---
layout: program
title: anvi-merge
excerpt: An anvi'o program. Merge multiple anvio profiles.
categories: [anvio]
comments: false
redirect_from: /m/anvi-merge
image:
  featurerelative: ../../../images/header.png
  display: true
---

Merge multiple anvio profiles.

🔙 **[To the main page](../../)** of anvi'o programs and artifacts.


{% include _toc.html %}
<div id="svg" class="subnetwork"></div>
{% capture network_path %}{{ "network.json" }}{% endcapture %}
{% capture network_height %}{{ 300 }}{% endcapture %}
{% include _project-anvio-graph.html %}


## Authors

<div class="anvio-person"><div class="anvio-person-info"><div class="anvio-person-photo"><img class="anvio-person-photo-img" src="../../images/authors/meren.jpg" /></div><div class="anvio-person-info-box"><a href="/people/meren" target="_blank"><span class="anvio-person-name">A. Murat Eren (Meren)</span></a><div class="anvio-person-social-box"><a href="http://merenlab.org" class="person-social" target="_blank"><i class="fa fa-fw fa-home"></i>Web</a><a href="mailto:a.murat.eren@gmail.com" class="person-social" target="_blank"><i class="fa fa-fw fa-envelope-square"></i>Email</a><a href="https://bsky.app/profile/merenbey.bsky.social" class="person-social" target="_blank"><i class="fab fa-fw fa-bluesky"></i>Bluesky</a><a href="http://github.com/meren" class="person-social" target="_blank"><i class="fab fa-fw fa-github"></i>Github</a></div></div></div></div>



## Requires


<p style="text-align: left" markdown="1"><span class="artifact-r">[single-profile-db](../../artifacts/single-profile-db) <img src="../../images/icons/DB.png" class="artifact-icon-mini" /></span> <span class="artifact-r">[contigs-db](../../artifacts/contigs-db) <img src="../../images/icons/DB.png" class="artifact-icon-mini" /></span></p>




## Provides


<p style="text-align: left" markdown="1"><span class="artifact-p">[profile-db](../../artifacts/profile-db) <img src="../../images/icons/DB.png" class="artifact-icon-mini" /></span></p>



## Can provide

<p style="text-align: left" markdown="1"><span class="artifact-p">[misc-data-items-order](../../artifacts/misc-data-items-order) <img src="../../images/icons/CONCEPT.png" class="artifact-icon-mini" /></span></p>


## Usage


The main function of `anvi-merge` is to convert multiple <span class="artifact-n">[single-profile-db](/help/main/artifacts/single-profile-db)</span>s into a single <span class="artifact-n">[profile-db](/help/main/artifacts/profile-db)</span> (also called a merged profile database). Basically, this takes the alignment data from each sample (each contained in its own <span class="artifact-n">[single-profile-db](/help/main/artifacts/single-profile-db)</span>) and combines them into a single database that anvi'o can look through more easily.

### Overview: How to run anvi-merge

1. Set up your <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span>. See that page for more information

