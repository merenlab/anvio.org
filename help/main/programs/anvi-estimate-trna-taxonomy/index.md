---
layout: program
title: anvi-estimate-trna-taxonomy
excerpt: An anvi'o program. Estimates taxonomy at genome and metagenome level using tRNA sequences.
categories: [anvio]
comments: false
redirect_from: /m/anvi-estimate-trna-taxonomy
image:
  featurerelative: ../../../images/header.png
  display: true
---

Estimates taxonomy at genome and metagenome level using tRNA sequences..

🔙 **[To the main page](../../)** of anvi'o programs and artifacts.


{% include _toc.html %}
<div id="svg" class="subnetwork"></div>
{% capture network_path %}{{ "network.json" }}{% endcapture %}
{% capture network_height %}{{ 300 }}{% endcapture %}
{% include _project-anvio-graph.html %}


## Authors

<div class="anvio-person"><div class="anvio-person-info"><div class="anvio-person-photo"><img class="anvio-person-photo-img" src="../../images/authors/meren.jpg" /></div><div class="anvio-person-info-box"><a href="/people/meren" target="_blank"><span class="anvio-person-name">A. Murat Eren (Meren)</span></a><div class="anvio-person-social-box"><a href="http://merenlab.org" class="person-social" target="_blank"><i class="fa fa-fw fa-home"></i>Web</a><a href="mailto:a.murat.eren@gmail.com" class="person-social" target="_blank"><i class="fa fa-fw fa-envelope-square"></i>Email</a><a href="https://bsky.app/profile/merenbey.bsky.social" class="person-social" target="_blank"><i class="fab fa-fw fa-bluesky"></i>Bluesky</a><a href="http://github.com/meren" class="person-social" target="_blank"><i class="fab fa-fw fa-github"></i>Github</a></div></div></div></div>



## Requires


<p style="text-align: left" markdown="1"><span class="artifact-r">[contigs-db](../../artifacts/contigs-db) <img src="../../images/icons/DB.png" class="artifact-icon-mini" /></span> <span class="artifact-r">[trna-taxonomy](../../artifacts/trna-taxonomy) <img src="../../images/icons/CONCEPT.png" class="artifact-icon-mini" /></span></p>



## Can use

<p style="text-align: left" markdown="1"><span class="artifact-r">[profile-db](../../artifacts/profile-db) <img src="../../images/icons/DB.png" class="artifact-icon-mini" /></span> <span class="artifact-r">[collection](../../artifacts/collection) <img src="../../images/icons/COLLECTION.png" class="artifact-icon-mini" /></span> <span class="artifact-r">[bin](../../artifacts/bin) <img src="../../images/icons/BIN.png" class="artifact-icon-mini" /></span> <span class="artifact-r">[metagenomes](../../artifacts/metagenomes) <img src="../../images/icons/TXT.png" class="artifact-icon-mini" /></span> <span class="artifact-r">[dna-sequence](../../artifacts/dna-sequence) <img src="../../images/icons/SEQUENCE.png" class="artifact-icon-mini" /></span></p>


## Provides


<p style="text-align: left" markdown="1"><span class="artifact-p">[genome-taxonomy](../../artifacts/genome-taxonomy) <img src="../../images/icons/CONCEPT.png" class="artifact-icon-mini" /></span></p>



## Can provide

<p style="text-align: left" markdown="1"><span class="artifact-p">[genome-taxonomy-txt](../../artifacts/genome-taxonomy-txt) <img src="../../images/icons/TXT.png" class="artifact-icon-mini" /></span></p>


## Usage


This program **uses the taxonomy associates of your tRNA sequences to estimate the taxonomy for genomes, metagenomes, or <span class="artifact-n">[collection](/help/main/artifacts/collection)</span> stored in your <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span>**.

This is the final step in the trna-taxonomy workflow. Before running this program, you'll need to have run <span class="artifact-p">[anvi-run-trna-taxonomy](/help/main/programs/anvi-run-trna-taxonomy)</span> on the <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span> that you're inputting to this program.

## Input options

### 1: Running on a single genome

By default, this program will assume that your <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span> contains only a single genome and will determine the taxonomy of that single genome.

