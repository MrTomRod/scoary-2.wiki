# How to use the app

Simply opening `overview.html` or `trait.html` in the web browser does not work:
browsers will not allow access to files on the local file system for security reasons.
There are multiple ways of using the app:

**a) local http server**

```shell
python3 -m http.server 8080
```

This will start a web server to host your entire directory listing at http://localhost:8080/.

**b) disable browser security features** (not recommended)

- **Firefox**: Set `security.fileuri.strict_origin_policy` to `false` in `about:config`
- **Chrome** (or Edge, etc.): Start the browser like this: `chrome --allow-file-access-from-files`

## overview.html

Navigate to `overview.html` in your browser or open our example output: [small dataset][example-output-small] or 
[large dataset][example-output-large].

![overview.html](media/overview.png)

**Explanation:**

- **A)** Dendrogram of traits
  - yellow rectangle: highlights a cluster of potentially related metabolites
- **B)** The scores calculated by Scoary2 on a logarithmic scale
  - range from high (left) to low (right), i.e. further right means more significant
  - meaning of the symbols (see also **F**):
    - green circle: the _q_-value from [Fisher’s test][fisher]
    - purple diamond: the _p_-value from the post-hoc test
    - red star: the product of the two values
- **C)** Trait names, followed by a metadata column of your choice. The bar on the right is a map of all traits: click on
  it to scroll.
- **D)** Search the traits, change their order, show only traits with a good score, and choose the metadata column
- **E)** Details about the trait under the mouse, including information from `trait_info.tsv`
- **F)** Legend

**See also:** [Understanding the _p_-values](Understanding%20the%20p-values)

**Usage:**

- Hover over a trait to see its details (**E**)
- Click on the trait name or on `Open` (**E**) to open `trait.html`; middle mouse clicks open it in a new tab
- Click on a trait to select it, or on a branch of the dendrogram to select a whole cluster. The names of the selected
  traits can be copied.
- The button in the top right corner switches between light and dark mode

## trait.html

Navigate to `trait.html?trait=<name-of-some-trait>` in your browser or open
our [example output][example-output-large-trait].

![trait.html](media/trait.png)

The second page (trait.html) of the Scoary2 data exploration tool.

**Explanation:**

- **A)** Trait name. Click on `Trait info` below to see more information.
- **B)** Phylogenetic tree of the isolates and name of the currently selected gene. The layout can be changed, and the
  tree can be downloaded as SVG or PNG.
- **C)** Color bars
  - top row: presence / absence of the orthogene
  - middle row: binarized trait
  - bottom row: continuous trait
- **D)** Interactive version of the `result.tsv` table, see [Output files](Output#output-files)
  - it is possible to show / hide columns using the `Columns` menu
  - the list can be sorted by clicking on column titles
- **E)** Interactive version of the `coverage-matrix.tsv` table, see [Output files](Output#output-files)
  - the numbers in the cells tell the number of genes in the genome that have the annotation
  - includes information from `isolate_info.tsv`
  - includes binary class and continuous values (if available) from `values.tsv`
- **F)** Scores of the selected gene and links to external tools, see [link-config](#configjson)
- **G)** Shows how the orthogene and the trait intersect in the dataset
- **H)** Histogram of the continuous values, colored by whether each isolate has the orthogene (`g+/g-`) and the trait
  (`t+/t-`)

**Usage:**

- Click on a **gene** (in **D** or **E**) to update the tree and the plots
- Click on a cell in the coverage matrix (**E**) to see a list of the genes (if the input was `gene-list`). Depending on
  [link-config](#configjson), they link to an external page.

## config.json

The file `app/config.json` modifies the behavior of `trait.html`.

**Parameters:**

(Self-explanatory parameters were omitted.)

- `table-config`: Configuration for the Genes table (**D**)
  - `sanitize-genes`: [PGAP][ncbi-pgap] formats some gene identifiers with stupid prefixes (e.g. `gnl|extdb|GENE_000000`);
    if set to `true`, these are removed
  - `default-hidden-cols`: column names from `results.tsv` which are hidden by default
  - `float-cols`: column names from `results.tsv` which are floats, not strings
- `tree-config`: Configuration for the phylogenetic tree
  - `type`: options: `Hierarchical`, `Rectangular`, `Diagonal`, `Circular`, `Radial`
  - `leaf-nodes`: options for `shape` property: `circle`, `square`, `diamond`, `triangle`, `pentagon`, `hexagon`, `octagon`, `star`, `cross`
- `link-config`: Configure the app to link with external pages (custom URLs)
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

<details>
  <summary>Example used on demo site</summary>

```json
{
  "colors": {
    "g+t+": "#d9571e", "g+t-": "#1f6bc4", "g+t?": "#868d97", "g-t+": "#f6b48f", "g-t-": "#a3c8f0", "g-t?": "#d3d7dc"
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
      "g+": {
        "shape": "hexagon",
        "fillColour": "#1b2027"
      },
      "g-": {
        "shape": "diamond",
        "fillColour": "#e3e6ea"
      }
    },
    "color-scale": [
      "#2370cd",
      "#e4e4e4",
      "#ec6a28"
    ],
    "metadata-bars": {
      "g+": {
        "colour": "#1b2027",
        "label": "present"
      },
      "g-": {
        "colour": "#e3e6ea",
        "label": "absent"
      },
      "t+": {
        "colour": "#f47230",
        "label": "present"
      },
      "t-": {
        "colour": "#84b9f3",
        "label": "absent"
      },
      "t?": {
        "colour": "#ffffff",
        "label": "unclear"
      }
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


[example-output-small]: https://scoary.bioinformatics.unibe.ch/scoary-1-tetracycline/overview.html
[example-output-large]: https://scoary.bioinformatics.unibe.ch/44-propioni/overview.html
[example-output-large-trait]: https://scoary.bioinformatics.unibe.ch/44-propioni/trait.html?trait=lc:Compound_8812
[fisher]: https://en.wikipedia.org/wiki/Fisher%27s_exact_test
[ncbi-pgap]: https://github.com/ncbi/pgap/wiki/
