# Options Pricing: Black-Scholes vs Monte Carlo [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sinch2901/Options-Pricing-MonteCarlo/blob/main/options.ipynb)


## Question
Does Monte Carlo simulation converge to the Black-Scholes price of a European call option, and how do the Greeks behave as spot price and time to expiry change?

## Inputs
S = 100, K = 100, T = 1 year, r = 5%, sigma = 20%

## What's inside
- Black-Scholes pricing (call and put) with a put-call parity check
- Monte Carlo pricing with standard error and 95% confidence interval
- Closed-form Greeks (delta, gamma, vega, theta, rho), verified against finite differences
- Plots of option price and Greeks against spot price and time

## Results obtained
| Method | Call price |
|---|---|
| Black-Scholes | 10.4506 |
| Monte Carlo (100,000 paths) | 10.4205 (SE 0.0468) |

- Black-Scholes lies inside the Monte Carlo 95% CI [10.3289, 10.5122].
- Put-call parity holds: C - P = 4.8771 = S - K·e^(-rT).
- Delta and gamma from formulas match finite-difference estimates to 5 decimal places.

## Key plots
![Monte Carlo convergence](plots/mc_convergence.png)
![Gamma vs spot](plots/gamma_vs_spot.png)
![Delta vs spot](plots/delta_vs_spot.png)

## I learnt
- Greeks are largest near the strike and change fastest close to expiry, which makes hedging at-the-money options near expiry hard.
- Monte Carlo error shrinks like 1/√n, so reaching a given accuracy takes many paths.

## Limitations
- Black-Scholes assumes constant volatility, no jumps, no dividends and continuous trading. Real markets violate all of these (e.g. the volatility smile).
- Only a European call was priced; American options and exotics need other methods.

## To run
```bash
pip install -r requirements.txt
jupyter notebook options.ipynb
```