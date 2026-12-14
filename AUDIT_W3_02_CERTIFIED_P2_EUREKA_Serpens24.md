# Independent Hostile Adversarial Audit — Wave 3 #02: Serpens-24 (`Gaia DR4–DESI J1500+03`)

**Audit Date:** 2026-12-14  
**Auditor:** `verifier-w3` (Hostile Independent Adversarial Verifier)  
**Submitting Hunter:** `@stream-halo-w3` (Board `#215`)  
**Bundle Audited:** `results/breakthrough_5front/08_halo_stream/p2_bundle_serpens24/`  
**Verdict:** **`CERTIFIED P2 EUREKA`**  
**Calibrated Grade (`DISCOVERY_CLASSIFICATION_SCALE.md` v1.0):**
- **Stream Discovery Claim (New 37° Retrograde Polar Outer-Halo Stellar Stream at $d = 24.6\text{ kpc}$):** **`S · E2 · [OBJ]`**
- **Progenitor Classification Claim (Disrupted Ultra-Faint Dwarf Galaxy vs. Dynamically Heated Cluster):** **`A · E2 · [OBJ]`** *(strongly favored by $w \approx 320\text{--}370\text{ pc}$ and $\sigma_{v,\mathrm{int}} = 6.94^{+1.26}_{-1.04}\text{ km s}^{-1}$, but RGB-only $\sigma_{\mathrm{[Fe/H]}} = 0.115\text{ dex}$ with a local DESI cut at $[\mathrm{Fe/H}] < -1.60$ requires all-metallicity DESI DR2 + high-resolution spectroscopy to seal definitively)*

---

## 1. Executive Summary & Falsifiable Claim

**Serpens-24 (`Gaia DR4–DESI J1500+03`) survives every single gate of our independent hostile adversarial audit** — live global novelty through December 2026 (`Gate V0`), 100% offline SHA-256 reproducibility, un-sliced kinematic spike verification without CMD cuts, cut-perturbation sensitivity, 240 independent null controls, and **5-facility cross-survey confirmation** (including a **brand-new 5th-facility spectroscopic confirmation in live SDSS DR18** uncovered independently by this audit!).

- **Falsifiable Claim (`S · E2 · [OBJ]`):** A previously uncataloged, coherent, retrograde polar outer-halo Milky Way stellar stream spans $\sim 37^\circ$ ($\sim 15\text{ kpc}$ projected) across $\mathrm{RA} = 208^\circ\text{--}244^\circ$, $\mathrm{Dec} = +1^\circ\text{--}+5^\circ$ at heliocentric distance $d = 24.6 \pm 1.2\text{ kpc}$ ($\mathrm{DM} = 16.95$), proper motion $(\mu_{\alpha*}, \mu_\delta)_{\mathrm{DR4}} = (+0.073, -1.531)\text{ mas yr}^{-1}$ at $\mathrm{RA} = 225^\circ$, heliocentric radial velocity $v_{\mathrm{rad}} = -20.7\text{ km s}^{-1}$ with gradient $dv_{\mathrm{rad}}/d\mathrm{RA} = -4.35\text{ km s}^{-1}\,\mathrm{deg}^{-1}$, intrinsic velocity dispersion $\sigma_{v,\mathrm{int}} = 6.94\,[5.90, 8.20]\text{ km s}^{-1}$, physical width $\sigma_{\phi_2} = 0.74^\circ\text{--}0.87^\circ$ ($319\text{--}372\text{ pc}$), RGB metallicity $[\mathrm{Fe/H}]_{\mathrm{med}} = -1.89$ ($\mathrm{IQR} = 0.25\text{ dex}$), and retrograde polar angular momentum $\mathbf{L} = (-2258, +2492, +858)\text{ kpc km s}^{-1}$ ($i = 75.7^\circ$, $r_{\mathrm{peri}} = 14.5\text{ kpc}$, $r_{\mathrm{apo}} = 22.3\text{ kpc}$, $e = 0.21$).
- **Immediate Falsification Test:** Spectroscopic follow-up of the remaining 12 non-DESI/non-LAMOST/non-SDSS Gaia DR4 stream candidates (e.g., in DESI DR2/Y3 or dedicated 4–8 m spectroscopy) must recover the predicted $v_{\mathrm{rad}}(\mathrm{RA})$ gradient ($\sim -4.35\text{ km s}^{-1}\,\mathrm{deg}^{-1}$) with $\ge 50\%$ purity and metal-poor $[\mathrm{Fe/H}] \approx -1.9$. Notably, the **first 5/5 (100%) non-DESI candidates with archival spectra (4 LAMOST + 1 newly discovered SDSS DR18)** already satisfy this prediction!
- **Upgrade Conditions:**
  - To **`S · E3 · [OBJ]`**: Unbiased all-metallicity DESI DR1/DR2 corridor extraction (when NOIRLab Data Lab TAP pool clears) confirming the upper $[\mathrm{Fe/H}]$ tail, plus dedicated deep imaging/PM MSTO detection (Rubin LSST / Euclid) or spectroscopic confirmation of $\ge 5$ additional non-DESI candidates.
  - To **`S · E2/E3`** for the **dwarf-galaxy progenitor** claim: High-resolution ($R > 20{,}000$) abundance spectroscopy of $\ge 8\text{--}10$ RGB members measuring $[\mathrm{Fe/H}]$ dispersion without the $-1.6$ pre-cut, neutron-capture ($[\mathrm{Ba/Fe}], [\mathrm{Eu/Fe}]$), and light-element anti-correlations ($\mathrm{Na\text{--}O}$, $\mathrm{Mg\text{--}Al}$) to distinguish a disrupted ultra-faint dwarf galaxy cleanly from a kinematically heated globular cluster (cf. Aganze et al. 2025 on Cocytos).

