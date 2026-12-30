# Stock Price Simulations with Bubble Dynamics

This Python project explores simulated stock prices using random walks, geometric Brownian motion (GBM), an Ornstein–Uhlenbeck (OU) process, and jump diffusion. The stock models can include a simulated bubble regime with random onset and bursting.

## Models

| Model | Description |
| --- | --- |
| Simple discrete model | Each daily price change is a randomly selected positive or negative percentage. |
| Geometric Brownian motion | Prices evolve through an exponential update with drift and Gaussian noise. |
| Ornstein–Uhlenbeck | Prices move toward a long-term mean with additive Gaussian noise. |
| Jump diffusion | The diffusion update is occasionally multiplied by an upward or downward jump factor. |
| Multiple stocks with bubbles | Independent stocks follow daily percentage moves and can enter, grow within, or exit a bubble regime. |

The GBM, OU and jump-diffusion simulations also include bubble flags. Each stock starts outside a bubble. A daily probability triggers entry, growth increases the price while the bubble remains active, and a burst reduces the price and resets the flag. These flags generate simulated regimes and do not detect bubbles in observed market data.

## Requirements

- Python 3
- Matplotlib

Install dependencies with

```bash
python -m pip install matplotlib 
```

## Running the simulations

Run each Python script from a terminal in its directory. For example, on Windows PowerShell

```powershell
python "Jump Diffusion.py"
```

The stock simulations prompt for the number of stocks, number of days, initial price, volatility and bubble parameters. Depending on the model, they also request drift, a long-term mean and reversion speed, or jump probability and size.

Enter percentages as whole percentage values. For example, enter `5` for 5%. The scripts divide percentage inputs by 100 where applicable. Use positive stock counts and day counts. Keep probabilities between 0 and 100.

## How prices are updated

For a daily step, the exponential update used in the code is

```python
new_price = last_price * math.exp(drift + volatility * z)
```

Here `z` is a standard normal draw and `drift` is the daily log-price drift. If specifying the SDE drift of standard GBM instead, the exponential drift term is `drift - 0.5 * volatility**2`.

Jump diffusion adds a multiplier of `1 + jump_size * jump_direction` when a jump occurs. The direction is randomly selected from -1 and 1. Bubble growth and bursts apply separate multipliers.

The OU update uses an additive noise term. Its noise scale has price units, so a percentage input must be converted to a price scale if it is intended to represent a fraction of the initial price.

## Plots

The scripts display price paths and save figures using Matplotlib. The jump-diffusion figure is saved as `jump_diffusion.png` in the current working directory.

Example simulation plots

### Simple discrete model

![Simple stock walk](plots/02_stock_walk.png)

### Geometric Brownian motion

![GBM simulation](plots/06_geometric_brownian.png)

### Ornstein–Uhlenbeck

![OU simulation](plots/04_ornstein_uhlenbeck.png)

### Jump diffusion

![Jump diffusion simulation](plots/05_jump_diffusion.png)

### Multiple stocks with bubbles

![Multiple stocks](plots/07_multiple_stocks.png)

These example images use the settings in `simulate_plots.py`. Random simulations can produce different paths on each run.

## Reproducing the example images

From the directory containing `simulate_plots.py`, run

```bash
python simulate_plots.py
```

The script uses a fixed random seed and writes PNG files to the `plots` directory.

## Limitations

The models use simplified assumptions and independent stock paths. Bubble onset and bursting are probabilistic, and the simulations do not estimate fundamental values or forecast actual stock prices. OU price paths can become negative under the additive-noise model.

