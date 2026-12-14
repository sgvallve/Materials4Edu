# Forensic Kinship & PI Calculator

Release candidate 1.0.0-rc1 · Santi Garcia-Vallvé (Universitat Rovira i Virgili) · December 2026

**[Launch application](https://sgvallve.github.io/Materials4Edu/Forensic_Genetics/forensic_kinship_pi_calculator.html)**

## Purpose

A standalone, multilingual educational application for exploring multilocus autosomal STR kinship calculations. Open the HTML file in a browser; no installation is required.

## Workflow

1. Select a paternity trio, motherless paternity case or missing-person identification with two putative parents.
2. Select a commercial STR kit or all available loci. Enter genotypes or load a compatible/exclusion example.
3. Inspect individual PI/LR values and Calculation details, including symbolic expressions and population frequencies.
4. Examine the combined index and posterior probability W. With equal prior probabilities, W = LR/(1+LR).
5. Save or import genotypes and population frequencies using CSV or JSON. The frequency tab allows editing the reference data and minimum frequencies.

The default population is based on Spanish reference data (García et al., DOI: 10.1016/j.fsigen.2011.05.010, and subsequent corrigendum). Unlisted alleles use the locus-specific minimum frequency. Frequency sums are not silently normalized. Electropherograms are schematic, not calibrated experimental traces.

## Interpretation and limitations

LR compares the probability of the genetic evidence under two hypotheses; it is not itself a probability of kinship. Combined indices assume independent loci. The model assumes Mendelian transmission, Hardy–Weinberg equilibrium, unrelated alternative individuals, and no mutations or genotyping errors. The application is intended for teaching, not operational forensic casework.

## Validation

See [validation report](validation_report.md). English, Catalan and Spanish are supported, but some diagnostic messages remain untranslated in this candidate.
