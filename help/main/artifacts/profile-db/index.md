---
layout: artifact
title: profile-db
excerpt: A DB-type anvi'o artifact. This artifact is typically generated, used, and/or exported by anvi'o (and not provided by the user)..
categories: [anvio]
comments: false
redirect_from: /m/profile-db
image:
  featurerelative: ../../../images/header.png
  display: true
---


{% include _toc.html %}


<img src="../../images/icons/DB.png" alt="DB" style="width:100px; border:none" />

A DB-type anvi'o artifact. This artifact is typically generated, used, and/or exported **by anvi'o** (and not provided by the user)..

🔙 **[To the main page](../../)** of anvi'o programs and artifacts.

## Provided by


<p style="text-align: left" markdown="1"><span class="artifact-p">[anvi-merge](../../programs/anvi-merge)</span></p>



## Can be provided by

<p style="text-align: left" markdown="1"><span class="artifact-p">[anvi-display-codon-frequencies](../../programs/anvi-display-codon-frequencies)</span></p>


## Required by


<p style="text-align: left" markdown="1"><span class="artifact-r">[anvi-cluster-contigs](../../programs/anvi-cluster-contigs)</span> <span class="artifact-r">[anvi-delete-collection](../../programs/anvi-delete-collection)</span> <span class="artifact-r">[anvi-delete-misc-data](../../programs/anvi-delete-misc-data)</span> <span class="artifact-r">[anvi-delete-state](../../programs/anvi-delete-state)</span> <span class="artifact-r">[anvi-export-collection](../../programs/anvi-export-collection)</span> <span class="artifact-r">[anvi-export-gene-coverage-and-detection](../../programs/anvi-export-gene-coverage-and-detection)</span> <span class="artifact-r">[anvi-export-items-order](../../programs/anvi-export-items-order)</span> <span class="artifact-r">[anvi-export-misc-data](../../programs/anvi-export-misc-data)</span> <span class="artifact-r">[anvi-export-splits-and-coverages](../../programs/anvi-export-splits-and-coverages)</span> <span class="artifact-r">[anvi-export-state](../../programs/anvi-export-state)</span> <span class="artifact-r">[anvi-gen-fixation-index-matrix](../../programs/anvi-gen-fixation-index-matrix)</span> <span class="artifact-r">[anvi-gen-gene-consensus-sequences](../../programs/anvi-gen-gene-consensus-sequences)</span> <span class="artifact-r">[anvi-gen-gene-level-stats-databases](../../programs/anvi-gen-gene-level-stats-databases)</span> <span class="artifact-r">[anvi-gen-variability-profile](../../programs/anvi-gen-variability-profile)</span> <span class="artifact-r">[anvi-get-split-coverages](../../programs/anvi-get-split-coverages)</span> <span class="artifact-r">[anvi-import-items-order](../../programs/anvi-import-items-order)</span> <span class="artifact-r">[anvi-import-metabolite-profile](../../programs/anvi-import-metabolite-profile)</span> <span class="artifact-r">[anvi-import-misc-data](../../programs/anvi-import-misc-data)</span> <span class="artifact-r">[anvi-import-protein-profile](../../programs/anvi-import-protein-profile)</span> <span class="artifact-r">[anvi-import-state](../../programs/anvi-import-state)</span> <span class="artifact-r">[anvi-inspect](../../programs/anvi-inspect)</span> <span class="artifact-r">[anvi-interactive](../../programs/anvi-interactive)</span> <span class="artifact-r">[anvi-merge-bins](../../programs/anvi-merge-bins)</span> <span class="artifact-r">[anvi-refine](../../programs/anvi-refine)</span> <span class="artifact-r">[anvi-rename-bins](../../programs/anvi-rename-bins)</span> <span class="artifact-r">[anvi-show-collections-and-bins](../../programs/anvi-show-collections-and-bins)</span> <span class="artifact-r">[anvi-show-misc-data](../../programs/anvi-show-misc-data)</span> <span class="artifact-r">[anvi-split](../../programs/anvi-split)</span> <span class="artifact-r">[anvi-summarize](../../programs/anvi-summarize)</span> <span class="artifact-r">[anvi-script-add-default-collection](../../programs/anvi-script-add-default-collection)</span> <span class="artifact-r">[anvi-script-gen-distribution-of-genes-in-a-bin](../../programs/anvi-script-gen-distribution-of-genes-in-a-bin)</span></p>



