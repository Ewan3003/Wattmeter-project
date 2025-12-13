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
To solve the problem we made our own signal conditioner.













