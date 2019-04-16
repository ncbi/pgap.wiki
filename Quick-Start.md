## Requirements

To run the PGAP pipeline you will need to be able to run Docker, and about 100GB
of storage for the supplemental data.

## Quick Start

Download the file using either
```shell
$ curl -OL https://github.com/ncbi/pgap/releases/download/2019-02-11.build3477/pgap.py```
or
```shell
$ wget https://github.com/ncbi/pgap/releases/download/2019-02-11.build3477/pgap.py
```
depending upon which utility your system has installed. If one does
not work, try the other.

Then try running the pipeline on the Mycoplasma genitalium genome provided with the installation:
```shell
$ chmod +x pgap.py
$ ./pgap.py --update # required files are downloaded and extracted
$ ./pgap.py -r test_genomes/MG37/input.yaml # watch the progress reports and wait for some time.]
```

## Bring Your Own Data

To run this pipeline using your own genomes, you will need three input
files. Instructions for preparing your data are in the [Input
Files](Input-Files) section.

1. A fasta file.
1. A YAML file containing metadata (usually called submol.yaml).
1. A YAML file the describes the pipeline inputs, including the above two files.

**Note that the pipeline outputs, while conforming to PGAP standards, are not suitable for submission to GenBank yet (we are working on this part!).**
