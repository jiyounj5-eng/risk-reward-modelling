# Modelling Risk-Reward Asymmetry Under Uncertainty

### An Empirical Study of Strategic Decision-Making in Competitive League of Legends

## Research Overview

As a Master-ranked League of Legends player on the European West (EUW) server, with a peak rating of 1,000 LP (approximately the top 0.1% of ranked players), I have developed a strong interest in strategic decision-making under uncertainty.

One recurring observation from my competitive experience was that players frequently engage in unnecessary fights despite holding substantial strategic advantages.

This project investigates whether these decisions are quantitatively justified.

The central hypothesis is that heavily favoured teams may face asymmetric risk: the potential downside of unnecessary combat may outweigh its incremental reward.

The research applies statistical modelling, probability estimation and risk-reward analysis to a competitive, dynamic environment.

## Research Questions

- How does the existing economic advantage influence combat outcomes?
- Can historical game-state data reliably estimate win probabilities?
- Does the risk-reward profile of fighting change as a team's probability of winning increases?
- Under comparable game conditions, is fighting associated with better outcomes than not fighting?
- Are these findings statistically reliable and robust to methodological changes?

## Dataset

| Dataset Component | Observations |
|---|---:|
| Ranked matches | 119 |
| Game-state observations | 3,506 |
| Algorithmically detected fights | 1,075 |
| Training matches | 95 |
| Testing matches | 24 |
| Matched fight versus non-fight comparisons | 150 |
| Same-match robustness comparisons | 128 |

Data was collected programmatically through the Riot Games API.

## Methodology

1. **Data Engineering:** Automated match collection, timeline extraction and structured dataset construction.
2. **Feature Engineering:** Extracted game time, gold differential, relative gold advantage and experience differential.
3. **Predictive Modelling:** Developed a logistic regression model to estimate game win probabilities.
4. **Out-of-Sample Validation:** Separated training and testing data at the match level to reduce data leakage.
5. **Risk-Reward Analysis:** Quantified changes in estimated win probability around detected combat events.
6. **Statistical Inference:** Applied 2,000 match-level bootstrap iterations to estimate confidence intervals.
7. **Matched Comparisons:** Compared combat and non-combat windows with similar starting probabilities, game times and measurement durations.
8. **Robustness Testing:** Repeated the comparison using exclusively same-match control observations.

## Model Performance

| Metric | Result |
|---|---:|
| Test Accuracy | 71.74% |
| ROC-AUC | 0.8185 |
| Log Loss | 0.5240 |
| Baseline Log Loss | 0.6922 |
| Brier Score | 0.1767 |
| Baseline Brier Score | 0.2495 |

The model demonstrated improved predictive performance relative to the constant-probability baseline on held-out matches.

## Risk-Reward Asymmetry

The analysis investigated whether the potential reward from fighting diminishes as a team's existing win probability increases.

| Pre-Fight Win Probability | Average Gain | Average Loss | Reward-to-Risk Ratio |
|---|---:|---:|---:|
| 50–60% | +7.767 pp | −6.489 pp | 1.197 |
| 60–70% | +8.643 pp | −9.998 pp | 0.865 |
| 70–80% | +8.361 pp | −9.243 pp | 0.905 |
| 80–90% | +4.515 pp | −7.687 pp | 0.587 |
| 90–100% | +3.544 pp | −5.230 pp | 0.678 |

The observed payoff distributions suggest that heavily favoured teams may experience limited incremental upside relative to their potential downside. However, the bounded nature of win probabilities contributes mechanically to this asymmetry.

## Fight Versus Non-Fight Analysis

The initial matched analysis suggested that the relative value of fighting declined as the favoured team's estimated win probability increased.

| Pre-Fight Win Probability | Initial Relative Fight Value | Same-Match Comparison |
|---|---:|---:|
| 50–60% | +2.403 pp | −0.344 pp |
| 60–70% | +2.565 pp | −3.053 pp |
| 70–80% | +2.036 pp | +2.208 pp |
| 80–90% | −0.426 pp | −1.889 pp |
| 90–100% | −1.004 pp | +0.104 pp |

