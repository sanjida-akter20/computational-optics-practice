# Computational Optics Practice: Fresnel Reflection & Transmission

Self-directed Python notebook exploring plane-wave reflection and transmission at a planar dielectric boundary using the Fresnel equations.

## Overview
- Computes amplitude and power reflectance ($R$) and transmittance ($T$) for TE ($s$-polarized) and TM ($p$-polarized) waves across incidence angles from $0^\circ$ to $90^\circ$[cite: 6].
- Evaluates Brewster's angle ($\theta_B = \arctan(n_2 / n_1)$), giving $56.31^\circ$ for an air–glass interface ($n_1 = 1.0$, $n_2 = 1.5$) where TM reflectance vanishes[cite: 6].
- Checks power conservation ($R + T = 1$) across all angles, reaching a maximum numerical error of $4.44 \times 10^{-16}$[cite: 6].
- Plots TE and TM reflectance and transmittance side by side (`fresnel_air_glass.png`)[cite: 6].

## Physical Assumptions & Scope
- Assumes a single flat interface between two non-magnetic ($\mu_1 = \mu_2 = \mu_0$), non-dispersive media with real refractive indices ($n_1 = 1.0$, $n_2 = 1.5$ by default)[cite: 6].
- Does not yet model thin-film interference, frequency dispersion, or absorbing/complex refractive indices.

## Output Preview
![TE and TM Reflectance and Transmittance at an Air–Dielectric Interface](fresnel_air_glass.png)[cite: 6]

## Repository Contents
- `fresnel_optics.ipynb` — Google Colab notebook containing the implementation, numerical checks, and plots[cite: 6, 7, 8, 13].
- `fresnel_air_glass.png` — Two-panel reflectance and transmittance figure for $n_1 = 1.0$, $n_2 = 1.5$[cite: 6].

## Background
Written independently in Python (`NumPy`, `Matplotlib`) to practice translating foundational optics and wave-propagation physics into clean, verifiable code.