1. Use <span class="artifact-p">[anvi-profile](/help/main/programs/anvi-profile)</span> to create a <span class="artifact-n">[single-profile-db](/help/main/artifacts/single-profile-db)</span> for each of your samples (formatted into a <span class="artifact-n">[bam-file](/help/main/artifacts/bam-file)</span>) *(Note: for each of these runs, you'll need to use the same <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span> and parameters)*

1. Use `anvi-merge` to merge those <span class="artifact-n">[single-profile-db](/help/main/artifacts/single-profile-db)</span>s into a single database, called a <span class="artifact-n">[profile-db](/help/main/artifacts/profile-db)</span>. This will look something like the following:

<div class="codeblock" markdown="1">
anvi&#45;merge &#45;c cool_contigs.db \
            Single_profile_db_1 Single_profile_db_2 \
            &#45;o cool_contigs_merge
</div>

This will put all of the output files (the final <span class="artifact-n">[profile-db](/help/main/artifacts/profile-db)</span> as well as a <span class="artifact-n">[misc-data-items-order](/help/main/artifacts/misc-data-items-order)</span> which is the result of your hierarchical clustering and describes the order to display your contigs in) into the folder `cool_contigs_merge `.

The auxiliary data files (`AUXILIARY-DATA.db`) of the single profiles are merged as well. If the single profiles include read identity histograms (see <span class="artifact-p">[anvi-profile](/help/main/programs/anvi-profile)</span>), the merged profile will include them only if all single profiles have them. Otherwise, `anvi-merge` will let you know which samples lack them, and continue merging everything else.


## Other Parameters

You must give `anvi-merge` your contigs database and single profile databases. However, you can also provide more information or give addtional instructions. Use the flag `-h` at any time to display the help menu.

### Hierarchical Clustering

#### To run or not to run?
* Use the flag `--skip-hierarchical-clustering` to turn hierarchical clustering off. This will save on computation time, but will skip out on creating the tree of contigs at the center of the interactive interface. If you have more than 25,000 splits in the final profile, this will be set automatically.
* Use the flag `--enforce-hierarchical-clustering` to turn hierarchical clustering back on. This will take a long time, but will produce a lovely contigs tree for the interactive interface.

#### Additional parameters
* Provide a custom distance metric for clustering using the flag `--distance.` (The default is euclidean)
* Provide a custom linkage method for clustering using the flag `--linkage.` (The default is ward)

### Providing additional information
* Provide the sample name using the flag `-S`. If you don't, anvi'o will come up with one, but it probably won't be any good.
* Provide a text file in markdown to describe the project using the flag `--description`. This will show up when you later use the interactive interface to analyze your profile-db.

### Output Information
* Provide an output destination with the flag `-o`.
* Add the flag `-W` to overwrite existing files in that directory.


{:.notice}
Edit [this file](https://github.com/merenlab/anvio/tree/master/anvio/docs/programs/anvi-merge.md) to update this information.



## Command line interface

The following is the list of parameters and their descriptions in the latest version of `anvi-merge`.

The code that generates this web page ensures that this information is the latest available in **9-dev (eunice)**. Which means, in some cases the information in this section (generated automatically) might be more comprehensive or up-to-date compared to the descriptions above (written by humans).

---

### Command line usage

{% raw %}
<div class="program-parameters-usage">anvi-merge [-h] -c CONTIGS_DB [-o DIR_PATH] [-S NAME] [--description TEXT_FILE] [--skip-hierarchical-clustering] [--enforce-hierarchical-clustering] [--distance DISTANCE_METRIC] [--linkage LINKAGE_METHOD] [-W] SINGLE_PROFILE(S) [SINGLE_PROFILE(S) ...]</div>
{% endraw %}

### Parameters and their descriptions

{% raw %}
<div class="program-parameters">
<section class="parameter-group parameter-group-positional-arguments">
<header class="parameter-group-header"><span class="parameter-group-title">positional arguments</span></header>
<dl class="parameter-list">
<dt class="parameter parameter-required parameter-positional" id="parameter-input"><code class="parameter-flags">SINGLE_PROFILE(S)</code> <span class="parameter-required-label">required</span></dt>
<dd class="parameter-details parameter-required"><span class="parameter-help">Anvi&#x27;o single profiles to merge</span></dd>
</dl>
</section>
<section class="parameter-group parameter-group-options">
<header class="parameter-group-header"><span class="parameter-group-title">options</span></header>
<dl class="parameter-list">
<dt class="parameter parameter-required" id="parameter-contigs_db"><code class="parameter-flags">-c, --contigs-db</code> <code class="parameter-metavar">CONTIGS_DB</code> <span class="parameter-required-label">required</span></dt>
<dd class="parameter-details parameter-required"><span class="parameter-help">Anvi&#x27;o contigs database generated by &#x27;anvi-gen-contigs-database&#x27;</span></dd>
<dt class="parameter" id="parameter-output_dir"><code class="parameter-flags">-o, --output-dir</code> <code class="parameter-metavar">DIR_PATH</code></dt>
<dd class="parameter-details"><span class="parameter-help">Directory path for output files</span></dd>
<dt class="parameter" id="parameter-sample_name"><code class="parameter-flags">-S, --sample-name</code> <code class="parameter-metavar">NAME</code></dt>
<dd class="parameter-details"><span class="parameter-help">It is important to set a sample name (using only ASCII letters and digits and without spaces) that is unique (considering all others). If you do not provide one, anvi&#x27;o will try to make up one for you based on other information (although, you should never let the software decide these things).</span></dd>
<dt class="parameter" id="parameter-description"><code class="parameter-flags">--description</code> <code class="parameter-metavar">TEXT_FILE</code></dt>
<dd class="parameter-details"><span class="parameter-help">A plain text file that contains some description about the project. You can use Markdown syntax. The description text will be rendered and shown in all relevant interfaces, including the anvi&#x27;o interactive interface, or anvi&#x27;o summary outputs.</span></dd>
<dt class="parameter parameter-switch" id="parameter-skip_hierarchical_clustering"><code class="parameter-flags">--skip-hierarchical-clustering</code></dt>
<dd class="parameter-details"><span class="parameter-help">If you are not planning to use the interactive interface (or if you have other means to add a tree of contigs in the database) you may skip the step where hierarchical clustering of your items are preformed based on default clustering recipes matching to your database type.</span></dd>
<dt class="parameter parameter-switch" id="parameter-enforce_hierarchical_clustering"><code class="parameter-flags">--enforce-hierarchical-clustering</code></dt>
<dd class="parameter-details"><span class="parameter-help">If you have more than 25,000 splits in your merged profile, anvi-merge will automatically skip the hierarchical clustering of splits (by setting --skip-hierarchical-clustering flag on). This is due to the fact that computational time required for hierarchical clustering increases exponentially with the number of items being clustered. Based on our experience we decided that 25,000 splits is about the maximum we should try. However, this is not a theoretical limit, and you can overwrite this heuristic by using this flag, which would tell anvi&#x27;o to attempt to cluster splits regardless.</span></dd>
<dt class="parameter" id="parameter-distance"><code class="parameter-flags">--distance</code> <code class="parameter-metavar">DISTANCE_METRIC</code></dt>
<dd class="parameter-details"><span class="parameter-help">The distance metric for the hierarchical clustering. If you do not use this flag, the default distance metric will be used for each clustering configuration which is &quot;euclidean&quot;.</span></dd>
<dt class="parameter" id="parameter-linkage"><code class="parameter-flags">--linkage</code> <code class="parameter-metavar">LINKAGE_METHOD</code></dt>
<dd class="parameter-details"><span class="parameter-help">The same story with the `--distance`, except, the system default for this one is ward.</span></dd>
<dt class="parameter parameter-switch" id="parameter-overwrite_output_destinations"><code class="parameter-flags">-W, --overwrite-output-destinations</code></dt>
<dd class="parameter-details"><span class="parameter-help">Overwrite if the output files and/or directories exist.</span></dd>
</dl>
</section>
</div>
{% endraw %}



## Additional Resources


* [Another description as part of the metagenomic workflow](http://merenlab.org/2016/06/22/anvio-tutorial-v2/#anvi-profile)


{:.notice}
Are you aware of resources that may help users better understand the utility of this program? Please feel free to edit [this file](https://github.com/merenlab/anvio/blob/master/anvio/cli/merge.py) on GitHub. If you are not sure how to do that, find the `__resources__` tag in [this file](https://github.com/merenlab/anvio/blob/master/anvio/cli/interactive.py) to see an example.
