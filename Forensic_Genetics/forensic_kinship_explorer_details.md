# Forensic Kinship & LR Explorer

**Version 1.0.0 · December 2026**

[Launch application](https://sgvallve.github.io/Materials4Edu/Forensic_Genetics/forensic_kinship_explorer.html) · [HTML source](https://github.com/sgvallve/Materials4Edu/blob/main/Forensic_Genetics/forensic_kinship_explorer.html)

![Screenshot](forensic_kinship_explorer.png)

## Overview

Forensic Kinship & LR Explorer is an interactive educational application designed to teach the statistical foundations of genetic kinship analysis in forensic genetics. It uses genetic Punnett squares to connect Mendelian inheritance, allele frequencies and genotype probabilities with the calculation and interpretation of likelihood ratios (LRs).

The tool is intended for university-level teaching and independent learning, rather than operational forensic casework. The interface is available in English (default), Spanish and Catalan and supports fullscreen mode. The standalone HTML application requires no computation server.

## Learning objectives

- Understand how Mendelian inheritance determines offspring genotype probabilities.
- Calculate genotype probabilities from population allele frequencies under Hardy–Weinberg equilibrium.
- Formulate competing kinship hypotheses and calculate the probability of genetic evidence under each hypothesis.
- Derive and simplify the likelihood ratio (LR) or paternity index (PI).
- Explore the influence of allele frequencies on the LR.
- Distinguish the LR from the posterior probability and understand the influence of prior assumptions.
- Interpret genetic compatibility, exclusion and evidence favouring either hypothesis.

## Kinship analysis scenarios

The application supports three single-marker kinship analysis scenarios:

| Scenario | Observed individuals | H₁: proposed relationship | H₀: alternative relationship |
| --- | --- | --- | --- |
| Standard paternity trio | Child, mother and alleged father | The alleged father is the biological father. | An unrelated random man is the biological father; the mother is known. |
| Paternity testing without a known mother (duo) | Child and alleged father | The alleged father is the biological father. | An unrelated random man is the biological father. |
| Missing person identification | Individual of unknown identity and two alleged parents | The individual is the biological offspring of both alleged parents. | The individual is unrelated to the alleged parents. |

Each scenario includes a pedigree, competing hypotheses and scenario-specific probability calculations. The unknown maternal contribution in the duo is modelled using population allele frequencies.

## Interactive features

- Editable observed genotypes and simulated allele frequencies, with a residual frequency R.
- Predefined examples illustrating different genetic configurations and LR outcomes.
- Genetic Punnett squares highlighting compatible allele combinations.
- Progressive derivation of individual probabilities, joint likelihoods and simplified LR expressions.
- Interactive exploration of LR as a function of allele frequency.
- Adjustable prior probability and automatic calculation of posterior probability (W).
- Contextual help and immediate interpretation of LR results.
- Randomly generated exercises with answer checking and complete worked solutions.

## Explorer mode

1. Select a kinship scenario and a predefined example, or edit the observed genotypes and allele frequencies.
2. Follow the probability calculations step by step, or display the complete derivation.
3. Examine the highlighted Punnett squares and the likelihoods under H₁ and H₀.
4. Inspect the simplified PI/LR expression and its numerical result.
5. Change the prior probability to explore its effect on W without changing the LR.
6. Select **Explore LR** to investigate how varying an allele frequency affects the LR. Other explicit frequencies remain constant and the residual frequency R is adjusted within valid limits. Alleles appearing in the simplified expression are prioritised in the selector.

## Exercise mode

Exercises are generated for the currently selected kinship scenario. Three difficulty levels are available: **Basic**, **Intermediate** and **Advanced**. Genotype configurations and allele frequencies can vary between exercises; advanced exercises may also involve different prior probabilities and exclusion cases.

Students calculate the individual probability factors, full likelihoods X and Y, PI/LR and posterior probability W (expressed as a percentage). Answers may be entered as decimal numbers or arithmetic expressions such as `1/2`, `0.1*0.1` or `1/(2*0.1)`.

The **Check answers** control provides feedback, while **Show solution** reveals the complete worked solution, including highlighted Punnett squares. **New exercise** generates another problem.


## Mathematical foundations

Let E denote the observed genetic evidence, H₁ and H₀ the competing hypotheses, and I the background information and model assumptions.

The likelihood ratio is:

$$LR=\frac{\Pr(E\mid H_1,I)}{\Pr(E\mid H_0,I)}=\frac{X}{Y}$$

Here X and Y are the full likelihoods of the observed evidence under the respective hypotheses. Common genotype probability factors cancel when the ratio is simplified. In paternity testing, the LR is referred to as the paternity index (PI).

Given a prior probability $p=\Pr(H_1\mid I)$ and two mutually exclusive and exhaustive hypotheses, Bayes' theorem gives the posterior probability:

$$W=\frac{LR\,p}{LR\,p+(1-p)}$$

For the default prior probability of 0.5, this simplifies to:

$$W=\frac{LR}{LR+1}$$

### Worked example: standard paternity trio

Consider a child with genotype AA, a mother with genotype AA and an alleged father with genotype AB. Let $a$ and $b$ denote the population frequencies of alleles A and B.

| Probability | Expression |
| --- | --- |
| Child genotype under H₁, conditional on both parental genotypes | 1/2 |
| Child genotype under H₀, conditional on the mother's genotype | a |
| Full likelihood X | (1/2) × a² × 2ab |
| Full likelihood Y | a × a² × 2ab |
| Paternity index | 1/(2a) |

If a = 0.1, the PI is 5. With a prior probability of 0.5, the posterior probability of paternity is 83.333…%.

## Interpretation of results

| LR | Interpretation |
| --- | --- |
| 0 | Genetic exclusion under the assumptions of the model. |
| Between 0 and 1 | The evidence favours H₀. |
| 1 | The evidence does not discriminate between the hypotheses. |
| Greater than 1 | The evidence favours H₁. |

The LR measures the relative probability of the evidence under the two hypotheses, not the probability that a hypothesis is true. The posterior probability W additionally depends on the assigned prior probability. The default prior of 0.5 is an educational assumption, not a result of genetic analysis.

## Assumptions and limitations

A single diploid autosomal marker, Mendelian inheritance, Hardy–Weinberg equilibrium and unrelated founders are assumed, without mutations, errors or population substructure. Allele frequencies are simulated and do not represent any real population. LR = 0 indicates exclusion under this model. An LR greater than 1 supports H₁; an LR less than 1 supports H₀. The posterior probability depends on the assumed prior and the hypotheses considered.

This is not a validated forensic tool and is not intended for forensic case reporting.

## Mathematical and functional testing

The numerical LRs were compared with an independent Mendelian calculation for all unordered genotype combinations of the six alleles A–F, using a fixed vector of positive frequencies (0.11, 0.17, 0.23, 0.19, 0.12, 0.08).

| Scenario | Combinations | Discrepancies |
| --- | ---: | ---: |
| Standard trio | 9,261 | 0 |
| Without mother | 441 | 0 |
| Missing person | 9,261 | 0 |
| Total | 18,963 | 0 |

Browser tests were also performed in Chromium across the three languages, three scenarios and three difficulty levels, including the graph, answer checking and solution display, with no JavaScript exceptions detected. These tests do not constitute exhaustive validation of all interactions, symbolic formulas, random distributions, browsers or screen resolutions.

## Technical specifications

- Version: 1.0.0 (December 2026).
- Standalone HTML application with browser-side calculations; no computation server required.
- Interface languages: English (default), Spanish and Catalan.
- Explorer and Exercise modes, contextual help and fullscreen support.

## Credits

Educational design: Santi Garcia-Vallvé, Universitat Rovira i Virgili.
Implementation with ChatGPT (GPT-6.2).

## License

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Unless otherwise noted, the original code and educational materials in this repository are licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). See the [license notice](../LICENSE.md) for details.
