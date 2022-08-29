# Example output

**a) Simple dataset from Scoary 1**

<details>
  <summary>How Scoary was run</summary>

```shell
scoary \
    --genes Gene_presence_absence.csv \
    --traits Tetracycline_resistance.csv \
    --outdir out \
    --n-permut 1000
```

</details>

See output [here][example-output-small].

**b) Large OrthoFinder-based dataset**

<details>
  <summary>How Scoary was run</summary>

```shell
 scoary \
    --genes N0.tsv \
    --gene-data-type 'gene-list:\t' \
    --gene-info N0_best_names.tsv \
    --traits traits.tsv \
    --trait-data-type 'gaussian:\t' \
    --trait-info trait_info.tsv \
    --isolate-info isolate_info.tsv \
    --n-permut 300 \
    --n-cpus 7 \
    --outdir out
# the following are optional: gene-info, trait-info, isolate-info
```

</details>

See output of a huge, unfiltered dataset [here][example-output-large].
(Takes a few seconds to load. The dendrogram is 20 MB in size.)
In reality, we recommend filtering out non-significant traits, for example with
`--multiple_testing bonferroni:0.01`.

# Output files

1) `summary.tsv`

   > Table that contains one row per trait analyzed, summarizing the result. Rows:
   > 
   > - `Trait`: name of the trait
   > - `best_fisher_p`: uncorrected _p_-value of [Fisher's test](fisher) for the "best" gene
   > - `best_fisher_q`: multiple testing corrected _p_-value of [Fisher's test](fisher) for the "best" gene
   > - `best_empirical_p`: _p_-value of the post-hoc permutation test for the "best" gene
   > - `best_fq*ep`: product of `fisher_q` and `empirical_p` for the "best" gene
   > - `...`: potential additional metadata columns from `trait-info.tsv`
   > 
   > The "best" gene is defined as the gene with the lowest `best_fq*ep` score.

2) `overview_plot.svg`: The traits dendrogram

   > This SVG image is made interactive in output.html.
   > Left: Dendrogram of traits.
   > Middle: negative logarithms of `best_fisher_q`, `best_empirical_p` and `best_fq*ep` calculated by Scoary 2.
   > Right: names of the traits.

3) `overview.html`: Makes `overview_plot.svg` interactive and links traits to `traits.html`

   > See section [How to use the app](#how-to-use-the-app)

4) `traits` (folder)

   > This folder contains a subfolder for each trait. These subfolders contain the following files:
   > - `results.tsv`: The content of this file is similar to the main output of original Scoary. Rows:
   >   
   >   - `Gene`: Name of the gene
   >   - `Name`: Description of the gene from `gene_info.tsv` (optional)
   >   - `g+t+`: Number of isolates that have the gene (`g+`) and have the trait (`t+`)
   >   - `g+t-`, `g-t+`,  `g-t-`: See `g+t+`. These four numbers constitute the input for Fisher's test.
   >   - `sensitivity`: The [sensitivity](sensitivity-and-specificity) if using the presence of this gene as a 
   >     diagnostic test to determine trait-positivity
   >   - `specificity`: The [specificity](sensitivity-and-specificity) if using the non-presence of this gene as a 
   >     diagnostic test to determine trait-negativity
   >   - `odds_ratio`: [Odds ration](odds-ratio) (quantifies the strength of the association)
   >   - `fisher_p`, `fisher_q`: corrected and uncorrected _p_-value of [Fisher's test](fisher)
   >   - `empirical_p`: _p_-value of the post-hoc permutation test for the "best" gene
   >   - `fq*ep`: product of `fisher_q` and `empirical_p`
   >   -  `contrasting`: The maximum number of pairs that contrast in both gene and trait characters that can be drawn 
   >      on the phylogenetic tree without intersecting lines ([Read & Nee, 1995](read-1995); [Maddison, 2000](maddison-2000)
   >   - `supporting`, `opposing`: The maximum number `contrasting` pairs that support/oppose the hypothesis
   >   - `best`: _p_-value of picking n `supporting` pairs out of n `contrasting` pairs ([`binom_test(supporting, n=contrasting)`](binomial-test)
   >   - `worst`: _p_-value of picking n `opposing` pairs out of n `contrasting` pairs ([`binom_test(opposing, n=contrasting)`](binomial-test))
   > 
   > - `coverage_matrix.tsv`: Table that indicates which isolates have which genes
   > - `meta.json`: Metadata about how the trait was binarized
   > - `values.tsv`: Table that indicates the original continuous value of each isolate and how it was classified (optional)

5) `trait.html`: Visualizes the data in a trait's folder interactively.

   > Shows a phylogenetic tree of the isolates, the tables `results.tsv` and `coverage_matrix.tsv`, 
   > a pie chart that shows how the orthogene and the trait intersect in the dataset and 
   > a histogram of the continuous values, colored by whether each isolates has the orthogene and the trait.
   > 
   > See section [How to use the app](#how-to-use-the-app)

6) `binarized_traits.tsv`: Binary trait matrix. Rows: isolates; columns: traits
7) `isolate_info.tsv`: Metadata about each isolate (optional)
8) `app`: folder that contains configuration, HTML and CSS for `overview.html` and `trait.html`

   > By modifying [link-config](#configjson), the behaviour of `trait.html` can be changed.
   > 
   > See section [How to use the app](#how-to-use-the-app)

9) `logs` (folder): Contains log files

# How to use the app

Simply opening `overview.html` or `trait.html` in the web browser does not work:
browsers will not allow access to files on the local file system for security reasons.
There are multiple ways of using the app:

**a) local http server**

