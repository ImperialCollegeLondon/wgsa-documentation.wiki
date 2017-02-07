# Introduction

Genotyphi is a sequence-based typing method for _Salmonella_ Typhi developed by Wong et al 2016 [Wong et al, 2016](http://www.nature.com/articles/ncomms12827/), with software available from [https://github.com/katholt/genotyphi](https://github.com/katholt/genotyphi). WGSA uses an in-house implementation designed to work with assembly output rather than mapping to CT18, and has been tested to ensure it provides the same assignments.

# Method

1. Genotyphi SNP-containing loci are BLASTed against the assembly with `blastn -task blastn -perc_identity 80.0 -evalue 1.0E-60 -max_target_seqs 200 -penalty -1 -reward 1`.

1. For each variant location the best (highest percent identity) overlapping match is selected and the nucleotide at the variant position is noted.

1. Each variant is then compared to the diagnostic variants from the genotyphi schema, and processed according to the rules encoded in the original genotyphi script.

1. Finally the result and the number of matched sites is reported to the user. If not all sites are matched it is possible that the incorrect assignment can be given.