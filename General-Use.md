# Instructions

## General Use

1. Open the downloaded pre-compiled executable from the folder with corresponding `.dll` and `main.bit` file. Clicking run with no electrodes attached to a single head stage typically generates ambient harmonic noise, which may look similar to Figure 1. The main changes are implemented in the `Discriminator` tab (Figure 2), in the tabbed panels in the bottom left of the user interface.

![Application Interface](https://github.com/m053m716/Intan-DAC-State-Machine-Detector/blob/master/img/Tutorial_01_Discriminator-Tab.PNG)  
**Figure 1.** Initial settings and overall interface. Most of the interface looks similar to the existing Intan Stimulation and Recording Controller application. 

2. Parameters can be set directly in the `Discriminator` tab, as shown in Figure 2. To turn on the state machine discriminator described in the paper, make sure the Window Discriminator checkbox in the top right of the panel is ticked. When the tick mark appears, the text on the button directly above it should change to read **Window Scope**. Before opening the **Window Scope**, select each DAC that you wish to use as a threshold, and route the corresponding amplifier channel to it. 

![Discriminator Tab](https://github.com/m053m716/Intan-DAC-State-Machine-Detector/blob/master/img/Tutorial_02_Window-Checkbox.PNG)  
**Figure 2.** The `Discriminator` tab allows direct manipulation of each window `Start`, `Stop`, `Type`, and `Threshold` parameter, as well as whether a given window is `Enabled`, and which amplifier channel is routed to it.  

3. Clicking the **Window Scope** button brings up the window scope dialog box (Figure 3). Before setting any of the threshold parameters, you will first want to enable or disable the appropriate number of DAC channels, and route the corresponding amplifier channels to each enabled DAC channel (step 4, below).

![Window Scope](https://github.com/m053m716/Intan-DAC-State-Machine-Detector/blob/master/img/Tutorial_03_Window-Scope.PNG)  
**Figure 3.** The **Window Scope** allows the user to directly interface with setting threshold parameters by clicking on a graphical window that displays the threshold level, relative start and stop samples, and type (blue: inclusion; red: exclusion). Parameters can equivalently be set in this window; the only parameter that cannot be set here is the assignment of the amplifier channel to a given DAC channel, which must be done in the `Discriminator` tab.

4. For example, if you wish to place two thresholds on amplifier channel A-009, click the data stream on the right corresponding to that channel (Figure 4, right), ensure that the radio button on the left is next to the desired DAC channel (Figure 4, left), and click Set to Selected in the `Discriminator` tab. Repeat this process for each DAC threshold that is desired, for any combination of amplifier channels that is desired, and make sure that all other DAC channels are disabled.

![Set Amplifier Channels](https://github.com/m053m716/Intan-DAC-State-Machine-Detector/blob/master/img/Tutorial_04_Set-Amplifier-Channel.PNG)  
**Figure 4.** Assign the desired amplifier channel or channels to each threshold level that you would like to use in the state machine detector.  

5. It is easier to set the window (threshold level) properties in the **Window Scope**. For example, increasing the `Stop` parameter for a given channel will cause the threshold window to grow longer in the **Window Scope** (Figure 5).

![Set Threshold Parameters](https://github.com/m053m716/Intan-DAC-State-Machine-Detector/blob/master/img/Tutorial_05_Set-Window-Properties-1.PNG)  
**Figure 5.** Set the desired threshold parameters. This can be done online, but note that any time a spike is detected (even during manipulation of parameters), a digital `HIGH` value will be generated on Digital-Out-13 and Digital-In-13, so be sure to disable stimulation on all channels while modifying parameters.  

6. The window `Type` and `Threshold` can be changed by clicking in the actual plot (Figure 6, right). Left-clicks cause the selected DAC threshold (chosen from the dropdown menu on the left) to become an `Inclusion` Level (blue; for positive levels, the value must be greater than this threshold; for negative levels, the value must be lower than this threshold). Similarly, right-clicks cause the selected DAC threshold to become an `Exclusion` level (red; for positive levels, the value must be lower than this threshold; for negative levels, the value must be greater than this threshold). The new amplitude will be automatically set to the y-coordinate of the cursor wherever it is clicked in the spike plot on the right.

![Click Plot Window To Set Parameters Quickly](https://github.com/m053m716/Intan-DAC-State-Machine-Detector/blob/master/img/Tutorial_06_Set-Window-Properties-2.PNG)  
**Figure 6**. Change `Type` and `Threshold` parameters by clicking in the plot window to set levels quickly.

7. For example, in this case, A-009 is disconnected from any electrodes, picking up ambient harmonics from the power line signals that are not fully attenuated by the high pass and common mode rejection filters (Figure 7). Waveforms shown in blue would all trigger a `HIGH` value for completing the state machine detector correctly.

![Example - Ambient harmonic noise](https://github.com/m053m716/Intan-DAC-State-Machine-Detector/blob/master/img/Tutorial_07_Example-Noise-1.PNG)  
**Figure 7**. Example of ambient harmonic noise. The `Threshold` value of DAC-1, which is an `Inclusion` level, is set to -85 micro-Volts. The Value of DAC-2, which is an `Exclusion` is set to -750 micro-Volts, and does not reject any of the waveforms.

8. Reducing the absolute value of the DAC-2 level makes the detector more restrictive, in this example (Figure 8).  

![Example - Rejected Waveforms](https://github.com/m053m716/Intan-DAC-State-Machine-Detector/blob/master/img/Tutorial_08_Example-Noise-2.PNG)  
**Figure 8**. Modifying the second (`Exclusion`) threshold causes a subset of waveforms to be rejected.  

9. Digital-Inputs 13, 14, and 15 and Digital-Outputs 13, 14, and 15 are each internally tied respectively in the Verilog code. To trigger closed-loop stimulation, for example, set Stimulation for the desired channel (see documentation at [Intan website](http://intantech.com/downloads.html)) to trigger from the rising `HIGH` edge of Digital-Input 13. Digital-Input 14 is `HIGH` while the state machine is `active` (meaning that a waveform has entered the series of levels, and could eventually be considered a spike), while Digital-Input 15 is `HIGH` while the state machine is `idle` (Figure 9).

![Example - Digital IO](https://github.com/m053m716/Intan-DAC-State-Machine-Detector/blob/master/img/Tutorial_09_Example-IO.PNG)  
**Figure 9**. Example of Digital-Outputs. Digital-Output 13 is tied to Digital-Input 13 internally, and signifies that the state machine detector has successfully detected a waveform of interest.   

**Please note:** Because Digital-In and Digital-Out 13, 14, and 15 are used for the state machine detector, this implementation is ***not compatible*** with those channels on the Stimulation/Record Controller I/O expander.