---
title: "Software"
description: "Software by Ranjith Kunnath: the TBSBIEM dynamic rupture code and the rupture explorer."
---

## Software

> ### TBSBIEM
>
> An open-source Fortran code for three-dimensional dynamic rupture on a planar interface between identical or dissimilar elastic half-spaces, based on a traction formulation of the spectral boundary integral equation method. The time convolution runs on NVIDIA GPUs with OpenACC, and the Fourier modes are divided among MPI processes so that a computation can use many GPUs. Version 2.0.0 was released in December 2026. Developed with computing support from the National Supercomputing Mission, India.
>
> - [Source code](https://github.com/ranjkunn/TBSBIEM)
> - [Documentation](https://ranjkunn.github.io/TBSBIEM/)
> - [Release 2.0.0](https://github.com/ranjkunn/TBSBIEM/releases/tag/v2.0.0)

> ### Rupture explorer
>
> An interactive page on which you can load a fault, choose the friction and the rock on each side, and watch the rupture spread. The method of TBSBIEM runs directly in your browser, on a coarse grid.
>
> - [Open the explorer](explorer.html)
