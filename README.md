# IOT Wattmeter project 
### General presentation 

<img width="642" height="700" alt="6112F44F-CDF7-467A-89FD-0143DD4022C0" src="https://github.com/user-attachments/assets/15c2b193-ed6d-4f23-812b-cccb0293ff23" />


The main goal of the poject is to develop a wattmeter using two AC sensors.<br>
We are using the AC Current Sensor V1.0 from DFRobot see image below. <br> 
![AC current sensor](https://www.gotronic.fr/media/cache/resolve/sylius_shop_product_original/media/images-arobases/product/25727.jpg)

The second sensor is the AC voltage sensor Grove 101991032, see image below. <br>
![AC Volatge sensor](https://www.gotronic.fr/media/cache/resolve/sylius_shop_product_original/media/images-arobases/product/36282.jpg)

The primary objective of this project is to build a connected digital wattmeter. This device is designed to measure, calculate, and transmit complex electrical power data (Voltage, Current, Active Power, Apparent Power, and Phase Shift) in real-time.

Using an ESP32 microcontroller, the system captures raw analog signals from voltage and current sensors, processes them mathematically to derive meaningful physical values, and transmits the results via MQTT to a Mosquito server and then a monitoring dashboard (Node-Red). 

To understand the core logic of this project, visualize the workflow in three distinct stages:

- **Raw Measurement**: Sampling the physical world.

- **Mathematical Processing**: Converting samples into physics (RMS, Power, Phase).

- **Communication: Sending** the data to the server.

### Signal conditioner

The initial phase of the project involved validating the signal conditioning circuitry to ensure it could accurately measure the AC component. We conducted independent tests on both sensors by acquiring 100 samples over a 100ms window and plotting the results. Given the standard European grid frequency of 50 Hz, this acquisition window captures exactly five full signal periods. While the voltage sensor performed as expected, the current sensor failed to resolve the signal effectively, yielding output indistinguishable from random noise.<br>
To solve the problem we made our own signal conditioner : Current and voltage are alternating signals (AC), meaning they oscillate between positive and negative values. However, the ESP32's Analog-to-Digital Converter (ADC) is 'Unsigned,' meaning it can only read strictly positive voltages (between 0V and 3.3V).<br>
To address this limitation, we modified the electronics of the current clamp by implementing a voltage divider to create a DC offset. This shifts the signal by 1.65V (the midpoint of the 0V-3.3V range). This was achieved using two identical resistors connected between the 3.3V rail and Ground (GND), along with a capacitor to stabilize this offset. <br>
Schematic : <br>
<img width="432" height="253" alt="Screenshot 2025-12-13 at 17 15 25" src="https://github.com/user-attachments/assets/53c49e2f-41d0-44a2-a840-03a1bce0de12" /> <br>
Picture : <br>
<img width="356" height="550" alt="F45DF6CF-59FB-48FB-80AB-43F0C10407D8" src="https://github.com/user-attachments/assets/f1b17027-c29d-4251-bc40-52e1bbab74f3" /> <br>

The DC offset introduced by the signal conditioning circuit is digitally subtracted to restore the zero-centered sinusoidal waveform.

### Analog to digital converter (ADC) 

The ESP32 integrates a 12-bit unsigned ADC, providing a resolution of 4096 discrete steps (0 to 4095). This is critical because the analogRead function returns raw digital values that do not correspond directly to physical units. To address this, the code implements a digital conversion process using specific calibration factors for both current and voltage. It is important to note that these coefficients are hardware-dependent and unique to the specific sensors employed in this project.

### Mathematical & Physical Theory

Now let's dive in the mathematics and calculations we went through to determine everything we needed. These calculations are used in the code. <br>
- First we calculate the RMS value of the voltage and current : <br>
<img width="538" height="128" alt="image" src="https://github.com/user-attachments/assets/f9a99fb5-b208-40df-82b4-5169d77606bb" /> <br>

The variable n corresponds to the sampling count, which is fixed at 100 for this implementation. <br>
<br>
- Then we calculate the Active Power and the Apparent Power : <br>
<img width="813" height="85" alt="image" src="https://github.com/user-attachments/assets/43c2889b-51d4-4ecf-acae-a0315b484fce" /> <br>
- Finally we calculate the power factor and the phase (we convert it from radian to degrees) : <br>
<img width="911" height="80" alt="image" src="https://github.com/user-attachments/assets/9ab70849-f22e-4e9c-8e7d-ba1541b560e4" /> <br>
<br>
These steps form the foundation of our main application logic. For further technical details and implementation specifics, please consult the source code.

### Limitations 
The developed instrument successfully measures various power components (Active, Apparent) and phase characteristics. However, the current hardware iteration faces a constraint: the voltage sensor exhibits saturation at inputs exceeding 155V. Consequently, measurements beyond this threshold are clipped and invalid.


