```shell
python -m http.server --cgi 8080
```

This will start a web server to host your entire directory listing at http://localhost:8080/.

**b) disable browser security features** (not recommended)

- **Firefox**: Set `security.fileuri.strict_origin_policy` to `false` in `about:config`
- **Chrome** (or Edge, etc.): Start the browser like this: `chrome --allow-file-access-from-files`

## overview.html

Navigate to `overview.html` in your browser or open our [example output]([example-output-small]).

![overview.html](media/overview.png)

**Explanation:**

- Left: dendrogram of traits.
- Middle: negative logarithms of the _p_-values calculated by Scoary 2
  - _p_-values range from high (left) to low (right)
  - meaning of the symbols:
    - `f`: the _p_-value from Fisher’s test
    - `e`: the _p_-value from the post-hoc test
    - `*`: the product of the two values
- Right: names of the traits
- Very right: Pop-up that shows up when hovering over the traits in the dendrogram

**Usage:**

- Hovering over the traits opens a pop-up with more information, including information from `trait_info.tsv`
- Middle mouse clicks open `trait.html` in a new tab
- Clicks on the trait name at the very top of the pop-up opens `trait.html`

## trait.html

Navigate to `trait.html?trait=<name-of-some-trait>` in your browser or open
our [example output]([example-output-large-trait]).

![trait.html](media/trait.png)

The second page (trait.html) of the Scoary 2 data exploration tool.

**Explanation:**

- **A)** Trait name: Click on Metadata or Trait info to see more information.
- **B)** Phylogenetic tree of the isolates, name of the currently selected gene
- **C)** Color bar
   - top row: presence (white) / absence (black) of orthogene
   - middle row: binarized trait
   - bottom row: continuous trait.
- **D)** Interactive version of the `results.tsv` table, see [above](#output-files)
   - it is possible to show / hide columns by clicking of the corresponding buttons
   - the list can be sorted by clicking on column titles
- **E)** Interactive version of the `coverage_matrix.tsv` table, see [above](#output-files)
   - the numbers in the cells tell the number of genes in the genome that have the annotation.
   - includes information from `isolate_info.tsv`
   - includes binary class and continuous values (if available) from `values.tsv`
- **F)** Pie chart that shows how the orthogene and the trait intersect in the dataset.
- **G)** Histogram of the continuous values, colored by whether each isolates 
  has the orthogene (`g+/g-`) and the trait (`t+/t-`)

**Usage:**

