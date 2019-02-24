**Purpose:** The purpose of this experiment is to evaluate any effects light color filtration (or more generally the wavelength of light) may have on the resistance output of a photoresistor.  The light emitted from a 200 lumen flashlight will be filtered by color using cellophane paper to determine how the resistance of the photoresistor is affected, if at all. Green, red, yellow, blue, orange, and violet wavelengths will be tested. As in Experiment 2, prior to beginning this experiment, it was determined that the 200 lumen flashlight would be held at a distance of 18.5 inches away from the photoresistor. This distance was determined as a constant because it generated an approximate 200 lumen reading on the light meter, without any shielding.

**Materials Used:**
* Arduino Board/Arduino Software
* Breadboard
* Photoresistor
* 10k Ohm Resistor
* 3 Wires
* 200 Lumen Flashlight
* Cellophane Paper (Green, red, yellow, blue, orange, and violet)
* Tape Measure
* Rubber Band
* Light Meter (I used the "Light Meter" app on iOS for iPhone)
* Very Dark Room
* PR Simple Circuit Source Code

**Procedure:**
1. Arrange the photoresistor and the 10k ohm resistor as illustrated in the "PR Simple Circuit Source Code" document located in the "Code" tab above.
2. Copy the source code provided into the Arduino software, compile the program, and upload it to the microprocessor.
3. Ensure your Arduino microprocessor and attached circuitry are relocated to a very dark room. Ensure the measurement panel on the Arduino software is displayed.
4. Using the tape measure, measure 18.5 inches above the photoresistor circuitry and mark this height (mark this in a way where you will know exactly at what level to continue to bring the flashlight up too).
5. Using one piece of cellophane paper at a time, cover the face of the flashlight with the paper and secure with the rubber band.
6. Shine the filtered light (at a height of 18.5 inches) directly onto the photoresistor. 
7. Record the resistance value displayed on the measurement display of the Arduino software for each color of filtered light.

**Results:**  The following figure illustrates how wavelength of light (in nm) correlates with the resistance output of the photoresistor. The red dots represent actual measured values of resistance at specific wavelengths, while the blue line represents extrapolated values for wavelengths outside of those able to be tested. 

![](https://i.imgur.com/0Jhh2qs.png)

Table 1 provides the color of light in relation to its wavelength.
 
![](https://i.imgur.com/7h9rcif.png)

**Discussion & Limitations:** Unlike the other experiments, there is no clear linear relationship between the wavelength of light and the resistance output of the photoresistor. The highest resistance values seem to be present on either end of the visible light spectrum (violet/blue and red light). The resistance seems to cut in half and reach its lowest values in the middle of the visible light spectrum (specifically around yellow and orange light threshold). 

Since cellophane paper was used for filtering, only the colors listed above were tested, because of this limitation, extrapolation was used to estimate resistance values at wavelengths between those capable of being tested. This extrapolation gives a general idea of what resistance values you might see at various other wavelengths within the spectrum. 