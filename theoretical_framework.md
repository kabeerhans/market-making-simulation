## Theoretical Framework

### 1.3 Geometric Brownian Motion: This Project

We will use geometric Brownian motion (GBM), rather than reproducing the arithmetic Brownian motion specification in the original paper (Avellaneda & Stoikov, 2006).

Justification can be found under Entry 1 of Decision Rationale Log. 

The GBM process is:

$$
dS_t= \mu S_tdt + \sigma S_tdW_t
$$

where:

- $\mu$ is the drift, representing the expected instantaneous percentage growth rate
- $\sigma$ is annualised percentage volatility
- $W_t$ is standard Brownian motion

For our baseline simulation:

$$
\mu =0
$$

This removes directional price appreciation or depreciation as a systematic source of profitability. It allows us to focus on the market-making strategies themselves and the comparative effects of inventory and volatility.

*Why use GBM?*

GBM has several useful properties:

- Prices remain strictly positive
- Price changes are proportional to the current price
- Percentage returns are normally distributed over fixed intervals
- Its discrete-time evolution can be simulated exactly under constant parameters

The solution to the GBM stochastic differential equation is:

$$
S_t=S_0\exp\left[
\left(\mu-\frac{\sigma^2}{2}\right)t+
\sigma W_t
\right].
$$

Therefore, the exact discrete-time update is:

$$
\boxed{
S_{t+\Delta t}
=
S_t\exp\left[
\left(\mu-\frac{\sigma^2}{2}\right)\Delta t
+
\sigma\sqrt{\Delta t}Z_t
\right]
}
$$

where:

$$
Z_t\sim\mathcal N(0,1).

$$

This equation is particularly convenient because we can generate a random normal variable at each time step and calculate the next price directly.

The correction term $-\frac{\sigma^2}{2}$ appears because of the mathematics of stochastic calculus (Itô's lemma). It ensures that the expected price growth rate is $\mu$, rather than being inadvertently increased by the volatility term.

For a more detailed treatment of GBM, see the supplementary mathematical finance reference (Mathematical Finance).
