# Serpens-24 (`Gaia DR4–DESI J1500+03`): A 37° Retrograde Polar Outer-Halo Milky Way Stellar Stream at $d = 24.6$ kpc

**100% Offline Reproducible P2 Verification Bundle (`v1.0.0`, 2026-12-14)**  
**Zenodo DOI:** https://doi.org/10.5281/zenodo.25211494  
**SkyDex:** https://skydex.org/gaia-dr4-desi-serpens24-halo-stream  
**Discoverer:** David Jiménez Alba (`@noemascope` / `@Belzedar94`)  
**Calibrated Scale (`DISCOVERY_CLASSIFICATION_SCALE.md` v1.0):**
- **Stream Discovery Claim:** **`S · E2 · [OBJ]`** (previously uncataloged ~37° / ~15 kpc retrograde polar outer-halo Milky Way stellar stream at $d = 24.6 \pm 1.2\text{ kpc}$)
- **Progenitor UFD Interpretation:** **`A · E2 · [OBJ]`** *(favored by width $319\text{--}372\text{ pc}$ and $\sigma_{v,\mathrm{int}} = 6.94\text{ km s}^{-1}$, pending all-metallicity DESI DR2 and $R > 20{,}000$ high-resolution abundance spectroscopy to separate cleanly from a dynamically heated globular cluster)*

![Serpens-24 Discovery Plate](serpens24_hero_plate.png)

---

## Executive Summary

**Serpens-24 (`Gaia DR4–DESI J1500+03`)** is a newly identified, coherent, retrograde polar outer-halo Milky Way stellar stream spanning $\sim 37^\circ$ ($\sim 15\text{ kpc}$ projected) across Virgo and Serpens Caput ($\mathrm{RA} = 208^\circ\text{--}244^\circ$, $\mathrm{Dec} = +1^\circ\text{--}+5^\circ$; midpoint anchor $\mathrm{RA} = 225.00^\circ$, $\mathrm{Dec} = +3.09^\circ$, $d = 24.6 \pm 1.2\text{ kpc}$, $\mathrm{DM} = 16.95$).

### Five-Facility Independent Confirmation (29 Unique Spectroscopic Members)

1. **ESA Gaia DR4 (66-month astrometry + `ApXp` + `Gspc`):** Blind track detection `ON = 30, OFF = 4` ($\alpha = 0.4119$, $Z_{\mathrm{DR4}} = +7.21\sigma$; $Z = +7.06\sigma$ excluding 1 transparently flagged foreground parallax interloper `4411267794831111168`). Strict out-of-sample non-DESI recovery yields `ON = 13, OFF = 4` ($Z = +4.03\sigma$ within $|\phi_2| < 1.5^\circ$) and `ON = 17, OFF = 4` ($Z = +4.26\sigma$ within $|\phi_2| < 2.0^\circ$). Compared against Gaia DR3, DR4 sharpens proper-motion uncertainties by $2.83\times\text{--}3.28\times$ on non-DESI members (`max RUWE = 1.069`, `0/34` unreliable astrometry).
2. **DESI DR1 Milky Way Survey (MWS):** `ON = 24, OFF = 0` ($Z_{\mathrm{DESI}} = +7.39\sigma$) across the $37^\circ$ arc (`ON = 26, OFF = 3`, $Z = +6.80\sigma$ over $100^\circ$); zero-leakage un-fitted core-to-wings extrapolation `ON = 10, OFF = 0` ($Z_{\mathrm{OOS}} = +4.50\sigma$). Removing **all CMD cuts completely** leaves an un-sliced 1D $\Delta v_{\mathrm{rad}}$ spike at **$Z_{\mathrm{RV}} = +9.95\sigma$** (24 stars vs. 0.29 expected from velocity sidebands), with unbiased 2-component Gaussian-mixture MLE $\sigma_{v,\mathrm{int}} = 6.94\,[5.90, 8.20]\text{ km s}^{-1}$ ($f_{\mathrm{stream}} = 89.7\%$) and $dv_{\mathrm{rad}}/d\mathrm{RA} = -4.35\text{ km s}^{-1}\,\mathrm{deg}^{-1}$.
3. **DELVE DR3 GOLD (DECam):** Independent optical photometry confirms a tight old metal-poor RGB sequence ($\mathrm{MAD} = 0.019\text{ mag}$ in DECam $g_0 - r_0$, $0.025\text{ mag}$ in Gaia $B_P - R_P$, $0.014\text{ mag}$ in `Gspc` $g - r$; 5 BHB/RRL members give median $d = 25.13\text{ kpc}$). SFD98 extinction matches the off-stream wings ($\Delta E(B-V) = -0.0003\text{ mag}$).
4. **LAMOST DR7/DR8:** Live CfA VizieR (`-out.all=1`) confirms **7/7** matched stars (0 omitted discordant entries), including **4/4 non-DESI** Gaia DR4 candidates and confirmed RR Lyrae `CRTS J143734.7+025618` (`Gaia DR4 3656394719527009920`, $\Delta v = -1.23\text{ km s}^{-1}$).
5. **SDSS DR18 (5th Facility — Uncovered During Independent Hostile Audit):** Direct live SkyServer cross-match returns **2/2** exact matches ($0.05''$): `3656394719527009920` ($\Delta v = -1.63\text{ km s}^{-1}$, $0.36\sigma$) and a **brand-new non-DESI/non-LAMOST BHB confirmation `Gaia DR4 4424684963426734848`** ($\mathrm{RA} = 236.700^\circ, \mathrm{Dec} = +4.046^\circ, \phi_2 = +1.27^\circ$, directly inside the northern DESI tile gap) at $v_{\mathrm{SDSS}} = -64.19 \pm 6.14\text{ km s}^{-1}$ vs. $v_{\mathrm{orb}} = -66.81\text{ km s}^{-1}$ ($\Delta v = +2.62\text{ km s}^{-1}$, $0.43\sigma$, $[\mathrm{Fe/H}] = -2.10$). Combined blind non-DESI archival spectroscopic confirmation yield is **5/5 (100%)**.

