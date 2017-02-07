# Description of WGSA GFF output

## Core Matches

### Example
```
{seqid}	{source}	{type}     {start}	{end}	{s}   {strand}	{phase}	{attributes}
##gff-version 3.2.1
ContigA	WGSA_Core	CDS_region	290     1000	90.2	+	0	ID=ContigA_290-1000;Name=fskA;Target=FskA 1 710;TargetLength=710;Note=Complete Match;Evalue=1e-100
ContigB	WGSA_Core	CDS_region	32900	35301	86.03	-	1	ID=ContigB_32900-35301;Name=grpA;Target=GrpA 2 2401;TargetLength=2499;Note=Partial Match;Evalue=1e-140
```

### Notes

* The score (`{s}`) is the percent identity to the reference allele.
* The `Name` attribute is the WGSA gene family name.
* `Target` is the reference allele identifier and the start-end of the match.

## MLST Matches

### Example

```
{seqid}	{source}	{type}	       {start}	{end} {s} {strand}  {phase}	{attributes}
ContigA	WGSA_MLST	genetic_marker	500     799	  98.5  +  	 1	ID=MLST_ContigA_500-799;Name=arcc;Target=arcc_1001 1 300;Note=Allele 1001;Evalue=1e-120
```

### Notes

* The score (`{s}`) is the percent identity to the reference allele.
* The `Name` attribute is the WGSA gene family name.
* `Target` is the reference allele identifier and the start-end of the match.

## PAARSNP Matches

### Example
```
{seqid}	{source}	{type}	{start}	{end}	{s}	{strand}	{phase}	{attributes}
ContigA	WGSA_PAAR	CDS	300	599	87.5	+	1	ID=PAAR_ContigA_300-599;Name=mecA;Target=mecA 1 399;Note=Methicillin;Evalue=1e-100;TargetLength=399
ContigB	WGSA_SNPAR	CDS	200	499	99.5	+	1	ID=SNPAR_23S_RNA_1;Name=23S_RNA_1;Target=23S_RNA 1 399;Evalue=1e-120;TargetLength=399
ContigB	WGSA_SNPAR	point_mutation	251	251	.	+	.	ID=SNPAR_23S_RNA_1_T52A;Name=23S_RNA_T52A;Parent=SNPAR_23S_RNA_1;Note=Erythromycin,Ciprofloxacin
ContigB	WGSA_SNPAR	CDS	1000	3000	99.0	+	1	ID=SNPAR_cpA_1;Name=cipA_1;Target=cipA1 1 2001;Evalue=1e-140;TargetLength=2001
ContigB	WGSA_SNPAR	point_mutation	1784	1784	.	+	.	ID=SNPAR_cpA_1_A262P;Name=cpA_A262P;Parent=SNPAR_cpA_1;Note=Cipidydoxin
```

### Notes on SNPAR

* Consists of two components - (1) the match to the SNPAR genes (type=CDS) (2) the individual resistance mutations (type=point_mutation)
* The CDS record describes the reference gene and match statistics. There can be 1 or more mutation records that cause an amino acid change leading to resistance. Each mutation should have a reference to a parent CDS feature.
