# **Metagenomic analysis of the Ethiopian cohort** #

---

**[PhyloPhlAn2 wiki](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2)**

---

Before starting make sure to have PhyloPhlAn2 [installed](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2#markdown-header-installation).

* Make sure PhyloPhlAn2 scripts are executable and available in your command line
* The commands in this tutorial assumes that you are in the tutorial folder, in this case `examples/03_metagenomic`
* All the steps below are reported in the `run_03.sh` script.

By following these steps, the user will be able to build two heatmaps of the 21 species genome bins (SGBs) most prevalent in 50 Ethiopian metagenomes. 

---

[TOC]

---

# Step 1. ** Download the genome bins** #

The feature exploited in this example is explained in the main [tutorial](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2#markdown-header-assigning-sgbs-phylophlan2_metagenomicpy-usage).

The metagenomes from which the genomes bins in this example were assembled are deposited in NCBI, Bioproject: [PRJNA504891](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA504891).

PhyloPhlAn2 takes as input the genome bins, so if you want to download directly the assembled bins you can download them from [here](https://www.dropbox.com/s/fuafzwj67tguj31/ethiopian_mags.tar.bz2?dl=1).

Retrieve 369 Ethiopian MAGs:
~~~Bash
wget https://www.dropbox.com/s/fuafzwj67tguj31/ethiopian_mags.tar.bz2?dl=0 -O ethiopian_mags.tar.bz2;
mkdir -p input_metagenomic;
tar -xjf ethiopian_mags.tar.bz2 -C input_metagenomic/;
~~~

# Step 2. **Assign taxonomic labels to each bin from the metagenomes** #

Execute the following command to assign taxonomic labels using PhyloPhlAn2:

~~~Bash
phylophlan2_metagenomic.py -i input_metagenomic \
-o output_metagenomic --nproc 4 -n 1 --verbose -d SGB.Jan19 \
2>&1 | tee logs/phylophlan2_metagenomic.log
~~~

In this specific case, we are interested in knowing only the closest taxonomic label assigned to each genome, that's why we have the `-n` parameter set to 1.


---

# Step 3. **Heatmaps of the top 21 SGBs found in the Ethiopian metagenomes** #

First, you need to provide a mapping file that maps each input bin to the metagenome it was assembled from. It should be a simple text file (default is tab-separated) where the input bins are in the first column and metagenomes in the second column. The mapping file `bin2meta.tsv` in the folder can be used in this tutorial only if you downloaded the assembled genomes. That is because the notation used in the mapping file for bins and metagenomes should be consistent with the one used in the input files you provided in the previous step.


~~~Bash
phylophlan2_draw_metagenomic.py -i output_metagenomic.tsv \
-o output_heatmap --map bin2meta.tsv \
--top 20 --verbose 2>&1 | tee logs/phylophlan2_draw_metagenomic.log
~~~

*The first heatmap shows the presence/absence profile for the top 21 SGBs found in each metagenome*
![output_heatmap_pres_abs_gimp.jpeg](https://bitbucket.org/repo/z8ybnR/images/1616279309-output_heatmap_pres_abs_gimp.jpeg)


*The second heatmap shows the number of uSGBs and kSGBs found in the top 21 SGBs in each metagenome*
![output_heatmap_counts_gimp2.jpeg](https://bitbucket.org/repo/z8ybnR/images/1439172125-output_heatmap_counts_gimp2.jpeg)

---

# **What to do after the SGBs profiling?** #

The SGBs profiles of the Ethiopian metagenomes cohort can be further analyzed focusing on some specific known and/or unknown species recapitulated in their SGB.

For instance, if we focus on the common gut commensal *Escherichia coli*, we can put into phylogenetic context the 8 Ethiopian bins falling into the kSGB 10068, as shown in [4. High-resolution phylogeny of known genomes reconstructed from metagenomes of a given species (*E. coli*)](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2_example4_ecoli).

Moreover, if we focus on the most prevalent unknown SGBs in the Ethiopian cohort: uSGB 19436, we can further phylogenetically characterize the 13 Ethiopian bins with respect to the reference genomes of the Proteobacteria phylum and the MAGs from *[Pasolli, E et al. Cell (2019)](https://doi.org/10.1016/j.cell.2019.01.001)* belonging to the uSGB 19436, as shown in [5. Phylogenetically characterization of unknown SGB from Proteobacteria phylum](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2_example5_proteobacteria).