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

