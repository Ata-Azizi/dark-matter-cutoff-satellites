# Small scale cutoffs in the power spectrum and Local Group satellites

> [!NOTE]
> Code rewritten and cleaned up in December 2026. AI assistance was used for debugging, and refinement of the notebook's Markdown documentation.

Warm dark matter (keV thermal relics) and fuzzy dark matter (ultra light scalars, $m \sim 10^{-22}$ eV) both cut small scale power from the linear spectrum. Fewer small haloes form, and a Milky Way mass host has fewer progenitors and satellites. This notebook starts from the linear transfer functions, finds the half mode scale, and carries the cutoff through the excursion set with a sharp $k$ filter to halo mass functions and to the progenitors of a Milky Way mass halo.

Notebook: [`dark_matter_cutoff_satellites.ipynb`](dark_matter_cutoff_satellites.ipynb) (saved with outputs).

## What it does

- Transfer functions: thermal WDM (Viel et al. 2005 fit) for 1, 2, 3, 5 keV; fuzzy DM (Hu, Barkana & Gruzinov 2000 fit) for $m_{22} = 1, 5, 20$. Half mode wavenumber ($T = 1/2$) and mass.
- Press–Schechter mass functions with a sharp $k$ filter. The mass assignment $M = \frac{4\pi}{3}\bar\rho(cR)^3$ is calibrated here so that CDM matches the top hat result ($c = 1.86$, agreement within 3.5% over $10^9$–$10^{13}\,M_\odot/h$).
- Conditional mass functions of a $1.17\times10^{12}\,M_\odot$ host at $z = 1, 2, 4$ for every model.

## Results (Planck 2018)

| model | $M_{\rm hm}$ [$M_\odot$] | progenitors $>10^8\,M_\odot$ at $z=2$ |
|---|---|---|
| CDM | – | 393 |
| WDM 1 keV | $1.9\times10^{10}$ | 23 |
| WDM 2 keV | $1.9\times10^{9}$ | 124 |
| WDM 3 keV | $4.9\times10^{8}$ | 238 |
| WDM 5 keV | $9.0\times10^{7}$ | 338 |
| FDM $m_{22}=1$ | $3.9\times10^{10}$ | 10 |
| FDM $m_{22}=5$ | $4.6\times10^{9}$ | 52 |
| FDM $m_{22}=20$ | $7.2\times10^{8}$ | 229 |

- WDM mass function at $M_{\rm hm}$: about 0.73 of CDM; at $10\,M_{\rm hm}$: 0.95. The FDM cutoff is sharper: 0.97 at $M_{\rm hm}$, then a steeper fall.
- All WDM masses used are above the Lyman α forest bound of Viel et al. (2005) for thermal relics, $m > 550$ eV.

## Running it

```
pip install numpy scipy matplotlib colossus jupyter
jupyter notebook dark_matter_cutoff_satellites.ipynb
```

A few seconds.

## Limitations

- Progenitor counts are not satellite counts: no tidal stripping, no disruption, no galaxy formation or reionization, no observational completeness.
- The sharp $k$ constant $c$ is calibrated on CDM Press–Schechter, not on WDM simulations, and Press–Schechter itself is not the most accurate mass function.
- Fitting formulae for the transfer functions instead of a Boltzmann code; FDM also changes the dynamics inside haloes, which is ignored.
- One host mass; the satellite count scales strongly with host mass.

## References

- M. Viel, J. Lesgourgues, M. G. Haehnelt, S. Matarrese, A. Riotto, *Constraining warm dark matter candidates including sterile neutrinos and light gravitinos with WMAP and the Lyman-α forest*, PRD 71, 063534 (2005). [arXiv:astro-ph/0501562](https://arxiv.org/abs/astro-ph/0501562)
- W. Hu, R. Barkana, A. Gruzinov, *Cold and fuzzy dark matter*, PRL 85, 1158 (2000). [arXiv:astro-ph/0003365](https://arxiv.org/abs/astro-ph/0003365)
- A. Schneider, R. E. Smith, D. Reed, *Halo mass function and the free streaming scale*, MNRAS 433, 1573 (2013). [arXiv:1303.0839](https://arxiv.org/abs/1303.0839)
- A. J. Benson et al., *Dark matter halo merger histories beyond cold dark matter: I*, MNRAS 428, 1774 (2013). [arXiv:1209.3018](https://arxiv.org/abs/1209.3018)
- B. Diemer, *COLOSSUS*, ApJS 239, 35 (2018). [arXiv:1712.04512](https://arxiv.org/abs/1712.04512)
