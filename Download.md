## Virtual Tissue Simulator (VTS) WPF Application Version 2.2

**Download:** [Vts.Gui.Wpf.Installer.msi](https://github.com/VirtualPhotonics/Vts.Gui.Wpf/releases/download/Version_2.2/Vts.Gui.Wpf.Installer.msi)

### Release Notes
* Updated the OxyPlot colors to remove the ones that were too similar.
* Fixed a crash bug with the DoubleToStringConverter.
* Fixed the height of the information textbox to allow it to fix on the screen at larger resolutions.
* On the Inverse Panel: modified Levenberg-Marquardt method used for inversions to be constrained instead of unconstrained.  This modification was done because the distributed point source inverse solver obtained negative optical properties during the inversion process.
* Fixed some padding and spacing issues with the buttons.

The functionality of this Desktop application mirrors that of our [Silverlight](http://www.virtualphotonics.org/software-silverlight-gui) application.

**Requirements:** 
* On Windows: .NET Framework 4.6.1 - download [here](https://www.microsoft.com/en-us/download/details.aspx?id=4998)