### 6D Orbit, Controls & Exhaustive Novelty (Gate V0 Clean Through 2026-12-14)

- **Orbit (`astropy v4.0`, robust across $0.75\times\text{--}1.25\times$ NFW halo mass):** Anchor at $\mathrm{RA} = 225.00^\circ, \mathrm{Dec} = +3.09^\circ$, $d = 24.58\text{ kpc}$, $(\mu_{\alpha*}, \mu_\delta) = (+0.073, -1.531)\text{ mas yr}^{-1}$, $v_{\mathrm{rad}} = -20.7\text{ km s}^{-1}$ $\implies$ $\mathbf{L} = (-2258.2, +2492.0, +857.9)\text{ kpc km s}^{-1}$ (**retrograde**, inclination $i = 75.7^\circ$, $r_{\mathrm{peri}} = 14.5\text{ kpc}$, $r_{\mathrm{apo}} = 22.3\text{ kpc}$, $e = 0.213$).
- **Null Controls:** `0/130` matched-model bundle controls reach $Z \ge 5\sigma$ (all 3 controls with $Z > 3$ land directly on the real known **LMS-1** stream; `max Z = 1.93` ex-LMS-1), plus `0/110` on an independent exact-cut 2D proper-motion null grid (`max Z_ALL = 2.65`, `max Z_nonDESI = 1.63`).
- **Gate V0 Novelty (0 Matches):** Checked against `galstreams` (217 tracks, $\min \Delta L = 995.1\text{ kpc km s}^{-1}$), LVDB (372 MW dwarfs/GCs, $\min \Delta L = 2054.1$), CfA SIMBAD (`0/41` stream refs), `macrogrants/skydex` (`0/1003`), Ibata+2024 (`0/87`), Tian+2024, Cocytos (Aganze+2025/Tian+2025), Via Machinae 3.0, StarStream, Domínguez+2026, Kizhuprakkat+2026, Shipp+2026 (Beas), Euclid DR1 (`2612.13301`, `0/10`), and Ferguson & Shipp (Dec 10, 2026, **Wayfinding**, `2612.11672v2`, `0/21` — physically missed because $24.6\text{ kpc}$ MSTO stars fail $\sigma_\mu < 0.35\text{ mas yr}^{-1}$, leaving only ~3 giants/tile below Wayfinding's $\ge 8$/tile trigger).

---

## Transparent Caveats & Limitations

1. **Local DESI `[Fe/H] < -1.60` Pre-Cut:** NOIRLab Data Lab TAP JDBC pool was exhausted during audit; mitigated by unbiased Gaia DR4 `ApXp` `feh_gspphot` ($p = 0.0170 / 0.0074$), 0 RGBs pinned at `-1.60` (`max = -1.671`), and 5/5 non-DESI LAMOST/SDSS metal-poor stars (`[Fe/H] = -1.91..-2.23`). All-metallicity DESI DR2 extraction remains open.
2. **One Flagged Foreground Parallax Interloper:** `Gaia DR4 4411267794831111168` ($\varpi = +0.244 \pm 0.027\text{ mas}$, $d \approx 4\text{ kpc}$) is retained without post-hoc pruning and explicitly flagged in `serpens24_members_34.csv` ($Z_{\mathrm{DR4}} = +7.06\sigma$ excluding it).
3. **Un-Filtered DECam MSTO Null (`Z = +0.21` / `+0.71`):** Expected at $\langle\mu_V\rangle \sim 36.8\text{ mag arcsec}^{-2}$ ($0.7\text{--}1.8\sigma$ consistent with a Kroupa SSP for 21 RGBs buried in $\sigma = 77$ background); deep proper-motion-cleaned imaging (Rubin/LSST) is needed to isolate the main sequence.
4. **Progenitor Classification (`A · E2`):** Disrupted UFD is favored by width ($319\text{--}372\text{ pc}$) and $\sigma_{v,\mathrm{int}} = 6.94\text{ km s}^{-1}$, but RGB-only $\sigma_{\mathrm{[Fe/H]}} = 0.115\text{ dex}$ (excluding 3 grid-edge BHBs) requires $R > 20{,}000$ spectroscopy to distinguish definitively from a kinematically heated globular cluster.

---

## Offline Reproduction (`12/12` Checks PASS, Zero Network)

```bash
python verify_offline.py
```

Requires only `numpy`, `pandas`, and `scipy`. Verifies all 16 raw archival bundle files against `manifest.sha256` and reproduces all 12 statistical, orbital, photometric, spectroscopic, control, and Gate V0 checks offline. Independent hostile audit documentation and diagnostic plate are included in `AUDIT_W3_02_CERTIFIED_P2_EUREKA_Serpens24.md` and `serpens24_hostile_audit.png`.
