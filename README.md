# Bio-Tools

Bio-Tools is a general-purpose repository for small support scripts used in bioinformatics and data-processing workflows.

The goal of this repository is to collect practical utilities that automate repetitive tasks, simplify file cleanup, and make downstream analyses easier to manage.

Some scripts in this repository are intended to bridge compatibility gaps between older downstream tools and newer versions of upstream bioinformatics software.

## Current scripts

### kingdom_rename.sh

`kingdom_rename.sh` updates Bracken `.report` files inside a target directory.

It scans every `.report` file and changes field 4 to `D` when field 5 matches one of the kingdom-level taxonomy IDs:

- `2157` for Archaea
- `2` for Bacteria
- `2759` for Eukaryota
- `10239` for Viruses

This script should be run before `kraken-biom`.

Recent Kraken and Bracken versions slightly changed how taxonomy rank information is represented, but `kraken-biom` has not been updated accordingly. In particular, `kraken-biom` still expects the domain/kingdom rank code `D`. When that code is missing, it may fail to interpret kingdom-level assignments correctly, which can prevent the creation of a valid BIOM file.

By restoring `D` for the main kingdom-level taxonomy IDs, this script makes the reports compatible with `kraken-biom` again and allows correct BIOM generation.

#### Usage

```bash
./kingdom_rename.sh /path/to/reports
```

#### Notes

- The script processes all `.report` files in the specified directory.
- Run it before generating BIOM output with `kraken-biom`.
- Use `-h` or `--help` to print the built-in help message.