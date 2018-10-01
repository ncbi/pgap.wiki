# Requirements

To run the PGAP pipeline you will need Linux, Docker, CWL (Common
Workflow Language), and about 30GB of supplemental data. We provide
instructions here for running under the CWL reference implementation,
cwltool.

# Quick start

These instructions assume that you have a python virtualenv, pip, and
docker installed. We provide more details about how to install these
prerequisites below.

```shell
~$ python3 -m venv cwl
~$ source cwl/bin/activate
(cwl) ~$ pip install -U pip
(cwl) ~$ pip install -U wheel setuptools
(cwl) ~$ pip install -U cwltool[deps] PyYAML cwlref-runner
(cwl) ~$ wget -qO- https://github.com/ncbi/pgap/archive/2018-09-18.build3030-beta.tar.gz | tar xvz
(cwl) ~$ cd pgap-2018-09-18.build3030-beta
(cwl) ~/pgap-2018-09-18.build3030-beta$ ./scripts/fetch_supplemental_data.sh
(cwl) ~/pgap-2018-09-18.build3030-beta$ cat input.yaml MG37/input.yaml > mg37_input.yaml
(cwl) ~/pgap-2018-09-18.build3030-beta$ ./wf_pgap_simple.cwl mg37_input.yaml
```
# Installation

## Retrieving the CWL code

The CWL software is available at GitHub at
https://github.com/ncbi/pgap. Download source code package for
the latest release, which is located at
https://github.com/ncbi/pgap/releases, and extract the code.

```shell
(cwl) ~$ wget -qO- https://github.com/ncbi/pgap/archive/2018-09-18.build3030-beta.tar.gz | tar xvz
```

## Download the Supplemental Data

The supplemental data is stored on S3. It is versioned, and must match
the CWL and Docker versions. A handy script to download the matching
version is provided in the CWL source tree. This will download and
extract the data to the input subdirectory.

```shell
(cwl) ~/pgap-2018-09-18.build3030-beta$ ./scripts/fetch_supplemental_data.sh
```