Relative fight value is defined as the difference between the average change in estimated win probability during detected combat windows and matched non-combat windows.

Positive values indicate comparatively favourable combat outcomes, while negative values indicate comparatively favourable non-combat outcomes.

## Statistical Robustness

Although the initial analysis suggested a potential strategic threshold around an 80% win probability, the results were sensitive to the matching methodology.

Only two of the five probability groups retained the same directional relationship under same-match matching.

Furthermore, all five same-match bootstrap confidence intervals included zero.

Consequently, the available evidence does not establish a statistically reliable advantage for fighting or avoiding combat in any individual probability group.

This highlights the importance of distinguishing apparent historical patterns from robust decision-making signals.

## Relevance to Quantitative and Proprietary Trading

Competitive gaming and financial markets share several decision-making characteristics, including incomplete information, dynamic conditions, uncertainty and asymmetric payoffs.

This project explores principles relevant to trading and risk management:

- Expected value and asymmetric payoff distributions
- Probability estimation under uncertainty
- Opportunity cost and the value of inaction
- Downside risk versus incremental reward
- Risk-adjusted decision-making
- Out-of-sample model validation
- Statistical uncertainty and robustness testing
- Avoiding overconfidence in historical patterns

A central lesson is that a favourable outcome does not necessarily imply a favourable decision. Decisions must be evaluated relative to their alternatives, associated risks and the reliability of the underlying evidence.

## Limitations and Future Research

- Limited sample size and held-out matches
- Approximate combat detection based on recorded events
- Unobserved strategic variables and player intentions
- Potential reuse of matched control observations
- Mechanical constraints arising from bounded win probabilities
- Observational comparisons rather than causal estimates
- Bootstrap confidence intervals conditional on the fitted prediction model

Future work would expand the dataset, improve combat detection, incorporate additional strategic variables and investigate alternative matching methodologies.

## Reproducibility

The repository includes the complete analysis notebook, Python dependencies, aggregate statistical results and research visualisations.

The refactored notebook was executed using the original cached dataset. All five aggregate statistical output files reproduced the original results within numerical tolerance.

Raw match data and API credentials are not included in the repository. Independent replication requires access to the Riot Games API, and newly collected samples may produce different results.

## Technologies

Python · Pandas · NumPy · Scikit-learn · Matplotlib · Riot Games API · Google Colab

## Conclusion

This exploratory study demonstrates how quantitative modelling can be applied to strategic decision-making under uncertainty.

While the initial results suggested potential advantages to exercising restraint when already in a favourable position, robustness testing revealed substantial statistical uncertainty.

Rather than claiming an optimal combat strategy, the project highlights the importance of evaluating expected value, opportunity cost, asymmetric risk and statistical reliability before committing to a decision.

*This is an independent research project and is not affiliated with Riot Games.*
A quantitative investigation of risk-reward asymmetry, opportunity cost and decision-making under uncertainty in high-Elo League of Legends.


---

## Research Visualisations

### 1. Win Probability Model Calibration

![Model Calibration](model_calibration.png)

The calibration curve compares predicted win probabilities with observed winning frequencies, providing an assessment of the reliability of the logistic regression model.

### 2. Risk-Reward Asymmetry

![Risk Reward Asymmetry](risk_reward_asymmetry.png)

The magnitude of average gains and losses varies across pre-fight win probability groups. Heavily favoured teams exhibit limited incremental upside relative to potential downside.

### 3. Relative Value of Combat

![Relative Fight Value](relative_fight_value.png)

Matched comparisons between combat and non-combat periods suggest diminishing relative benefits from combat at higher pre-fight win probabilities.

### 4. Robustness Analysis

![Robustness Analysis](robustness_analysis.png)

Same-match comparisons provide an additional robustness check. However, all confidence intervals include zero, indicating that the preliminary findings are sensitive to methodological choices and remain statistically inconclusive.

The results should therefore be interpreted as exploratory evidence rather than a validated decision-making strategy.
