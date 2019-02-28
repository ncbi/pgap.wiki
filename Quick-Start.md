# PGAP in a single container

To run this pipeline using your own genomes, you will need three input files.

1. A fasta file.
1. A YAML file containing metadata (usually called submol.yaml).
1. A YAML file the describes the pipeline inputs, including the above two files.

Instructions for preparing your data are in the [Input Files](Input-Files) section.

## Requirements

To run the PGAP pipeline you will need to be able to run Docker, and about 100GB
of storage for the supplemental data.

## Quick Start

Download the file using either
```shell
$ curl -OL https://github.com/ncbi/pgap/raw/master/scripts/pgap.py
```
or
```shell
$ wget https://github.com/ncbi/pgap/raw/master/scripts/pgap.py
```
depending upon which utility your system has installed. If one does
not work, try the other.

Then try running the pipeline on the Mycoplasma genitalium genome provided with the installation:
```shell
$ chmod +x pgap.py
$ ./pgap.py --update # required files are downloaded and extracted
$ ./pgap.py test_genomes/MG37/input.yaml # watch the progress reports and wait for some time.]
```

Or run PGAP on your own data. Instructions for preparing your data are in the [Input Files](Input-Files) section.

**Note that the pipeline outputs, while conforming to PGAP standards, are not suitable for submission to GenBank (we are working on this part!).**
