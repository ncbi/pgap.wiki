The input.yaml file provides most of the required input parameters for the data in the input subdirectory. The other parameters are specific to the genome being annotated, and must be provided by the user. An example MG37 genome is provided with the CWL source, which may be run thusly.

```shell
(cwl) ~/pgap-2018-09-18.build3030-beta$ cat input.yaml MG37/input.yaml > mg37_input.yaml
(cwl) ~/pgap-2018-09-18.build3030-beta$ ./wf_pgap_simple.cwl mg37_input.yaml
```