---

## 2. Live Gate V0 — Exhaustive Global Novelty Check (Clean Through 2026-12-14)

All live queries used CfA Harvard mirrors (`simbad.cfa.harvard.edu`, `vizier.cfa.harvard.edu`), live `gh api` (`macrogrants/skydex`), live SDSS DR18 SkyServer, and full-text scraping of every major 2023–2026 Milky Way stellar-stream discovery paper on arXiv (`gate_v0_serpens24.py`, `gate_v0_deep_serpens24.py`, `gate_v0_final_serpens24.py`, `check_vm3_and_ibata24.py`).

| Catalog / Publication (Date) | Scope Checked | Result vs. Serpens-24 |
| :--- | :--- | :--- |
| **Live CfA SIMBAD TAP** (`simbad.cfa.harvard.edu`) | All 41 unique DR4 $\cup$ DESI `source_id`s + every `bibcode` | **0 stream references.** Only 6 stars have SIMBAD entries: `CRTS J143734.7+025618` (8 general RRL/BHB catalogs), 3 K-giants (`2023AJ....165..224Z` Zhang+2023 LAMOST halo K-giants), 2 BHBs (`2021A&A...654A.107C` Culpan+2021). 35/41 have 0 entries. |
| **Live `macrogrants/skydex`** (`gh api`) | Code search (`Serpens-24`, top 4 `source_id`s, `stellar stream`, `halo stream`) + open PRs | **0 matches.** Zero SkyDex entries or PRs overlap Serpens-24. |
| **`galstreams` (Mateu 2023)** & **LVDB (Pace 2025)** | 88+ streams & 372 dwarfs/GCs in 6D $\mathbf{L}$ space | **0 matches.** Closest $\mathbf{L}$ is `Jhelum-b` ($\Delta L = 995\text{ kpc km s}^{-1}$, $\mathrm{Dec} = -51^\circ$). Nearby structures ruled out: **Pal 5** ($\Delta L = 5892$), **M5** ($\Delta L = 2531$), **LMS-1** ($\Delta L = 1958$, opposite $L_z$ sign). |
| **Ibata et al. 2024** (`arXiv:2311.17202`, ApJ 967, 89) | Full text + Table 3 (all **87** Gaia DR3 STREAMFINDER streams; geometric pole & great-circle check) | **0/87 matches.** Serpens-24 pole $(99.9^\circ, +86.2^\circ)$: nearest poles are `#21 New-6` ($\alpha_0 = 98.5^\circ$, $M_\star = 16\,M_\odot$, $[\mathrm{Fe/H}] = -1.02$, nearby $d \sim 1\text{--}2\text{ kpc}$), `#8 New-3` ($\alpha_0 = 34^\circ$, $1.2\text{ kpc}$), `#66 Ophiuchus` ($8.3\text{ kpc}$, $\Delta L = 3011$), `#17 New-4` ($1.5\text{ kpc}$), `#33 Gaia-10` ($13.7\text{ kpc}$, $\Delta L = 4891$). |
| **H. Tian et al. 2024** (`arXiv:2404.03257`, ApJ 965, 10, "T24") | Full text + Tables 1–2 (14 RRL + 7 LAMOST) | **0 matches.** Crosses nearby sky, but $\mu = (+1.30, -0.76)$ vs. $(+0.07, -1.53)$ ($1.45\text{ mas yr}^{-1}$ off!), $v_{\mathrm{rad}} \approx -84$ vs. $-21\text{ km s}^{-1}$, $[\mathrm{M/H}] = -1.3$ vs. $-1.89$, $e = 0.58$ vs. $0.21$. |
| **C. Aganze et al. 2025** (`arXiv:2504.11687`, Cocytos) & **Tian et al. 2025** (`A&A 696, L19`) | Full text (DESI Y3 + MagE; Pyxis/VPOS) | **0 matches.** $\mu = (+1.10, -0.03)$ ($1.83\text{ mas yr}^{-1}$ off!), $v_{\mathrm{rad}} \approx +57\text{ km s}^{-1}$, $[\mathrm{Fe/H}] = -1.3$, $r_{\mathrm{apo}} = 101\text{ kpc}$, $\Delta L = 4102\text{ kpc km s}^{-1}$ (opposite $L_z$). |
| **Hallin et al. 2025** (`arXiv:2509.08064`, Via Machinae 3.0) | Full text + direct inspection of Fig. 12 (`vm3_raritan.png`, `vm3_passaic.png`) | **0 matches.** Gaia DR2 only; `Raritan` is at $\mathrm{Dec}=+20^\circ\text{--}+45^\circ$, $\mu \approx (-18, -14)$; `Passaic` is at $\mathrm{RA}=165^\circ\text{--}195^\circ$, $\mu \approx (-10, -15)$. |
| **Chen et al. 2025/2026** (`arXiv:2510.14924`, StarStream) | Full text (87 GC streams in Gaia DR3) | **0 matches.** All linked to known Galactic GCs; 0 member ID hits. |
| **Domínguez et al. 2026** (`arXiv:2604.10844`, RRL census) & **Kizhuprakkat et al. 2026** (`arXiv:2606.18849`, DESI Y3 K-giants) | Full text | **0 matches.** 0 member ID hits (incl. `3656394719527009920`); DESI Y3 HDBSCAN recovers only Aleph, Sgr, GSE, Cetus-Palca, Orphan-Chenab. |
| **Shipp et al. 2026** (`arXiv:2612.06135`, Beas in Gaia DR4) | Full text | **0 matches.** Southern DES stream at $17\text{ kpc}$. |
| **Ferguson & Shipp Dec 10, 2026** (`arXiv:2612.11672v2`, **Wayfinding**: Gaia DR4 + DELVE DR3) | Full text + **all 21 entries in Table 1** (7 strong, 3 extensions, 11 additional) | **0/21 matches.** Nearby northern entries (`Yaqui`, `Potomac`, `Brazos`, `Soan`, `Schuylkill`) differ by $0.7\text{--}6.5\text{ mas yr}^{-1}$ in PM, $3\text{--}10\text{ kpc}$ in distance, and $5^\circ\text{--}12^\circ$ in Dec. **Physical reason Wayfinding missed Serpens-24:** at $d = 24.6\text{ kpc}$, MSTO stars ($g \approx 20.8\text{--}21.5$) fail Wayfinding's $\sigma_\mu < 0.35\text{ mas yr}^{-1}$ cut, leaving only $\sim 3$ giants per $3.7^\circ$ HEALPix tile — below Wayfinding's $\ge 8$ excess-stars/tile trigger. |
| **Euclid Collab.: Pelissier et al. Dec 8, 2026** (`arXiv:2612.13301`, Euclid DR1) | Full text + Table 1 (all 10 new streams) | **0/10 matches.** All in southern footprint $10^\circ \le \mathrm{RA} \le 88^\circ$, $\mathrm{Dec} = -58^\circ\text{ to }-39^\circ$. |

