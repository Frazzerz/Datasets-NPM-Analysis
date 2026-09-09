# Datasets npm Analysis

Goodware and malware CSV datasets used in Chapter 6 of my Master's Thesis *"Metric-based Analysis to Identify Anomalous Releases in the npm Ecosystem Software Supply Chain"* (University of Genoa, DIBRIS). The datasets were produced with [npm-packages-analyzer](https://github.com/Frazzerz/npm-packages-analyzer), using [Download-malicious-npm-packages](https://github.com/Frazzerz/Download-malicious-npm-packages) to retrieve the compromised tarballs.

- **Author:** Michele Frattini
- **Thesis repository:** [Thesis-Frattini-Metric-analysis-NPM](https://github.com/Frazzerz/Thesis-Frattini-Metric-analysis-NPM)

---

## Contents

```
.
├── Goodware dataset/
│   ├── file_types_GD.csv
│   ├── package_size_GD.csv
│   ├── longest_line_length_GD.csv
│   ├── unique_hexadecimal_values_GD.csv
│   ├── unique_hexadecimal_values_GD_GreaterThan0.csv
│   ├── unique_ethereum_addresses_GD.csv
│   └── unique_ethereum_addresses_GD_GreaterThan0.csv
└── Malware dataset/
    ├── file_types_MD.csv
    ├── package_size_MD.csv
    ├── longest_line_length_MD.csv
    ├── unique_hexadecimal_values_MD.csv
    └── unique_ethereum_addresses_MD.csv
```

- **Goodware dataset (`_GD`)** — 629 popular npm packages, each with its 20 most recent versions at the time of collection.
- **Malware dataset (`_MD`)** — 20 packages affected by one of the four SSCAs studied in the thesis, each with its 19 most recent legitimate versions plus the compromised release.
- **`_GreaterThan0` files** — filtered view of the corresponding goodware CSV, keeping only the packages/versions where the metric value is non-zero (useful since, for hexadecimal values and Ethereum addresses, most goodware versions score 0).

## File format

Each CSV has one row per package and one column per version, ordered chronologically from oldest to most recent:

```
package, version_-19, version_-18, ..., version_-1, version_0
```

`version_0` is always the most recent version analyzed — for the malware dataset, this is the compromised release. The value in each cell depends on the metric file:

| File | Metric | Cell content |
|---|---|---|
| `file_types_*` | File Types | JSON-encoded list of unique file type labels detected in that version (via [Magika](https://github.com/google/magika)) |
| `package_size_*` | Package Size | Total uncompressed size of the version, in bytes |
| `longest_line_length_*` | Longest Line Length | Length, in characters, of the longest line found across the version's plain-text files (comments stripped) |
| `unique_hexadecimal_values_*` | Unique Hexadecimal Values | Count of unique hexadecimal tokens (`0x...`) found in the version |
| `unique_ethereum_addresses_*` | Unique Ethereum Addresses | Count of unique Ethereum-address-shaped tokens (`0x` + 40 hex chars) found in the version |

Example (`package_size_GD.csv`):

```
package,version_-19,...,version_-1,version_0
chalk,26924,...,44342,44342
commander,162734,...,208150,208153
```

## How these datasets were generated

1. Package lists (popular packages for the goodware dataset, packages affected by the four analyzed SSCAs for the malware dataset) were fed to **npm-packages-analyzer**, which downloaded the tarballs and computed the per-version metrics.
2. For the malware dataset, the compromised tarballs — already unpublished from the official npm registry — were first retrieved via **Download-malicious-npm-packages**, querying npm mirror registries, and then passed to the analyzer through its `--local` flag.
3. The per-version outputs were aggregated into the wide-format CSVs found in this repository, one per metric.

## Related repositories

- 📄 **[Thesis-Frattini-Metric-analysis-NPM](https://github.com/Frazzerz/Thesis-Frattini-Metric-analysis-NPM)** — LaTeX sources of the Master's Thesis these datasets support.
- 🔎 **[npm-packages-analyzer](https://github.com/Frazzerz/npm-packages-analyzer)** — the tool used to compute all the metrics in this repository.
- 📥 **[Download-malicious-npm-packages](https://github.com/Frazzerz/Download-malicious-npm-packages)** — the tool used to retrieve the compromised tarballs in the malware dataset.