<div class="codeblock" markdown="1">
anvi&#45;estimate&#45;trna&#45;taxonomy &#45;c <span class="artifact&#45;n">[contigs&#45;db](/help/main/artifacts/contigs&#45;db)</span>
</div>

This will give you only the best taxonomy hit for your genome based on your tRNA data. If you want to look under the hood and see what results from <span class="artifact-p">[anvi-run-trna-taxonomy](/help/main/programs/anvi-run-trna-taxonomy)</span> it's using to get there, add the `--debug` flag.

<div class="codeblock" markdown="1">
anvi&#45;estimate&#45;trna&#45;taxonomy &#45;c <span class="artifact&#45;n">[contigs&#45;db](/help/main/artifacts/contigs&#45;db)</span> \
                           &#45;&#45;debug
</div>

### 2: Running on a metagenome

In metagenome mode, this program will assume that your <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span> contains multiple genomes and will try to give you an overview of the taxa within it.  To do this, anvi'o will determine which anticodon has the most hits in your contigs (for example `GGG`), and then will look at the taxnomy hits for tRNA with that anticodon across your contigs.

<div class="codeblock" markdown="1">
anvi&#45;estimate&#45;trna&#45;taxonomy &#45;c <span class="artifact&#45;n">[contigs&#45;db](/help/main/artifacts/contigs&#45;db)</span> \
                           &#45;&#45;metagenome&#45;mode
</div>

If instead you want to look at a specific anticodon, you can specify that with the `-S` parameter. For example, to look at `GGT`, just run the following:

<div class="codeblock" markdown="1">
anvi&#45;estimate&#45;trna&#45;taxonomy &#45;c <span class="artifact&#45;n">[contigs&#45;db](/help/main/artifacts/contigs&#45;db)</span> \
                           &#45;&#45;metagenome&#45;mode \
                           &#45;S GGT
</div>

Since each row of the resulting table spells out an entire lineage, it can be hard to tell what is actually in your metagenome when the same taxon shows up over and over again. If you would rather see the taxonomic composition itself, add the flag `--tree-output`:

<div class="codeblock" markdown="1">
anvi&#45;estimate&#45;trna&#45;taxonomy &#45;c <span class="artifact&#45;n">[contigs&#45;db](/help/main/artifacts/contigs&#45;db)</span> \
                           &#45;&#45;metagenome&#45;mode \
                           &#45;&#45;tree&#45;output
</div>

which will show you the very same results as a hierarchical tree, where the number next to each taxon is the number of tRNA genes that were assigned to it or to anything under it. Since metagenome mode surveys a single anticodon, the root of the tree names the one anvi'o ended up using:

```
All GGG copies (28)
├── Bacteria (26)
│   ├── Bacillota (14)
│   │   └── Bacilli (14)
│   │       └── Staphylococcales (14)
│   └── Unknown_phyla (12)
└── Archaea (2)
```

By default the tree does not go deeper than genus names. Use `--tree-output-level` if you want a different cutoff (note that this parameter has nothing to do with `--taxonomic-level`, and only influences the tree in your terminal):

<div class="codeblock" markdown="1">
anvi&#45;estimate&#45;trna&#45;taxonomy &#45;c <span class="artifact&#45;n">[contigs&#45;db](/help/main/artifacts/contigs&#45;db)</span> \
                           &#45;&#45;metagenome&#45;mode \
                           &#45;&#45;tree&#45;output \
                           &#45;&#45;tree&#45;output&#45;level t_family
</div>

This flag only changes what is displayed -- any output file you ask for will contain the usual TAB-delimited table. And since the tree is the only thing this flag produces, anvi'o will not let you use it together with `--quiet` or `--as-markdown`.

### 3: Running on multiple metagenomes

You can use this program to look at multiple metagenomes by providing a <span class="artifact-n">[metagenomes](/help/main/artifacts/metagenomes)</span> artifact. This is useful to get an overview of what kinds of taxa might be in your metagenomes, and what kinds of taxa they share.

Running this

<div class="codeblock" markdown="1">
anvi&#45;estimate&#45;trna&#45;taxonomy &#45;&#45;metagenomes <span class="artifact&#45;n">[metagenomes](/help/main/artifacts/metagenomes)</span> \
                           &#45;&#45;output&#45;file&#45;prefix EXAMPLE
</div>

