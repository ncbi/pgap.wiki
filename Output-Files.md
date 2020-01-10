Here are the expected output files for a successful annotation.
- **annot.fna:** Genomic sequence(s) in FASTA format, as provided on input
- **annot.faa:** Protein products annotated on the genome in FASTA format. The FASTA definition line is formatted as a type general identifier (gnl|extdb|<locus_tag>) plus the product name. You can provide the locus tag prefix of your choice in the input metadata YAML file (see the [Note about locus tags](Input-Files#Note-about-locus-tags), and how to prepare your [Input files](Input-Files)).
- **annot.gbk:** Annotated genomic sequence(s) in GenBank flat file format. Genes use the <locus_tag>, and protein_ids use the format extdb:<locus_tag>
- **annot.gff:** Annotation of the genomic sequence(s) in Generic Feature Format Version 3 (GFF3). Sequence identifiers (column 1) correspond to the identifier in the input FASTA file. Identifiers for genes use the format gene-locus_tags (gene-<locus_tag>), and identifiers for CDSs use the format cds-locus_tag (cds-<locus_tag>), matching locus tags in the annot.gbk file. Protein_ids use the format extdb:<locus_tag> similarly to the annot.faa file. Additional information about NCBI's GFF files is available at [README_GFF3.txt](ftp://ftp.ncbi.nlm.nih.gov/genomes/README_GFF3.txt).
- **annot.sqn:** Submission-ready annotated sequence(s). To submit the genome and the annotation to GenBank, please go to [the genome submission portal](https://submit.ncbi.nlm.nih.gov/subs/genome/).


