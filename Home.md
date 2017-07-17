SIM808 module is a GSM/GPS/BT three-in-one function module. It is based on the latest GSM/GPS/BT module SIM808 from SIMCOM, supports GSM/GPRS Quad-Band network and combines GPS technology for satellite navigation. It has a high GPS receive sensity with 22 tracking and 66 acquisition receiver channels. Besides, it supports A-GPS that available for indoor localization, and it also supports for Bluetooth 4.0. The module is controlled by AT command via UART and supports 3.3v and 5v logical level.

![](https://www.elecrow.com/wiki/images/thumb/f/fc/GPRS%2BGSM%2BGPS_Shield.jpg/500px-GPRS%2BGSM%2BGPS_Shield.jpg)

Features

Quad-band 850/900/1800/1900MHz.

GPRS multi-slot class12 connectivity: max. 85.6kbps(down-load/up-load).

GPRS mobile station class B.

Controlled by AT Command (3GPP TS 27.007, 27.005 and SIMCOM enhanced AT Commands).

Supports Real Time Clock.

Supply voltage range 5V ~ 12V.

Supports for Bluetooth 4.0.

Integrated GPS/CNSS and supports A-GPS.

Supports 3.0V to 5.0V logic level.

Low power consumption, 1mA in sleep mode.

Supports GPS NMEA protocol.

Standard Micro SIM Card.

Application Ideas

M2M (Machine 2 Machine) Applications - To transfer control data using SMS or GPRS between two machines located at two different factories.

Remote control of appliances - Send SMS while you are at your office to turn on or turn off your washing machine at home.

Remote Weather station or a Wireless Sensor Network- Make it with [Crowduino v1.0|Crowduino v1.0 ] and creat a sensor node capable of  transferring sensor data (like from a weather station-temperature, humidity etc.) to a web server(like [http://www.pachube.com/](1)).

Vehicle Tracking System-Install  GPRS+GSM+GPS Shield in your car and publish your location live on the inernet. Can be used as a automotive burglar alarm.

Cautions

Make sure your SIM card is unlocked.

The product is provided as is without an insulating enclosure. Please observe ESD precautions specially in dry (low humidity) weather.

The factory default setting for the GPRS Shield UART is autobaoding. It supports baud rate from 1200 bps to 115200bps. (Can be changed using AT commands).

Specifications

Item	Min	Typical	Max	Unit

Voltage	4.8	5.0	12	VDC

Current	2	-	500	mA

Dimension(with antenna)	Arduino shield	mm

Net Weight	47±2	g

Interface Function

![1](https://www.elecrow.com/wiki/images/thumb/c/cf/GPRS%2BGSM%2BGPS_Shield_interface.jpg/800px-GPRS%2BGSM%2BGPS_Shield_interface.jpg)

Power supply - Vin connected to external 5~9VDC power supply

Antenna interface - connected to external antenna
Serial port select - select either software serial port or hareware serial port to be connected to GPRS+GSM+GPS Shield Shield

Hardware Serial - D0/D1 of Arduino/Crowduino

Software serial - D7/D8 of Arduino/Crowduino

Status LED - tell whether the power of SIM808 is on

Net light - tell the status about SIM808 linking to the net

1PPS - tell the status about SIM808 get the location

UART of SIM808 - UART pins breakout of SIM808

Microphone - to answer the phone call

Speaker - to answer the phone call

GPIO,PWM and ADC of SIM808 - GPIO,PWM and ADC pins breakout of SIM808

Power key - power up and down for SIM808

Pins usage on Arduino

D0 - Unused if you select hardware serial port to communicate with GPRS+GSM+GPS Shield

D1 - Unused if you select hardware serial port to communicate with GPRS+GSM+GPS Shield

D2 - Unused

D3 - Unused

D4 - Unused

D5 - Unused

D6 - Unused

D7 - Used if you select software serial port to communicate with GPRS+GSM+GPS Shield

D8 - Used if you select software serial port to communicate with GPRS+GSM+GPS Shield

D9 - Used for software control the power up or down of the SIM808

D10 - Unused

D11 - Unused

D12 - Unused

D13 - Unused

D14(A0) - Unused

D15(A1) - Unused

D16(A2) - Unused

D17(A3) - Unused

D18(A4) - Unused

D19(A5) - Unused

Usage

Hardware Installation

1.Insert an Micro SIM card to SIM card Holder

6 Pin Holder for SIM cards. Both 1.8 volts and 3.0 volts SIM Cards are supported by SIM808 - the SIM card voltage type is automatically detected.

![](https://www.elecrow.com/wiki/images/thumb/3/3a/Inserting_the_SIM_Card_into_the_holder4.jpg/500px-Inserting_the_SIM_Card_into_the_holder4.jpg)

![](https://www.elecrow.com/wiki/images/thumb/a/ab/Inserting_the_SIM_Card_into_the_holder3.jpg/500px-Inserting_the_SIM_Card_into_the_holder3.jpg)

2.Connect the Antenna

A miniature coaxial RF connector is present on the SIM808 GPRS/GSM+GPS Shield board to connect with a GSM Antenna. The connector present on the SIM808 GPRS/GSM+GPS Shield is called a[http://en.wikipedia.org/wiki/Hirose_U.FL](1). The GSM Antanna supplied with the GPRS Shield has an [http://en.wikipedia.org/wiki/SMA_connector](2) (and not an RP-SMA connector) on it. The connection topology is shown in the diagram below:

![](https://www.elecrow.com/wiki/images/thumb/a/a5/GPRS%2BGSM%2BGPS_Shield_antenna_pad2.jpg/850px-GPRS%2BGSM%2BGPS_Shield_antenna_pad2.jpg)

![](https://www.elecrow.com/wiki/images/thumb/e/e7/GPRS%2BGSM%2BGPS_Shield_antenna_pad3.jpg/800px-GPRS%2BGSM%2BGPS_Shield_antenna_pad3.jpg)

3.Plug to Arduino/Crowduino

The GPRS+GSM+GPS Shield, like any other well designed shield, is stackable as shown in the photo below.

![12](https://www.elecrow.com/wiki/images/thumb/4/4c/Plug_SIM808_GPRS_GSM%2BGPS_to_arduino.jpg/800px-Plug_SIM808_GPRS_GSM%2BGPS_to_arduino.jpg)

Turn on the SIM808 GPRS/GSM + GPS Shield

1.Turn on through Hardware. Press the 'POWERKEY' for few seconds until Power-on indicator(Green) is on.

![](https://www.elecrow.com/wiki/images/thumb/9/96/GPRS%2BGSM%2BGPS_PowerKEY.jpg/800px-GPRS%2BGSM%2BGPS_PowerKEY.jpg)

2.Turn on through Software. If the JP is soldered, run the following code, the SIM808 will POWER on or POWER off.

int Powerkey = 9;
void setup() {                
  pinMode(Powerkey, OUTPUT);   // initialize the digital pin as an output.  
  power();                     //power on the sim808 or power down the sim808
}
void loop() 
{

}

void power(void)
{
  digitalWrite(Powerkey, LOW); 
  delay(1000);               // wait for 1 second
  digitalWrite(Powerkey, HIGH);
}

Serial Port(UART)Communication

The SIM808  GPRS/GSM+GPS Shield is used UART protocol to communicate with an Arduino/Arduino clone; Users can use jumpers to connect (RX,TX) of the shield to either Software Serial(D8,D7) or Hardware Serial(D1,D0) of the Arduino.Detailed information is showed as the following picture:

![1](https://www.elecrow.com/wiki/images/3/38/Coms1.jpg)

No higher resolution available.[https://www.elecrow.com/wiki/images/3/38/Coms1.jpg](1) (600 x 450 pixels, file size: 141KB, MIME type: image/jpeg)


 





