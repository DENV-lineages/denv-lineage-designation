# denv-lineage-designation

Repository for proposing new dengue virus lineages and for accessing the lineage
designations of each version of the [dengue lineage system](https://dengue-lineages.org/versions.html).
Versions are incremental: each one includes all lineages from the previous version.

## Lineage designations

`designations/` contains machine-readable files listing all designated lineages
and their parent lineage, one folder per version.

- `<version>/lineages.yaml`: all serotypes combined
- `<version>/denv1` … `denv4/lineages.yaml`: one file per serotype
- `latest/`: copy of the most recent version

## Number of lineages in each version

Number of lineages in each version, including genotypes as well as major and minor lineages.

| Version    | Total lineages (DENV-1 / 2 / 3 / 4) | Lineages added |
|------------|-------------------------------------|----------------|
| 2026-07-15 | 241 (75 / 94 / 41 / 31)             | 23             |
| 2025-07-15 | 218 (70 / 82 / 37 / 29)             | 30             |
| 2024-07-08 | 188 (64 / 71 / 32 / 21)             | 52             |
| 2023-07-28 | 136 (41 / 54 / 24 / 17)             | 136            |