- Clicks on a **gene** (in **D** and **E**)
  - updates the plots
  - depending on [link-config](#configjson), opens a pop-up with further options
- Clicks on a cell in the coverage matrix (**E**)
  - depending on [link-config](#configjson), opens a pop-up with a list of genes (if the input was `gene-list`)

## config.json

The file `app/config.json` modifies the behavior of `trait.html`.

<details>
  <summary>Example used on demo site</summary>

```json
{
  "colors": {
    "g+t+": "#1f78b4", "g+t-": "#a6cee3", "g+t?": "#e0f4ff", "g-t+": "#b2df8a", "g-t-": "#33a02c", "g-t?": "#edffdf"
  },
  "table-config": {
    "sanitize-genes": true,
    "default-hidden-cols": ["sensitivity", "specificity", "odds_ratio", "contrasting", "supporting", "opposing", "best", "worst", "fisher_p"],
    "float-cols": ["fisher_p", "fisher_q", "empirical_p", "fq*ep", "best", "worst", "sensitivity", "specificity"]
  },
  "tree-config": {
    "type": "Hierarchical",
    "height": 400,
    "leaf-nodes": {
      "g+": {"shape": "hexagon", "fillColour": "#000000"},
      "g-": {"shape": "diamond", "fillColour": "#e3e3e3"}
    },
      "color-scale": ["yellow", "red"],
      "metadata-bars": {
        "g+": {"colour": "#000000", "label": "present"},
        "g-": {"colour": "#e3e3e3", "label": "absent"},
        "t+": {"colour": "red", "label": "present"},
        "t-": {"colour": "yellow", "label": "absent"},
        "t?": {"colour": "#ffffff", "label": "unclear"}
    }
  },
  "link-config": {
    "single-gene": "https://opengenomebrowser.bioinformatics.unibe.ch/gene/{gene}",
    "many-genes": {
      "gene trait matching": "https://opengenomebrowser.bioinformatics.unibe.ch/gene-trait-matching/?g1={have-isolates}&g2={lack-isolates}",
      "compare genes": "https://opengenomebrowser.bioinformatics.unibe.ch/compare-genes/?genes={all-genes}"
    },
    "concat-string": "+"
  }
}
```

</details>

**Parameters:**

(Self-explanatory parameters were omitted.)

- `table-config`: Configuration for the Genes table (**D**)
  - `sanitize-genes`: [PGAP](ncbi-pgap) formats some gene identifiers with stupid prefixes (e.g. `gnl|extdb|GENE_000000`);
    if set to `true`, these are removed
  - `default-hidden-cols`: column names from `results.tsv` which are hidden by default
  - `float-cols`: column names from `results.tsv` which are floats, not strings
- `tree-config`: Configuration for the phylogenetic tree (visualized using [phylocanvas.gl](phylocanvas))
  - `type`: options: `Diagonal`, `Hierarchical`, `Radial`, `Rectangular`
  - `leaf-nodes`: options for `shape` property: click [here](phylocanvas-shapes)
- `link-config`: Configure the app to link with external pages
  - `single-gene`: template string
    - used in coverage matrix (**E**)
    - placeholder: `{gene}`
  - `many-genes`:
    - dictionary with potentially multiple entries
    - key is a description
    - value is a template string
    - placeholders: `{orthogene}`, `{have-isolates}`, `{lack-isolates}`,
      `{all-genes}`, `{positive-genes}`, `{negative-genes}`, `{unclear-genes}`
  - `concat-string`: character(s) to combine arrays

[example-output-small]: https://gfv-oberburg.ch/FILES/SCOARY2_TETR/overview.html

[example-output-large]: https://gfv-oberburg.ch/FILES/SCOARY2.2/overview.html

[example-output-large-trait]: https://gfv-oberburg.ch/FILES/SCOARY2.2/trait.html?trait=lc:Compound_8812

[sensitivity-and-specificity]: https://en.wikipedia.org/wiki/Sensitivity_and_specificity

[fisher]: (https://en.wikipedia.org/wiki/Fisher%27s_exact_test)

[odds-ratio]: (https://en.wikipedia.org/wiki/Odds_ratio)

[read-1995]: https://doi.org/10.1006/jtbi.1995.0047

[maddison-2000]: https://doi.org/10.1006/jtbi.1999.1050

[binomial-test]: https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.binom_test.html

[ncbi-pgap]: https://github.com/ncbi/pgap/wiki/

[phylocanvas]: https://www.phylocanvas.gl/docs/

[phylocanvas-shapes]: https://www.phylocanvas.gl/docs/constants.html#shapes
