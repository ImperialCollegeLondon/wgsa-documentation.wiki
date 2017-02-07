# The PAAR & SNPAR Protocols (PAARSNP)

A mechanism for highlighting presence / absence of genes and SNPs implicated in antimicrobial resistance.


## General Rules

* Genes or mutations are grouped into “sets” according to how they combine to confer resistance for each antibiotic. 

* Most sets consist of a single gene or mutation - i.e. often only a single mutation is required to confer resistance. It is possible for a single gene or SNP to belong to more than one set, for instance if they can confer resistance to more than one antibiotic.

* Identified resistance elements are aggregated into their sets and the sets segregated in "complete" and "partial".

* Complete sets can confer high or intermediate resistance, while partial sets can be intermediate or sensitive.

* Resistance can also be "inducible" (meaning that treatment with one antibiotic can confer resistance to another antibiotic) depending on the presence of extra elements.

* Other extra elements may cause a resistant set to become sensitive.

## PAAR (Presence/Absence-based Antibiotic Resistance)

### The PAAR library

* The library is defined as a collection of representative DNA sequences for known antibiotic resistance conferring genes. 

### Search Method

* The representative sequences are collated into a FASTA file and a BLAST library prepared. 

* Query assembly FASTA files are searched against the library using blastn. 

* At least 80% of the reference gene must be matched with at least 80% sequence identity. 

* Selected matches are then collated into the resistance sets and the sets segregated into “complete” and “partial”.

## SNPAR (SNP-based Antibiotic Resistance)

### The SNPAR library

* This comprises a collection of representative coding and RNA gene sequences and amino acid or nucleotide mutations in those sequences known to be implicated in AMR. 

### Search Method

* The representative DNA sequences are collated into a FASTA file and converted to a BLAST library. 

* Query assembly FASTA files are searched against the library using blastn. At least 80% of the reference gene must be matched with at least 80% sequence identity. 

* For each coding sequence mutation in the library, the appropriate codon is identified in the query sequence via the BLAST alignment and translated to check if it matches the resistance-causing amino acid. For RNA genes the specified nucleotide is checked directly. Identified mutations are then collated into the resistance sets, and the sets segregated into “complete” and “partial”.
