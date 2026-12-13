# Forensic Kinship & LR Explorer

**Version 1.0.0 · December 2026**

[Launch application](https://sgvallve.github.io/Materials4Edu/Forensic_Genetics/forensic_kinship_explorer.html) · [HTML source](https://github.com/sgvallve/Materials4Edu/blob/main/Forensic_Genetics/forensic_kinship_explorer.html)

![Screenshot](forensic_kinship_explorer.png)

## Learning objectives

Understand Mendelian inheritance, genotype probability calculations and the derivation of likelihood ratios using genetic Punnett squares. Distinguish the LR from the posterior probability.

## Kinship scenarios

- Standard trio: child, mother and alleged father.
- Paternity without a known mother: child and alleged father.
- Missing person identification: individual and two alleged parents.

## How to use the tool

In Explorer mode, select the scenario, genotypes and simulated allele frequencies. Proceed step by step or display the complete solution. The Punnett squares highlight compatible combinations. Contextual help explains the probability factors. The Explore LR button allows you to vary one allele frequency while keeping the others constant and adjusting the residual frequency R.

In Exercise mode, select a difficulty level (Basic, Intermediate or Advanced). Problems correspond to the active kinship scenario. Enter the individual probabilities, full X and Y, PI/LR, and W as a percentage. Answers can be entered as decimals or arithmetic expressions such as `1/2` or `0.1*0.1`. Check your answers or display the complete solution.

The interface is available in English (default), Spanish and Catalan and supports fullscreen mode. The standalone HTML application requires no computation server.

## Mathematical foundations

LR = Pr(E | H₁, I) / Pr(E | H₀, I) = X / Y.

In paternity cases, the LR is called the paternity index (PI). Given a prior probability p, the posterior probability is:

W = LR × p / (LR × p + 1 − p).

By default, p = 0.5, and W = LR / (LR + 1).

Example: child AA, mother AA and alleged father AB. The reduced conditional probabilities are X = 1/2 and Y = a, where a is the frequency of A. PI = 1/(2a). If a = 0.1, PI = 5 and W = 83.333…% for p = 0.5.

## Assumptions and limitations

A single diploid autosomal marker, Mendelian inheritance, Hardy–Weinberg equilibrium and unrelated founders are assumed, without mutations, errors or population substructure. Allele frequencies are simulated and do not represent any real population. LR = 0 indicates exclusion under this model. An LR greater than 1 supports H₁; an LR less than 1 supports H₀. The posterior probability depends on the assumed prior and the hypotheses considered.

This is not a validated forensic tool and is not intended for forensic case reporting.

## Version 1.0.0 testing

The numerical LRs were compared with an independent Mendelian calculation for all unordered genotype combinations of the six alleles A–F, using a fixed vector of positive frequencies (0.11, 0.17, 0.23, 0.19, 0.12, 0.08).

| Scenario | Combinations | Discrepancies |
| --- | ---: | ---: |
| Standard trio | 9,261 | 0 |
| Without mother | 441 | 0 |
| Missing person | 9,261 | 0 |
| Total | 18,963 | 0 |

Browser tests were also performed in Chromium across the three languages, three scenarios and three difficulty levels, including the graph, answer checking and solution display, with no JavaScript exceptions detected. These tests do not constitute exhaustive validation of all interactions, symbolic formulas, random distributions, browsers or screen resolutions.

## Credits

Educational design: Santi Garcia-Vallvé, Universitat Rovira i Virgili.
Implementation with ChatGPT (GPT-6.2).

## License

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Unless otherwise noted, the original code and educational materials in this repository are licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). See the [license notice](../LICENSE.md) for details.
