## MLST Assignment

1. The reference MLST schema for each organism is imported into WGSA, along with representative loci. A SHA-1 hash digest of each sequence is generated to uniquely identify the allele.

1. Each assembly is searched against a representative of each locus from the appropriate schema using "`blastn -perc_identity 70.0 -evalue 1.0E-40 -max_target_seqs 10 -penalty -1 -reward 1`". The SHA-1 digest of each matching sequence is then compared to the schema to produce a set of loci assignments.

1. The loci assignments are used to generate the ST code as according to the schema.

1. If a novel allele is identified, it is given a temporary code beginning with 'WS#'. If the allele is added to the reference schema, this will be imported into WGSA during updates, and the alleles renamed to the reference name. Temporary codes are comparable across independently uploaded collections.

1. Similarly if a novel ST is identified, whether due to a novel allele or novel combination of alleles, then a temporary code beginning with 'W' is assigned.