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

At the initial collection session, no actual application screenshots or source files were available. Two actual application screenshots have since been published in the gallery; local source and new solver logs have not yet been reviewed. Do not substitute conceptual mockups for real results. Separate reported, personally tested, independently validated and planned features. Review rights and confidentiality before adding evidence to this public repository.


---

# Latest development record — December 15–16, 2026

The decisions below supersede conflicting earlier proposals. They are based on project discussions and user testing, not an independent inspection of the current local source.

## December 15–16, 2026 — Evidence and user testing

**Status:** Observed in screenshots / user-reported

The user supplied two real stress visualization screenshots, now in the project gallery. One shows four applied force labels (500 N and 1,000 N on each upper arm), numbered region markers and a displayed von Mises range of 0–53.8 MPa. The other shows a ribbed bracket with a 10,000 N load label and a displayed range of 0–17.6 MPa. These establish visualization progress, not solver accuracy, peak stresses or failure loads.

FDM testing of a relatively simple part at three outer walls, 25% rectilinear infill produced 1,680,144 occupied cells and 1,240,218 merged bricks against a 40,000-brick budget (31.0 times the limit). The alternative fast baseline requested separate fixed and loaded faces. The user also reported that overall and orientation optimization fail because analysis exceeds its budget. Exact code-level causes have not been verified.

Other reported usability issues: the Return to FDM button is hard to find; loads and constraints are buried in text; prerequisites are unclear; optimization and topology comparison present too many competing numbers; and some topology surfaces remain unexpectedly flat. Preserve these as regression targets, not evidence of a confirmed diagnosis.

## Architecture decision — Separate workspaces, shared numerical infrastructure

**Status:** Agreed design; implementation pending verification

Keep conventional Structural Analysis, Topology Optimization and FDM Printing as distinct interfaces. Share CAD import, geometry, meshing, solver and boundary-condition infrastructure. FDM-specific stress, deformation, risk and optimization remain in FDM. An optional Switch to FDM action transfers the original geometry and applicable conditions. An earlier proposal to send prepared printed parts back to conventional analysis was superseded.

Python orchestrates compiled tools: PySide6 for the desktop interface, PyVista/VTK for visualization, Gmsh/OpenCASCADE for CAD and meshing, and CalculiX for structural FEM (reported/proposed stack; exact current integration not independently inspected). Reuse mature numerical engines instead of rewriting them without profiling.

One primary analysis action replaces Fast/Detailed selectors. Internally choose the appropriate validated representation and refine automatically. Keep actual model assumptions visible in optional technical details. Preserve original CAD, independent workspace state, physical load regions and result invalidation after relevant changes.

## Numerical design — Multiscale printed-part mechanics

**Status:** Agreed architecture; implementation and validation pending

FDM differs from a conventional solid in both material anisotropy (extrusion and interlayer directions) and porosity (walls, shells and internal voids). A scalar modulus multiplied by infill fraction cannot represent these effects reliably.

Use a hybrid shell–core representation: explicit perimeter walls and solid top/bottom layers with directional printed-material properties; a homogenized porous core with pattern- and density-dependent stiffness. Where practical, align local wall material axes to the perimeter extrusion direction. The separate regions retain material distribution about the neutral axis, important in bending.

Support orthotropic elasticity with Ex, Ey, Ez, Gxy, Gxz, Gyz and three independent Poisson ratios; enforce reciprocal consistency and positive-definite stiffness. Use a more general tensor when symmetry assumptions are not justified. Rotate local material axes relative to the physical loads when print orientation changes.

Use representative volume element (RVE) homogenization with six independent macroscopic strain cases (three normal and three shear), appropriate periodic or validated boundary conditions and volume-averaged stresses to determine effective stiffness. Cache by material, pattern, density, extrusion width, layer height, bonding and orientation as applicable. Validate against explicit cells and published measurements. Stiffness does not establish strength.

Separate manufacturing, preview and analysis resolutions. Estimate elements, degrees of freedom and memory before solving; use local explicit refinement or submodels where scale separation is insufficient, such as regions with only a few infill cells. Do not silently change physical print settings or disable safeguards. If reliability cannot be established, report the limitation.

Retain the mini-slicer concept: 400 × 400 mm bed, face placement, XYZ rotation, section/layer inspection, modeled volume, estimated mass and achieved infill fraction. Default: PLA, three walls, 25% infill, 0.42 mm extrusion width, 0.2 mm layers, four top/bottom layers. Evaluate rectilinear, grid, gyroid, honeycomb and cubic (triangular if supported); no universal strongest pattern.

