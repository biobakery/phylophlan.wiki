# **High-resolution phylogeny of 135 *Staphylococcus aureus* isolate genomes** #

---

**[PhyloPhlAn2 wiki](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2)**

---

Before starting make sure to have PhyloPhlAn2 [installed](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2#markdown-header-installation).

* Make sure PhyloPhlAn2 scripts are executable and available in your command line
* The commands in this tutorial assumes that you are in the tutorial folder, in this case `examples/01_saureus`
* All the steps below are reported in the `run_01.sh` script.

By following these steps, the user will be able to build a high-resolution phylogeny of 135 *S. aureus* isolate genomes as published in *[Manara, S et al. Genome Medicine (2018)](https://doi.org/10.1186/s13073-018-0593-7)*.

---

[TOC]

---


# Step 1. **Download the 135 *S. aureus* isolate genomes** #

Create a directory called `input_isolates` in the PhyloPhlAn2 `examples/01_saureus` directory:

~~~Bash
mkdir -p input_isolates
~~~

The 135 genomes needed for this tutorial can be downloaded by following one of the below steps:

* Automatic download using the `download_saureus_genomes.sh` script (remember to execute this command from the main directory):

~~~Bash
for i in $(cut -f4 135_saureus_isolates.tsv | sed 1d); do
    o=`basename $i | cut -f1 -d'.'`;
    wget $i -O input_isolates/${o}.fna.gz;
done;
~~~

* or, alternatively, manual download the genomes deposited in NCBI, Bioproject: [PRJNA400143](https://www.ncbi.nlm.nih.gov/bioproject/400143), and move the downloaded genomes into the `input_genomes` directory, i.e.:

~~~Bash
mv *.fna input_isolates/
~~~

---


# Step 2. **Generate the phylogenetic markers database for *S. aureus* based on the core set of UniRef90 proteins** #

Automatically retrieve the core genes based on the UniRef90 for the *S. aureus* species

~~~Bash
phylophlan2_setup_database.py -g s__Staphylococcus_aureus -o examples/01_saureus/ \
    --verbose 2>&1 | tee logs/phylophlan2_setup_database.log
~~~

When downloading UniRef90 proteins some downloads might fail, PhyloPhlAn2 will try to solve invalid IDs. 
In the end, if there are proteins that were not downloaded they will be reported in `<db_name>/<db_name>_core_proteins_not_mapped.txt`, so in this case in `s__Staphylococcus_aureus/s__Staphylococcus_aureus_core_proteins_not_mapped.txt`

---


# Step 3. **Build the phylogeny of the 135 *S. aureus* isolate genomes** #

In order to build a high-resolution phylogenetic tree of the *S. aureus* isolate genomes, provide to PhyloPhlAn2 the directory containing the input genomes with `-i`, the database generated in the previous step with `-d` and a configuration file with `-f`

~~~Bash
phylophlan2.py \
    -i input_isolates \
    -o output_isolates \
    -d s__Staphylococcus_aureus \
    --trim greedy --not_variant_threshold 0.99 --remove_fragmentary_entries \
    --fragmentary_threshold 0.67 --min_num_entries 135 -t a \
    -f isolates_config.cfg --diversity low --force_nucleotides --nproc 4 \
    --verbose 2>&1 | tee logs/phylophlan2__output_isolates.log
~~~

The configuration file is already provided in the file `isolates_config.cfg` and can be easily generated with: 

~~~Bash
phylophlan2_write_config_file.py -o isolates_config.cfg -d a --force_nucleotides --db_aa diamond \
    --map_aa diamond --map_dna diamond --msa mafft --trim trimal --tree1 fasttree --tree2 raxml
~~~

We use the `--diversity low` option since we are building a phylogenetic tree with genomes coming from a single bacterial species.
If you would like to run PhyloPhlAn2 with a different number of CPUs, modify the option `--nproc` as explained in the main [tutorial](https://bitbucket.org/nsegata/phylophlan/wiki/phylophlan2#markdown-header-parallel-computations)

Using 4 CPUs the process should take approximately 24 hours.

The files produced by the pipeline are available in the `output_isolates` output folder.
The final refined Newick phylogeny will be the `RAxML_bestTree.output_isolates_refined.tre` file.

---


# Step 4. **Add *S. aureus* reference genomes** #

This command allows to download a number `-n` of *S. aureus* reference genomes:

~~~Bash
phylophlan2_get_reference.py -g s__Staphylococcus_aureus -o input_references/ \
    -n 1000 --verbose 2>&1 | tee logs/phylophlan2_get_reference.log
~~~

To create a phylogenetic tree that includes both the 135 *S. aureus* isolates and the 1000 *S. aureus* reference genomes, first you need them to be in the same directory: 

~~~Bash
cp -a input_isolates/* input_references/
~~~

Now you can execute the following command:

~~~Bash
phylophlan2.py \
    -i input_references \
    -o output_references \
    -d s__Staphylococcus_aureus \
    -t a -f references_config.cfg --nproc 4 \
    --subsample twentyfivepercent --diversity low --fast \
    2>&1 |tee logs/phylophlan2__reference_genomes__s__Staphylococcus_aureus.log
~~~

The configuration file provided as `references_config.cfg` has been generated with: 

~~~Bash
phylophlan2_write_config_file.py -o references_config.cfg -d a --db_aa diamond \
    --map_aa diamond --map_dna diamond --msa mafft --trim trimal --tree1 fasttree --tree2 raxml
~~~

The files produced by the pipeline are available in the `output_references` folder and
`RAxML_bestTree.output_references_refined.tre` is the final refined Newick tree.

---


# Step 5. **Visualize the phylogenetic tree with GraPhlAn** #

The resulting tree can be visualized using all the common tree editors ([see here for a list](https://en.wikipedia.org/wiki/List_of_phylogenetic_tree_visualization_software))

For this example, we provide instructions and annotations files to visualize the phylogenetic tree with [GraphlAn](https://bitbucket.org/nsegata/graphlan/wiki/Home), built from the 135 *S. aureus* isolates.

Make sure to have GraphlAn installed in your system, [see here for the installation instructions](https://bitbucket.org/nsegata/graphlan/wiki/Home).

The annotation file is available as `isolates_annotation.txt` in the `graphlan` directory.

The first step links the annotation file to the phylogenetic tree:

~~~Bash
graphlan_annotate.py --annot graphlan/isolates_annotation.txt \
    output_isolates/RAxML_bestTree.input_isolates.tre \
    graphlan/isolates_annotated.xml
~~~

The second step generates the output image in *png* format with a resolution of 300 dpi (other formats available: svg, pdf, ps, eps)

~~~Bash
graphlan.py --dpi 300 graphlan/isolates_annotated.xml \
    graphlan/saureus_isolates.png
~~~

*Final image resulting from GraPhlAn*
![saureus_isolates2.png](https://bitbucket.org/repo/z8ybnR/images/2943820464-saureus_isolates2.png)