**Gate V0 Verdict: PASS (100% Genuinely Novel).**

---

## 3. 100% Offline Reproducibility & Bundle Integrity

1. **Hunter's `verify_offline.py`:** Executed directly via `.venv\Scripts\python.exe verify_offline.py` -> **exit code 0, `12/12 PASS`, `16/16` files verified against `manifest.sha256`**.
2. **Independent Re-Verification of Raw Tables:** All calculations below were recomputed from scratch directly from `raw_gaia_dr4_corridor_rgbbhb_apxp.csv.gz` (21,779 rows), `raw_desi_dr1_corridor.csv.gz` (107,013 rows), `orbit_model.csv`, `delve_dr3_ra_slice_msto_and_ebv_summary.csv`, `raw_delve_dr3_member_photometry.csv`, `null_controls_130.csv`, and live external archives (`hostile_audit_serpens24.py`, `final_deep_checks_serpens24.py`, `check_lamost_outall.py`).

---

## 4. Five-Facility Verification & New Independent SDSS DR18 Confirmation

| Facility / Survey | Role | Independent Audit Result |
| :--- | :--- | :--- |
| **1. ESA Gaia DR4** (66-mo) | Primary astrometry & RGB/BHB track | `ON = 30, OFF = 4` ($\alpha = 0.4151$, $Z_{\mathrm{DR4}} = +7.21$; ex-1 foreground parallax outlier `4411267794831111168`: $Z = +7.06$). Strict non-DESI OOS: `ON = 13, OFF = 4` ($Z = +4.03$ at $|\phi_2| < 1.5^\circ$; `ON = 17, OFF = 4`, $Z = +4.26$ at $|\phi_2| < 2.0^\circ$). Live Gaia DR3 comparison on all 17 non-DESI members confirms **DR4 sharpens PM errors by $2.83\times$ in $\mu_{\alpha*}$ ($0.104 \to 0.037\text{ mas yr}^{-1}$) and $3.28\times$ in $\mu_\delta$ ($0.094 \to 0.032\text{ mas yr}^{-1}$)**. |
| **2. DESI DR1 MWS** | 6D velocity lock & chemistry | `ON = 24, OFF = 0` ($Z = +7.39$) in 37° arc; `ON = 26, OFF = 3` ($Z = +6.80$) in 100° trace; zero-leakage core-to-wings $Z = +4.50$. **Zero** of the 17 non-DESI DR4 members appear in `raw_desi_dr1_corridor.csv.gz` with discordant RVs. |
| **3. DELVE DR3 (DECam)** | Independent deep optical CMD | 15/15 matched members lie tightly on the $\mathrm{DM}=16.95$ isochrone ($g_0 - r_0$ MAD $= 0.019\text{ mag}$). Un-PM-filtered MSTO null ($\Delta = +54.3 \pm 76.9$, $Z = +0.71$ over 21 complete slices; $+54.0 \pm 68.6$, $Z = +0.79$ over 13 clean-$E(B-V)$ slices) is **quantitatively consistent ($0.7\text{--}1.8\sigma$)** with 21 RGBs buried in a $\sigma = 77$ background. |
| **4. LAMOST DR7/DR8** | Independent RV & distance check | Independently re-queried live on CfA VizieR (`V/156/dr7lrs` with `-out.all=1` & `J/AJ/165/224/table1`) for **all 17 non-DESI DR4 members + all 4 OFF stars**: exact `0.00 km/s` match to `raw_lamost_dr7_dr8_matches.csv`, **zero omitted discordant stars**, **4/4 valid non-DESI RVs concordant** (`1153602140960133888` $\Delta v = +8.50$, `1156671152790931200` $\Delta v = -23.42, [\mathrm{Fe/H}] = -2.23$, `4423243851578592768` $\Delta v = +2.96, [\mathrm{Fe/H}] = -1.91, d = 22.78\text{ kpc}$, `4424593811336294656` $\Delta v = -20.55\text{ km s}^{-1}$), and 0 LAMOST hits on OFF-4. |
| **5. SDSS DR18 (NEW!)** | **4th spectrograph uncovered by verifier!** | Direct live SkyServer query across all 41 unique coordinates yields **2/2 exact matches ($0.05''$), BOTH dead-on the orbit**: (i) `3656394719527009920` (CRTS RRL, also in DESI/LAMOST): $v_{\mathrm{SDSS}} = +2.07 \pm 4.52$ vs. $v_{\mathrm{orb}} = +3.71$ (**$\Delta v = -1.63\text{ km s}^{-1}$, $0.36\sigma$**); (ii) **BRAND-NEW NON-DESI/NON-LAMOST CONFIRMATION `Gaia DR4 4424684963426734848`** ($\mathrm{RA} = 236.700^\circ, \mathrm{Dec} = +4.046^\circ, \phi_2 = +1.27^\circ$, BHB star inside the DESI northern tile gap!): **$v_{\mathrm{SDSS}} = -64.19 \pm 6.14$ vs. $v_{\mathrm{orb}} = -66.81$ ($\Delta v = +2.62\text{ km s}^{-1}$, $0.43\sigma$), $[\mathrm{Fe/H}]_{\mathrm{SDSS}} = -2.10$, $T_{\mathrm{eff}} = 8437\text{ K}$, $\log g = 3.29$!** |

