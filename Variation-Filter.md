## The variation filter

The variation filter is used to identify and remove loci that show an unusually large (or small in more distant comparisons)  number of variant sites given the mutation rate over the rest of the genome. For this we assume that the distribution of mutations amongst loci should approximate a Poisson variation, and exclude loci that fall outside of a predetermined probability threshold. "Excessively" variant loci are likely to be so due to either (a) erroneous assembly - not unlikely when dealing with significant numbers of genomes 

## Determining the threshold

The ideal threshold is still under investigation, and may change in the future, however the following approach is applied.


## Creating the variation filter

1 During the reference assignment task each locus is also screened for the total number of differences between the query and reference loci.
1 After the initial screen an average mutation rate across the genome is determined .
1 This is done by assuming that mutation counts would show a Poisson distribution (i.e. that the mutational events happen independently. 

  * The mutation rate is then scaled by multiplying by the number of nucleotides in the locus to produce an expected number of mutations.