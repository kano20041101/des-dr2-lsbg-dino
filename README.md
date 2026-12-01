# DES DR2 Low-Surface-Brightness Galaxy Candidate Catalog

This catalog lists **4,132 newly identified low-surface-brightness galaxy (LSBG) candidates** from a search of multiband images from the Dark Energy Survey Data Release 2 (DES DR2) with LSBG-DINO. The final sample was selected through catalog cross-matching, visual inspection, and screening based on re-estimated structural and photometric parameters. The candidates are absent from the existing LSBG catalogs compared in the study.

## Download

[Download the complete candidate catalog (CSV)](./des_dr2_lsbg_dino_candidates.csv)

The UTF-8 CSV contains 4,132 data rows and 25 columns, with one row per candidate. Use `object_id` to match entries to the sample shown in Table 4 of the companion manuscript.

## Columns

The `Pred_` columns contain estimates from LSBGPENet or quantities derived from those estimates. The `Unc_` columns contain the reported predictive uncertainties in the units of the corresponding parameters. The catalog uses the DES *g*, *r*, and *i* bands.

| Column | Unit | Description |
| --- | --- | --- |
| `object_id` | Dimensionless | Unique candidate identifier within this catalog. |
| `Pred_ell` | Dimensionless | Estimated projected ellipticity, defined as 1 − b/a, where b and a are the minor and major axes. |
| `Unc_ell` | Dimensionless | Predictive uncertainty in `Pred_ell`. |
| `Pred_n` | Dimensionless | Estimated Sérsic index. |
| `Unc_n` | Dimensionless | Predictive uncertainty in `Pred_n`. |
| `Pred_re_g` | arcsec | Estimated *g*-band effective (half-light) radius. |
| `Unc_re_g` | arcsec | Predictive uncertainty in `Pred_re_g`. |
| `Pred_re_r` | arcsec | Estimated *r*-band effective (half-light) radius. |
| `Unc_re_r` | arcsec | Predictive uncertainty in `Pred_re_r`. |
| `Pred_re_i` | arcsec | Estimated *i*-band effective (half-light) radius. |
| `Unc_re_i` | arcsec | Predictive uncertainty in `Pred_re_i`. |
| `Pred_mag_g` | mag | Estimated total apparent magnitude in the *g* band. |
| `Unc_mag_g` | mag | Predictive uncertainty in `Pred_mag_g`. |
| `Pred_mag_r` | mag | Estimated total apparent magnitude in the *r* band. |
| `Unc_mag_r` | mag | Predictive uncertainty in `Pred_mag_r`. |
| `Pred_mag_i` | mag | Estimated total apparent magnitude in the *i* band. |
| `Unc_mag_i` | mag | Predictive uncertainty in `Pred_mag_i`. |
| `Pred_mu_mean_g` | mag arcsec⁻² | Mean *g*-band surface brightness within the effective radius. |
| `Pred_mu_mean_r` | mag arcsec⁻² | Mean *r*-band surface brightness within the effective radius. |
| `Pred_mu_mean_i` | mag arcsec⁻² | Mean *i*-band surface brightness within the effective radius. |
| `Pred_mu_0_g` | mag arcsec⁻² | Central (*R* = 0) surface brightness of the inferred Sérsic profile in the *g* band. |
| `Pred_mu_0_r` | mag arcsec⁻² | Central (*R* = 0) surface brightness of the inferred Sérsic profile in the *r* band. |
| `Pred_mu_0_i` | mag arcsec⁻² | Central (*R* = 0) surface brightness of the inferred Sérsic profile in the *i* band. |
| `t1_ra` | deg | Right ascension of the candidate in ICRS, in decimal degrees. |
| `t1_dec` | deg | Declination of the candidate in ICRS, in decimal degrees. |

## Quantities shown in Table 4

- The *g − i* color in mag is `Pred_mag_g - Pred_mag_i`.
- The projected axis ratio *q* is `1 - Pred_ell`.

## Citation

If you use this catalog, please cite the companion manuscript **Searching for Low-Surface-Brightness Galaxy Candidates in DES DR2 Using LSBG-DINO** by Yue Zheng et al. Sections 5.2–5.4 describe the candidate selection, parameter estimation, and catalog.

- [DES Data Release 2 — Abbott et al. (2021)](https://doi.org/10.3847/1538-4365/ac00b3)
- [LSBGPENet — Zhang et al. (2026)](https://doi.org/10.3847/1538-4365/ae7b29)
