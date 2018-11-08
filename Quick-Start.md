# A Simpler Version

If you want an even quicker start, please see the [Standalone Container](Standalone-Container) page.

# Requirements

To run the PGAP pipeline you will need Linux, Docker, CWL (Common
Workflow Language), and about 30GB of supplemental data. We provide the
instructions for running under the CWL reference implementation,
cwltool.

# Quick Start

These instructions assume that you have a python virtualenv, pip, and
docker installed. We provide more details about how to install these
prerequisites in the [installation guide](Installation).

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