## Material database and failure assessment

**Status:** Research and implementation planned

Construct a local offline library from published experimental data, manufacturer datasheets and validated numerical characterization. Prioritize PLA and PETG, then ABS, ASA, PA, PC, TPU and carbon-fiber-filled grades where reliable data exists. Record grade, orientation, printing parameters, test conditions, uncertainties and source provenance; distinguish measured, calculated and estimated properties. Do not invent missing constants or combine incompatible datasets as if exact.

Use directional tensile, compressive and shear limits in material coordinates. Initial proposed criterion: maximum ratio of each normal/shear stress component to its applicable directional limit (FI); for a supported proportional linear load case, estimated material-limit multiplier = 1/FI. Separate allowable service load at target safety factor from material-limit estimate. Von Mises alone is insufficient for anisotropic FDM failure assessment.

Report unsupported strength quantities as unavailable, rather than inferring them from elastic stiffness. Consider calibrated Tsai–Hill or Tsai–Wu only when coefficients and evidence justify them. Distinguish interlayer tension, wall stress, core shear and deformation; buckling, fatigue, creep and fracture require appropriate additional analysis.

Physical coupon testing is deferred until the software is mature. Published experimental results are the initial data source; future tensile, shear, compression and bending tests will provide independent validation, not a prerequisite for development.

## Optimization — Strength per unit mass

**Status:** Agreed objective; existing operations reported failing

Optimize Overall should automatically establish the baseline, evaluate feasible combinations of wall count, infill density and all sufficiently characterized supported patterns, and recommend the highest estimated load-capacity-to-mass ratio among tested feasible candidates. The previous default Pareto knee recommendation is superseded; keep it as a secondary option alongside maximum strength and lightest acceptable configuration.

Preserve required service loads, minimum safety margin and applicable displacement limits. For multiple forces use a consistent proportional load-case multiplier rather than an arbitrary scalar sum. If no candidate qualifies, state this. Do not present estimated limit loads as measured breaking loads.

Screen candidates with the validated automatic model, cache reusable characterization and refine/independently validate promising finalists as feasible. Report actual search coverage and unsupported patterns; do not claim a global optimum. Orientation search has separate arbitrary-orientation and flat-face modes and must transform material axes without moving physical load locations.

Primary output: one recommended configuration, wall count, density, pattern, mass, estimated capacity, safety factor and efficiency change relative to baseline. Apply only on user request. Pareto frontier and detailed candidates remain accessible through a small graph icon rather than dominating the results panel.

## Topology optimization — Algorithm and geometry quality

**Status:** Observed symptoms; improvement plan

Investigate whether unexpectedly flat surfaces arise from excessive passive-solid masks, and whether jagged geometry or thin connections arise from filtering, sensitivity updates or reconstruction. These are hypotheses, not confirmed defects.

Benchmark against established SIMP/BESO implementations. In density-based SIMP, element stiffness interpolates with density; minimize compliance Fᵀu subject to volume constraints and repeatedly solve/update the load paths. Use consistent sensitivities, density/sensitivity filtering, projection, minimum feature size, mesh-dependency controls and convergence. Compliance minimization is not proof of failure strength.

Replace mandatory broad interface confirmation with minimal physical protection of required load and mounting regions. Provide optional cylindrical hole preservation (selected/all detected holes and adequate surrounding material) and manual protected/forbidden regions. Avoid preserving arbitrary full faces or exterior skins; retain sufficient material for physically meaningful load transfer.

Reconstruct smooth, watertight geometry from the density field using suitable isosurface extraction, controlled smoothing and repair. Check connectivity, thickness, self-intersections, volume and design domain. Independently remesh and analyze the actual reconstructed shape.

Redesign comparison around synchronized original/optimized geometry and four prominent metrics: weight reduction, estimated load capacity retained, strength-to-weight improvement and safety factor. Show stiffness/displacement instead when failure strength is unavailable. Keep compliance, stresses, mesh statistics and convergence in expandable technical details. Validation status must be explicit.

## Reference implementations and research direction

**Status:** Candidates for investigation, not claimed dependencies

Strecs3D / StrecsFEM: investigate its documented CalculiX FEM integration, stress-field processing, regional infill assignment and slicer export. Distinguish stress-driven infill assignment from a validated structural simulation of the resulting print. Adaptive infill and regional 3MF export are future options, not immediate priorities.