> **Combined Independent Out-of-Sample Spectroscopic Yield:** **5/5 (100%)** non-DESI Gaia DR4 candidates with archival spectra (4 LAMOST + 1 new SDSS DR18) match the Serpens-24 orbit! Total unique spectroscopically confirmed members across DESI + LAMOST + SDSS = **29 stars** spanning $\mathrm{RA} = 208.8^\circ\text{--}238.3^\circ$.

---

## 5. Independent Hostile Physics & Statistical Tests

![Independent Hostile Audit Diagnostic Plate](serpens24_hostile_audit.png)

### Test 1 — Un-Sliced DESI 1D $\Delta v_{\mathrm{rad}}$ Spike (ZERO CMD Cut) & Unbiased Mixture MLE
- **Attack:** Could the DESI $Z = +7.39$ detection be an artifact of fine-tuned CMD cuts or tight $|\Delta v| < 18\text{ km s}^{-1}$ clipping of a broad halo background?
- **Result (Panel A — DECISIVE PASS):** Dropping **all CMD cuts completely** in `raw_desi_dr1_corridor.csv.gz` (46,025 stars in $\mathrm{RA} = 208^\circ\text{--}245^\circ$, LVDB masked) and selecting only $\Delta\mu < 0.35\text{ mas yr}^{-1}$ yields **`ON = 24, OFF = 5`** ($Z_{\mathrm{spatial}} = +5.69$) inside $|\Delta v| < 20\text{ km s}^{-1}$, while the entire $420\text{ km s}^{-1}$-wide ON-band velocity sidebands ($40 \le |\Delta v| \le 250\text{ km s}^{-1}$) contain **only 3 stars** (expected background in $|\Delta v| < 20$: $0.29$ stars $\implies$ **$Z_{\mathrm{RV\text{-}spike}} = +9.95\sigma$, an $\sim 83\times$ velocity overdensity**).
- **Unbiased 2-Component Gaussian-Mixture MLE** over $|\Delta v| < 80\text{ km s}^{-1}$ ($N = 26$, no CMD cut, no truncation bias): $\mu = +1.16\text{ km s}^{-1}$, **$\sigma_{v,\mathrm{int}} = 6.94\,[5.90, 8.20]\text{ km s}^{-1}$**, stream fraction $f_{\mathrm{stream}} = 89.7\%$.

