# The Five Major Greeks

Understanding option Greeks: Delta, Gamma, Theta, Vega, and Rho.

## Table of Contents

1. [Delta (Δ)](#1-delta-δ)
2. [Gamma (Γ)](#2-gamma-γ)
3. [Theta (Θ)](#3-theta-θ)
4. [Vega (V)](#4-vega-v)
5. [Rho (ρ)](#5-rho-ρ)
6. [Understand All Greeks Together](#6-understand-all-greeks-together)
7. [Why Greeks Matter in Actual Trading](#7-why-greeks-matter-in-actual-trading)

## 1. Delta (Δ)

**Sensitivity to underlying price movement**

> **Very important**

Delta tells you approximately how much an option's premium changes when the underlying asset moves by ₹1.

### Example

Suppose you buy a NIFTY 25,000 CE.

- Current option premium = ₹100
- Delta = 0.50
- NIFTY increases by 100 points

Approximate new premium:

$$
100 + (0.50 \times 100) = ₹150
$$

So your option premium increases approximately ₹50.

| Option        | Typical Delta |
| ------------- | ------------- |
| Deep ITM Call | Close to +1   |
| ATM Call      | Around +0.50  |
| OTM Call      | Close to 0    |
| Deep ITM Put  | Close to -1   |
| ATM Put       | Around -0.50  |
| OTM Put       | Close to 0    |

Remember: **Call Delta is positive; Put Delta is negative.**

## 2. Gamma (Γ)

**Rate of change of Delta**

Gamma tells you how much Delta changes when the underlying moves by ₹1.

### Example

- Current Delta = 0.50
- Gamma = 0.02
- NIFTY increases by 10 points

New Delta approximately:

$$
0.50 + (0.02 \times 10) = 0.70
$$

Your option becomes more sensitive to further price movements.

### Important observations

- Gamma is generally highest around ATM options.
- Gamma can become particularly high near expiry.
- Long options have positive Gamma.
- Short options have negative Gamma.

## 3. Theta (Θ)

**Sensitivity to passage of time**

> **Very important**

Theta measures how much an option loses or gains value as time passes, assuming other factors remain unchanged.

This is called **time decay**.

### Example

- Option premium = ₹100
- Theta = -5

Approximately, after one day:

$$
100 - 5 = ₹95
$$

Your option premium loses ₹5 due to time decay.

### Important

- Option buyers generally have negative Theta.
- Option sellers generally have positive Theta.
- Time decay accelerates as expiry approaches, particularly for ATM options.

This is why buying options and simply waiting can be costly.

## 4. Vega (V)

**Sensitivity to implied volatility (IV)**

> **Very important**

Vega tells you approximately how much an option premium changes when implied volatility increases by one percentage point.

### Example

- Option premium = ₹100
- Vega = 4
- Implied volatility increases from 15% to 16%

New premium approximately:

$$
100 + 4 = ₹104
$$

### Why does this matter?

Options become more expensive when expected volatility increases, all else being equal.

### Important observations

- Long options generally have positive Vega.
- Short options generally have negative Vega.
- Longer-dated options usually have more Vega exposure than short-dated options.

## 5. Rho (ρ)

**Sensitivity to interest rates**

Rho measures how much an option premium changes when interest rates change.

Generally:

- Call options have positive Rho.
- Put options have negative Rho.

This is usually less significant for short-term index options than Delta, Gamma, Theta, and Vega.

## 6. Understand All Greeks Together

Here's a cheat sheet worth remembering.

| Greek | Measures       | Long Call | Long Put |
| ----- | -------------- | --------- | -------- |
| Delta | Price movement | +         | -        |
| Gamma | Delta movement | +         | +        |
| Theta | Time decay     | -         | -        |
| Vega  | IV movement    | +         | +        |
| Rho   | Interest rates | +         | -        |

The signs shown are typical for standard long option positions. Short positions generally have the opposite signs.

## 7. Why Greeks Matter in Actual Trading

Imagine you buy a NIFTY ATM Call.

NIFTY rises 50 points.

You might expect your option premium to increase.

But something else happens:

- **Delta** determines how much the premium responds to NIFTY.
- **Gamma** changes Delta as NIFTY moves.
- **Theta** reduces the premium as time passes.
- **Vega** changes the premium if implied volatility moves.

Therefore, your option premium is affected by several factors simultaneously.

A useful approximation is:

$$
\begin{aligned}
\Delta P \approx {}& (\Delta \times \Delta S) \\
&+ \frac{1}{2}(\Gamma \times (\Delta S)^2) \\
&+ \Theta \times \Delta t \\
&+ \text{Vega} \times \Delta IV
\end{aligned}
$$

Here, \(P\) is the option premium and \(S\) is the underlying price.

This is an approximation, not an exact prediction. It ignores higher-order effects and assumes small changes.

# **THE 5 MAJOR OPTION GREEKS**

F&O Trading – Quick Reference Sheet

| Greek         | Measures                  | What it tells you                                                                 | Example                                                                                          |
| ------------- | ------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Delta (Δ)** | Underlying price movement | How much option premium changes when the underlying moves by 1 point.             | Delta = 0.50. NIFTY rises 100 points → Premium rises approximately ₹50.                          |
| **Gamma (Γ)** | Change in Delta           | How much Delta changes when the underlying moves by 1 point.                      | Gamma = 0.02. NIFTY rises 10 points → Delta increases approximately 0.20.                        |
| **Theta (Θ)** | Time decay                | How much option premium changes as time passes (usually per day).                 | Theta = -5 → Premium loses approximately ₹5 per day.                                             |
| **Vega (V)**  | Implied Volatility (IV)   | How much option premium changes when IV changes by 1 percentage point.            | Vega = 4. IV rises from 15% to 16% → Premium rises approximately ₹4.                             |
| **Rho (ρ)**   | Interest rate changes     | How much option premium changes when interest rates change by 1 percentage point. | Rho = 2 → Interest rate rises by 1 percentage point → Premium rises approximately ₹2 for a call. |

## **Option Greeks – Sign Convention**

| Greek         | Long Call | Long Put |
| ------------- | --------- | -------- |
| **Delta (Δ)** | +         | −        |
| **Gamma (Γ)** | +         | +        |
| **Theta (Θ)** | −         | −        |
| **Vega (V)**  | +         | +        |
| **Rho (ρ)**   | +         | −        |

## **Quick Memory Trick**

| Greek | Remember       |
| ----- | -------------- |
| Delta | Direction      |
| Gamma | Speed of Delta |
| Theta | Time decay     |
| Vega  | Volatility     |
| Rho   | Interest rates |
