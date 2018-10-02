While we are working on a procedure to simplify the process of running this pipeline on your own genomes, please use the following instructions to do so.

## Overview

The input.yaml file provides most of the required input parameters for the data in the input subdirectory. The other parameters are specific to the genome being annotated, and must be provided by the user. 

An example MG37 genome is provided with the CWL source, and a boilerplate suitable for using with a new genome is provided in the `skeleton_genome` directory. Additional example genomes may be downloaded from [http://pgap-data.s3.amazonaws.com/test_genomes.tgz](http://pgap-data.s3.amazonaws.com/test_genomes.tgz)

To use PGAP with your data, perform the following steps.

1. Copy the user_genome directory to a new directory.
1. Place a (multi)fasta file, [new sequence], containing your genome into this new directory.
1. Edit the genome.yaml file (see instructions below).
1. Edit the genome.template file (see instructions below).
1. Concatenate the main input file and the genome specific yaml files together.
1. Run the pipeline using this new, combined input file.

## Example Shell Code

```shell
(cwl) $ cp -r user_genome [new genome]
(cwl) $ cp [new sequence].fasta [new genome]/genome.fa
(cwl) $ nano -w [new genome]/genome.yaml
(cwl) $ nano -w [new genome]/genome.template
(cwl) $ cat input.yaml [new genome]/genome.yaml > [new genome]_input.yaml
(cwl) $ ./wf_pgap_simple.cwl [new genome]_input.yaml
```
## input.yaml

The `input.yaml` file contains user parameters for the CWL pipeline. The file format is [YAML](http://yaml.org/) and it contains the following entries:

1. **submit_block_template** location of template file.
1. **fasta** location of the fasta file.
1. **taxid** the organism ID from NCBI's taxonomy database.
1. **gc_assm_name** the name of genome.

Also enter only one of the following options:

* **completeness**: complete
* **tech**: wgs

## genome.template

The `genome.template` file is an [ASN.1 Text](https://www.ncbi.nlm.nih.gov/Structure/asn1.html) formatted file. It is almost, but not quite like JSON. It contains 3 main sections:

1. Submit-block
   1. Contact and their affiliation.
   1. List of authors for citation.
   1. date
1. Seqdesc - source
   1. A taxonomy description block with information from NCBI's taxonomy database.
1. Seqdesc - molinfo
   1. Information about the genomic molecule. 