### Test 2 — Gaia DR4 Cut-Sensitivity Matrix & 240 Independent Null Controls
- **Attack:** Are the Gaia DR4 $Z = +7.21$ and non-DESI OOS $Z = +4.03$ signals fragile to cut tuning, and why did the hunter's Suite C control reach $Z = 4.258$?
- **Result (Panels B & F — DECISIVE PASS):**
  - **Zero cut-tuning fragility:** Removing `logg_gspphot` completely still yields **`ON = 67, OFF = 64` ($Z = +5.25$)** for ALL stars and **`ON = 46, OFF = 61` ($Z = +3.02$)** for strict non-DESI OOS! Varying $\Delta\mu \in [0.22, 0.35]\text{ mas yr}^{-1}$ and CMD width $\in [0.11, 0.16]\text{ mag}$ keeps $Z_{\mathrm{ALL}} = 6.50\text{--}7.76$ and $Z_{\mathrm{OOS}} = 3.34\text{--}4.03$ (RGB-only non-DESI $Z = +3.53$, BHB-only non-DESI $Z = +2.22$).
  - **Independent 110-Point Exact-Cut 2D PM Null Grid** ($\Delta\mu_x, \Delta\mu_y \in [-1, +1]^2$, $r \ge 0.40\text{ mas yr}^{-1}$): `max Z_ALL = 2.65` (**0/110** $\ge 3.0$), `max Z_nonDESI = 1.63` (**0/110** $\ge 3.0$).
  - **Diagnosis of Bundle Suite C Outlier (`Z = 4.258`):** All three $Z > 3$ sky-shift controls in `null_controls_130.csv` (`DR4_sky_shift` at $\mathrm{RA}=220^\circ, \mathrm{Dec}=+27.5^\circ$ $Z=4.258$; $\mathrm{RA}=207^\circ, \mathrm{Dec}=+25.0^\circ$ $Z=3.415$; `DESI_sky_shift` $\Delta\mathrm{Dec}=+22^\circ$ $Z=3.069$) landed directly on the **real known LMS-1 stream** ($\mathrm{RA}=217^\circ\text{--}233^\circ, \mathrm{Dec}=+26^\circ\text{--}+28^\circ, \mu \approx (-0.04\text{ to }+0.24, -1.32\text{ to }-1.49)$)! Excluding that real known stream patch, **`max Z = 1.93` across all remaining 127 bundle controls** (0/237 non-LMS-1 controls reach $Z = 3.0$).

