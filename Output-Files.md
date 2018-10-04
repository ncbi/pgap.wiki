Here are the expected output files for a successful annotation. Note that they are not suitable for submission to GenBank (we are working on this part!).
- **annot.fna:** FASTA format of the genomic sequence(s), as provided on input
- **annot.faa:** FASTA format of the protein products annotated on the genome. The FASTA definition line is formatted as a type general identifier (gnl|extdb|pgaptmp_*) plus the product name.
- **annot.gbk:** GenBank flat file format of the genomic sequence(s). This file includes the annotation and the genomic sequence. Genes use the arbitrary locus_tag pgaptmp_\*, and protein_ids use the format extdb:pgaptmp_\*
- **annot.gff:** Annotation of the genomic sequence(s) in Generic Feature Format Version 3 (GFF3). Sequence identifiers (column 1) correspond to the identifier in the input FASTA file. Identifiers for genes use the format gene-locus_tags (gene-pgaptmp_\*), and identifiers for CDSs use the format cds-locus_tag (cds-pgaptmp_\*), matching locus tags in the annot.gbk file. Protein_ids use the format extdb:pgaptmp_\* similarly to the annot.faa file. Additional information about NCBI's GFF files is available at [README_GFF3.txt](ftp://ftp.ncbi.nlm.nih.gov/genomes/README_GFF3.txt).
- **annot-gb.ent:** ASN format of the annotated genomic sequence(s).


