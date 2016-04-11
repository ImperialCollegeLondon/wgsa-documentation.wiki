## The variation filter

The variation filter is used to identify and remove loci that show an unusually large (or small in more distant comparisons)  number of variant sites given the mutation rate over the rest of the genome. For this we assume that the distribution of mutations amongst loci should approximate a Poisson variation, and exclude loci that fall outside of a predetermined probability threshold. "Excessively" variant loci are likely to be so due to either (a) erroneous assembly - not unlikely when dealing with significant numbers of genomes or (b) the result of lateral gene transfer.

## Determining the threshold

The ideal threshold is still under investigation, and may change in the future, however the following approach is applied. For a given pair of assemblies we would expect to observe twice as many loci as the size of the core, so the first calculation is 1 / (2 x core families). At this point it would expected to use the number of comparisons in the calculation to further lower the threshold. However, this makes calculations between collections not directly comparable, so we use a fixed size of comparisons that takes into account the large number comparisons we expect to run in WGSA. Thus the final threshold calculation is:

> 1 / (100000 x 2 x C) where C is the number of core families.

## Creating the variation filter

1. During the reference assignment task each locus is also screened for the total number of differences between the query and reference loci.

1. After the initial screen an average mutation rate across the genome is determined .

1. Then the pairs of loci are iterated through again

1. The mutation rate is then scaled by multiplying by the number of nucleotides in the locus to produce an expected number of mutations. If the expected number is below 1 a minimum value of 1 is used.

1. The expected value is used as the mean of a poisson curve and the cumulative probability of observing that many mutations or more is determined. Or the inverse of the number of mutations is below the mean (i.e. fewer may be observed than expected).

1. Loci that fail to meet the threshold are noted and excluded from further comparisons.