**Does Docker need to be installed on my machine?**

> Not necessarily. You need Docker or Docker-compatible software, such as Singularity or podman. By default the pipeline runs in a Docker container. If you wish to use a compatible container technology instead, provide the path to the executable to [pgap.py](https://github.com/ncbi/pgap/raw/prod/scripts/pgap.py) with the parameter `--docker <path>`. 
> If, you wish to execute in Docker, follow the appropriate instructions at https://docs.docker.com/install/ for your distribution. Once it is installed, please ensure you can successfully execute the following command to test your configuration:

```shell
$ docker run hello-world 
```

**Why does my run occasionally not finish, producing no logs or message in terminal, and yet the pipeline still seem to be running?**

> You are most likely running the pipeline on a remote machine over ssh, and the connection has been interrupted. Use the nohup utility, or a terminal multiplexer, such as tmux or screen when working on a remote machine, to allow [pgap.py](https://github.com/ncbi/pgap/raw/prod/scripts/pgap.py) to continue in case the ssh connection is interrupted.

**What are the runtime resource requirements?**

> The amount varies based upon the size and complexity of the input genome. Typically we run on instances using 8 CPUs and 32GB of memory to be safe. However you can get away with only 8GB for smaller genomes. You may have to decrease the number of CPUs to fit your available memory. Around 2GB-4GB per CPU is recommended.

**Can I run under MacOS or Windows?**

> Although Linux is our primary development platform, we do support running under other operating systems using [pgap.py](https://github.com/ncbi/pgap/raw/prod/scripts/pgap.py). You will still need Python 3.5 or greater, and Docker. Ensure that Docker is running with Linux support enabled. See this [blog post](https://blog.docker.com/2016/03/docker-for-mac-windows-beta/) for more information. Note that for both Windows and OSX you might need to increase the default amount of memory available to the Docker containers. Please see the runtime resource requirements above.

**Do I need network access?**

> No. To run PGAP without accessing the network, make sure to set the flag `--no-internet` of [pgap.py](https://github.com/ncbi/pgap/raw/prod/scripts/pgap.py). It will disable internet access for all programs in the pipeline.

**Can I run PGAP on a metagenomic sample?**

> No. PGAP runs on a single genome at a time. It uses the genus of the organism provided on input by the user to determine sets of proteins to align to the genome for gene prediction. The user is therefore required to associate a genus- or species-lvel organism name with the input FASTA.

**What if PGAP fails in the validation of the input FASTA?**

> PGAP validates input FASTA files and fails by default if a genome contains vector or adaptor contamination, or is smaller or larger than expected for the species. For organisms for which no [size range](ftp://ftp.ncbi.nlm.nih.gov/genomes/ASSEMBLY_REPORTS/species_genome_size.txt.gz) is defined, the minimum and maximum size allowed for the input genome are 15 Kb and 100 Mb respectively. You can choose to ignore the validation errors by setting the flag `--ignore-all-errors` in [pgap.py](https://github.com/ncbi/pgap/raw/prod/scripts/pgap.py). Keep in mind that the annotation obtained with the `--ignore-all-errors` flag may not comply with GenBank's standards of quality. 

**What information is reported to NCBI when I turn on the report usage flag (`-r` or `--report-usage-true`)?**

> For each run of the pipeline, two reports will be generated. One at the beginning, and one at the end. These reports help us measure our impact on the community, which in turns helps us get funds, so please report your usage. We collect:
> 
> 1. Date and time.
> 2. A randomly generated UUID for each run.
> 3. IP address.
> 4. Pipeline version.

**Do you support Debian 10?**

> We temporarily do not support Debian 10. We are currently working on fixing the issue behind it.

**Will it work on any CPU**

> No. The CPU must be an Intel compatible instruction set architecture which supports SSE4.2 or later. This includes most processors released after 2008 (see https://en.wikipedia.org/wiki/SSE4#SSE4.2). 