#### Base call using albacore v1.2.1:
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
It is obvious that 1D^2 base calling needs to be redone. Once I get the new version running on NCI and if I have time and enough incentives then I may end up calling 1D^2 again. Otherwise current results are using v1.2.1.

One *.fastq and one *.fasta containing identical set of sequences were generated for each *.tar.gz and *.zip file that was uploaded. These files can be found at ftp://130.56.254.90/pub/minion_upload/`your_lastname`/basecalled_data/reads/.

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

**All *.fasta and *.fastq files for each user were concatenated into merged usable file that can be found at ftp://130.56.254.90/pub/minion_upload/`your_lastname`/basecalled_data/.**

I have generated summary statistics from *.fasta file and they can be found in a text file next to merged *.fasta file. Following is the tabular output for everyone's summary data.


| FileName               | LibKit     | Lib Type | # of bases | # of sequences | GC% | Mean read length | Median read length | Longest read length | Shortest read length | N50   | N90  |
|------------------------|------------|:--------:|-----------:|---------------:|----:|-----------------:|-------------------:|--------------------:|---------------------:|------:|-----:|
| Aitken FAH05303        | SQK-LSK308 | 1D^2     | 713130447  | 93854          | 46  | 7598             | 4866               | 674505              | 11                   | 11387 | 3519 |
| Chandler FAH05313      | SQK-RAD002 | Rapid    | 316577671  | 101735         | 45  | 3111             | 1169               | 888759              | 5                    | 8735  | 1189 |
| Furlan FAH05510        | SQK-LSK308 | 1D^2     | 1182305279 | 119977         | 39  | 9854             | 4271               | 1994265             | 33                   | 24555 | 4075 |
| Hall FlowCellID        | SQK-LSK108 | 1D       | 10017519   | 3999           | 45  | 2505             | 2355               | 9123                | 52                   | 2632  | 1785 |
| Hill FAH05307          | SQK-LSK108 | 1D       | 1663504555 | 144074         | 49  | 11546            | 4233               | 458847              | 5                    | 30740 | 5045 |
| Hu FAH05731            | SQK-LSK108 | 1D       | 570192909  | 188068         | 46  | 3031             | 2815               | 235716              | 5                    | 3454  | 1968 |
| Irinyi FAH05181        | SQK-LSK108 | 1D       | 76860492   | 28530          | 50  | 2694             | 1519               | 773543              | 5                    | 4331  | 1225 |
| mahar FAH05058         | SQK-LSK308 | 1D^2     | 1375032123 | 190608         | 37  | 7213             | 3021               | 1563673             | 35                   | 18814 | 3192 |
| Milburn FAH05717       | SQK-LSK108 | 1D       | 443251164  | 42892          | 41  | 10334            | 3042               | 390923              | 5                    | 30591 | 4277 |
| Nekrasov FAH05241      | SQK-RAD002 | Rapid    | 69523117   | 11437          | 49  | 6078             | 1596               | 1133404             | 5                    | 49924 | 2212 |
| parajuli FAH05196      | SQK-RAD002 | Rapid    | 2162407181 | 211358         | 50  | 10231            | 3126               | 499947              | 5                    | 33730 | 3746 |
| Park FAH06757          | SQK-RAD002 | Rapid    | 156692620  | 24085          | 56  | 6505             | 1876               | 1498654             | 5                    | 21745 | 2851 |
| Ranjard FlowCellID     | SQK-LSK108 | 1D       | 551836996  | 75138          | 41  | 7344             | 4335               | 1422147             | 5                    | 13723 | 3834 |
| Razook FAH05336        | SQK-LSK108 | 1D       | 3418413904 | 388568         | 25  | 8797             | 4591               | 261316              | 5                    | 18088 | 4188 |
| Simonsen FAH05508      | SQK-RAD002 | Rapid    | 64809301   | 6755           | 48  | 9594             | 1248               | 2069763             | 5                    | 47195 | 5896 |
| Soetanto FAH05162      | SQK-LSK108 | 1D       | 833676138  | 126961         | 33  | 6566             | 3548               | 392003              | 5                    | 12718 | 2882 |
| Vaughn FAH05403        | SQK-LSK308 | 1D^2     | 1472279233 | 472162         | 46  | 3118             | 2266               | 1832791             | 36                   | 4580  | 1537 |
| Wong Kanagroo19        | SQK-LSK108 | 1D       | 1690867545 | 355660         | 40  | 4754             | 3537               | 1087316             | 5                    | 7030  | 2475 |