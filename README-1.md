
# Mathematical Modeling and Simulation of Amyloid-Beta Accumulation in Alzheimer's Disease

## Objective

This project investigates amyloid-beta accumulation under normal conditions, reduced clearance and increased production.

## Dataset

The dataset was generated using mathematical simulation in Python. No external patient dataset was used.

The simulation contains 1001 time points.
Time is expressed in days and concentration in arbitrary units (AU).

## Model Parameters

- Simulation duration: 100 days
- Time interval: 0.1 days
- Initial concentration: 1 AU
- Hypothetical threshold: 15 AU

| Scenario | P (AU/day) | k (1/day) |
|---|---:|---:|
| Normal | 1.0 | 0.10 |
| Reduced Clearance | 1.0 | 0.05 |
| Increased Production | 2.0 | 0.10 |

## Mathematical Model

dA/dt = P - kA

A = Amyloid-beta concentration
P = Production rate
k = Clearance coefficient
A0 = Initial concentration

## Analytical Solution

A(t) = P/k + (A0 - P/k) * exp(-k*t)

## Numerical Solution

The differential equation was solved using scipy.integrate.solve_ivp.

## Accumulation Metrics

Steady-state concentration = P/k

Half-time = ln(2)/k

AUC = Integral of A(t) over time

Absolute Error = |Analytical - Numerical|

Relative Error = Absolute Error / |Analytical|

## Classification

Critical: Concentration reaches the hypothetical threshold.

Elevated: Steady-state concentration exceeds the normal reference without reaching the threshold.

Normal: Neither condition is satisfied.

## Results

Reduced clearance and increased production resulted in higher amyloid-beta accumulation compared with normal conditions.

## Limitations

All parameters and thresholds are hypothetical.
This is a simplified mathematical simulation, not a clinically validated diagnostic tool.