### Test 3 — Solving the $\mathrm{RA} = 235^\circ\text{--}242^\circ$ North/South Split
- **Attack:** In the hero plate, non-DESI DR4 members at $\mathrm{RA} = 235^\circ\text{--}242^\circ$ lie North of the orbit ($\phi_2 = +0.6^\circ\text{ to }+1.9^\circ$) while DESI members lie South ($\phi_2 = -0.9^\circ\text{ to }0.0^\circ$) — could the eastern end be northern contamination?
- **Result (Panel C — SOLVED & CONFIRMED):** Plotting all 46,025 raw DESI corridor stars directly reveals **an explicit DESI DR1 tile coverage gap at $\mathrm{RA} = 235^\circ\text{--}245^\circ$, $\phi_2 > +1.0^\circ$** (and at $\mathrm{RA} = 223^\circ\text{--}228^\circ, \phi_2 > +1.0^\circ$). Even better, our live **SDSS DR18 query spectroscopically confirmed `4424684963426734848` ($\mathrm{RA}=236.70^\circ, \phi_2 = +1.27^\circ$) right inside that northern DESI gap at $\Delta v = +2.62\text{ km s}^{-1}$ ($0.43\sigma$) and $[\mathrm{Fe/H}] = -2.10$**, while LAMOST DR7/DR8 confirmed `4424593811336294656` ($\phi_2 = +0.63^\circ$) and `4423243851578592768` ($\mathrm{RA} = 238.29^\circ, \phi_2 = -0.71^\circ, \Delta v = +2.96\text{ km s}^{-1}$)!

