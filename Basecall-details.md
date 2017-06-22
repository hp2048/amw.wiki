Refer to the basic information provided [here](https://community.nanoporetech.com/protocols/albacore-offline-basecalli/v/abec_2003_v1_revt_29nov2016/how-the-data-are-processed).

All base calling was performed using Albacore v1.2.1. However, Nanopore released v1.2.2 on the night of when I finished the base calling for all .tar.gz files. Release notes for v1.2.2 stated:
```
Albacore v1.2.2 release
Dear Nanopore Community,
We are releasing an updated version of Albacore (v1.2.2). Features of this release are:
1. Support for new chemistry
2. Minor bug fixes for software crashes
3. A reduction in the permitted time between strands when classifying a 1D^2 read. Previously a 1s window was used, this has now been reduced to 0.3s with the result that fewer false positives should now be identified.
```
It was obvious that 1D^2 base calling had to be redone. Once I get the new version running on NCI and if I have time and enough incentives then I may end up calling 1D^2 again. Otherwise current results are using v1.2.1.


Base called fast(a|q) files were merged using following command:
```
for i in `ls /short/nk44/minion_upload/*/basecalled_data/reads/*.fasta`
 do
 outname=`echo $i | cut -f1-6 -d '/'`/`basename $i .fasta | cut -f1,2,4 -d '_'`.fasta
 cat $i >> $outname
done
for i in `ls /short/nk44/minion_upload/*/basecalled_data/reads/*.fastq`
 do
 outname=`echo $i | cut -f1-6 -d '/'`/`basename $i .fastq | cut -f1,2,4 -d '_'`.fastq
 cat $i >> $outname
done
```

