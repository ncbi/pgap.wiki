**Does Docker need to be installed on my machine?**

> Yes.

**Do I need to be able to execute in Docker?**

> Yes. Please ensure you can successfully execute the following command to test your configuration:

```shell
$ docker run hello-world 
```

**Why does my run occasionally not finish, producing no logs or message in terminal, and yet the pipeline still seem to be running?**

> You are most likely running the pipeline on a remote machine over ssh, and the connection has been interrupted. Use the nohup utility, or a terminal multiplexer, such as tmux or screen when working on a remote machine, to allow pgap.py to continue in case the ssh connection is interrupted.

**What are the runtime resource requirements?**

> The amount varies based upon the size and complexity of the input genome. Typically we run on instances using 8 CPUs and 32GB of memory to be safe. However you can get away with much less than that for smaller genomes. You may have to decrease the number of CPUs to fit your available memory. Around 8GB per CPU is recommended.

**Can I run under MacOS or Windows?**

> Although Linux is our primary development platform, we do support running under other operating systems using [pgap.py](https://github.com/ncbi/pgap/raw/prod/scripts/pgap.py). You will still need Python 3.5 or greater, and Docker. Ensure that Docker is running with Linux support enabled. See this [blog post](https://blog.docker.com/2016/03/docker-for-mac-windows-beta/) for more information. Note that for both Windows and OSX you might need to increase the default amount of memory available to the Docker containers.

**Do I need network access?**

> Yes - currently several programs require network access. We are working on lifting this requirement

**Can I run PGAP on a metagenomic sample?**

> No. PGAP runs on a single genome at a time. It uses the species provided on input by the user to determine sets of proteins to align to the genome for gene prediction. The user is therefore required to associate a species-level organism name with the input FASTA.

**What information is reported to NCBI when I turn on the report usage flag (`-r` or `--report-usage-true`)?**

> For each run of the pipeline, two reports will be generated. One at the beginning, and one at the end. We collect:
> 
> 1. Date and time.
> 2. A randomly generated UUID for each run.
> 3. IP address.
> 4. Pipeline version.
