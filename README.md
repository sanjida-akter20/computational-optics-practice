# Computational Optics Practice — Fresnel Equations

A foundational Python notebook exploring reflection and transmission of electromagnetic waves at a planar dielectric interface using the Fresnel equations.

## What This Notebook Does
- Computes amplitude and power reflectance ($R$) and transmittance ($T$) for TE ($s$-polarized) and TM ($p$-polarized) light across angles of incidence ($0^\circ\text{–}90^\circ$).
- Identifies Brewster's angle ($\theta_B = \arctan(n_2 / n_1)$) for TM polarization and checks energy conservation ($R + T = 1$) numerically.
- Generates side-by-side plots of reflectance and transmittance (`fresnel_air_glass.png`).

## Physical Assumptions & Scope
- Models a single planar interface between two non-magnetic ($\mu_1 = \mu_2 = \mu_0$), non-dispersive media with real refractive indices ($n_1 = 1.0$, $n_2 = 1.5$ by default).
- Does not yet account for thin-film interference, dispersion, or absorbing/complex refractive indices.

## Preview
![Fresnel Reflectance and Transmittance](fresnel_air_glass.png)

## Context
Written as a self-directed study exercise while building computational foundations in optics and photonics.
