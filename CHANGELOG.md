SFEModeling.jl Changelog
===========================
  
[badge-breaking]: https://img.shields.io/badge/BREAKING-red.svg
[badge-deprecation]: https://img.shields.io/badge/Deprecation-orange.svg
[badge-feature]: https://img.shields.io/badge/Feature-green.svg
[badge-experimental]: https://img.shields.io/badge/Experimental-yellow.svg
[badge-enhancement]: https://img.shields.io/badge/Enhancement-blue.svg
[badge-bugfix]: https://img.shields.io/badge/Bugfix-purple.svg
[badge-fix]: https://img.shields.io/badge/Fix-purple.svg
[badge-info]: https://img.shields.io/badge/Info-gray.svg

Version 1.0.11-DEV
-------------- 

Version 1.0.10
--------------
- ![ENHANCEMENT][badge-enhancement] The duration of the CER period, tCER, is reported in minutes by `show`, by `export_results` and by the graphical interface, instead of in seconds, which is the unit of the other times given by the user (the extraction times) and the unit used in the literature. The value stored in `result.tcer` remains in seconds, as all internal quantities are in SI units, so code that reads it is unaffected. Results files written by earlier versions report this parameter in seconds.

Version 1.0.9
------------- 
- ![FIX][badge-fix] The graphical interface (`sfegui`) starts with HTTP 2: HTTP 2 no longer re-exports `Sockets` and changed the signature of `serve!`, so the server failed to start when the package resolved to it. The search for a free port when the default one is busy also works.
- ![INFO][badge-info] JSON3 was replaced by JSON: JSON3 is marked as deprecated and unmaintained in the General registry. This is an internal change, the interface is unaffected.
- ![INFO][badge-info] The dependencies were updated to their current versions: HTTP 2, Roots 3, XLSX 0.13.5 and BlackBoxOptim 0.6.13. None of these required changes in the models or in the fitting.
- ![ENHANCEMENT][badge-enhancement] The six models are fitted, exported to text and to Excel files, and have their parameters checked against their default bounds in the tests. Only the Sovová model was tested before.
- ![ENHANCEMENT][badge-enhancement] The endpoints of the graphical interface are tested end to end (page, data upload, fitting and download of the results), so that a breaking change in HTTP or JSON is caught in the CI.
- ![ENHANCEMENT][badge-enhancement] The CI runs the tests on Linux, macOS and Windows, which the package supports, and on the latest stable Julia release besides the minimum supported version (1.12).
- ![ENHANCEMENT][badge-enhancement] Every pull request adds an entry to this file, which is checked in the CI.
- ![FIX][badge-fix] The link to the Windows installer in the documentation pointed to version 1.0.7. It now points to the latest release, and does not have to be updated at each release.
- ![INFO][badge-info] Broken cross-references make the documentation build fail, instead of only warning. The installation page states that Julia 1.12 or later is required.

Version 1.0.8
------------- 
- ![FIX][badge-fix] Sovová model: the extracted mass at the last experimental time was not computed for some numbers of time steps, and the solution was unstable in space at low flow rates. The fluid phase equation is now integrated exactly within each time step, which is bounded for any discretization, and the default bounds of the mass transfer coefficients were widened.
- ![INFO][badge-info] Documentation: the reference of the PKM model was corrected to Maksimović et al. (2012), the reference of the spline model (Rodrigues et al., 2003) was added, and the updated numerical scheme of the Sovová model is described.

Version 1.0.7
------------- 
- ![FIX][badge-breaking] The `flow_rate` of an `ExtractionCurve` is the solvent **mass** flow rate, in g/min. It was the volumetric flow rate, in cm³/min. Existing scripts and data must be converted.
- ![FIX][badge-fix] Internal unit conversion of the flow rate.
- ![INFO][badge-info] Windows installer fixes.

Version 1.0.6
------------- 
- ![FIX][badge-fix] Windows installer fixes.

Version 1.0.5
------------- 
- ![INFO][badge-info] Windows installer updates.

Version 1.0.4
------------- 
- ![INFO][badge-info] Windows installer updates.

Version 1.0.3
------------- 
- ![INFO][badge-info] Windows installer updates.

Version 1.0.2
------------- 
- ![ENHANCEMENT][badge-enhancement] The Windows installer takes options.

Version 1.0.1
------------- 
- ![INFO][badge-info] References updated in the documentation index, and the Windows installer script renamed.

Version 1.0.0
------------- 
- ![FEATURE][badge-feature] First registered release. `fit_model` fits six kinetic models to supercritical fluid extraction curves by global optimization, without initial guesses: the Sovová broken-and-intact-cells model (`Sovova`), a shrinking core model (`ShrinkingCoreModel`) and the empirical models of Esquível (`Esquivel`), Zeković (`Zekovic`), Maksimović (`PKM`) and Rodrigues (`SplineModel`). Several curves and replicates are fitted jointly, sharing `xk/x0` in the Sovová model.
- ![FEATURE][badge-feature] `ExtractionCurve` stores the data and the operating conditions of one experiment, in laboratory units, read from text (`TextTable`) or Excel (`ExcelTable`) files. `export_results` writes the fitted parameters and the calculated curves to text or Excel files.
- ![FEATURE][badge-feature] `sfegui()` opens a graphical interface in the web browser, which performs the same steps without programming. A Windows installer and a desktop shortcut (`create_shortcut`) are provided.