## Can be used by

<p style="text-align: left" markdown="1"><span class="artifact-r">[anvi-db-info](../../programs/anvi-db-info)</span> <span class="artifact-r">[anvi-display-metabolism](../../programs/anvi-display-metabolism)</span> <span class="artifact-r">[anvi-display-structure](../../programs/anvi-display-structure)</span> <span class="artifact-r">[anvi-estimate-genome-completeness](../../programs/anvi-estimate-genome-completeness)</span> <span class="artifact-r">[anvi-estimate-metabolism](../../programs/anvi-estimate-metabolism)</span> <span class="artifact-r">[anvi-estimate-scg-taxonomy](../../programs/anvi-estimate-scg-taxonomy)</span> <span class="artifact-r">[anvi-estimate-trna-taxonomy](../../programs/anvi-estimate-trna-taxonomy)</span> <span class="artifact-r">[anvi-get-aa-counts](../../programs/anvi-get-aa-counts)</span> <span class="artifact-r">[anvi-get-codon-frequencies](../../programs/anvi-get-codon-frequencies)</span> <span class="artifact-r">[anvi-get-codon-usage-bias](../../programs/anvi-get-codon-usage-bias)</span> <span class="artifact-r">[anvi-get-sequences-for-function-hits](../../programs/anvi-get-sequences-for-function-hits)</span> <span class="artifact-r">[anvi-get-sequences-for-hmm-hits](../../programs/anvi-get-sequences-for-hmm-hits)</span> <span class="artifact-r">[anvi-get-short-reads-from-bam](../../programs/anvi-get-short-reads-from-bam)</span> <span class="artifact-r">[anvi-import-collection](../../programs/anvi-import-collection)</span> <span class="artifact-r">[anvi-migrate](../../programs/anvi-migrate)</span> <span class="artifact-r">[anvi-search-sequence-motifs](../../programs/anvi-search-sequence-motifs)</span> <span class="artifact-r">[anvi-update-db-description](../../programs/anvi-update-db-description)</span> <span class="artifact-r">[anvi-script-gen-genomes-file](../../programs/anvi-script-gen-genomes-file)</span></p>


## Description

An anvi'o database that **contains key information about the mapping of short reads *from multiple samples* to your contigs.**

You can think of this as a extension of a <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span> that contains information about how your contigs align with each of your samples. The vast majority of programs that use a profile database will also ask for the contigs database associated with it.

