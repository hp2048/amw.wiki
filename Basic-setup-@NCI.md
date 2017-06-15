#### Albacore base-calling software can be downloaded and installed on NCI as follows
```
mkdir -p $HOME/myapps/albacore/1.1.1  ###change 1.1.0 to reflect the version of albacore software
mkdir $HOME/mypackages
cd $HOME/mypackages
wget https://mirror.oxfordnanoportal.com/software/analysis/ont_albacore-1.1.1-cp35-cp35m-manylinux1_x86_64.whl
module load python3/3.5.2
pip3 install ont_albacore-1.1.1-cp35-cp35m-manylinux1_x86_64.whl --ignore-installed --prefix $HOME/myapps/albacore/1.1.1
export PYTHONPATH=$HOME/myapps/albacore/1.1.1/lib/python3.5/site-packages
export PATH=$PATH:$HOME/myapps/albacore/1.1.1/bin
read_fast5_basecaller.py -h
read_fast5_basecaller.py -l
##how to run the software
read_fast5_basecaller.py -i /inputdir/with/fast5/files/ -t threads -s /my/output/directory/ -c r94_450bps_linear.cfg -o fastq,fast5 -q 1000000
```

#### Creating a module file for easy usage of the albacore software as follows:

```
mkdir -p $HOME/mymodules/albacore
nano $HOME/mymodules/albacore/1.1.1
```
Add following text into the file

```
#%Module1.0#####################################################################
source /opt/Modules/extensions/extensions.tcl
proc ModulesHelp { } {
        puts stderr "\tAdds albacore bin directory to the path"
}
module-whatis    "albacore"
soft-prereq python3/3.5.2
set albacoreversion 1.1.1
prepend-path PATH ~/myapps/albacore/1.1.1/bin
prepend-path PYTHONPATH ~/myapps/albacore/1.1.1/lib/python3.5/site-packages
```
PLEASE NOTE: I am not expert in the usage of modules, but if someone can help us down the track then modules can be very useful.

Add the following in your `~/.bash_profile` at the end of the file using `nano` software:

```
module use -a $HOME/mymodules
```

#### Downloading and installing poretools software

```
cd $HOME/mypackages
git clone https://github.com/arq5x/poretools
mkdir -p $HOME/myapps/poretools/0.6.0/lib/python2.7/site-packages
module load python/2.7.11 python/2.7.11-matplotlib gcc/system mpi4py petsc/3.4.3 openmpi/1.6.3 hdf5/1.8.10p
export HDF5_VERSION=1.8.10
export PYTHONPATH=$HOME/myapps/poretools/0.6.0/lib/python2.7/site-packages:$PYTHONPATH
cd poretools
python2.7 setup.py install --prefix=$HOME/myapps/poretools/0.6.0 ##go for a coffee now
#you will have to rerun the above command as there are some errors thrown
#File "Cython/Compiler/Visitor.py", line 286, in Cython.Compiler.Visitor.CythonTransform.__call__ (/short/z00/aab900/python/Cython-0.24/Cython/Compiler/Visitor.c:6795)
#I think it is due to /short/z00/aab900 file permissions
#Will consult with NCI later to solve it
#For now, run the command again
python2.7 setup.py install --prefix=$HOME/myapps/poretools/0.6.0
```

#### Creating the module file for poretools

```
mkdir -p $HOME/mymodules/poretools
nano $HOME/mymodules/poretools/0.6.0
```

Add the following into the file

```
#%Module1.0#####################################################################
source /opt/Modules/extensions/extensions.tcl
proc ModulesHelp { } {
        puts stderr "\tAdds poretools bin directory to the path"
}
module-whatis    "poretools"
soft-prereq python/2.7.11
soft-prereq python/2.7.11-matplotlib
set poretoolsversion 0.6.0
prepend-path PATH ~/myapps/poretools/0.6.0/bin
prepend-path PYTHONPATH ~/myapps/poretools/0.6.0/lib/python2.7/site-packages
```

If you have added `module use -a $HOME/mymodules` line to your `/.bash_profile` then you can run `module avail` command to see what software are available as modules. One can load the module for a software by running `module load poretools/0.6.0` to load poretools. Now the binary for poretools will be in your path.