will give you an output file containing all taxonomic levels found and their coverages in each of your metagenomes, based on their tRNA.

### 4: Estimating the taxonomy of bins

You can use this program to estimate the taxonomy of all of the <span class="artifact-n">[bin](/help/main/artifacts/bin)</span>s in a <span class="artifact-n">[collection](/help/main/artifacts/collection)</span> by providing the <span class="artifact-n">[collection](/help/main/artifacts/collection)</span> and the associated <span class="artifact-n">[profile-db](/help/main/artifacts/profile-db)</span>.

<div class="codeblock" markdown="1">
anvi&#45;estimate&#45;trna&#45;taxonomy &#45;c <span class="artifact&#45;n">[contigs&#45;db](/help/main/artifacts/contigs&#45;db)</span> \
                           &#45;&#45;C <span class="artifact&#45;n">[collection](/help/main/artifacts/collection)</span>  \
                           &#45;&#45;p <span class="artifact&#45;n">[profile&#45;db](/help/main/artifacts/profile&#45;db)</span>
</div>

When doing this, you can also put the final results into your <span class="artifact-n">[profile-db](/help/main/artifacts/profile-db)</span> as a <span class="artifact-n">[misc-data-layers](/help/main/artifacts/misc-data-layers)</span> with the flag `--update-profile-db-with-taxonomy`

### 5: I don't even have a contigs-db. Just a fasta file.

This program can run the entire ad hoc sequence search without a <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span> involved (just a fasta and number of target sequences as a percent of the total; default: 20 percent), but this is not recommended. However, if you provide other parameters, they will be ignored.

<div class="codeblock" markdown="1">
anvi&#45;estimate&#45;trna&#45;taxonomy &#45;&#45;dna&#45;sequence <span class="artifact&#45;n">[fasta](/help/main/artifacts/fasta)</span> \
                           &#45;&#45;max&#45;num&#45;target&#45;sequences 10
</div>

## The Output

