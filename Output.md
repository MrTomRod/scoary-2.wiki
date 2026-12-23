# Example output

**a) Simple dataset from Scoary 1**

<details>
  <summary>How Scoary was run</summary>

```shell
# download dataset
wget --recursive -nd --no-parent -A csv,tsv https://scoary.bioinformatics.unibe.ch/datasets/scoary-1-tetracycline/
# run Scoary2
scoary2 \
    --genes Gene_presence_absence.csv \
    --gene-info gene-info.tsv \
    --traits Tetracycline_resistance.csv \
    --outdir out \
    --multiple_testing native:0.05 \
    --n-permut 10000
# the argument gene-info is optional
```

</details>

See output [here][example-output-small].

**b) Large metabolomics dataset (OrthoFinder)**

<details>
  <summary>How Scoary was run</summary>

```shell
# download dataset
wget --recursive -nd --no-parent -A tsv,txt https://scoary.bioinformatics.unibe.ch/datasets/44-propioni/
# run Scoary2
scoary2 \
    --genes N0.tsv \
    --gene-data-type 'gene-list:\t' \
    --gene-info N0_best_names.tsv \
    --traits traits_44_noraw.tsv \
    --trait-data-type 'gaussian:kmeans:\t' \
    --trait-info traits_info_44_noraw.tsv \
    --newicktree SpeciesTree_rooted.txt \
    --isolate-info isolate_info_44.tsv \
    --multiple_testing fdr_bh:0.1 \
    --n-permut 1000 \
    --n-cpus 8 \
    --random-state 42 \
    --outdir out

# After identifying significant traits, consider running Scoary2 again with '--trait-wise-correction True'
# and '--multiple_testing bonferroni:0.999' to see the significant traits in context of the wider dataset.
# This will lead to many more traits in the output, including many false positives, but it will also show 
# traits that may be related to the significant traits.

# The following are optional: gene-info, trait-info, isolate-info
```

</details>

See output of a metabolomics dataset [here][example-output-large]. 
Click [here][example-output-large-traitwise] to see the output of the same dataset, but with `--trait-wise-correction`.

We recommend using `limit_traits` and a low `n-permut` to determine the optimal Scoary parameters before crunching the full dataset. 
If the dataset has a particularly strong population structure, also use `worst_cutoff` to remove traits that merely correlate with the phylogeny. (See [manual][manual].)

# Output files

## `summary.tsv`

Table that contains one row per trait analyzed, summarizing the result. Rows:

- `Trait`: name of the trait
- `best_fisher_p`: uncorrected _p_-value of [Fisher's test][fisher] for the "best" gene
- `best_fisher_q`: multiple testing corrected _p_-value of [Fisher's test][fisher] for the "best" gene
- `best_empirical_p`: _p_-value of the post-hoc permutation test for the "best" gene
- `best_fq*ep`: product of `fisher_q` and `empirical_p` for the "best" gene
- `...`: potential additional metadata columns from `trait-info.tsv`

The "best" gene is defined as the gene with the lowest `best_fq*ep` score.

**See also:** [Understanding the _p_-values](Understanding%20the%20p-values)

## `overview_plot.svg`

Static version of the plot in `overview.html`. It contains:

- Left: Dendrogram of traits.
- Middle: negative logarithms of `best_fisher_q`, `best_empirical_p` and `best_fq*ep` calculated by Scoary2.
- Right: names of the traits.

## `overview.html`

Interactive overview of all traits. Links traits to `trait.html`.

See section [How to use the app](App)

## `traits` (folder)

This folder contains a subfolder for each trait. These subfolders contain the following files:

- `results.tsv`: The content of this file is similar to the main output of original Scoary. Rows:

    - `Gene`: Name of the gene
    - `Name`: Description of the gene from `gene_info.tsv` (optional)
    - `g+t+`: Number of isolates that have the gene (`g+`) and have the trait (`t+`)
    - `g+t-`, `g-t+`,  `g-t-`: See `g+t+`. These four numbers constitute the input for Fisher's test.
    - `sensitivity`: The [sensitivity][sensitivity-and-specificity] of using this gene as a diagnostic test to determine
      trait-positivity; more details [here][issue-12-sens-spec]
    - `specificity`: The [specificity][sensitivity-and-specificity] of using this gene as a diagnostic test to determine
      trait-negativity; more details [here][issue-12-sens-spec]
    - `odds_ratio`: [Odds ratio][odds-ratio] (quantifies the strength of the association)
    - `fisher_p`, `fisher_q`: uncorrected and corrected _p_-value of [Fisher's test][fisher]
    - `empirical_p`: _p_-value of the post-hoc permutation test for the "best" gene
    - `fq*ep`: product of `fisher_q` and `empirical_p`
    - `contrasting`: The maximum number of pairs that contrast in both gene and trait characters that can be drawn
      on the phylogenetic tree without intersecting lines
    - `supporting`, `opposing`: The maximum number of `contrasting` pairs that support/oppose the hypothesis. Only
      pairings that reach the maximum number of `contrasting` pairs are considered. (Scoary 1 and Scoary2 up to version
      0.0.16 also considered other pairings, so their numbers are sometimes too high.)
    - `best`: _p_-value of picking n `supporting` pairs out of n `contrasting` pairs
    - `worst`: _p_-value of picking n `opposing` pairs out of n `contrasting` pairs

- `coverage_matrix.tsv`: Table that indicates which isolates have which genes
- `meta.json`: Metadata about how the trait was binarized
- `values.tsv`: Table that indicates the original continuous value of each isolate and how it was classified (optional)

## `trait.html`

Visualizes the data in a trait's folder and makes it interactive.

Shows a phylogenetic tree of the isolates, the tables `results.tsv` and `coverage_matrix.tsv`,
a plot that shows how the orthogene and the trait intersect in the dataset and
a histogram of the continuous values, colored by whether each isolates has the orthogene and the trait.

See section [How to use the app](App)

## `binarized_traits.tsv`

Binary trait matrix. Rows: isolates; columns: traits

## `isolate_info.tsv`

Metadata about each isolate (optional)

## `app` (folder)

Contains configuration, HTML and CSS for `overview.html` and `trait.html`

By modifying [link-config](App#configjson), the behaviour of `trait.html` can be changed.

See section [How to use the app](App)

## `logs` (folder)

Contains log files


[example-output-small]: https://scoary.bioinformatics.unibe.ch/scoary-1-tetracycline/
[example-output-large]: https://scoary.bioinformatics.unibe.ch/44-propioni/
[example-output-large-traitwise]: https://scoary.bioinformatics.unibe.ch/44-propioni-traitwise/
[manual]: https://github.com/MrTomRod/scoary-2/wiki/Usage#manual
[example-output-large-trait]: https://scoary.bioinformatics.unibe.ch/44-propioni/trait.html?trait=lc:Compound_8812
[sensitivity-and-specificity]: https://en.wikipedia.org/wiki/Sensitivity_and_specificity
[fisher]: https://en.wikipedia.org/wiki/Fisher%27s_exact_test
[odds-ratio]: https://en.wikipedia.org/wiki/Odds_ratio
[issue-12-sens-spec]: https://github.com/MrTomRod/scoary-2/issues/12#issuecomment-2203394519