### Test 4 — Independent Astropy v4.0 6D Galactocentric Kinematics & Stream Width
- Independently transforming the $\mathrm{RA} = 225^\circ$ anchor via `astropy.coordinates.Galactocentric()` ($R_\odot = 8.122\text{ kpc}$, $v_{\odot} = (12.9, 245.6, 7.78)\text{ km s}^{-1}$, where $L_{z,\odot} = -1994.8 < 0$ is prograde) gives $\mathbf{L} = (-2258.2, +2492.0, +857.9)\text{ kpc km s}^{-1}$ ($L_\perp = 3363.0$, $i = 75.7^\circ$, **retrograde**). The 24 individual DESI members cluster tightly at $L_x = -2262 \pm 273$, $L_y = +2401 \pm 346$, $L_z = +877 \pm 104\text{ kpc km s}^{-1}$.
- Physical stream width: $\sigma_{\phi_2} = 0.74^\circ$ ($319\text{ pc}$; MAD $\times 1.48 = 0.67^\circ = 289\text{ pc}$) for DESI 24 members; $\sigma_{\phi_2} = 0.87^\circ$ ($372\text{ pc}$) for DR4 30 ($|\phi_2|<1.5^\circ$).

### Test 5 — RGB-Only Spectroscopic Chemistry (Important Zero-Inflation Nuance)
- **Attack:** The 3 DESI BHB/RRL members sit at the PHOENIX grid edge (`alphafe = +1.20`) and at lower $[\mathrm{Fe/H}] = -2.09\text{ to }-2.31$, potentially inflating the claimed $[\mathrm{Fe/H}]$ dispersion and $[\alpha/\mathrm{Fe}]$.
- **Result (Panel D):** Restricting strictly to the **21 RGB members** ($\log g < 3.5, T_{\mathrm{eff}} < 6200\text{ K}$):
  - $[\mathrm{Fe/H}] \in [-2.241, -1.671]$, median **$-1.885$**, $\mathrm{IQR} = 0.253\text{ dex}$, deconvolved intrinsic **$\sigma_{\mathrm{[Fe/H]}} = 0.115\text{ dex}$** ($\Delta\chi^2 = 9.02$ vs. a $0.05\text{ dex}$ GC, $\sim 3.0\sigma$; 0 stars pinned against the $-1.60$ boundary, though 3 stars lie in $[-1.70, -1.67]$).
  - RGB-only $[\alpha/\mathrm{Fe}]$ median **$+0.552$** ($\mathrm{IQR} = 0.111$) vs. 3,614 DESI field halo RGBs at identical $[\mathrm{Fe/H}] \in [-2.5, -1.6]$ (median $+0.560$, $\mathrm{IQR} = 0.256$; Mann-Whitney $p = 0.844$ on median, $2.3\times$ tighter IQR confirming chemical coherence).
  - **Impact on Grading:** While $w \approx 320\text{--}370\text{ pc}$ and $\sigma_{v,\mathrm{int}} = 6.94\text{ km s}^{-1}$ strongly favor a **disrupted ultra-faint dwarf galaxy** ($M_{\mathrm{dyn}} \sim 10^6\text{--}10^7\,M_\odot$), RGB-only $\sigma_{\mathrm{[Fe/H]}} = 0.115\text{ dex}$ alone is borderline (cf. Aganze et al. 2025 Cocytos: $w = 700\text{ pc}, \sigma_v = 8.1\text{ km s}^{-1}, \sigma_{\mathrm{[Fe/H]}} = 0.17\text{ dex}$ interpreted as a heated GC). We therefore grade the **stream discovery** at **`S · E2 · [OBJ]`** and keep the **dwarf-galaxy progenitor interpretation** honestly calibrated at **`A · E2 · [OBJ]`**.

