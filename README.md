# Stochastic Mortality and Life Insurance Provisioning

**How much should a life insurer expect to pay over the next three years, and which amount covers 95% or 99% of scenarios?**

This project calibrates a stochastic mortality model on French Eurostat life tables (1998-2024) and uses it to simulate the payouts of a death-benefit portfolio.

🇬🇧 [English notebook](Mortality_Provisioning_english.ipynb) · 🇫🇷 [Notebook français](Mortalité_Provisionnement_français.ipynb)

*The notebooks focus on the method, the results and their interpretation. The calculation code is not included.*

## Key Results

| Result | Value |
|---|---|
| Median $R^2$ of the yearly log-linear fits | 0.9885 |
| Average annual decline of the mortality level | 3.3% |
| Expected payouts in 2024 / 2025 / 2026 (€k) | 9,262 / 9,519 / 9,752 |
| 99% quantile of payouts in 2024 (€k) | 11,864 |
| Probability of exceeding €9m in both 2024 and 2025 | 0.408 |

![Payout distributions](images/07_payout_distributions.png)

**Main takeaway:** payouts rise although mortality improves, because the ageing of a closed portfolio dominates.

## Model

$$
\mu_x(t)=\alpha(t)\,e^{\beta(t)x},\qquad d\alpha=-\kappa\alpha\,dt,\qquad d\beta=\nu\,dt+\sigma\,dW_t
$$

## Methodology

1. Yearly OLS regressions of log death rates on age (ages 18 to 90)
2. Estimation of $\kappa$, $\nu$ and $\sigma$, with a normality test
3. Simulation of 14,698 fictitious policyholders with 50,000 Monte Carlo scenarios
4. Binomial deaths and Gamma-distributed total payouts, fully vectorised
5. Quantiles, TVaR and Wilson confidence intervals

## Limitations

- The model underestimates mortality after age 80. Compared with observed 2024 rates, expected payouts are about 12% too low.
- Mortality improvement slowed sharply after 2013 ($\kappa\approx0.6\%$ per year), so extrapolating 3.3% is optimistic.
- Ages 85 to 90 are not available before 2014 and were filled with the first observation.

## Skills Demonstrated

Life insurance · Mortality modelling · Provisioning · Stochastic differential equations · Monte Carlo · Risk measures (quantiles, TVaR) · Critical model validation

## Technologies

Python · NumPy · Pandas · SciPy · Matplotlib · Eurostat API

## Résumé en français

Modèle de mortalité de Gompertz stochastique calibré sur les tables Eurostat françaises (1998-2024), puis simulation de 50 000 scénarios de versements pour un portefeuille fictif de 14 698 assurés. Les versements attendus passent de 9 262 k€ en 2024 à 9 752 k€ en 2026 : le vieillissement du portefeuille l'emporte sur l'amélioration de la mortalité. Les limites sont chiffrées, notamment une sous-estimation d'environ 12 % liée aux âges élevés.

## Author

**Souleymane Diabate**

MSc Probability and Finance (El Karoui)

Sorbonne Université
