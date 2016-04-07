## The variation filter

* During the reference assignment task each locus is also screened for the total number of differences between the query and reference loci.
* After the initial screen an average mutation rate across the genome is determined .
* The matches are then iterated through again and the number of differences checked to see if it falls outside what we would expect. 
  * This is done by assuming that mutation counts would show a Poisson distribution (i.e. that the mutational events happen independently. 

## Creating the variation filter
  * The mutation rate is then scaled by multiplying by the number of nucleotides in the locus to produce an expected number of mutations.