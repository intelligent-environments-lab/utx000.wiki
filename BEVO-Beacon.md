<img src="https://github.com/intelligent-environments-lab/utx000/blob/master/images/beacons/ut1000_beacon_header.png" alt="BB1" align="center" width="960"/><br>

The Building EnVironment and Occupancy Beacon, or otherwise named the BEVO Beacon, is the small environmental monitoring device created by the [Intelligent Environments Lab](https://nagy.caee.utexas.edu) under the guidance of [Dr. Zoltan Nagy](https://nagy.caee.utexas.edu/team/prof-zoltan-nagy-phd/) with help and feedback from [Dr. Kerry Kinney](https://www.caee.utexas.edu/faculty/directory/kinney) and other members of the [Whole Communities, Whole Health](https://bridgingbarriers.utexas.edu/whole-communities-whole-health/) team and community. 

The BEVO Beacon leverages data collected by multiple affordable and commercially-available sensors to monitor multiple aspects of a person's indoor environment. There are multiple generations of the BEVO Beacon, explained in more detail below, but all are powered by a Raspberry Pi (RPi) connected to multiple sensors through printed circuit boards (PCBs) developed by the IEL team. 

# BEVO Beacons Through the Generations
The following sections detail the history and development of the BEVO Beacon. 

## Generation 1 - The Grandfather
The first BEVO Beacon was developed solely by IEL's Sepehr Bastami in the Fall of 2018 and was distributed to 5 participants in the UT1000 study and another 10 in the UT2000 study. 

<img src="https://github.com/intelligent-environments-lab/utx000/blob/master/images/beacons/ut1000_beacon.png" alt="BB1" align="right" width="400"/>

This generation featured the following sensors:
* Plantower PMS5003 Particulate Matter Sensor
* Adafruit SGP30 Total Volatile Organic Compounds Sensor
* Adafruit SHT31-D Temperature and Relative Humidity Sensor
* Adafruit PCF8523 Battery-Powered Real-Time Clock
<br></br>
<br></br>
<br></br>
<br></br>
<br></br>
<br></br>

The baseboards used to mount the components, brackets used to hold the PMS50003 in place, and the plexiglass covers were manufactured in the [Texas Inventionworks](https://inventionworks.engr.utexas.edu) using laser cutting and 3D printing technologies. Heat management and issues pertaining to airflow to the sensors were ultimately why this model was discontinued in favor of the second generation. 

## Generation 2 - The Double-Decker
The second generation of the BEVO Beacon featured a two-level design where the RPi was separated from the other sensors and cooled by a fan to help with the heat regulation issues that plagued the temperature, relative humidity, and particulate matter sensors in the first generation. 

<img src="https://github.com/intelligent-environments-lab/utx000/blob/master/images/beacons/ut2000_beacon_iel_stylized.png" alt="BB2" align="right" width="400"/>

This generation featured the following sensors:
* Plantower PMS5003 Particulate Matter Sensor
* Adafruit SGP30 Total Volatile Organic Compounds Sensor
* Adafruit SHT31-D Temperature and Relative Humidity Sensor
* Adafruit PCF8523 Battery-Powered Real-Time Clock
* 128px X 64px OLED Module Display
* 30mm X 30mm Brushless Cooling Fan
* Omnidirectional Microphone with On/Off Functionality

A video of the assembly of the beacon in CAD can be found [here](https://www.youtube.com/watch?v=IgZu1Xf4Xr0).

Despite the better performance of this generation in testing, they were only deployed once for a test to a few students on campus but for the UT2000 or UTX000 studies. This model was discontinued because of newer sensor technologies that arrived on the scene and because of the lack of sensing capability. 

## Generation 3 - The IAQ Beacon
The most recent model is one of the most compact and partitions the RPi from the sensors while still providing cooling with the same fan. Even more sensors are included to better characterize the indoor environmental quality.

<img src="https://github.com/intelligent-environments-lab/utx000/blob/master/images/beacons/utx000_beacon.png" alt="BB3" align="right" width="350"/>

This generation featured the following sensors:
* Sensirion SDS30 Particulate Matter Sensor
* Sensirion SCD30 Carbon Dioxide Sensor
* Sensirion SVM30 Total Volatile Organic Compounds Sensor
* SPEC DGS Nitrogen Dioxide Sensor
* SPEC DGS Carbon Monoxide Sensor
* Adafruit TSL2591 Light Sensor
* Adafruit PCF8523 Battery-Powered Real-Time Clock
* 30mm X 30mm Brushless Cooling Fan

This generation has received the most attention and has been pre- and post-calibration before its deployment in both cohorts of the UTX000 study. The software, hardware, and design are still being refined. 

# Acknowledgements
The following people were instrumental in the development and production of some or all of the BEVO Beacon devices.

- Sepehr Bastami
- Hagen Fritz
- Zoltan Nagy, PhD
- Kerry Kinney, PhD
- Kingsley Nweye
- June Young Park, PhD
- Tung To

<img src="https://github.com/intelligent-environments-lab/utx000/blob/master/images/beacons/ut2000_building_kingsley.JPG" alt="BB1" align="left" width="288"/>

<img src="https://github.com/intelligent-environments-lab/utx000/blob/master/images/beacons/ut2000_building_Sep.JPG" alt="BB1" align="center" width="288"/>

<img src="https://github.com/intelligent-environments-lab/utx000/blob/master/images/beacons/ut2000_building_hagen.JPG" alt="BB1" align="right" width="288"/>

<br><img src="https://github.com/intelligent-environments-lab/utx000/blob/master/images/beacons/ut2000_building_kingsley_sep_hagen.png" alt="BB1" align="center" width="960"/>
