# Bell's inequality — interactive lab presentation

**Columbia University · Quantum Laboratory · December 7, 2026**  
Udaya Vijay Anand, Harmandeep, Sandra, Harriet, Michael

A 15-minute, 11-scene, keyboard-driven scientific presentation. No dependencies, installation, build step, CDN, analytics, or backend. Canvas draws perspective-projected 3D geometry; SVG and DOM render interactive charts. All visuals are schematics, not physical simulations of photon trajectories.

## Run offline
Clone or download this repository, then open `index.html` in a modern browser. Alternatively run `python3 -m http.server 8000` and open http://localhost:8000. Keep all three source files together. On a projector use fullscreen and the arrow keys.

| Key | Action |
| --- | --- |
| Left / Right, Page Up / Page Down | Previous / next scene |
| F | Fullscreen |
| N | Speaker notes (includes board prompts and source references) |
| O | Slide overview |
| P | Pause visual motion |
| Home / End | First / last slide |

## Before the demonstration
1. Confirm the group lineup with the instructor: five names were supplied, but the email requests groups of no more than four.
2. Enter the team's actual 16 raw integer coincidence counts on slide 10 ("Our data"). Use equal exposure times, not count rates. Verify angles and outcome ordering. Data are saved in browser-local storage; export JSON to keep a backup. Results do not automatically transfer to another browser/computer.
3. Enter the actual difficulties or observations from the lab in the same dialog; the limitations slide otherwise shows only possible issues documented in the manual.
4. Rehearse the 15-minute plan and ensure the lab display supports fullscreen.

## Scientific conventions
CHSH: S = E(0°,22.5°) + E(45°,22.5°) − E(0°,67.5°) + E(45°,67.5°). Each E is derived from four outcomes (++,+−,−+,−−); the minus setting rotates that analyzer by 90°. Independent Poisson count propagation uses variance(E)=4xy/(x+y)^3, where x is the sum of same outcomes and y is the sum of opposite outcomes. The ideal state Φ+ gives correlations (+1/√2,+1/√2,−1/√2,+1/√2) and S=2√2. The local bound is |S|≤2.

**No student measurements were provided.** The reference manual's Fig. 2.4 reports S=2.766 ±0.007, but its signed correlation terms do not match the displayed CHSH convention; that mode shows the reported magnitude only and is explicitly labeled manufacturer data. The acquisition scan is an ideal rounded simulation. These are not results from this team. The teaching experiment does not constitute a loophole-free Bell test.

## Sources
- Supplied `BellsInequality.pdf`, lecture slides 3–17: EPR, spin model, Bell inequality, polarization, apparatus.
- Supplied `quED_manual.pdf`, qutools quED Manual V2.0, 19 October 2021: §§1.2.1, 1.4.5, 1.5, 2.1; Fig. 2.4 (printed p. 30).

The source PDFs are not redistributed. 
