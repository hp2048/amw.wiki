##### Running albacore for .zip files
```
for i in `ls /short/nk44/minion_upload/*/raw_data/*.zip`
 do 
 dataid=`basename $i .zip`
 libkit=`echo $dataid | cut -f4 -d '_'`
 outputdir=`echo $i | cut -f1-5 -d '/'`/basecalled_data
 qsub -P nk44 \
 -o $outputdir/ \
 -N $dataid \
 -j oe \
 -q normal \
 -l walltime=00:30:00 \
 -l mem=12000MB \
 -l ncpus=16 \
 -l jobfs=100GB \
 -v dataid=$dataid,inputfile=$i,outputdir=$outputdir,flowcell=FLO-MIN107,libkit=$libkit,configfile=r95_450bps_linear.cfg \
 runAlbacore.sh
done
```
##### Running albacore for .tar.gz files
```
for i in `ls /short/nk44/minion_upload/*/raw_data/*.tar.gz`
 do 
 dataid=`basename $i .tar.gz`
 libkit=`echo $dataid | cut -f4 -d '_'`
 outputdir=`echo $i | cut -f1-5 -d '/'`/basecalled_data
 qsub -P nk44 \
 -o $outputdir/ \
 -N $dataid \
 -j oe \
 -q normal \
 -l walltime=00:30:00 \
 -l mem=12000MB \
 -l ncpus=16 \
 -l jobfs=100GB \
 -v dataid=$dataid,inputfile=$i,outputdir=$outputdir,flowcell=FLO-MIN107,libkit=$libkit,configfile=r95_450bps_linear.cfg \
 runAlbacore.sh
done
```
##### Creating archive files on Mac
```
for ((i=0;i<=10;i++))
do
tar -czf LastName_FlowCellID_RunID_LibKit_$i.tar.gz \
/Library/MinKNOW/data/reads/XXXXXXXXXXXX/fast5/$i .
done
```
###### NOTES:
FlowCellID be replaced by the flowcell ID that you have used.
RunID be replace by Run1,Run2 etc or something unique with only **alphanumeric** characters only.
Options for LibKit are as follows:
1. 1D^2  = SQK-LSK308
2. Rapid = SQK-RAD002
3. 1D    = SQK-LSK108

It will create lot of hard work later if one doesn't follow this guidelines in naming their files as analysis relies on this naming convention.

##### Useful commands:
Some of these commands have been borrowed/modified from the original commands available at [here](https://github.com/stephenturner/oneliners).

###### Print sequence IDs and their lengths in sorted order
```
cat input.fasta | awk '$0 ~ ">" {print c; c=0;printf substr($0,2,100) "\t"; } $0 !~ ">" {c+=length($0);} END { print c; }' | sort -g -k5,5
```
###### Get the length of the longest sequence
```
cat input.fasta | awk '$0 ~ ">" {print c; c=0;printf substr($0,2,100) "\t"; } $0 !~ ">" {c+=length($0);} END { print c; }' | sort -g -k5,5 | tail -n1
```
* Replacing `tail` with `head` will give you the shortest sequence.
* You can use `*.fasta` wildcards to process all of your fasta at once.

###### Get the fasta file out of the .tar.gz archive
```
tar -xf archive.tar.gz */*/*.fasta
```
This should create a directory structure too with the fasta file inside it.