CalculiX BESO: investigate compatibility with the existing solver and evolutionary optimization. FEniTop: study density filtering, scalable solves and geometry processing. Top3d and DTU TopOpt: reference SIMP, sensitivities and filtering. TOP3D_XL: investigate matrix-free large-scale methods. Verify current repository locations, licenses, benchmark results and integration suitability before incorporating source code.

Research priorities include directional FDM coupon data, RVE homogenization and pattern-specific effective properties. The application should remain offline after installation. Maintain source URLs/DOIs and data provenance; no literature values are presented here as validated FormaSim material constants.

- [Strecs3D](https://github.com/tomohiron907/Strecs3D)
- [CalculiX BESO](https://github.com/calculix/beso)
- [FEniTop (candidate repository)](https://github.com/missionlab/fenitop)
- [Top3d](https://github.com/kliu99/Top3d)
- [DTU TopOpt](https://www.topopt.mek.dtu.dk/apps-and-software/efficient-topology-optimization-in-matlab)
- [TOP3D_XL](https://github.com/PSLer/TOP3D_XL)

## Usability and workflow decisions

**Status:** Requested improvements; implementation pending verification

Design principle: simple by default, technically rigorous underneath, details on demand. Keep the neutral charcoal interface. Use recognizable icons, tooltips and accessibility labels for universal New/Open/Save/Import/Export/Undo/Redo/Settings actions; retain text for domain-specific Run Analysis and Optimize actions.

Show a dedicated persistent Loads & Constraints panel across workspaces, with magnitudes, directions, regions, edit/delete/enable controls and model highlighting. Preserve explicit Add/Select/Preview/Done/Cancel editing; prevent accidental geometry selection and scroll-wheel parameter changes. Place Done — Return to FDM immediately below the boundary-condition controls.

Use state-driven availability: grey out unavailable actions and explain missing prerequisites on hover. Show a clear next action. Automatically perform valid prerequisite calculations rather than requiring ambiguous separate steps.

Preserve smooth stress visualization, adaptive percentile default color ranges, full/custom limits, separate numerical maxima and numbered clickable structural-risk markers. Distinguish clipped ranges from physical limits and provide appropriate material-specific risk assessment.

## Development roadmap and evidence policy

**Status:** Prioritized plan

P0: reproduce the FDM budget and baseline boundary-condition failures; repair mapping; establish automatic resource-aware anisotropic shell–core analysis and research-based material/failure characterization. P1: improve FDM navigation and visible loads; minimal topology protection, benchmark algorithms, reconstruct and validate geometry; simplify topology comparison and toolbar. P2: repair orientation and overall optimization, evaluate supported patterns and provide one clear recommendation with optional graph.

Future: independent physical specimen validation, adaptive infill, regional 3MF export, manufacturing-aware topology (unrestricted, minimize supports, no additional supports relative to existing geometry).

Maintain regression tests, numerical benchmark logs, Windows application test evidence, actual screenshots, code/algorithm summaries, source provenance, failed iterations and before/after comparisons. Checkpoint development in PROGRESS.md and preserve existing branches. Neither the latest local implementation nor new numerical results have been independently reviewed in this portfolio update.


## Additional pre-update topology regression — December 16, 2026

Pre-update topology regression — December 16, 2026: user supplied screenshots from the build before the latest development prompt. Alternative 2 (target 30%) is marked 'Unvalidated alternative'; original mass 11,475 g; 'Unsuccessful · Thickness unchecked · sampling budget exceeded.' Export selected STL and Next appear disabled. The displayed geometry retains extensive flat surfaces with a narrow elongated opening. Achieved mass reduction and structural performance are not established. Potential causes (not verified): excessive passive-solid masks, density optimization/reconstruction issues, and inefficient thickness sampling. Add a regression case: profile the thickness checker, investigate spatial acceleration (BVH/AABB trees or distance-field queries) and adaptive sampling with conservative uncertainty handling, retain minimum-thickness requirements and independent remeshing/validation, and report incomplete checks explicitly. Do not bypass validation merely to enable export. Retest after the latest architecture changes. Screenshots supplied in chat; image files not yet uploaded to the public repository.


User clarification: the topology optimization run stopped without producing any of the requested alternatives, not only the 30% target shown in the screenshot. Treat this as a batch-level failure, with the exact failure stage for other targets not yet established. Regression requirements: record per-target solver, reconstruction and thickness-validation status; isolate candidate-specific failures so remaining targets can continue when safe; retain successful validated alternatives, report shared fatal errors clearly, and never bypass export validation. Retest all requested targets after the update.


## Further mesh and FDM density regressions

Additional user testing — conventional structural mesh rejected: 43,781 generated elements against a 30,000-element budget. The mesh was rejected before simulation; the CAD was visible. Proposed regression: resource-aware preflight, automatic coarsening/retry and local refinement, preserving boundary regions and convergence requirements; do not merely raise limits or imply accuracy when convergence fails.

FDM follow-up screenshot: baseline fails for Automatic and Screen Rectilinear, three walls / 25% infill, with 'Core density mismatch exceeds 5 percentage points. Use detailed mode.' Actual measured density is not displayed. The interface now visibly includes Run Analysis, Technical details, a loads list and PolyLite PLA printed E XY/Z 3426.9/3064.9 MPa with estimated Poisson ratio and shear, small-strain screening only; these are displayed values, not independently verified material properties. Investigate core-volume denominator, clipping, extrusion spacing/width, wall overlap, discretization and RVE versus finite-part density distinctions. Report target and achieved densities, distinguish geometric deviation from numerical error, refine/retry appropriately and preserve physical settings and safeguards. Remove stale instructions to manually select detailed mode; automatic analysis should select validated representation or explain why it cannot proceed. Both failures remain unresolved; screenshots supplied in chat but not uploaded to repository.


## FDM force-center preservation regression

Further FDM user testing: a simple rounded plate with three holes, fixed entire face F10 and circular 100 N load on F2, failed both Automatic and Screen Rectilinear three-wall/25% baselines with 'Unable to preserve the force center. Refine print geometry.' No valid baseline established. Investigate CAD-to-FDM boundary mapping, patch clipping, supported surface coverage, discretization and force distribution. Preserve resultant force and moment about a common reference through consistent surface traction integration or validated equivalent nodal loads; locally refine and retry where appropriate. Do not bypass conservation checks or silently relocate loads. If the physical patch cannot be represented, report actionable geometry/coverage details. Exact cause unverified; screenshot provided in chat, not uploaded to public repository.


## Proposed moments and cylindrical boundary conditions

New boundary-condition design proposal: add Moment/Torque (N·m or N·mm), applied to a selected face/patch via validated distributed coupling or equivalent nodal forces preserving zero resultant force and the specified moment. Auto-detect cylindrical CAD surface axis, radius and extent; support ordinary fixed/force selection of cylindrical faces, idealized cylindrical support with independent radial, tangential and axial displacement constraints, and bearing load (compression-only radial pressure over the loaded arc, normalized to the requested transverse resultant). Distinguish fully fixed hole, idealized radial support, pin/hinge and bolt clamp; a cylindrical support is not automatically a physically realistic screw or contact model. Axial bolt loads should act through appropriate seat/head interface or validated connector; bolt preload, friction, clearance and explicit contact are future extensions. Keep shared Add/Edit/Done workflow across structural, topology and FDM; preserve physical selections through remeshing, check force/moment conservation and rigid-body modes, and protect only essential load-transfer regions in topology. Validate with torsion shaft, pure bending, pin-loaded plate and cylindrical support benchmarks. Prioritize existing numerical regressions first. References: CalculiX distributing coupling https://www.feacluster.com/CalculiX/ccx_2.18/doc/ccx/node254.html ; FEBio bearing load https://febiosoftware.github.io/febio-docs/features/features/solid_load_bearing_load/ . Proposed, not yet implemented or verified.


## Hardware-aware resource budgets and larger STEP regression

Additional user testing: somewhat larger STEP models immediately report out-of-memory failures despite the user's 32 GB RAM desktop (Ryzen 7 7800X3D, RX 7800 XT). It is not established whether this is an actual allocation failure or an artificial preflight cap. New resource-management requirement: replace arbitrary fixed element/brick/sample limits with hardware-aware budgets based on currently available RAM, solver degrees of freedom, matrix fill-in and measured peak memory including child processes. Allow larger legitimate computations and long runtimes, with a configurable high-memory option, OS reserve, cancellation, progress, conservative preflight and monitored hard safety limits. For a 32 GB machine, 24 GB nominal and up to 28 GB extended are illustrative upper caps, not guaranteed safe allocations; runtime available memory and other processes take precedence. Do not count GPU VRAM unless the solver actually supports it. Profile import, geometry/voxel generation, meshing, assembly, factorization, reconstruction and validation separately; avoid full dense arrays and duplicate geometry, use sparse/chunked structures and adaptive refinement, and distinguish actual memory exhaustion from configured cap, numerical failure or stalled worker. Preserve geometry, physical print settings and convergence criteria; if resources truly insufficient, report limitations without claiming a validated result. Apply across structural, topology and FDM; add larger STEP regression tests and record actual peak memory. Proposed, unresolved.


## Topology automatic objectives and thin-wall regressions

Latest user testing: a thin-walled enclosure FDM analysis reports 3,888,017 occupied cells and exactly 3,888,017 bricks after merging, budget 255,429 (15.2× over budget); periodic analysis message mentions wider core and Rectilinear/Grid support. The topology enclosure alternative at target 30% is unvalidated, displayed mass 132.7 g, with 'Feature 5 mm · eroded core splits or disappears.' User reports the 30–70% topology range failed for this case. Investigate baseline wall thickness versus imposed minimum feature size before optimization; thin shell regions may need shell-aware meshing and appropriate shell topology/design-domain representation rather than global 3D erosion. Do not silently lower user-specified manufacturing limits. For the reinforced bracket, the comparison displays 11,470 g (rounded) to 8,548 g, 25.5% removal, estimated stiffness retained 72.7%, unavailable capacity comparison, three meshes with max change 1.15%, repeated capped hotspot/possible singularity, poor element quality and unvalidated alternative; removal reduced to retain sampled member core. User reports most targets in 30–70% range do not exceed 30% achieved removal. Jagged corners and surfaces remain. New requirement: default automatic multiobjective topology search rather than mandatory 30–70% target sweep. Offer Lightest (minimize mass subject to service constraints), Stiffest (minimize compliance under meaningful user mass/removal constraint), and Best Overall (balanced mass/stiffness Pareto knee or transparent normalized tradeoff). Retain optional custom target/range in advanced settings. Use achieved mass and validated stiffness/deflection on identical loads and supports, distinguish stiffness from strength and exclude unvalidated candidates from recommendations. Show one recommended result and optional Pareto plot, indicate infeasible targets and search coverage. For same load case, relative global stiffness can be expressed as C_original/C_candidate; bracket reported efficiency 0.727/0.745 ≈ 0.976 of original, if metric is compliance-based, not strength. Smooth actual geometry using filtered/projected density field, interpolated isosurface/implicit reconstruction and constrained smoothing; preserve interfaces and design domain, check volume, thickness, mesh quality, connectivity and independently remesh/reanalyze. Investigate why merging yields no reduction and use shell/core or shell FE representation for thin enclosure where justified. Reference minimum-length-scale and smooth-boundary techniques: https://link.springer.com/article/10.1007/s00158-017-1883-1 and https://www.sciencedirect.com/science/article/pii/S0045782521002760 . Observations and requested changes, not confirmed root causes or implemented fixes. Screenshots supplied in chat, not uploaded to public repository.


## Further FDM representation failures

Further FDM user testing: two additional components failed without an accepted analysis. First, a bracket with tall cylindrical feature: 7,248,078 occupied cells, 7,246,478 merged bricks, budget 241,065 (30.06× over budget; merging reduces count by only 0.022%). Second, a ribbed upright bracket: 1,239,679 occupied cells, 735,603 merged bricks, budget 243,401 (3.02× over budget; 40.66% reduction by merging). Both display the periodic-analysis caveat concerning wider cores and supported Rectilinear/Grid patterns; geometry unchanged. These observations indicate ineffective merging for some geometries and persistent dependence on expensive explicit discretization, but exact code-level causes are unverified. Prioritize a geometry-aware, validated multiscale shell/continuum and homogenized-core representation before full-component voxelization; preflight geometry generation itself, detect thin regions, use local explicit refinement and validate shell/solid coupling, load transfer, convergence and material orientation. Preserve physical settings and safety limits. Add both cases to regression coverage; actual peak memory and exact print configurations not established by screenshots. Images supplied in chat, not yet in public repository.


## FDM layer visualization and persistent engineering metrics

December 17, 2026 — FDM visualization, optimization coverage and live metrics (user requests; implementation unverified). Preserve visible force/moment arrows, load magnitudes and fixed-support markers after Run Analysis and while comparing candidates, with independent viewport overlay toggles. Display actual generated print-layer contours in print coordinates (derived from layer height and geometry, not decorative stripes), plus build direction and optional cross-section/infill preview. Provide a default directional structural-risk view where supported, a conventional macroscopic stress view, and optional layer-normal tensile stress and interlayer shear views in material coordinates. Homogenized continuum stress can legitimately look smooth: it is volume-averaged, not individual extrusion stress. Never manufacture layerwise stress stripes or imply resolved debonding; show genuine local variations only for validated explicit local/submodel or stress-localization results, identify scales and assumptions, and mark missing directional strength data as unavailable. Reference: RVE study https://doi.org/10.1177/14644207251392380 and multiscale material modeling https://link.springer.com/article/10.1007/s43939-026-00769-2 . Overall Optimization must consider every supported and mechanically characterized infill pattern, not only Rectilinear/Grid; track evaluated, failed and unsupported patterns explicitly and avoid unverified generic strength rankings. Keep the best feasible estimated capacity/mass objective, with stiffness-only alternatives clearly distinguished. Add a persistent compact top/viewport metric strip displaying estimated mass (g or kg), effective structural stiffness for the specified load case (e.g. N/mm for a meaningful single force/displacement pair; otherwise compliance Fᵀu and relative stiffness Cbaseline/Ccandidate), and comparison to original baseline. Mass can update from valid geometry as settings change; stiffness updates only after a completed valid solve; mark stale/pending values and distinguish current settings, best validated candidate and original. During optimization show latest completed candidate or best-so-far metrics with clear status, no invented interpolations. Reduce persistent prose aggressively throughout the interface; use concise labels, icons with accessible names, hover tooltips after about 1–2 s and keyboard-accessible explanations. Keep important warnings, validation status, units, prerequisites and actionable failures visible without hover; move secondary technical explanations and graphs to optional panels. Preserve results-summary boxes. Proposed changes, not verified in current local build.


## Experimental verification and validation milestone

December 17, 2026 — Verification and physical validation milestone. User reports topology output still jagged/unfinished; prioritize actual smooth geometry reconstruction and independent remesh/validation, not shading. After implementing preceding FDM overlays, all-pattern evaluation, compact persistent mass/stiffness metrics and UI simplification, run automated verification and independent experimental validation. Candidate published sources: https://www.mdpi.com/2076-3417/13/24/13218 (2023 aerospace bracket: original and level-set/density-based optimized PLA specimens, 50% triangular infill, 0.2 mm layers, 1.5 kN load, reported masses 59 to 48 g, mean displacements 1.45/1.47/1.56 mm respectively; exact geometry/fixture/print inputs must be verified before reproduction); https://www.mdpi.com/2073-4360/18/23/3004 and https://www.mdpi.com/article/10.3390/polym18233004/s1 (160 main PLA tensile specimens across 16 infill patterns, downloadable experimental workbook); https://www.mdpi.com/2673-3161/6/1/17 and https://link.springer.com/article/10.1186/s44147-023-00273-x (candidate tensile/compression/bending or infill density studies). Distinguish analytical/code verification, numerical convergence, independent solver comparison and physical validation. Freeze material calibration separately from held-out validation; no fitting to target results. Record source, licenses, geometry, exact print settings, fixtures, load, measured curves and uncertainty, assumptions, reproducibility and error per metric. Compare elastic slopes, displacement, mass, strain field where available and failure initiation only within model capabilities; do not equate linear failure-index estimate with measured breaking force. Run analytical tension/bending/torsion/hole and topology benchmark cases plus regressions, mesh convergence and independent final geometry validation; report failed and unavailable cases, runtime and memory. Aim for approximately 5% error on well-defined elastic benchmarks, not a universal physical accuracy claim; characterize experimental scatter and report actual errors, with no invented validation. Preserve reproducible scripts, input files, raw references, CSV/plots and reports in portfolio evidence, respecting source licenses. These are planned tests, not executed results.


Scope clarification — December 17, 2026: the immediate engineering verification and published experimental validation milestone is for FDM only. Complete the requested FDM visualization, all-pattern optimization and compact metrics/UI changes, then verify FDM elasticity, anisotropy, shell–core/RVE representation, mass, boundary mapping and optimization against reproducible analytical, explicit-model and held-out physical printed-part experiments. Ordinary topology reconstruction remains an unresolved backlog item and is not part of this immediate validation session. Printed brackets from topology studies may serve solely as fixed-geometry FDM experimental benchmarks if sufficiently documented; no topology optimization implementation or validation is requested now.


## Experimental benchmark CAD source search

Experimental benchmark source search — December 17, 2026. The 2023 aerospace bracket study (https://doi.org/10.3390/app132413218) documents overall dimensions 107.8 × 50 × 67.3 mm, 10 mm thickness, CAD volume 77,444 mm³, 50% triangular infill, original printed mass 59 g and mean displacement 1.45 mm at 1.5 kN; no publicly downloadable original STEP/STL was located and the article data statement refers to the article itself. Do not treat reconstructed geometry as exact. Better candidate sources: https://data.mendeley.com/datasets/8jxw5533py/2 — associated paper https://pmc.ncbi.nlm.nih.gov/articles/PMC13333362/ explicitly identifies ASTM D638–22_TYPE1_Test Specimen.STEP and raw tensile data for 21 PLA specimens across seven build orientations; use tensile data, not modal validation in current scope. https://data.mendeley.com/datasets/zhygf2vdsr/1 — downloadable STL archive and bending/compression test data for cellular solids. https://data.mendeley.com/datasets/pbj7zcv55y/1 — documented STL geometry, Bambu Studio print projects, PLA-CF characterization, mass and force–displacement data for gyroid energy absorbers; restrict comparison to supported elastic behavior. https://data.mendeley.com/datasets/9dr5zcg9r7/1 — L-bracket experimental data, original CAD availability unconfirmed. Dataset descriptions and article file inventories checked; actual archives not downloaded or simulated in this update. Current Codex prompt not yet sent; immediate scope FDM visualization, optimization and reproducible experimental validation only; topology deferred. Prioritize exact source CAD or original solid-envelope STL plus complete print settings; avoid double-generating infill in already explicit lattice geometry. Separate calibration and held-out validation and retain provenance/licensing.


## 0.9.0 — FDM engineering review (December 20, 2026)

**Status:** Experimental comparisons completed, as reported by Codex. Committed locally on `codex/foundation`; working tree reported clean; no merge into main. Independent inspection of the source, CSVs and plots is pending.

| Verification | Reported result |
| --- | --- |
| Windows FDM regression suite | 51 passed |
| Final numerical regression suite | 28 passed |
| ASTM tensile simulations | 21 completed |
| Infill simulations | 30 completed |
| Maximum tensile mesh change | 0.031% |
| Offline wheel installation | Passed |

Physical comparisons used the supplied ASTM specimen and [published tensile measurements](https://data.mendeley.com/datasets/8jxw5533py/2), plus six infill patterns evaluated against [independent experimental data](https://www.mdpi.com/2073-4360/18/23/3004).

| Measurement | Reported mean error |
| --- | --- |
| Published elastic modulus | 4.89% |
| Raw tensile stiffness | 16.43% |
| Raw tensile extension | 20.46% |
| Open-gauge infill modulus | 19.49% |

**Engineering finding:** Numerical convergence is encouraging, but experimental accuracy is insufficient. At 50% infill, FormaSim selected Rectilinear while Honeycomb performed best experimentally. Refinement and revised boundary mapping did not resolve the discrepancy. Failed cases were retained and the optimization interface gained a warning. These results do not establish universal accuracy, reliable strength predictions or safe load capacity.

**Next numerical priority:** Match deposited toolpaths, extrusion widths, wall counts, overlap and measured mass before changing material parameters. Review measurement definitions and grip/gauge boundary conditions; characterize the directional stiffness of wall/core geometries for each pattern and density. Freeze calibration before rerunning held-out cases, and assess pattern ranking rather than only aggregate error. Do not correct individual patterns by arbitrary factors or report calibration agreement as independent validation. Maintain the FDM-only validation scope; topology reconstruction remains a separate backlog item.

**Evidence reported to exist locally:** `portfolio-evidence/0.9/README.md`, `force.png`, `accuracy.csv`, `DEVELOPMENT.md`, and `PROGRESS.md`. These local files have not yet been transferred to or independently reviewed for this public archive. Linux, physical bracket validation, ultimate-strength prediction and reliable pattern recommendations remain unverified.


## 0.9.1 — FDM visualization, automatic optimization and accuracy (requested)

**Status:** Requested, implementation and verification pending.

Replace dense layer-line rendering with sparse, evenly spaced build-plane contours intersecting the part, for orientation only; distinguish them from actual toolpaths, preserve actual layer height and analysis geometry, and retain loads, constraints and directional stress overlays. User observed only Grid and Rectilinear on the Overall Optimization graph: audit the actual candidate list, screening, feasibility, solver failures and graph filters. Include all mechanically supported and characterized infill patterns; explicitly report unsupported, failed and infeasible cases. Automatically apply the best feasible verified-by-current-model candidate for estimated capacity per mass, update the active settings and matching results together, preserve original configuration and undo, and keep the graph optional. If capacity is not supported or no feasible result exists, do not claim a reliable strength optimum or replace settings silently. Carry forward the 0.9.0 engineering priorities: deposited geometry, measured mass, wall/core geometry, orthotropic material properties, directional pattern stiffness, gauge and grip conditions, frozen calibration and held-out validation. Repeat the 21 tensile and 30 infill simulations and regression suite; compare per-case signed/absolute errors, pattern rankings, mass, mesh convergence and resource use against the 0.9.0 baseline. Target 5–10% mean experimental stiffness error without overfitting; report achieved values and failures. FDM scope only; implementation and rerun pending.


## 0.9.1 — FDM workflow and experimental review (completed)

**Status:** Completed and tested as reported; evidence files pending independent review.

Codex reports six milestone commits on codex/foundation, final commit 716f07e, a clean working tree and no merge into main. Implemented adaptive orientation contours (3–14 guides), optimization across six explicit infill patterns and multiple wall counts/densities, automatic eligible configuration application with matching results and original configuration restoration, optional graph separating preliminary candidates from finalists, extended periodic stiffness characterization, experimental anisotropic material tools and offline toolpath volume auditing with overlap detection.

| Measurement | 0.9.0 | 0.9.1 |
| --- | --- | --- |
| Published modulus error | 4.89% | 4.89% |
| Raw stiffness error | 16.43% | 16.43% |
| Raw extension error | 20.46% | 20.46% |
| Mass error, 20% infill | 5.14% | 2.36% |
| Mass error, 50% infill | 6.51% | 1.99% |
| Mass error, 80% infill | 6.97% | 1.96% |
| Open-gauge modulus error | 19.49% | 21.51% |

63 physical-experiment benchmark simulations completed: 51 previous cases plus 12 additional configurations. Correcting specimen thickness using the published nominal volume substantially improved mass prediction; actual deposited path validation was not completed. Separate same-printer material calibration produced modulus errors of 11.23% at 40% infill and 12.87% at 60% infill (calibration/validation separation must be examined in the underlying report). The physical pattern ranking remains incorrect: Honeycomb outperformed the predicted winner. OrcaSlicer exported the project but crashed while slicing. Strength optimization remains engineering screening, not verified failure prediction.

**Source:** [Published infill experiments](https://www.mdpi.com/2073-4360/18/23/3004).

**Software verification:** 59 Windows FDM regression tests passed; nine final workflow/material tests passed and overlap the regression suite; four supplied components passed numerical regressions; offline wheel installation and formatting checks passed.

**Next engineering milestone:** Next: establish actual deposited geometry using successful slicing and independently inspect path classifications, extrusion widths, wall overlap and mass; compare explicit anisotropic simulations against homogenized results; characterize directional bonding from matched specimens with separate calibration and held-out validation. Compare the measurement definitions and boundary conditions directly. Do not expand strength optimization or claim reliable pattern ranking before demonstrating independent agreement. The 21.51% infill modulus error is worse than 0.9.0; preserve this result. Experimental targets remain 5–10% stiffness error and about 5% mass error.

Reported local artifacts: dist/formasim-0.9.1-py3-none-any.whl, portfolio-evidence/0.9.1/README.md, trade5.png, force.png and PROGRESS.md. These have not been transferred to the public archive or independently inspected; all outcomes above are reported by Codex.


## FDM interface refinement — requested after 0.9.1

**Status:** Requested, not implemented.

Replace fixed inverse/scientific display scaling in the top metrics with automatic engineering unit scaling and sensible significant digits; retain units and sufficient precision and distinguish zero/uncomputed values. Reduce persistent right-sidebar text. Move Place Face on Bed to a recognizable slicer-style toolbar icon; activating it highlights selectable valid faces directly on the part, supports picking, preview and cancel. Move Run Analysis to a top toolbar icon with tooltip, progress and enabled/disabled state. Consolidate Best Overall and the other three existing optimization objectives (including Stiffest and Lightest) in one compact control group. Automatically apply each selected objective's eligible solution and update top summary with the resulting infill pattern, density and outer wall count, along with matching mass, stiffness and other supported metrics; preserve original/restore and optional graph. Maintain validation warnings and avoid displaying stale results. UI-only scope, with regression tests and screenshots; implementation pending.
