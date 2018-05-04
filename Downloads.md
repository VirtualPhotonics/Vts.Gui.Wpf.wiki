## Virtual Tissue Simulator (VTS) WPF Application Version 1.2

**Download:** [Vts.Gui.Wpf.Installer.msi](https://github.com/VirtualPhotonics/Vts.Gui.Wpf/releases/download/Version_1.2/Vts.Gui.Wpf.Installer.msi)

### Release Notes
* On the Monte Carlo Solver panel:
  1. Disabled the ability to change Simulation Input while the simulation is running.
  2. Added a folder selector to the Track statistics checkbox to allow the user to select a location to save the statistics.txt file.
  3. Added error handling when Monte Carlo simulation inputs are invalid.
  4. Added support for all downloadable infiles.  If the infile does not specify an R(rho) or Fluence(rho,z), then a log message indicates that no plots will be presented after the simulation runs.  The user can still save the results and those will include all detectors specified in the infile.
  5. Added missing MATLAB files to the saved simulation data that were available in the Silverlight version.
* Updated dependencies.

The functionality of this Desktop application mirrors that of our [Silverlight](http://www.virtualphotonics.org/software-silverlight-gui) application.