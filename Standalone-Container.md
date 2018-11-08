# Motivation

This version is designed for those want to run the pipeline without having to do a lot of setup. Note that it can only run on a single instance and does not allow you to choose a different CWL Platform. If that is what you need, please see the [Installation](Installation) instructions.

# Requirements

If you can run docker containers and have access to ~100GB of disk space, then you should be able to run this version. To get started, download and run this script: [setup_pgap_standalone.sh](https://github.com/ncbi/pgap/raw/master/scripts/setup_pgap_standalone.sh)

This will download the latest released [run_pgap_standalone.sh](https://github.com/ncbi/pgap/raw/master/scripts/run_pgap_standalone.sh) script, the required supplemental data, and several test genomes to get started. To test the installation, run the pipeline using one of the input.yaml files provided for each of the test genomes. For example:

```shell
$ wget https://github.com/ncbi/pgap/raw/master/scripts/setup_pgap_standalone.sh
$ ./setup_pgap_standalone.sh
  [required files are downloaded and extracted]
$ ./run_pgap_standalone.sh test_genomes/MG37/input.yaml
  [watch the progress reports and wait for some time.]
```
The results will appear in a new directory called output in the current working directory.
