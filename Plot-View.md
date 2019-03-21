![Plot View](/VirtualPhotonics/Vts.Gui.Wpf/wiki/images/WPF-Plot-View.png)

### **Plot View** 
This view will appear on the right side of the application window when there is a graph to be plotted.

At the top of the plot in the tab next to the Plot View label there is an icon ![](/VirtualPhotonics/Vts.Gui.Wpf/wiki/images/plotpopouticon.png) that when clicked will pop out a separate window containing the current plot. The main plot can then be cleared and a new plot can be created. This feature will allow you to compare several plots.

#### **Hide Key**
This checkbox is unchecked by default and will hide the key when checked. It is useful when using the pop out window or plotting multi-axis selection.

#### **Hold On**
When the Hold On checkbox is checked, the plot will not be cleared between plots. 

**Note:** The plot will clear automatically even if this checkbox is checked if the plotting is incompatible, example: Complex plot followed by a non Complex plot.

#### **Clear All**
This button will clear all the plots.

#### **Clear Newest**
This button will clear the last plot plotted.

#### **Auto-X**
When the Auto-X checkbox is checked, the Min and Max values for X are populated but they are inactive. If the checkbox is unchecked these values become editable and you can change the minimum and maximum values of the x-axis. Recheck the checkbox to reset the x-axis to the default values.

#### **Auto-Y**
When the Auto-Y checkbox is checked, the Min and Max values for Y are populated but they are inactive. If the checkbox is unchecked these values become editable and you can change the minimum and maximum values of the y-axis. Recheck the checkbox to reset the y-axis to the default values.

#### **X Axis Spacing**
This option toggles the x-axis spacing between Linear and Log 10.

#### **Y Axis Spacing**
This option toggles the y-axis spacing between Linear and Log 10.

#### **Plot Toggle**
When a complex plot is plotted, the Plot Toggle option will be displayed. The choices are Complex, Phase and Amp.

#### **Normalization**
The choices for Normalization are None, Max or Curve

#### **Plot Label**
This textbox is optional, when text is entered here, it will be displayed as a label in the key.

#### **Export As Image**
Clicking this button will bring up a file save dialog where you can enter an image filename and save the plot as an image. 

#### **Export Data**
Clicking this button will bring up a file save dialog where you can enter a filename to save the plot data as a text file. For more information about processing this file see [Exporting Data](https://github.com/VirtualPhotonics/Vts.Gui.Wpf/wiki/Exporting-Data).