Usage of modules is highly recommended since there are many updates to albacore and this can help you maintain all versions of albacore for your need and use as required. Please see `albacore_poretools.sh` for how to run these two software in tandem to get fastq and fasta files.

#### Creating new directories for shared resources
 All new directories created that need to be shared by all members of the group should have appropriate `rwx` permissions. Therefore, we will be using [setfacl](http://linuxcommand.org/man_pages/setfacl1.html) access control utility. I have taken the liberty to create `software` (for binaries), `packages` (for downloaded package src), `modules` (for modules), and `reference` (for reference datasets). Following commands ensure that new directories are created and appropriate permission set for future use. 

```
newdir=/short/nk44/software
mkdir $newdir
chmod -R g+s $newdir ## to attach the sticky bit (don't know what it means but is recommended @ http://tinyurl.com/mbggvm4)
chmod -R g+rwx $newdir ## to change the permissions of files to make it group read/write/executable
setfacl -R -m g::rwx $newdir ## set access control for existing files
setfacl -d -m g::rwx $newdir ## set default access control for new files/directories
```
#### Passwordless entry to Raijin:

1. Check if you have `.ssh/id_rsa.pub` file available on your computer by typing in `cat ~/.ssh/id_rsa.pub` in the Terminal. Go to step 5 if you do.
1. If you have the file then a large string of characters will be visible on the terminal. (e.g. `ssh-rsa adfadffafdafaufa................ username@computename`). This is called public SSH key which will be required for interacting with a remote machine.
1. If you don't have that file then you will get a message saying `No such file or directory`. Then you need to create SSH public key.
1. Run `ssh-keygen` command in the Terminal. Hit enter when prompted. DO NOT enter any values there. If command runs successfully then you will have the SSH keys for your computer.
1. Run `cat ~/.ssh/id_rsa.pub` command to get the value of the key.
1. Log in to Raijin using `ssh raijinusername@raijin.nci.org.au` command. Enter your designated password when prompted and hit `Enter`.
1. Run `nano .ssh/authorized_keys` to open the file containing authorized keys.
1. Paste you SSH Key in a new line followed by 'Ctrl+X' to exit and 'Y' to save changes.
1. This will make sure that you don't have to type in your password and when you want to login in to Raijin.

Further details about SSH can be found at [here](https://opus.nci.org.au/display/Help/Using+SSH+keys)

#### Modifying `~/.ssh/config` file on your local computer for quick login 

Run `nano ~/.ssh/config` command in terminal to open the file and add the following:
```
host n ##this n can be anything you want to remember Raijin by.
hostname raijin.nci.org.au
user "username" ##replace this with you Raijin username
```
Enter `Ctrl-X` followed by `Y` to exit and save respectively.
Now you can log into Raijin by typing `ssh n` and it will take you Raijin.   

#### Modifying .bash_profile

`.bash_profile` file can be modified to record all commands that we run with a very long history maintained in `.bash_history` file. I have added following lines in my `.bash_profile` file for achieving this goal. This allows me to search for commands that I have run in the past.

```
if [ -f /etc/bashrc ]; then
    . /etc/bashrc
fi
export HISTCONTROL=ignoreboth
export HISTSIZE=1000
export HISTFILESIZE=1000000000
export PROMPT_COMMAND='history -a'
```

To search for command history, we can use `grep` if you can remember the keyword to search for. For example, one can run `grep poretools ~/.bash_history` to search for all occurrences of poretools in previous commands you have run. You can get the context lines by adding `-C 10` (10 lines around the search term) or `-A 10` (10 lines after the search pattern) or `-B 10` (10 lines before the search term) as arguments. So one can `grep -A 10 poretools ~/.bash_history` for retrieving all commands containing poretools as the search word and 10 lines following it. If you do that, you will also notice that some numbers are displayed too like `#1471576598`. This is the [UNIX time](https://en.wikipedia.org/wiki/Unix_time) when command was run and one can use the converter [here](https://www.epochconverter.com/) to get the human time. 

#### Copying data to Raijin

From your local computer to Raijin
```
rsync -avP /path/to/file/on/local/computer raijinusername@raijin.nci.org.au:/path/to/file/on/raijin ##if you have modified your .ssh/config file then you can use the following as well
rsync -avP /path/to/file/on/local/computer n:/path/to/file/on/raijin ##assuming n represent the .ssh connection you specified
```

