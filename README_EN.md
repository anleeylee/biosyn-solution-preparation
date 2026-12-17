# BioSyn Solution Preparation Batch

> **Batch solution preparation calculator** — plan multiple buffers, reagents, and stock solutions at once with molar, stock dilution, mass concentration, and percentage modes.

## Overview

Preparing a batch of buffers? Each component needs its own mass or volume calculation. **BioSyn Solution Preparation Batch** takes a recipe table and computes every component amount at once — with purity correction, unit normalization, and a full audit trail for each calculation.

> For online calculation, use the [Stock Solution Calculator](https://biosyn-inc.com/stock-solution-calculator/), [Molarity Calculator](https://biosyn-inc.com/molarity-calculator/) and [Dilution Calculator](https://biosyn-inc.com/dilution-calculator/) — each runs locally in your browser and uploads nothing. This repo is the batch desktop companion for the same workflow.

## Online tools quick reference

No install required; calculations run locally in your browser. Pick the online tool by task:

| Task | BioSyn online calculator |
|---|---|
| Weighing, molar mass and molarity | [Molarity Calculator](https://biosyn-inc.com/molarity-calculator/) · [Molar Mass Calculator](https://biosyn-inc.com/molar-mass-calculator/) |
| Stock solutions, dilutions and percentages | [Stock Solution Calculator](https://biosyn-inc.com/stock-solution-calculator/) · [Dilution Calculator](https://biosyn-inc.com/dilution-calculator/) · [Serial Dilution Calculator](https://biosyn-inc.com/serial-dilution-calculator/) · [Percent Solution Calculator](https://biosyn-inc.com/percent-solution-calculator/) |
| Buffers and unit conversion | [Buffer Calculator](https://biosyn-inc.com/buffer-calculator/) · [Unit Sheet](https://biosyn-inc.com/unit-sheet/) |
| PCR / qPCR | [Primer Tm Calculator](https://biosyn-inc.com/primer-tm-calculator/) · [PCR Master Mix Calculator](https://biosyn-inc.com/pcr-master-mix-calculator/) · [qPCR Efficiency Calculator](https://biosyn-inc.com/qpcr-efficiency-calculator/) · [Delta Delta Ct Calculator](https://biosyn-inc.com/delta-delta-ct-calculator/) |
| DNA / RNA and cloning | [DNA Concentration Calculator](https://biosyn-inc.com/dna-concentration-calculator/) · [Ligation Ratio Calculator](https://biosyn-inc.com/ligation-ratio-calculator/) · [Transformation Efficiency Calculator](https://biosyn-inc.com/transformation-efficiency-calculator/) |
| Protein and cell culture | [Protein Concentration Calculator](https://biosyn-inc.com/protein-concentration-calculator/) · [Cell Counting Calculator](https://biosyn-inc.com/cell-counting-calculator/) · [Cell Seeding Density Calculator](https://biosyn-inc.com/cell-seeding-density-calculator/) |
| All tools / method guides | [33 calculators](https://biosyn-inc.com/calculators/) · [36 method guides](https://biosyn-inc.com/guides/) |

## Quick Start

```bash
git clone https://github.com/anleeylee/biosyn-solution-preparation.git
cd biosyn-solution-preparation
pip install -r requirements.txt

python -m src.main examples/sample_recipes.csv --output preparation_sheet.xlsx
```

## Calculation Modes

| Mode | Formula |
|------|---------|
| Molar | mass = C × V × MW |
| From Stock | C1V1 = C2V2 |
| Mass Conc. | mass = C(g/L) × V(L) |
| % w/v | mass(g) = % / 100 × V(mL) |
| % v/v | vol(mL) = % / 100 × V(mL) |

## Audit Trail

Every result shows: Input → Unit Normalization → Formula → Substitution → Result.

## Disclaimer

Mathematical planning only. Does not assess reagent compatibility, chemical stability, pH adjustment, or storage. Verify against lab SOP.

## Keywords

`solution preparation calculator`, `buffer preparation`, `molar solution calculator`, `stock dilution`, `reagent preparation`, `lab calculation`, `purity correction`, `preparation sheet`

## About

Built by [BioSyn](https://biosyn-inc.com/) — browse the [BioSyn calculators](https://biosyn-inc.com/calculators/) and [method guides](https://biosyn-inc.com/guides/).

## License

[MIT](LICENSE)
