# Motivation

This version is designed for those want to get run the pipeline without having to do a lot of setup. 

# Requirements

## Docker

Detailed instructions are found on the docker website, [Docker Install](https://docs.docker.com/install/). Afterwards you should be able to successfully execute:

```shell
(cwl) $ docker run hello-world
```

# Scripts

Download and run this script: [setup_pgap_standalone.sh](https://github.com/ncbi/pgap/raw/master/scripts/setup_pgap_standalone.sh)

This will download the run script, the required supplemental data, and several test genomes to get started. Run the pipeline using the provided input.yaml file for one of the test genomes. 

```shell
$ wget https://github.com/ncbi/pgap/raw/master/scripts/setup_pgap_standalone.sh
$ ./setup_pgap_standalone.sh
  [required files are downloaded and extracted]
$ ./run_pgap_standalone.sh test_genomes/MG37/input.yaml
  [watch the progress reports and wait for some time.]
```
The results will appear in a new directory called output in the current working directory.