A profile database contains information about how short reads map to the contigs in a <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span>. Specifically, for each sample, a profile database contains
* the coverage and abundance per nucleotide position for each contig
* variants of various kinds (single-nucleotide, single-codon, and single-amino acid)
* structural variants (ex. insertions and deletions)
These terms are explained on the [anvi'o vocabulary page.](http://merenlab.org/vocabulary/)

![Contents of the contigs and profile databases](../../images/contigs-profile-db.png)

This information is necessary to run anvi'o programs like <span class="artifact-p">[anvi-cluster-contigs](/help/main/programs/anvi-cluster-contigs)</span>, <span class="artifact-p">[anvi-estimate-metabolism](/help/main/programs/anvi-estimate-metabolism)</span>, and <span class="artifact-p">[anvi-gen-gene-level-stats-databases](/help/main/programs/anvi-gen-gene-level-stats-databases)</span>. You can also interact with a profile database using programs like <span class="artifact-p">[anvi-interactive](/help/main/programs/anvi-interactive)</span>.

Technically, "profile-db" refers to a profile database that contains the data from several samples -- in other words, the result of running <span class="artifact-p">[anvi-merge](/help/main/programs/anvi-merge)</span> on several <span class="artifact-n">[single-profile-db](/help/main/artifacts/single-profile-db)</span>. However, since a <span class="artifact-n">[single-profile-db](/help/main/artifacts/single-profile-db)</span> has a lot of the functionality of a profile-db, it might be easier to think of a profile database as a header referring to both single-profile-dbs and profile-dbs (which can also be called a merged-profile-dbs). For simplicity's sake, since most users are dealing with multiple samples, the name was shortened to just profile-db. The following are a list of differences in functionality between a single profile database and a merged profile database:
* You can run <span class="artifact-p">[anvi-cluster-contigs](/help/main/programs/anvi-cluster-contigs)</span> on only a merged profile database (or profile-db), since they look at the alignment data in many samples
* You cannot run <span class="artifact-p">[anvi-merge](/help/main/programs/anvi-merge)</span> or <span class="artifact-p">[anvi-import-taxonomy-for-layers](/help/main/programs/anvi-import-taxonomy-for-layers)</span> on a merged profile database, only on a <span class="artifact-n">[single-profile-db](/help/main/artifacts/single-profile-db)</span>.

## How to make a profile database

### If you have multiple samples
1. Prepare your <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span>
2. Run <span class="artifact-p">[anvi-profile](/help/main/programs/anvi-profile)</span> with an appropriate <span class="artifact-n">[bam-file](/help/main/artifacts/bam-file)</span>. The output of this will give you a <span class="artifact-n">[single-profile-db](/help/main/artifacts/single-profile-db)</span>. You will need to do this for each of your samples, which have been converted into a <span class="artifact-n">[bam-file](/help/main/artifacts/bam-file)</span> with your short reads.
3. Run <span class="artifact-p">[anvi-merge](/help/main/programs/anvi-merge)</span> on your <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span> (from step 1) and your <span class="artifact-n">[single-profile-db](/help/main/artifacts/single-profile-db)</span>s (from step 2). The output of this is a profile-db.

### If you have a single sample
1. Prepare your <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span>
2. Run <span class="artifact-p">[anvi-profile](/help/main/programs/anvi-profile)</span> with an appropriate <span class="artifact-n">[bam-file](/help/main/artifacts/bam-file)</span>. The output of this will give you a <span class="artifact-n">[single-profile-db](/help/main/artifacts/single-profile-db)</span>. You can see that page for more information, but essentially you can use a single-profile-db instead of a profile database to run most anvi'o functions.

## Variants

Profile databases, like <span class="artifact-n">[contigs-db](/help/main/artifacts/contigs-db)</span>s, are allowed to have different variants, though the only currently implemented variant, the <span class="artifact-n">[trnaseq-profile-db](/help/main/artifacts/trnaseq-profile-db)</span>, is for tRNA transcripts from tRNA-seq experiments. The default variant stored for "standard" profile databases is `unknown`. Variants should indicate that substantially different information is stored in the database. For instance, single codon variability is applicable to protein-coding genes but not tRNA transcripts, so SCV data is not recorded for the `trnaseq` variant. The $(trnaseq-workflow)s generates <span class="artifact-n">[trnaseq-profile-db](/help/main/artifacts/trnaseq-profile-db)</span>s using a very different approach to <span class="artifact-p">[anvi-profile](/help/main/programs/anvi-profile)</span>.

## Info for Developers

This section describes some implementation details of profile databases that are relevant to anyone writing code that reads from or writes to them.

### Handling zero values

To save space, profile databases do not store rows with zero values in the view tables (e.g., `mean_coverage_splits`, `detection_contigs`, and so on). This matters a lot when reads from a metagenome are mapped to a large collection of references, since most contigs and splits will have no coverage in most samples. Instead of writing the same zero to every view table, each (item, sample) pair without coverage is listed once in one of the following tables:

* `zero_coverage_contigs`: contigs with no coverage in a given sample (columns `item` and `layer`, where `layer` is the sample name)
* `zero_coverage_splits`: splits with no coverage in a given sample (same columns)

These tables are filled by <span class="artifact-p">[anvi-profile](/help/main/programs/anvi-profile)</span> in two places:

1. Before profiling, the BAM file index is used to find contigs that have no mapped reads at all. These contigs are not profiled, and they and all of their splits are added to the zero coverage tables (see `store_zero_coverage_for_skipped_splits` in `anvio/profiler.py`).
2. After profiling, the remaining contigs and splits are checked for zero mean coverage. A contig can have zero coverage despite being counted in the BAM index if none of its reads survived filtering (for instance, when all of them are removed by a `--fetch-filter` or `--min-percent-identity`, or when they lack a CIGAR string or query sequence). Such contigs and all of their splits are added to the zero coverage tables. A split within an otherwise-covered contig can also have zero coverage if the reads do not map to that split region, in which case only that split is added to `zero_coverage_splits`.

When single profiles are merged with <span class="artifact-p">[anvi-merge](/help/main/programs/anvi-merge)</span>, the zero value tables of all input profiles are concatenated. When a profile is split with <span class="artifact-p">[anvi-split](/help/main/programs/anvi-split)</span>, the rows for the contigs and splits in each bin are copied over.

When data are read from the database, the zero-values are added back into the returned data on-the-fly. `DB.get_view_data()` (in `anvio/db.py`) reads the non-zero rows from the view table, then uses `DB.get_zero_value_tables_for_view_table()` to find which zero value tables apply to it (the `_contigs` or `_splits` version, based on the suffix of the view table name), and fills in a value of 0 for every (item, sample) pair listed there. As a result, code that uses `get_view_data()` sees the complete matrix including zero values. Code that reads view tables directly (e.g., with `get_all_rows_from_table()`) will only see the non-zero rows, and therefore may need to additionally work with the zero value tables.

{:.notice}
Profile databases older than version 42 stored the explicit zero rows in the view tables. The migration to version 42 moved them into the zero coverage tables, and the migration to version 43 moved the remaining zero rows of contigs whose reads were all filtered out.

### Number of reads tables

Since version 43, profile databases store the number of reads that map to each contig and to each split in each sample, in the following tables:

* `num_reads_contigs`: the number of reads per contig
* `num_reads_splits`: the number of reads assigned to each split (see below)
* `zero_read_splits`: splits that have nonzero coverage but no reads assigned to them

The first two tables have the same structure as view tables (`entry_id`, `item`, `layer`, `value`), but they are not registered as views, so they are not shown in the interactive interface or used for clustering. They also follow the same convention for zero values: contigs and splits without coverage are not stored in these tables, since they are already listed in the zero coverage tables described above (and every contig with nonzero coverage has at least one read). A split with nonzero coverage, however, can still have zero reads assigned to it (see below), so such splits are listed in the `zero_read_splits` table, which is the counterpart to the `num_reads_splits` table.

To get the complete data including zeros, use `get_view_data()` with these table names, just like for view tables. For `num_reads_contigs`, use `expand_to_splits=False`, since copying the read count of a contig to each of its splits would not make sense.

The self table key `num_reads_stored` tells you whether these tables contain data. It is `False` (0) for blank profiles, and for databases migrated from older versions, in which case the tables exist but are empty, since the number of reads cannot be recovered without the BAM file. Code that uses these tables should check this key first, and ask the user to re-run <span class="artifact-p">[anvi-profile](/help/main/programs/anvi-profile)</span> if the read counts are missing. <span class="artifact-p">[anvi-merge](/help/main/programs/anvi-merge)</span> refuses to merge profiles with different values for this key (unless `--force` is used).

**Which reads are counted**

The number of reads in these tables is not necessarily the number of reads that map to a contig according to the BAM file. Only the reads that are actually used to compute coverage are counted, which means that the following are excluded:

* reads that are removed by a `--fetch-filter`
* reads with a percent identity below `--min-percent-identity`
* reads without a CIGAR string or query sequence

Note also that each alignment in the BAM file is counted, so (for paired-end data) the two reads in a pair are counted separately, and secondary or supplementary alignments are also counted unless a fetch filter removes them. In other words, the read count of a contig is the number of alignments that contribute to its coverage values. This keeps the read counts consistent with the coverage data stored in the same database, which is important for analyses that use both (such as the expected spread used in <span class="artifact-n">[discov-stats](/help/main/artifacts/discov-stats)</span>).

**How reads are assigned to splits**

A read can span the boundary between two (or more) splits of a contig. To avoid counting such reads more than once, each read is assigned to exactly one split, so that the read counts of all splits of a contig add up to the read count of the contig. A read is assigned to the split that contains most of its aligned bases, that is, the bases in the aligned blocks of the read (the same ones that contribute to coverage, so soft-clipped bases, insertions, and deletions are not considered). If two splits contain the same number of aligned bases, the read is assigned to the earlier one. Reads that do not cross a split boundary (the vast majority) are simply assigned to the split in which they start. See `Coverage.get_split_index_for_read()` in `anvio/bamops.py` for the implementation.

As a result of this assignment, a split can have nonzero coverage but zero reads assigned to it, if every read that covers it has most of its aligned bases in neighboring splits. This can happen, for example, with long reads that span multiple splits. These are the splits that are listed in the `zero_read_splits` table.

### Read identity histograms

The auxiliary data file (`AUXILIARY-DATA.db`) that accompanies a profile database stores both per-split, per-sample coverage arrays and a per-split, per-sample histogram of the percent identity of reads aligned to the reference. The latter are computed during <span class="artifact-p">[anvi-profile](/help/main/programs/anvi-profile)</span> and stored in the auxiliary database's `split_identity_histograms` table:

* `split_name` and `sample_name`: the split and the sample the histogram describes
* `num_below_min`: the number of reads with a percent identity below the first bin
* `histogram`: the number of reads in each bin, as a gzip-compressed numpy array of `uint32` values. When no reads map (or pass the fetch filters, if applicable), then this cell contains an integer (the number of bins) rather than a compressed histogram of all zeros.

Use `AuxiliaryDataForSplitCoverages.get_identity_histograms(split_name)` in `anvio/auxiliarydataops.py` to read them, which returns `{sample_name: (num_below_min, histogram)}` and takes care of the decompression.

**Histogram Bins**

The bins are defined by `bamops.ReadIdentityBins`. With the default parameters (`READ_IDENTITY_HISTOGRAM_MIN` and `READ_IDENTITY_HISTOGRAM_BIN_WIDTH` in `anvio/constants.py`), there are 41 bins: [80, 80.5), [80.5, 81), ..., [99.5, 100), and [100, 100.5), which only holds reads with 100% identity. The parameters used for the histograms in an auxiliary data file are stored in its self table (`identity_histogram_min`, `identity_histogram_bin_width`, and `identity_histogram_num_bins`). Code that reads the histograms should get the bin parameters from the self table with `get_identity_histogram_bins()` rather than from the constants, which may change in the future.

**Percent identity**

The percent identity of a read is calculated by `bamops.get_read_identity_counts()` as the percentage of its aligned positions (CIGAR operations `M`, `=`, and `X`) where the read base matches the reference base. This is recorded as `identity_definition = gap_excluded` in the self table. The number of mismatches comes from the `=`/`X` operations if the CIGAR string uses them instead of `M`, otherwise from the `MD` tag, otherwise from the `NM` tag minus the number of inserted and deleted bases. When the `MD` tag lists an ambiguous reference base that is identical to the read base (e.g., `N` vs `N`), it is counted as a match. Reads for which none of these sources are available (or whose tags are inconsistent with their CIGAR string) have no percent identity, and are not counted in the histograms.

**Which reads are counted**

The histograms include the same reads as the number of reads tables described above, and reads are assigned to splits the same way. So for each sample, the sum of all histograms and `num_below_min` values is the `total_reads_kept` of the sample, minus any reads without a percent identity (which should be rare, since BAM files that lack the necessary tags do not get histograms at all; see below).

**When are they stored**

To compute percent identities, anvi'o needs reads that carry the right information in the BAM file. Thus, before profiling, <span class="artifact-p">[anvi-profile](/help/main/programs/anvi-profile)</span> will sample 10,000 reads from a given <span class="artifact-n">[bam-file](/help/main/artifacts/bam-file)</span> to perform a sanity check. If at least 99% of them carry the information needed for these calculations, it will calculate the identity histograms. Otherwise anvi'o will skip these calculations, and you will get a warning.

The self table key `identity_histograms_stored` tells you whether the table contains data. It is `False` (0) for profiles that don't pass the aforementioned sanity check, as well as for blank profiles and for auxiliary data files migrated from version 2.

<span class="artifact-p">[anvi-merge](/help/main/programs/anvi-merge)</span> merges the histograms of single profiles only if all of them have histograms (if only some of them do, it warns the user and merges the profiles without histograms), and it refuses to merge profiles whose histograms were built with different bins. <span class="artifact-p">[anvi-split](/help/main/programs/anvi-split)</span> copies the histograms of the splits in each bin.

**Caveats**
- Only auxiliary databases v3 and above will include the read percent identity histograms


{:.notice}
Edit [this file](https://github.com/merenlab/anvio/tree/master/anvio/docs/artifacts/profile-db.md) to update this information.

