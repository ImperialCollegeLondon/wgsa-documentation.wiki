The PAAR & SNPAR Protocols
A mechanism for highlighting presence / absence of genes and SNPs implicated in antimicrobial resistance.

PAAR (Presence/Absence-based Antibiotic Resistance)
The PAAR library
The library is defined as a collection of representative DNA sequences for known antibiotic resistance conferring genes. 
Genes are grouped into “sets”, with all members of a set required to be present in the query assembly in order to confer resistance. 
Most sets consist of a single gene. It is possible for a single gene to belong to more than one set.
Search Method
The representative sequences are collated into a FASTA file and a BLAST library prepared. 
Query assembly FASTA files are searched against the library using blastn. 
At least 80% of the reference gene must be matched with at least 80% sequence identity. 
We can provide individual gene thresholds as validation proceeds. 
Selected matches are then collated into the resistance sets and the sets segregated into “complete” and “partial”.
Proposed Extensions
Adding negative modifiers - e.g. leader peptides that remove resistance if present.
Allowing recovery of high sequence identity fragments caused by poor gene assembly - e.g. matches >90% identity and most/whole gene is present in multiple parts. 

SNPAR (SNP-based Antibiotic Resistance)
The SNPAR library
This comprises a collection of representative gene sequences and amino acid mutations in those sequences known to be implicated in AMR. 
Mutations are grouped into sets, as done with the PAAR library. As previously mentioned, most sets consist of a single mutation.
Search Method
The representative DNA sequences are collated into a FASTA file and converted to a BLAST library. 
Query assembly FASTA files are searched against the library using blastn. At least 80% of the reference gene must be matched with at least 80% sequence identity. 
For each mutation in the library, the appropriate codon is identified in the query sequence via the BLAST alignment and translated to check if it matches the resistance-causing amino acid. Identified mutations are then collated into the resistance sets, and the sets segregated into “complete” and “partial”.
PAARSNP Report Contents
Basic BLAST match statistics for each identified gene.
Complete and partial sets of resistance genes.
Complete and partial sets of resistance mutations.

Also combined with SNPAR results to provide an aggregated set of resisted antimicrobials.