# IOT Wattmeter project 
### General presentation 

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

The first thing we had to do is ensure that the sensor's conditionners are able to measure the AC component of the signal. To do so we did a measurement compaing with both the sensors independently. We aquired 100 samples in a 100 millisecond range of time and then we drew a graph to visualize the signals. As Europe's regulation about AC power supply frequency is 50 Hz, 100 milliseconds is five signal periods. The voltage sensor passed the test but the current sensor couldn't sample the signal well enough, we could only visualize some random noise.<br>
To solve the problem we made our own signal conditioner : Current and voltage are alternating signals (AC), meaning they oscillate between positive and negative values. However, the ESP32's Analog-to-Digital Converter (ADC) is 'Unsigned,' meaning it can only read strictly positive voltages (between 0V and 3.3V).<br>
To address this limitation, we modified the electronics of the current clamp by implementing a voltage divider to create a DC offset. This shifts the signal by 1.65V (the midpoint of the 0V-3.3V range). This was achieved using two identical resistors connected between the 3.3V rail and Ground (GND), along with a capacitor to stabilize this offset. See image below <br>
<img width="432" height="253" alt="Screenshot 2025-12-13 at 17 15 25" src="https://github.com/user-attachments/assets/53c49e2f-41d0-44a2-a840-03a1bce0de12" />

The offset created by this elctrical circuit is removed in the code to maintain the zero centered sinusoid. 

### Analog to digital converter (ADC) 

The ESP32 integrates a 12-bit non signed ADC, which represent a resolution of 4096 (between 0 and 4095). This is imortant because in the project we are using the sensors with the "analog.read" function of the ESP32. It means the signal needs to be converted digitaly in the code. For this we used a constant factor for the curent and the voltage. Note that these coefficients are unique to the sensors we used.

### Mathematical & Physical Theory

Now let's dive in the mathematics and calculations we went through to determine everything we needed. These calculations are used in the code. <br>
- First we calculate the RMS value of the voltage and current : <br>
<img width="538" height="128" alt="image" src="https://github.com/user-attachments/assets/f9a99fb5-b208-40df-82b4-5169d77606bb" /> <br>

(n is the amount of samples, as said previously we are working with 100 samples). <br>
<br>
- Then we calculate the Active Power and the Apparent Power : <br>
<img width="813" height="85" alt="image" src="https://github.com/user-attachments/assets/43c2889b-51d4-4ecf-acae-a0315b484fce" /> <br>
- Finally we calculate the power factor and the phase (we convert it from radian to degrees) : <br>
<img width="911" height="80" alt="image" src="https://github.com/user-attachments/assets/9ab70849-f22e-4e9c-8e7d-ba1541b560e4" /> <br>
<br>
We followed all these steps to build our main code, check the source code for more details. gjjg






















