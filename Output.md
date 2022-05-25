# Example output

1) Dataset from Scoary 1

```shell
# Dataset from Scoary 1: genes in Roary gene count format
scoary \
    --genes Gene_presence_absence.csv \
    --traits Tetracycline_resistance.csv \
    --outdir out \
    --n-permut 1000
```

See output [here][example-output-small].

2) OrthoFinder-based data

```shell
 scoary \
    --genes N0.tsv \
    --gene-data-type 'gene-list:\t' \
    --gene-info N0_best_names.tsv \
    --traits traits.tsv \
    --trait-data-type 'gaussian:\t' \
    --trait-info trait_info.tsv \
    --isolate-info isolate_info.tsv \
    --n-permut 200 \
    --n-cpus 7 \
    --outdir out
# the following are optional: gene-info, trait-info, isolate-info
```

See output of a huge, unfiltered dataset [here][example-output-large].
(Takes a few seconds to load. The dendrogram is 20 MB in size.)


[example-output-small]: https://gfv-oberburg.ch/FILES/SCOARY2_TETR/overview.html

[example-output-large]: https://gfv-oberburg.ch/FILES/SCOARY2.2/overview.html
