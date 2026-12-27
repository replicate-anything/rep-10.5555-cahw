# Voors et al. — Selection and Incentives in Local Service Provision (Sierra Leone)

**Draft / not public.** This folder is a local working copy. It is **not** a registered public study: there is no `registry/studies/10.5555_cahw.yml` stub, and it is not listed in `index.csv` or the Shiny study dropdown.

Local draft stub (not indexed): `registry/drafts/10.5555_cahw.yml`.

Folder-backed replication materials for [10.5555/cahw](https://doi.org/10.5555/cahw). The DOI is a local placeholder.

## Run

From this study folder. Display uses baked files in `outputs/` (for example `outputs/fig_1.png`). This draft is not registered, so use `"local"` rather than looking the placeholder DOI up in the public registry:

```r
library(replicateEverything)
run_replication("local", "fig_1", format = TRUE)
```

## Layout

```
replication.yml
data/
code/
outputs/
tests/testthat/
```

Materials stay in this study folder. The indexed registry stubs live under `registry/studies/` for published studies only.

## Bake and validate

```r
replicateEverything::build_study_outputs(".", install_deps = TRUE)
replicateEverything::check_and_bake_study(".", build_artifacts = FALSE)
```

Note: replications marked `incomplete: true` in `replication.yml` (tab_7, tab_12, tab_14, tab_15) are excluded from automated artifact builds; precomputed `.rds` artifacts are kept where available.