Now that you've inputted your desired inputs, you think about whether you want an output and what it will look like. By default, this program won't give you an output (just <span class="artifact-n">[genome-taxonomy](/help/main/artifacts/genome-taxonomy)</span> information in your <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span>. However, if you add any of these output options, it will instead produce a <span class="artifact-n">[genome-taxonomy-txt](/help/main/artifacts/genome-taxonomy-txt)</span>.

### Anticodon Frequencies

If you want to look at the anticodon frequencies before getting taxonomy info at all (for example because you can't decide which anticodon to use for input option 2), add the flag `--report-anticodon-frequencies`. This will report the anticodon frequencies to a tab-delimited file and quit the program.

### A single output

To get a single output (a fancy table for your viewing pleasure), just add the output file path.

In this example, the input will be a single <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span> (input option 1),

<div class="codeblock" markdown="1">
anvi&#45;estimate&#45;trna&#45;taxonomy &#45;c <span class="artifact&#45;n">[contigs&#45;db](/help/main/artifacts/contigs&#45;db)</span> \
                           &#45;o path/to/output.txt
</div>

This will give you a tab-delimited matrix with all levels of taxonomic information for the genome stored in your <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span>. Specifically, the output is a <span class="artifact-n">[genome-taxonomy-txt](/help/main/artifacts/genome-taxonomy-txt)</span>.

If you want to focus on a single taxonomic level, use the parameter `--taxonomic-level`, like so:

<div class="codeblock" markdown="1">
anvi&#45;estimate&#45;trna&#45;taxonomy &#45;c <span class="artifact&#45;n">[contigs&#45;db](/help/main/artifacts/contigs&#45;db)</span> \
                           &#45;o path/to/output.txt  \
                           &#45;&#45;taxonomic&#45;level genus
</div>

You can also simplify the taxonomy names in the table with the flag `--simplify-taxonomy-information`

If you're running on a <span class="artifact-n">[profile-db](/help/main/artifacts/profile-db)</span>, you can also choose to add the anticodon coverage to the output with `--compute-anticodon-coverages`.

### Multiple outputs

If you have multiple outputs (i.e. you are looking at multiple metagenomes (input option number 3) or you are looking at each anticodon individually with `--per-anticodon-output-file`), you should instead provide a output filename prefix.

<div class="codeblock" markdown="1">
anvi&#45;estimate&#45;trna&#45;taxonomy &#45;&#45;metagenomes <span class="artifact&#45;n">[metagenomes](/help/main/artifacts/metagenomes)</span> \
                           &#45;&#45;output&#45;file&#45;prefix EXAMPLE
</div>

The rest of the options listed for the single output (i.e. focusing on a taxonomic level, simplifying taxonomy information, etc.) still apply.


{:.notice}
Edit [this file](https://github.com/merenlab/anvio/tree/master/anvio/docs/programs/anvi-estimate-trna-taxonomy.md) to update this information.



## Command line interface

The following is the list of parameters and their descriptions in the latest version of `anvi-estimate-trna-taxonomy`.

The code that generates this web page ensures that this information is the latest available in **9-dev (eunice)**. Which means, in some cases the information in this section (generated automatically) might be more comprehensive or up-to-date compared to the descriptions above (written by humans).

---

### Command line usage

{% raw %}
<div class="program-parameters-usage">anvi-estimate-trna-taxonomy [-h] [-c CONTIGS_DB] [-m] [-p PROFILE_DB] [-C COLLECTION_NAME] [-M FILE_PATH] [--dna-sequence DNA SEQ] [--max-num-target-sequences NUMBER] [-o FILE_PATH] [--per-anticodon-output-file FILE_PATH] [-O FILENAME_PREFIX] [--taxonomic-level {t_domain,t_phylum,t_class,t_order,t_family,t_genus,t_species}] [--matrix-format] [--raw-output] [--tree-output] [--tree-output-level {t_domain,t_phylum,t_class,t_order,t_family,t_genus,t_species}] [-T NUM_THREADS] [-S ANTICODON] [--report-anticodon-frequencies FILE_PATH] [--just-do-it] [--simplify-taxonomy-information] [--compute-anticodon-coverages] [--update-profile-db-with-taxonomy] [--trna-taxonomy-data-dir PATH]</div>
{% endraw %}

### Parameters and their descriptions

{% raw %}
<div class="program-parameters">
<section class="parameter-group parameter-group-input-1">
<header class="parameter-group-header"><span class="parameter-group-title">INPUT #1</span> <span class="parameter-group-description">The minimum you must provide this program is a contigs database. In which case anvi&#x27;o will attempt to estimate taxonomy for all contigs in it, assuming that the contigs database represents a single genome. If the contigs database is actually a metagenome, you should use the `--metagenome` flag to explicitly declare that.</span></header>
<dl class="parameter-list">
<dt class="parameter" id="parameter-contigs_db"><code class="parameter-flags">-c, --contigs-db</code> <code class="parameter-metavar">CONTIGS_DB</code></dt>
<dd class="parameter-details"><span class="parameter-help">Anvi&#x27;o contigs database generated by &#x27;anvi-gen-contigs-database&#x27;</span></dd>
<dt class="parameter parameter-switch" id="parameter-metagenome_mode"><code class="parameter-flags">-m, --metagenome-mode</code></dt>
<dd class="parameter-details"><span class="parameter-help">Treat a given contigs database as an unbinned metagenome rather than treating it as a single genome.</span></dd>
</dl>
</section>
<section class="parameter-group parameter-group-input-2">
<header class="parameter-group-header"><span class="parameter-group-title">INPUT #2</span> <span class="parameter-group-description">In addition, you can also point out a profile database. In which case you also must provide a collection name. When you do that anvi&#x27;o will offer taxonomy estimates for each bin in your collection.</span></header>
<dl class="parameter-list">
<dt class="parameter" id="parameter-profile_db"><code class="parameter-flags">-p, --profile-db</code> <code class="parameter-metavar">PROFILE_DB</code></dt>
<dd class="parameter-details"><span class="parameter-help">Anvi&#x27;o profile database</span></dd>
<dt class="parameter" id="parameter-collection_name"><code class="parameter-flags">-C, --collection-name</code> <code class="parameter-metavar">COLLECTION_NAME</code></dt>
<dd class="parameter-details"><span class="parameter-help">Collection name.</span></dd>
</dl>
</section>
<section class="parameter-group parameter-group-input-3">
<header class="parameter-group-header"><span class="parameter-group-title">INPUT #3</span> <span class="parameter-group-description">You can also work with a metagenomes file, assuming that you have multiple metagenomes with or without associated mapping results, and anvi&#x27;o would generate a singe output file for all.</span></header>
<dl class="parameter-list">
<dt class="parameter" id="parameter-metagenomes"><code class="parameter-flags">-M, --metagenomes</code> <code class="parameter-metavar">FILE_PATH</code></dt>
<dd class="parameter-details"><span class="parameter-help">A two-column TAB-delimited flat text file. The header line must contain these columns: &#x27;name&#x27;, &#x27;contigs_db_path&#x27;, and &#x27;profile_db_path&#x27;. Each line should list a single entry, where &#x27;name&#x27; can be any name to describe the metagenome stored in the anvi&#x27;o contigs database. In this context, the anvi&#x27;o profiles associated with contigs database must be SINGLE PROFILES, as in generated by the program `anvi-profile` and not `anvi-merge`.</span></dd>
</dl>
</section>
<section class="parameter-group parameter-group-input-4">
<header class="parameter-group-header"><span class="parameter-group-title">INPUT #4</span> <span class="parameter-group-description">Ad hoc sequence search. No contigs databases, no profiles. The lazy stayla. Please note that if you use parameters defined under this optin, none of the other standard parameters for this program will be taken into consideration.</span></header>
<dl class="parameter-list">
<dt class="parameter" id="parameter-dna_sequence"><code class="parameter-flags">--dna-sequence</code> <code class="parameter-metavar">DNA SEQ</code></dt>
<dd class="parameter-details"><span class="parameter-help">Literally a DNA sequence. For the very lazy.</span></dd>
<dt class="parameter" id="parameter-max_num_target_sequences"><code class="parameter-flags">--max-num-target-sequences</code> <code class="parameter-metavar">NUMBER</code></dt>
<dd class="parameter-details"><span class="parameter-help">Maximum number of target sequences to request from BLAST or DIAMOND searches. The default is 20%.</span> <span class="parameter-default"><span class="parameter-label">Default:</span> <code class="parameter-default-value">20</code></span></dd>
</dl>
</section>
<section class="parameter-group parameter-group-output-and-formatting">
<header class="parameter-group-header"><span class="parameter-group-title">OUTPUT AND FORMATTING</span> <span class="parameter-group-description">Anvi&#x27;o will do its best to offer you some fancy output tables for your viewing pleasure by default. But in addition to that, you can ask the resulting information to be stored in a TAB-delimited file (which is a much better way to include the results in your study as supplementary information, or work with these results using other analysis tools such as R). Depending on the mode you are running this program, anvi&#x27;o may ask you to use an &#x27;output file prefix&#x27; rather than an &#x27;output file path&#x27;.</span></header>
<dl class="parameter-list">
<dt class="parameter" id="parameter-output_file"><code class="parameter-flags">-o, --output-file</code> <code class="parameter-metavar">FILE_PATH</code></dt>
<dd class="parameter-details"><span class="parameter-help">File path to store results.</span></dd>
<dt class="parameter" id="parameter-per_anticodon_output_file"><code class="parameter-flags">--per-anticodon-output-file</code> <code class="parameter-metavar">FILE_PATH</code></dt>
<dd class="parameter-details"><span class="parameter-help">A more detailed output file that will describe taxonomy of each anticodon in a single bin. When consensus taxonomy is generated per bin or genome, taxonomy for each underlying item is not reported. This additional optional output file will elucidate things.</span></dd>
<dt class="parameter" id="parameter-output_file_prefix"><code class="parameter-flags">-O, --output-file-prefix</code> <code class="parameter-metavar">FILENAME_PREFIX</code></dt>
<dd class="parameter-details"><span class="parameter-help">A prefix to be used while naming the output files. No file type extensions please; just a prefix -- all ouptut file names and extensions will be appended to this prefix.</span></dd>
<dt class="parameter" id="parameter-taxonomic_level"><code class="parameter-flags">--taxonomic-level</code> <code class="parameter-metavar">TAXONOMIC_LEVEL</code></dt>
<dd class="parameter-details"><span class="parameter-help">The taxonomic level to use whenever relevant and/or available. The default taxonomic level is None, but if you choose something specific, anvi&#x27;o will focus on that whenever possible.</span> <span class="parameter-choices"><span class="parameter-label">Choices:</span> <code class="parameter-choice">t_domain</code> <code class="parameter-choice">t_phylum</code> <code class="parameter-choice">t_class</code> <code class="parameter-choice">t_order</code> <code class="parameter-choice">t_family</code> <code class="parameter-choice">t_genus</code> <code class="parameter-choice">t_species</code></span></dd>
<dt class="parameter parameter-switch" id="parameter-matrix_format"><code class="parameter-flags">--matrix-format</code></dt>
<dd class="parameter-details"><span class="parameter-help">If you want the reports to look like sparse matrices whenever possible, declare this flag. Matrices are especially good to use when you are working with internal/external genomes since they can show you quickly the distribution of each taxon across all metagenomes in programs like EXCEL. WELL TRY IT AND SEE.</span></dd>
<dt class="parameter parameter-switch" id="parameter-raw_output"><code class="parameter-flags">--raw-output</code></dt>
<dd class="parameter-details"><span class="parameter-help">Just store the raw output without any processing of the primary data structure.</span></dd>
<dt class="parameter parameter-switch" id="parameter-tree_output"><code class="parameter-flags">--tree-output</code></dt>
<dd class="parameter-details"><span class="parameter-help">Rather than showing you a table where each row describes the entire lineage of a single item, display the results as a hierarchical tree in your terminal, where each node shows the number of items that were assigned to that taxon or to anything under it. This is a much better way to get a quick sense of the taxonomic make up of a metagenome (based on SCGs, anticodons, or who knows what else, since the items will depend on the program you use and your parameters). Declaring this flag will not influence any of the output files you may have asked for. While they will continue describing the very same results in their usual TAB-delimited fashion, this flag will add more fabulous to your terminal.</span></dd>
<dt class="parameter" id="parameter-tree_output_level"><code class="parameter-flags">--tree-output-level</code> <code class="parameter-metavar">TREE_OUTPUT_LEVEL</code></dt>
<dd class="parameter-details"><span class="parameter-help">The deepest taxonomic level to show when you are asking for a tree with `--tree-output`. The default is &#x27;t_genus&#x27;, which means the tree will not show you species names. Please note that this parameter has nothing to do with the parameter `--taxonomic-level`, and it will only influence the tree that is displayed in your terminal.</span> <span class="parameter-choices"><span class="parameter-label">Choices:</span> <code class="parameter-choice">t_domain</code> <code class="parameter-choice">t_phylum</code> <code class="parameter-choice">t_class</code> <code class="parameter-choice">t_order</code> <code class="parameter-choice">t_family</code> <code class="parameter-choice">t_genus</code> <code class="parameter-choice">t_species</code></span></dd>
</dl>
</section>
<section class="parameter-group parameter-group-performance">
<header class="parameter-group-header"><span class="parameter-group-title">PERFORMANCE</span> <span class="parameter-group-description">We are not sure if allocating more threads for this operation will change anything. But hey. One can try.</span></header>
<dl class="parameter-list">
<dt class="parameter" id="parameter-num_threads"><code class="parameter-flags">-T, --num-threads</code> <code class="parameter-metavar">NUM_THREADS</code></dt>
<dd class="parameter-details"><span class="parameter-help">Maximum number of threads to use for multithreading whenever possible. Very conservatively, the default is 1, unless the environmental variable `ANVIO_THREADS` sets another positive integer. If you use this parameter, it will override `ANVIO_THREADS`. It is a good idea to not exceed the number of CPUs / cores on your system. Plus, please be careful with this option if you are running your commands on a SGE -- if you are clusterizing your runs, and asking for multiple threads to use, you may deplete your resources very fast.</span> <span class="parameter-default"><span class="parameter-label">Default:</span> <code class="parameter-default-value">1</code></span></dd>
</dl>
</section>
<section class="parameter-group parameter-group-authority">
<header class="parameter-group-header"><span class="parameter-group-title">AUTHORITY</span> <span class="parameter-group-description">Assert your dominance.</span></header>
<dl class="parameter-list">
<dt class="parameter" id="parameter-anticodon_for_metagenome_mode"><code class="parameter-flags">-S, --anticodon-for-metagenome-mode</code> <code class="parameter-metavar">ANTICODON</code></dt>
<dd class="parameter-details"><span class="parameter-help">When running in metagenome mode, anvi&#x27;o automatically chooses the most frequent anticodon to estimate the taxonomic composition within a contigs database. If you have a different preference you can use this parameter to communicate that.</span></dd>
<dt class="parameter" id="parameter-report_anticodon_frequencies"><code class="parameter-flags">--report-anticodon-frequencies</code> <code class="parameter-metavar">FILE_PATH</code></dt>
<dd class="parameter-details"><span class="parameter-help">Report anticodon frequencies in a TAB-delimited file and quit. This is a great way to decide which anticodon to use in metagenome mode (we often wish to use the most frequent anticodon to increase the detection of taxa).</span></dd>
<dt class="parameter parameter-switch" id="parameter-just_do_it"><code class="parameter-flags">--just-do-it</code></dt>
<dd class="parameter-details"><span class="parameter-help">Don&#x27;t bother me with questions or warnings, just do it.</span></dd>
</dl>
</section>
<section class="parameter-group parameter-group-advanced">
<header class="parameter-group-header"><span class="parameter-group-title">ADVANCED</span> <span class="parameter-group-description">Very pro-like stuff.</span></header>
<dl class="parameter-list">
<dt class="parameter parameter-switch" id="parameter-simplify_taxonomy_information"><code class="parameter-flags">--simplify-taxonomy-information</code></dt>
<dd class="parameter-details"><span class="parameter-help">The taxonomy output may include a large number of names that contain clade-specific code for not-yet-characterized taxa. With this flag you can simplify taxon names. This will influence all output files and displays as the use of this flag will on-the-fly trim taxonomic levels with clade-specific code names.</span></dd>
<dt class="parameter parameter-switch" id="parameter-compute_anticodon_coverages"><code class="parameter-flags">--compute-anticodon-coverages</code></dt>
<dd class="parameter-details"><span class="parameter-help">When this flag is declared, anvi&#x27;o will go back to the profile database to learn coverage statistics of tRNA genes used for taxonomy.</span></dd>
<dt class="parameter parameter-switch" id="parameter-update_profile_db_with_taxonomy"><code class="parameter-flags">--update-profile-db-with-taxonomy</code></dt>
<dd class="parameter-details"><span class="parameter-help">When anvi&#x27;o knows all both taxonomic affiliations and coverages across samples for single-copy core genes, it can, in theory add this information to the profile database. With this flag you can instruct anvi&#x27;o to do that and find information on taxonomy in the `layers` tab of your interactive interface.</span></dd>
</dl>
</section>
<section class="parameter-group parameter-group-boring">
<header class="parameter-group-header"><span class="parameter-group-title">BORING</span> <span class="parameter-group-description">Options that you will likely never need.</span></header>
<dl class="parameter-list">
<dt class="parameter" id="parameter-trna_taxonomy_data_dir"><code class="parameter-flags">--trna-taxonomy-data-dir</code> <code class="parameter-metavar">PATH</code></dt>
<dd class="parameter-details"><span class="parameter-help">The directory for tRNA taxonomy data to be stored (or read from, depending on the context). If you leave it as is without specifying anything, anvi&#x27;o will set up everything in (or try to read things from) a pre-defined default directory. The advantage of using the default directory at the time of set up is that every user of anvi&#x27;o on a computer system will be using a single data directory, but then you may need to run the setup program with superuser privileges. If you don&#x27;t have superuser privileges, then you can use this parameter to tell anvi&#x27;o the location you wish to use to setup your databases. If you are using a program (such as `anvi-run-trna-taxonomy` or `anvi-estimate-trna-taxonomy`) you will have to use this parameter to tell those programs where your data are.</span></dd>
</dl>
</section>
</div>
{% endraw %}



## Additional Resources



{:.notice}
Are you aware of resources that may help users better understand the utility of this program? Please feel free to edit [this file](https://github.com/merenlab/anvio/blob/master/anvio/cli/estimate_trna_taxonomy.py) on GitHub. If you are not sure how to do that, find the `__resources__` tag in [this file](https://github.com/merenlab/anvio/blob/master/anvio/cli/interactive.py) to see an example.
