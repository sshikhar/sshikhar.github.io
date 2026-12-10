---
title: Research
permalink: /research/
description: Research interests, publications and preprints of Shikhar Shah.
---

## Numerical Linear Algebra for Analog Hardware
{: #analog}

{% include banner.html image="/assets/img/analog-crossbar.svg" width=1099 height=586 alt="Diagram of an analog crossbar array beside its signal path, marking five sources of error: limited DAC precision, input noise, write noise, output noise, and limited ADC precision." %}

Analog in-memory computing performs matrix–vector products in parallel, directly where the matrix is stored, which avoids much of the cost of moving data. The trade-off is accuracy: each product is affected by noise, quantization, and imperfections in the device.

I study how to solve linear systems reliably in this setting. Preconditioners are a natural fit for analog hardware because an iterative method can tolerate an inexact one, while a digital processor handles the steps that need full precision. My work asks how preconditioners should be designed when hardware noise is taken into account from the start.

### Publications
{: #analog-publications}

{% include publications.html area="analog" %}

## Algorithmic Advances in Density Functional Theory
{: #dft}

{% include banner.html image="/assets/img/rpa-landscape.webp" width=2578 height=1383 alt="Surface plot of solver iterations for the block linear systems in a random phase approximation calculation. Systems at low frequency and high orbital energy need hundreds of iterations and benefit from block Krylov methods; the rest need only a handful, and small blocks are fastest." %}

Density functional theory is a standard tool for predicting the properties of molecules and materials from quantum mechanics. Its cost is dominated by large eigenvalue problems and linear systems, which limits the size of the systems that can be studied.

I develop numerical methods that reduce this cost and scale on parallel computers. Much of this work concerns the random phase approximation, a more accurate but more expensive treatment of electron correlation, where block Krylov methods can solve the many related linear systems that arise. I have also worked on accelerating the subspace diagonalization step in ground-state calculations.

### Publications
{: #dft-publications}

{% include publications.html area="dft" %}
