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

(Todo)

# How to use the app

Simply opening `overview.html` or `trait.html` in the web browser does not work: 
browsers will not allow access to files on the local file system for security reasons.
There are multiple ways of using the app:

**a) local http server**

```shell
python -m http.server --cgi 8080
```

This will start a web server to host your entire directory listing
at `http://localhost:8080/`.

**b) disable browser security features** (not recommended)

- **Firefox**: Set `security.fileuri.strict_origin_policy` to `false` in `about:config`
- **Chrome** (or Edge, etc.): Start the browser like this: `chrome --allow-file-access-from-files`

## overview.html

(Todo)

## trait.html

(Todo)

[example-output-small]: https://gfv-oberburg.ch/FILES/SCOARY2_TETR/overview.html

[example-output-large]: https://gfv-oberburg.ch/FILES/SCOARY2.2/overview.html
