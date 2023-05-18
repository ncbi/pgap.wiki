This guide is intended to quickly get you up and running with PGAP. If you have any questions please read the [FAQs](https://github.com/ncbi/pgap/wiki/FAQ), watch [this webinar](https://www.youtube.com/watch?v=pNn_-_46lpI) or look over the rest of the [documentation](https://github.com/ncbi/pgap/wiki).

## Requirements

To run the PGAP pipeline you will need:
* Python (version 3.6 or higher), 
* the ability to run Docker (see https://docs.docker.com/install/ if it is not already installed), Singularity, or Podman
* about 100GB of storage for the supplemental data and working space,
* and 2GB-4GB of memory available per CPU used by your container.
* The CPU must have SSE 4.2 support (released in 2008).

## To Note
Our software development and the bulk of our testing is conducted in Docker containers on single 8 CPU 32 GB RAM and 16 CPU 64 GB RAM Linux CentOS 7 machines. We have limited experience executing in non-Docker containers (Singularity or Podman) or on Mac and Windows machines. We do not have the resources to help troubleshoot issues with these platforms, or with running PGAP on distributed compute clusters.
 
Before opening an [Issue](https://github.com/ncbi/pgap/issues), please test your installation with the Mycoplasma genitalium genome distributed with the software (MG37), as described below, to verify that your platform is configured correctly. If this test doesn't succeed, try reinstalling fresh. Please also consult the [FAQs](https://github.com/ncbi/pgap/wiki/FAQ).

## Quick Start

Download the file using either
```shell
$ curl -OL https://github.com/ncbi/pgap/raw/prod/scripts/pgap.py
```
or
```shell
$ wget -O pgap.py https://github.com/ncbi/pgap/raw/prod/scripts/pgap.py
```
depending upon which utility your system has installed. If one does
not work, try the other.

Install the pipeline. By default it will install in `$HOME/.pgap`, but this location can be changed by setting environmental variable `PGAP_INPUT_DIR`.
```shell
$ chmod +x pgap.py
$ ./pgap.py --update # required files are downloaded and extracted
```
Run the pipeline on the Mycoplasma genitalium genome provided with the installation:
```shell
$ ./pgap.py -r -o mg37_results $HOME/.pgap/test_genomes/MG37/input.yaml # watch the progress reports and wait for some time.]
```

Output will be located in the `mg37_results` subdirectory as specified by the `-o` flag. If that directory exists, then a new directory will be created, with a version number appended.

## Bring Your Own Data

To run this pipeline using your own genomes, you will need three input
files, all in the same directory. Instructions for preparing your data are in the [Input
Files](Input-Files) section.

1. A fasta file.
1. A YAML file containing metadata (usually called `submol.yaml`).
1. A YAML file that describes the pipeline inputs, including the above two files.

## Useful options

To get a complete list of options, use the `-h` flag. However, here are some notable options.

| Command | Description |
| ------- | ----------- |
| `-r, --report-usage-true`  | Report to NCBI whenever the pipeline is run. |
| `-n, --report-usage-false` | Do not report to NCBI. |
| `-o path, --output path`   | Output directory to be created, which may include a full path. |
| `--ignore-all-errors`      | Ignore errors from quality control analysis, in order to obtain a draft annotation. |
| `--no-internet`            | Disable internet access for all programs in pipeline. |
| `-D <path>, --docker <path>` | Docker-compatible executable (e.g. docker, podman, singularity), which may include a full path like /usr/bin/docker |
| `--taxcheck`               | Also calculate the Average Nucleotide Identity to type assemblies |
| `--taxcheck-only`          | Only calculate the Average Nucleotide Identity to type assemblies, do not run PGAP|
| `--auto-correct-tax`       | Override the organism provided in the input YAML file, if the taxcheck predicts a different organism with high confidence. Use in combination with the `--taxcheck` flag |
| `-d, --debug`              | Debug mode. Retain intermediate files needed for [investigating failures](https://github.com/ncbi/pgap/wiki/FAQ) |