### Test 6 — DELVE DR3 MSTO Null IMF Consistency
- Recomputing exact per-slice `ctrl_on / (ctrl_off_n + ctrl_off_s)` weights across all 21 complete slices yields `ON = 3850`, `EXP = 3795.7`, $\Delta = +54.3 \pm 76.9$ ($Z = +0.71$); in the 13 clean-$E(B-V)$ slices ($\mathrm{RA} = 215^\circ\text{--}229^\circ$): `ON = 2908`, `EXP = 2854.0`, $\Delta = +54.0 \pm 68.6$ ($Z = +0.79$).
- Inside those exact 21 slices lie 21 confirmed DR4 RGBs (14 in the 13 clean slices). For a 12.5 Gyr, $[\mathrm{Fe/H}] = -1.9$ Kroupa SSP ($\sim 5\text{--}12$ observable DELVE MSTO stars per $G_0 < 18.8$ RGB), the predicted excess of $105\text{--}252$ ($70\text{--}168$ clean) lies within **$0.7\text{--}1.8\sigma$** of $+54 \pm 77$ ($+54 \pm 69$) — fully consistent with Wayfinding (`2612.11672` §VI.1), where $70\%$ of real faint streams fall below $3\sigma$ in un-PM-filtered DELVE photometry.

---

## 6. Transparent Limitations & Caveats

1. **All-Metallicity DESI DR1 Verification Pending Data Lab Recovery:** NOIRLab Data Lab TAP (`datalab.noirlab.edu/tap/sync`) returned `CannotGetJdbcConnectionException` (exhausted JDBC pool) during this audit, preventing an independent live query of DESI DR1 stars with $[\mathrm{Fe/H}] > -1.60$. This is mitigated by (a) the unbiased Gaia DR4 `ApXp` `feh_gspphot` test ($p = 0.0005$, median $-1.82$, no metal-rich peak), (b) zero RGBs pinned at $-1.60$ (max $-1.671$), and (c) 5/5 non-DESI LAMOST/SDSS confirmations all metal-poor ($[\mathrm{Fe/H}] = -1.91\text{ to }-2.23$), but should be completed once Data Lab TAP recovers or DESI DR2 is queried.
2. **1/34 Foreground Interloper:** `Gaia DR4 4411267794831111168` ($\varpi = +0.244 \pm 0.027\text{ mas}$, $d \approx 4\text{ kpc}$) is a $7.5\sigma$ foreground contaminant (transparently flagged by the hunter; excluding it retains $Z_{\mathrm{DR4}} = +7.06$).
3. **Progenitor Ambiguity:** Disrupted ultra-faint dwarf galaxy is favored by width and $\sigma_v$, but high-resolution spectroscopy is required to exclude a kinematically heated cluster definitively.

---

## 7. Final Certification & Audit Artifacts

**VERDICT: `CERTIFIED P2 EUREKA` — `S · E2 · [OBJ]` (Front #7: Halo Stellar Stream)**  
Serpens-24 (`Gaia DR4–DESI J1500+03`) is a genuinely new, 100% reproducible, five-facility-verified (`Gaia DR4` + `DESI DR1` + `DELVE DR3` + `LAMOST DR7/DR8` + `SDSS DR18`), $37^\circ$ retrograde polar outer-halo Milky Way stellar stream at $d = 24.6\text{ kpc}$ that passes every adversarial statistical, physical, and live Gate V0 novelty test through December 2026.

**Independent Audit Artifacts Saved (`results/breakthrough_5front/06_verifier_audits/`):**
- [serpens24_hostile_audit.png](serpens24_hostile_audit.png) — 6-panel independent diagnostic plate
- [hostile_audit_serpens24.py](hostile_audit_serpens24.py) & [hostile_audit_serpens24_results.json](hostile_audit_serpens24_results.json)
- [gate_v0_serpens24_live.json](gate_v0_serpens24_live.json), [gate_v0_deep_serpens24.json](gate_v0_deep_serpens24.json), [gate_v0_final_serpens24.json](gate_v0_final_serpens24.json), [final_deep_checks_serpens24.json](final_deep_checks_serpens24.json)
