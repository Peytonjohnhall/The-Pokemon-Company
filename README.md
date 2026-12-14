# Dual Types and Base Stat Totals in Pokémon

## 1. Research Question

Do Pokémon with two types have higher base stat totals than Pokémon with a single type? Base stat total is the main summary of a Pokémon's strength, so this tests whether the game's designers gave dual-type Pokémon more total power alongside their extra type.

## 2. Hypothesis

Null hypothesis (H0): Having a second type has no relationship with base stat total. Any observed difference in mean base stat total between dual-type and single-type Pokémon is no larger than random shuffling of the type labels would produce.

Alternative hypothesis (H1): Dual-type Pokémon have a higher mean base stat total than single-type Pokémon.

## 3. Data Description

* Source: pokemon.csv, a public GitHub Gist by user armgilles (https://gist.github.com/armgilles/194bcff35001e7eb53a2a8b441e8b2c6).
* Size and variables: 800 rows covering 721 Pokédex numbers from Generations 1 to 6. The columns are Pokédex number, name, Type 1, Type 2, the six base stats (HP, Attack, Defense, Sp. Atk, Sp. Def, Speed), Total, Generation and Legendary.
* Unit of analysis: one species per row after cleaning.
* Cleaning: Mega Evolutions, Primal forms and other alternate forms share a Pokédex number with their base form. Keeping them would count some species up to five times, and every Mega form adds 100 to the total. The first row for each Pokédex number is the base form, so only that row was kept, which leaves 721 species: 371 single-type and 350 dual-type. Total equals the sum of the six stats in every row. A Single or Dual label was created from whether Type 2 is blank.

## 4. Methods

* Test statistic: the difference in mean base stat total (dual-type minus single-type).
* Permutation test: the Single and Dual labels were shuffled across the 721 species 10,000 times, and the difference was recomputed each time. The one-sided p-value is the share of shuffled differences at least as large as the observed one.
* Bootstrap: species were resampled with replacement within each group 10,000 times, and the 95% percentile interval was taken for two metrics: the difference in means and the difference in medians.
* Non-CLT metric: the difference in medians. The Central Limit Theorem describes the sampling distribution of means, not of medians, so its interval comes from the bootstrap alone. For the difference in means, a normal-theory (CLT) interval is shown beside the bootstrap interval as a check.
* Robustness check: the test and bootstrap were repeated without Legendary Pokémon.
* A fixed random seed (631) makes every result reproducible.

## 5. Results

| Measure | Single-type | Dual-type | Difference (dual minus single) |
|---|---|---|---|
| Species | 371 | 350 | |
| Mean total | 404.1 | 432.6 | 28.5 |
| Median total | 405.0 | 452.5 | 47.5 |

Only 3 of the 10,000 shuffled differences were at least as large as the observed difference of 28.5 points, which gives a one-sided p-value of about 0.0004. The data are not consistent with H0, so H0 is rejected in favour of H1: dual-type Pokémon have a higher mean base stat total than single-type Pokémon.

Without Legendary Pokémon (675 species), the difference is 23.9 points with a p-value of about 0.001, so the result does not depend on Legendary Pokémon.

## 6. Uncertainty Estimation

| Metric | Estimate | Bootstrap 95% interval | CLT 95% interval |
|---|---|---|---|
| Difference in means | 28.5 | 12.8 to 44.7 | 12.6 to 44.4 |
| Difference in medians | 47.5 | 15 to 66 | Not applicable |
| Difference in means, non-Legendary | 23.9 | 9.1 to 38.8 | |
| Difference in medians, non-Legendary | 25.0 | 5 to 65 | |

Every interval stays above zero. The bootstrap and CLT intervals for the mean agree closely. The median interval is wider and its bootstrap distribution is uneven, because base stat totals are often round numbers, so the median moves in steps.

## 7. BS-Audit

1. Question your source. The file was compiled by an individual GitHub user, not by The Pokémon Company, and it appears to have been made as a practice dataset for data analysis. The values appear to have been copied from fan databases, so errors in copying are possible. Two blind spots are visible in the file itself. First, it uses the stats and types as of Generation 6, so older Pokémon carry later changes (Clefairy is listed as Fairy, a type added in Generation 6). Second, the Legendary column marks some Pokémon usually treated as special, such as Mew, Celebi and Manaphy, as not Legendary, which affects the robustness check. The values were not checked against PokéAPI in this project.

2. Check your comparisons. Both groups use the same stat definitions and the same six generations. The comparison could be unfair in two ways. Alternate forms would have counted some species several times, so only one row per species was kept. Evolution stage is not in the data: fully evolved Pokémon are stronger and often gain a second type when they evolve (Charmander is Fire with a total of 309, while Charizard is Fire and Flying with 534). Part of the gap may come from evolution stage and not from the second type, and this analysis cannot separate the two.

3. Interrogate a too-good result. A p-value of 0.0004 is very small. The result is not a product of cleaning, because cleaning worked against the hypothesis: with all 800 rows, the difference was 44.6 points, and keeping one row per species reduced it to 28.5. It is not a product of the Legendary Pokémon either, since removing them leaves a difference of 23.9 points. The boxes in the box plot overlap heavily, so the difference appears on average and many single-type Pokémon are stronger than many dual-type Pokémon.

4. Sanity-check the magnitude. A typical total is about 420, made of six stats of about 70 each. A gap of 28.5 points is about 7% of a typical total, or about 5 points per stat. For comparison, one evolution step usually adds around 100 points and a Mega Evolution adds exactly 100. A gap of about 30 points between two large groups of species is therefore a plausible size: noticeable, but much smaller than the change from a single evolution.

5. Name your confirmation bias. I expected dual-type Pokémon to be stronger, which is why H1 is one-sided. That expectation could have shaped the cleaning choice, but the choice made (one row per species) lowered the difference. The test, the metrics and the Legendary check were written into this README before the analysis was run. A result showing no gap within the same evolution stage would change my conclusion, because it would mean evolution stage, not the second type, explains the difference.

## 8. Limitations and Scope of Inference

The 721 species are every species in Generations 1 to 6, not a random sample, so the p-value answers whether the labels and totals are related more strongly than random assignment would produce. The result describes how the designers of these games assigned stats and types. It does not show that a second type causes higher stats, because types and stats were chosen together and evolution stage may explain part of the gap. The results may not hold for Generations 7 onwards, which are not in the file.

## 9. Repository Contents and How to Run

* `pokemon.csv`: the data.
* `EDA.ipynb`: the exploratory analysis from the EDA Checkpoint.
* `analysis.ipynb`: the main analysis, with the cleaning, permutation test, bootstrap intervals and robustness check.
* `README.md`: this file.

To reproduce the results, keep `pokemon.csv` in the same folder as `analysis.ipynb`, install pandas, NumPy and Matplotlib, and run every cell from top to bottom.

## 10. References

* armgilles, pokemon.csv, GitHub Gist: https://gist.github.com/armgilles/194bcff35001e7eb53a2a8b441e8b2c6
* PokéAPI: https://pokeapi.co
* Python libraries: pandas, NumPy, Matplotlib
* Bergstrom, C. T. and West, J. D., Calling Bullshit (2020)
