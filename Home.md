Welcome to the Abraxas_TP wiki!

Connect the Device to the N2k Bus with the M12 Plug.
ESP boot, red LED is on.
After client connect blink the blue LED. 

You can connect to the WLAN Abraxas_TP. Use in the Browser 192.168.14.1 for connect Webpage.

Change the configuration.h
for NMEA0183 Stream-Sender

`//Configuration Client

#define CL_SSID      "NoWa"		//Connect to AP NMEA0183 Sender

#define CL_PASSWORD  "12345678"		//Passwort`

`//Configuration NMEA0183

#define SERVER_HOST_NAME "192.168.4.1"		//IP Adresse Sender

#define TCP_PORT 6666				//Data-Port`

