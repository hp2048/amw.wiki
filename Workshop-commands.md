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
for i in `ls /short/nk44/minion_upload/*/raw_data/*.tar.gz `
 do 
 dataid=`basename $i .tar.gz`; libkit=`echo $dataid | cut -f4 -d '_'`
 outputdir=`echo $i | cut -f1-5 -d '/'`/basecalled_data 
 config=/short/nk44/software/albacore/1.2.1/lib/python3.5/site-packages/albacore/data_versioned/r95_450bps_linear.cfg
 if [[ $libkit == "SQK-LSK308" ]]
  then 
  config=/short/nk44/software/albacore/1.2.1/lib/python3.5/site-packages/albacore/data_versioned/r95_450bps_1dsq.cfg 
 fi 

 qsub \
 -P nk44 \
 -o $outputdir/ \
 -N $dataid \
 -j oe \
 -q normal \
 -l walltime=00:30:00  \
 -l mem=12000MB \
 -l ncpus=16 \
 -l jobfs=100GB \
 -v dataid=$dataid,inputfile=$i,outputdir=$outputdir,flowcell=FLO-MIN107,libkit=$libkit,configfile=$config \
 runAlbacore.sh
done
```
##### Creating archive files on Mac
```
for ((i=0;i<=10;i++))
do
tar -czf LastName_FlowCellID_RunID_LibKit_$i.tar.gz \
-C /Library/MinKNOW/data/reads/XXXXXXXXXXXX/fast5/$i .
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

###### Get summary statistics of fasta file
```
perl -lne 'if($_=~/>/){push(@l,length($s));$s="";}else{$s.=$_;$total+=length($_);$gc+=$_=~tr/[GC]//;$ncount+=$_=~tr/N//;}END{push(@l,length($s));shift@l;@l=sort{$b<=>$a}@l;print"Total length of all contigs = $total bp";print"Total number of contigs = ".scalar(@l);print"GC percent=".(($gc*100)/$total)."%";print"Number of Ns in all contigs = $ncount";print"Mean contig length=".($total/scalar(@l))." bp";print"Median contig length = ".($l[int(scalar(@l)/2)])." bp";print"Longest contig length = $l[0] bp";print"Shortest contig length = $l[$#l] bp";$n9p=0;$n5p=0;foreach(@l){$n+=$_;if($n>=$total*0.5 && $n5p==0){print"N50 = $_ bp";$n5p=1}elsif($n>=$total*0.9 && $n9p==0){print"N90 = $_ bp";$n9p=1}}}' INPUT.FASTA
```
NOTE: Change INPUT.FASTA to your file name.

###### Get sequences larger than 100000 KB for blasting
```
##Count reads greater than 100000 in length
perl -lne 'if($_=~/(>.*)/){$h=$1}else{$s=$_; $seq{$h}=$s if (length($s)>100000)} END { map { print "$_\n$seq{$_}" } keys %seq }' INPUT.fasta | grep -c '>'
##If the number is between 2-10 then stick with it and go to the next command
##if the number is 0 then try reducing the 100000 to something smaller and see if you can get numbers between 2-10 for blasting
perl -lne 'if($_=~/(>.*)/){$h=$1}else{$s=$_; $seq{$h}=$s if (length($s)>100000)} END { map { print "$_\n$seq{$_}" } keys %seq }' INPUT.fasta >output.verylong.fasta
```
NOTE: Change the number 100000 to a smaller/bigger number 