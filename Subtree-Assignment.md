## Purpose

* Sub-cluster assemblies in taxonomically close sub-groups for easier browsing and integration with public datasets.
* Generating a profile of variation within the query assembly. This profile can then be used to identify loci that contain a smaller or larger than expected number of mutations.

## Identifying the subgroup

* For each of the reference assemblies a core search has been pre-calculated and positions that vary from the reference genes noted. After the core search has been run on the query, these positions are searched for in the query assembly and each match counted. The reference assembly with the highest number of matches is selected as the best representative and the assembly assigned to that subgroup.

## Generating the variable loci filter

* During the reference assignment task each locus is also screened for the total number of differences between the query and reference loci.
* After the initial screen an average mutation rate across the genome is determined .
* The matches are then iterated through again and the number of differences checked to see if it falls outside what we would expect. 
  * This is done by assuming that mutation counts would show a Poisson distribution (i.e. that the mutational events happen independently. 
  * The mutation rate is then scaled by multiplying by the number of nucleotides in the locus to produce an expected number of mutations.