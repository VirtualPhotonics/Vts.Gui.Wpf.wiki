# Virtual Tissue Simulator (VTS) WPF Application

The current [VTS GUI](http://www.virtualphotonics.org/software-silverlight-gui) is written in Silverlight and although Microsoft is supporting Silverlight through 2020, it is already unsupported in Chrome and FireFox browsers.

This WPF GUI is a port of the Silverlight application to WPF (Windows Presentation Foundation) that uses the VTS library from [NuGet](https://www.nuget.org/packages/VirtualPhotonics.Vts/). It has all the functionality of the Silverlight GUI and runs on the Windows platform.

## Getting Started
In Visual Studio 2010, 2013, 2015 or 2017 open the file <root>/Vts.Gui.Wpf/Vts.Gui.Wpf.sln

Rebuild the application to bring in the nuget packages and run the application.