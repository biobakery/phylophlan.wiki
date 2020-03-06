
~~~Bash
mkdir -p input_bins
for i in $(grep uSGB_19436 ../03_metagenomic/output_metagenomic.tsv | cut -f1); do
    cp -a ../03_metagenomic/input_metagenomic/$i.fna input_bins/;
done;
~~~

```Bash
mkdir -p input_bins
for i in $(grep uSGB_19436 ../03_metagenomic/output_metagenomic.tsv | cut -f1); do
    cp -a ../03_metagenomic/input_metagenomic/$i.fna input_bins/;
done;
```





# **Phylogenetic characterization of unknown SGBs from the Proteobacteria phylum** #

---

**[PhyloPhlAn2 wiki](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2)**

---
Before starting make sure to have PhyloPhlAn2 [installed](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2#markdown-header-installation) and to have already followed the first two steps of the tutorial in [3. Metagenomic](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2_example3_metagenomic).

* Make sure PhyloPhlAn2 scripts are executable and available in your command line
* The commands in this tutorial assumes that you are in the tutorial folder, in this case `examples/05_chlamydiae`
* All the steps below are reported in the `run_05.sh` script.

By following these steps, the user will be able to build the phylogeny of genomes bins that have been assigned to the Proteobacteria uSGB 19436 from the metagenomic analysis carried out in [3. Metagenomics](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2_example3_metagenomic). 

---

[TOC]

---


# Step 1. **Retrieve the genome bins in uSGB 19436 found in Metagenomic** #

First, you need to retrieve the genomes of interest, so the ones that have been assigned by `phylophlan2_metagenomic.py` to the Proteobacteria phylum in the uSGB 19436 and move them into a `input_bins` folder you will create. Information about the belonging of a genome to a bin can be found in the `examples/03_metagenomic/output_metagenomic.tsv` file obtained in the first step of the [3. Metagenomics](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2_example3_metagenomic) example.

~~~Bash
mkdir -p input_bins
for i in $(grep uSGB_19436 ../03_metagenomic/output_metagenomic.tsv | cut -f1); do
    cp -a ../03_metagenomic/input_metagenomic/$i.fna input_bins/;
done;

~~~
Now you should have an `input_bins` folder.

---

# Step 2. **Download other genomes of uSGB 19436** #
To retrieve other genome bins that have been assigned to the same uSGB you need to follow these steps:

* Go to the [SGB collection](https://opendata.lifebit.ai/table/sgb) curated by *[Pasolli E, et al. Cell 176.3 (2019)](https://www.cell.com/cell/fulltext/S0092-8674(19)30001-7?_returnURL=https%3A%2F%2Flinkinghub.elsevier.com%2Fretrieve%2Fpii%2FS0092867419300017%3Fshowall%3Dtrue)*

* In the search bar type `"SGB id: 19436"`, quotes included

* Click on `Get Data / Run Analysis` and select the format `sequence` from the drop-down box

By following these steps you will get a zip file which contains four files with all the necessary information to download the genomes, among them:

* One `.txt` file with a list of all the urls for the files to download

* One `.sh` file which is a shell script that allow to download all files

The genomes downloaded will have `.fa` extension, change it to `.fna` in order to be consistent with all other files.

We have already provided you with these two files. To automatically download the genomes execute the following command:

~~~Bash
download_files.sh \
sequence_url_opendata_19436.txt \
input_bins
~~~

You may want to execute all the previous paragraph also for the the uSGB 19435 since its bins are phylogenetically similar to the ones in uSGB 19436 and building a phylogeny with these bins may add information to your tree.

Use `sequence_url_opendata_19435.txt` in the previous command instead of `sequence_url_opendata_19436.txt` 

---

# Step 3. **Download reference genomes for each species in Espilonproteobacteria class** #

Now download all reference genomes for each species in the Epsilonproteobacteria class with:

~~~Bash
phylophlan2_get_reference.py -g c__Espilonproteobacteria -n -1 \
-o input_bins --verbose 2>&1 | \
tee logs/phylophlan2_get_reference.log
~~~

---

# Step 4. **Download reference genomes from close phyla** 

Download up to one reference genomes for these phyla: Spirochaetes, Chlamydiae, Planctomycetes, Candidatus Omintrophica, Lentisphaerae, and Verrucomicrobia, that are found to be phylogenetically close to the class of Epsilonproteobacteria.

~~~Bash
for i in Spirochaetes Chlamydiae Planctomycetes Candidatus_Omintrophica Lentisphaerae Verrucomicrobia; do
    phylophlan2_get_reference.py -g p__${i} -n 1 -o input_bins --verbose 2>&1 | \
        tee logs/phylophlan2_get_reference_${i}.log;
done
~~~

--- 

# Step 5. **Build the phylogeny** #

Build the phylogenetic tree with:

~~~Bash
phylophlan2.py -i examples/05_proteobacteria/input_bins \
-d phylophlan --diversity medium --accurate -f examples/05_proteobacteria/proteobacteria_config.cfg \
-o output_proteobacteria --output_folder examples/05_proteobacteria/ --nproc 4 -t a \
--verbose 2>&1 | tee examples/05_proteobacteria/logs/phylophlan2_proteobacteria.log 
~~~

Since the lowest taxonomic rank is at the phylum level, the phylogeny has been built using `-d phylophlan`, the database containing 400 universal marker genes *[Segata, N et al. NatComm 4:2304 (2013)](https://www.nature.com/articles/ncomms3304)*.

The configuration file in `-f` is already provided as `examples/05_proteobacteria/proteobacteria.cfg` and can be easily built with:

~~~Bash
phylophlan2_write_config_file.py  \
    -d a \
    -o examples/05_proteobacteria/proteobacteria_config.cfg \
    --db_aa diamond \
    --map_dna diamond \
    --map_aa diamond \
    --msa mafft \
    --trim trimal \
    --tree1 fasttree \
    --tree2 raxml \
    --verbose 2>&1 | tee examples/05_proteobacteria/logs/phylophlan2_write_config_file.log
~~~

The tree obtained is in `RaxML_bestTree.input_bins_refined.tre`.

---

*Annotated phylogeny reconstructed*

![FigureS5.png](https://bitbucket.org/repo/z8ybnR/images/625753195-FigureS5.png)