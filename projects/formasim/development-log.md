# FormaSim — portfolio collection (draft)

Status: in development. Collection for later review; not a finished case study.

## Project purpose
Offline, open-source desktop engineering simulation for practical mechanical design: import CAD, define loads and constraints, inspect stress and deformation, reduce weight through topology optimization, and eventually optimize FDM printing settings.

## Development record — December 2026
- Architecture decision: Python orchestration with compiled numerical and geometry libraries; avoid rewriting established solvers in Rust without profiling. Stack proposed: PySide6, PyVista/VTK, Gmsh/OpenCASCADE, CalculiX.
- Initial prototype reported by Codex: STEP/STP/STL import, material presets, face-based loads and constraints, quadratic tetrahedral meshing and structural solver. STL solving was initially unfinished.
- Initial validation reported by Codex (not independently reproduced): 18 tests passed; axial extension error <0.001%, refined cantilever 0.013%, pure bending 0.52%, torsion 1.69%, perforated plate remote stress 0.025%. These are benchmark-specific, not physical accuracy guarantees.
- User tested the Windows interface and identified adjacent-face meshing errors, stale/duplicate loads, confusing force visualization, restrictive mesh sizes and unintended mouse-wheel changes.
- Design iteration: neutral charcoal/black UI, red force arrows, normal-to-face direction, XYZ inputs and sliders, circular and rectangular load patches, explicit Add/Edit/Done/Cancel workflow.
- Numerical design decision: automatic adaptive mesh refinement and convergence by default; optional empty advanced overrides. Distinguish numerical convergence from physical accuracy.
- User tested topology optimization and found jagged output and fragile-looking thin connections. Next iteration should address iterative optimization, filtering, minimum feature size, smooth reconstruction and independent final validation. Exact cause not verified.
- Planned structural risk mode: material-limit-based coloring beside stress distribution, numbered hotspot markers and actionable recommendations; no automatic CAD reinforcement.
- Planned FDM workspace: virtual 400 x 400 mm bed, place face on bed, XYZ rotation, wall loops, infill patterns/density, material, explicit geometry and homogenized analysis; recommend best tested overall and flat-face orientations and print configurations.
- Future: print-aware topology with unrestricted, minimize supports and no additional supports modes; sliced 3MF/G-code reconstruction; assembly analysis and advanced analyses.

## Evidence to collect
- Actual application screenshots at each milestone, with date/version and description.
- Before/after UI screenshots and topology examples, including failed iterations.
- CAD input example and boundary-condition setup; mesh convergence history.
- Benchmark output, test logs, comparison tables and commit links.
- FDM geometry cross-sections and orientation/configuration comparisons when implemented.
- Architecture diagrams and rationale for engineering trade-offs.
- Source code links and selected snippets once accessible and approved for portfolio use.

No actual application screenshots or source files were available in this collection session. Do not substitute conceptual mockups for real results. Separate reported, personally tested, independently validated and planned features. Review rights and confidentiality before adding evidence to this public repository.
