# Gas foil bearing two-frequency harmonic balance data

Numerical data accompanying **Efficient Two-Frequency Harmonic Balance Analysis for Gas Foil Bearing-Supported Rotors: Quasi-Periodic Whirl Branches and Supercritical/Subcritical Onset**.

Authors are Bo Liu, Akira Heya, Riko Ogawara and Tsuyoshi Inoue, Nagoya University.

This data deposit contains the numerical coordinates of plotted curves and markers for Figures 3–11, numerical summaries, and the values reported in Tables 1–3. Figures 1 and 2 are schematics. Curve data were extracted from the archived plotting inputs and saved numerical results.

## Plot coordinates

Each directory from `data/figure03/` to `data/figure11/` contains CSV coordinates and a `series.json` index. The complete file listing is [data/plot_series_index.csv](data/plot_series_index.csv).

CSV columns `x` and `y` are the horizontal and vertical coordinates shown on the corresponding axes. Consult the axis labels in `series.json` for the physical quantities and units. For an orbit panel, the horizontal coordinate can be rotor displacement y and the vertical coordinate rotor displacement x. Line-segment files use `segment, point, x, y` and include spectral bars where applicable.

The indexes identify each series by its plotted color, line style and marker. Labels beginning with `_child` are automatic plotting labels. They can be identified using the style and axis information. Axis numbers follow the stored plotting axes, including auxiliary frequency axes. Reference points, nominal-clearance curves and plotted literature comparisons are included where present. Shaded backgrounds and lettering are graphical annotations.

| Figure | CSV series files |
|---|---:|
| [3](data/figure03/) | 10 |
| [4](data/figure04/) | 30 |
| [5](data/figure05/) | 3 |
| [6](data/figure06/) | 25 |
| [7](data/figure07/) | 18 |
| [8](data/figure08/) | 16 |
| [9](data/figure09/) | 12 |
| [10](data/figure10/) | 25 |
| [11](data/figure11/) | 9 |

## Numerical summaries and tables

| File | Contents |
|---|---|
| [data/figure03.json](data/figure03.json) | Synchronous response and Floquet onset |
| [data/figure04.json](data/figure04.json) | Bifurcation diagrams and branch endpoints |
| [data/figure05.json](data/figure05.json) | Response to a finite displacement inside the bistable interval |
| [data/figure06.json](data/figure06.json) | Torus and transient comparison, including spectral components |
| [data/figure07.json](data/figure07.json) | L/D = 1 comparison with Zhou et al. |
| [data/figure08.json](data/figure08.json) | L/D = 2 locked whirl and quasi-periodic whip comparison |
| [data/figure09.json](data/figure09.json) | Experimental transition speeds and computed speed-ramp responses |
| [data/figure10.json](data/figure10.json) | Load-scan onset speeds, fold speeds and branch summaries |
| [data/figure11.json](data/figure11.json) | Boundary between onset types and load-scan coordinates |
| data/table01_parameters.csv | Baseline physical parameters and numerical settings |
| data/table02a_fixed_speed.csv | Harmonic-order convergence at fixed shaft speed |
| data/table02b_fixed_amplitude.csv | Harmonic-order convergence at fixed whirl amplitude |
| data/table03_parameter_effects.csv | Reported effects of mass, foil stiffness and clearance |
| data/table03_unrounded.json | Unrounded onset, fold and orbit quantities for Table 3 |

## Reading the data

JSON files can be opened with a text editor or a standard JSON reader. CSV files use UTF-8 encoding and can be imported into spreadsheet software. Scientific notation in the CSV tables uses forms such as `10^(-7)`. Empty cells in section rows belong to the table layout. JSON `null` denotes an unavailable or inapplicable quantity, according to its field and case.

Field names retain the names used in the archived figure exports. A top-level `fig4` or `fig3` label can reflect an earlier internal figure number. The filenames and index above use the current manuscript numbering. Internal absolute paths and references to unavailable local result files have been removed.

## Quantities and units

- `rpm` denotes shaft speed in revolutions per minute, and `hz` denotes frequency in hertz.
- `um` denotes micrometres. Orbit RMS is measured about the mean rotor position.
- Rotor mass and load are stated per bearing. Unbalance values use g·mm unless a field specifies another unit.
- The whirl ratio is whirl frequency divided by shaft frequency.
- Bearing number and eccentricity are dimensionless. Eccentricity is normalized by nominal radial clearance.
- Positive branch curvature denotes supercritical onset, and negative curvature denotes subcritical onset under the convention used in the manuscript.

Table 3 lists rounded speeds. Bistable interval widths are calculated from the unrounded onset and fold speeds. `Film limit` indicates that continuation reached the film-thickness limit before the requested quantity was obtained. It is distinct from a zero value.

## Literature comparisons

Comparison values attributed to Zhou et al. originate from *Nonlinear dynamic analysis of supercritical and subcritical Hopf bifurcations in gas foil bearing-rotor systems*, https://doi.org/10.1007/s11071-021-06234-4. Experimental transition speeds originate from Bonello and Bin Hassan, *An experimental and theoretical analysis of a foil-air bearing rotor system*, https://doi.org/10.1016/j.jsv.2017.10.036, and the doctoral thesis of M.F. Bin Hassan (2017). Values read from published plots are subject to the resolution of those plots. The original papers remain the authoritative sources for the literature results.

## Version history

Initial deposit prepared on 28 November 2026 from the figure exports and tables accompanying the submission manuscript. Subsequent corrections and additions are recorded in GitHub commits.

On 28 November 2026, the deposit was expanded with per-series CSV plot coordinates. File integrity can be checked with `SHA256SUMS.txt`.
