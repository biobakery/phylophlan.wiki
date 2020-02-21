# ** Build the tree of life and insert newly sequenced genomes into it** #

---

**[PhyloPhlAn2 wiki](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2)**

---
Before starting make sure to have PhyloPhlAn2 [installed](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2#markdown-header-installation).

* Make sure PhyloPhlAn2 scripts are executable and available in your command line
* The commands in this tutorial assumes that you are in the tutorial folder, in this case `examples/02_tol`
* All the steps below are reported in the `run_02.sh` script.

By following these steps, the user will be able to build the microbial tree of life and, if desired, place newly sequenced genomes into it.

---

[TOC]

---

# Step 1. ** Download the genomes for the microbial tree of life ** #

For this tutorial, you need to download at least one genome from each species. The parameters needed for this purpose are `-n 1` and `-g all` as explained in the [tutorial](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2#markdown-header-getting-reference-genomes-of-a-specified-species-phylophlan2_get_referencepy-usage):

~~~Bash
phylophlan2_get_reference.py -g all -o input_genomes/ \
-n 1 --verbose 2>&1 | tee logs/phylophlan2_get_reference.log
~~~

This will create a directory called `input_genomes` in the PhyloPhlAn2 `examples/02_tol` directory, containing all the genomes necessary to build the tree of life.

If you wish to insert your genomes into the tree, move your newly sequenced genomes in the same directory of the tree of life genomes:

~~~Bash
mv <your_genome*.fna> input_genomes/
~~~
---

# Step 2. ** Build the microbial tree of life with your genomes ** #

Providing the directory containing the genomes and the proper configuration file, you will be able to build the tree of life containing your "newly" sequenced genomes and check where they are rooted in the tree.
We provide the `02_tol.cfg` configuration file that can be easily built with the following command: 

~~~Bash
phylophlan2_write_config_file.py  \
-d a -o tol_config.cfg --db_aa diamond \
--map_dna diamond --map_aa diamond \
--msa mafft --trim trimal \
--tree1 iqtree --verbose 2>&1 | \
tee phylophlan2_write_config_file.log
~~~

We use the `--diversity high` and `--fast` options since we are building a phylogenetic tree with genomes coming from many bacterial phyla [see here for more information](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2#markdown-header-accurate-or-fast).

~~~Bash
phylophlan2.py -i input_genomes \
-d phylophlan -f 02_tol.cfg --diversity high --fast \
-o output_tol \
--verbose 2>&1 | tee logs/phylophlan2.log 
~~~

In this case, we suggest to run PhyloPhlAn2 with as many cores as possible by adding the option `--nproc` as explained in the main [tutorial](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2#markdown-header-parallel-computations). Since the tree of life contains many genomes, it's computationally expensive.

The files produced by the pipeline are available in the folder created in the `output_tol` directory; the final tree file is `input_genomes.tre.treefile`.

The resulting tree can be visualized using all the common tree editors ([see here for a list](https://en.wikipedia.org/wiki/List_of_phylogenetic_tree_visualization_software)).

*Final image resulting from GraPhlAn*
![treeoflife_thesis-min.png](https://bitbucket.org/repo/z8ybnR/images/1107200413-treeoflife_thesis-min.png)