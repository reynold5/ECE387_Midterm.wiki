**Purpose:** The purpose of this information is to provide the user with a greater understanding of the overall operation of a flex sensor.  The goal is to work backwards from the sensor code used with the Arduino to better understand the mathematical operations used to calculate resistance and angle as the flex sensor is bent.  Refer to the "FS Simple Circuit Code" under the "Code" tab above for the exact source code referenced in this document.  

**Considerations:** In the case of flex sensors, it is important to realize that the resistance of the flex sensor when straight and when bent can vary significantly from flex sensor to flex sensor. Most references regarding flex sensors suggest that when straight most flex sensors will measure resistance at approximately 30k Ohm and 70k Ohms went bent. Realistically, these numbers will vary.  For example, the flex sensor that I used registered at approximately 9200 Ohms when straight and 16k Ohms went bent. 

Before building your flex sensor circuit, use a multimeter to measure the resistance of your particular flex sensor when bent and when straight. Record this measurements for later use. 


Resistance of flex sensor when straight = 24.60k Ohms
Resistors used in series: 2 10k Ohm, 1 5k Ohm
(Actual total resistance of resistors = 24,653 Ohms)

The resistance of the resistors in the circuit should be equal to the resistance of the flex sensor when straight. These two resistance values being equal, or as close as possible, improves the sensitivity of the measurements taken.  