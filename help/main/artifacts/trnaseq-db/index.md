---
layout: artifact
title: trnaseq-db
excerpt: A DB-type anvi'o artifact. This artifact is typically generated, used, and/or exported by anvi'o (and not provided by the user)..
categories: [anvio]
comments: false
redirect_from: /m/trnaseq-db
image:
  featurerelative: ../../../images/header.png
  display: true
---


{% include _toc.html %}


<img src="../../images/icons/DB.png" alt="DB" style="width:100px; border:none" />

A DB-type anvi'o artifact. This artifact is typically generated, used, and/or exported **by anvi'o** (and not provided by the user)..

🔙 **[To the main page](../../)** of anvi'o programs and artifacts.

## Provided by


<p style="text-align: left" markdown="1"><span class="artifact-p">[anvi-trnaseq](../../programs/anvi-trnaseq)</span></p>




## Required by


<p style="text-align: left" markdown="1"><span class="artifact-r">[anvi-merge-trnaseq](../../programs/anvi-merge-trnaseq)</span></p>




## Description

A tRNA-seq database **contains information on tRNA sequences predicted from a single tRNA-seq sample**.

This database is the key output of **<span class="artifact-p">[anvi-trnaseq](/help/main/programs/anvi-trnaseq)</span>**. That program predicts which reads are tRNA through structural profiling, clusters tRNA reads into discrete biological sequences, and predicts the positions of nucleotide modifications.

The series of steps implemented in <span class="artifact-p">[anvi-trnaseq](/help/main/programs/anvi-trnaseq)</span> sequentially adds the following information to the database.

* Unique sequences predicted to be tRNA, including read counts
* Primary sequence and secondary structural features (stems and loops) predicted in each profiled tRNA
* Unconserved nucleotides in the primary sequence that differ from expectation
* Unpaired nucleotides in the stems
* "Trimmed" tRNA sequences, formed from unique sequences only differing by 3' nucleotides of the CCA acceptor region and 5' nucleotides beyond the acceptor stem
* "Normalized" tRNA sequences, formed by dereplicating trimmed tRNA sequences that are 3' fragments from incomplete reverse transcription and by mapping biological 5' and interior tRNA fragments
* Potentially modified tRNA sequences, formed by clustering normalized tRNA sequences with 3-4 different nucleotides at aligned positions, each normalized sequence being in no more than one modified sequence
* Placements of each trimmed tRNA sequence in modified tRNA sequences, and in normalized tRNA sequences that are not part of these, used by <span class="artifact-p">[anvi-merge-trnaseq](/help/main/programs/anvi-merge-trnaseq)</span> to count each read once in a seed and to assign reads to seeds

This database is the key input to **<span class="artifact-p">[anvi-merge-trnaseq](/help/main/programs/anvi-merge-trnaseq)</span>**, which takes one or more databases comprising the samples in an experiment and generates a <span class="artifact-n">[trnaseq-contigs-db](/help/main/artifacts/trnaseq-contigs-db)</span> of tRNA seed sequences and <span class="artifact-n">[trnaseq-profile-db](/help/main/artifacts/trnaseq-profile-db)</span>s. These tRNA-seq variant contigs and profile databases can then be manipulated and displayed in anvi'o like normal <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span>s and <span class="artifact-n">[profile-db](/help/main/artifacts/profile-db)</span>s.


{:.notice}
Edit [this file](https://github.com/merenlab/anvio/tree/master/anvio/docs/artifacts/trnaseq-db.md) to update this information.

