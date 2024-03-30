## Deliverable Statement

In the first half of the semester, I succeeded in building a modular portable computer that will be used for this wardriving project. It has a 7.4” screen, two WiFi antennas, and a GPS module, complete with all the necessary software and drivers needed to run them. The only thing left to do now is to begin data generation through wardriving, and compiling the nodes on a map as part of my final deliverable.

## Objectives

- Learn the ins-and-outs of running Kismet and collecting wardriving logs
- Conduct datagen/wardriving around Burlington
- Compile wardriving logs and upload them to WiGLE

***

## Objectives Accomplished:
Note: My complete documentation of getting the software to work can be found [here](https://github.com/LilPest0/CAPSTONE-PROJECT-Benji-Gifford-Warskating/wiki/Wardriving-on-a-Raspberry-Pi:-Software-Installation-(Kismet,-GPSD-and-Aircrack))

### Successfully Installing Kismet
For starters, Kismet is no longer a part of the Raspberry Pi repositories, which I discovered after trying to get it to install for about 30 hours. The project up until this point has had a ton of roadblocks, a significant portion of those being with this software. It turns out that Kismet runs pretty well now that I've got it working, but the road to this point was long and full of challenges.

### Getting the GPS to Work

Getting the GPS to work with Kismet on the Raspberry Pi was a challenging task due to various hardware and software compatibility issues. GPSD failed to start and fetch data countless times, so I had to go back and do quite a bit of troubleshooting to get it to work. This mostly consisted of tweaking permissions and configs to let GPSD access the USB directory where the actual GPS module was plugged into. 

Additionally, at times I had to go outside with the Raspberry Pi to get a better GPS signal for testing. I still haven't quite figured out how to easily start GPSD and pick up a signal, but it's something I'm making progress on.

### Running Kismet

802.11 (WiFi):
- Kismet utilizes passive scanning techniques to detect and monitor Wi-Fi networks. This means that it sends no packets out by default, making it pretty much undetectable. I found out that it listens to the traffic on each channel without associating with any particular network, making it stealthier than active scanning methods.

- Kismet hops between different Wi-Fi channels to capture traffic from all available networks, allowing it to monitor a wide range of channels and detect hidden or less commonly used networks. With this feature, I was astonished to see just how much data I was pulling in from different devices. The captured packets can be analyzed to extract information about the detected networks, including SSID, BSSID, signal strength, encryption type, and connected clients.

Bluetooth:
- Joe Eastman wanted me to look into what I can find in terms of Bluetooth over Kismet, particularly in cars. I've found out that it can detect both discoverable and non-discoverable Bluetooth devices, identifying and extracting information like device name, MAC address, device class, and supported services.

- Kismet tracks the presence and movement of Bluetooth devices over time, which can be useful for location tracking and analyzing the behavior of Bluetooth-enabled devices in a given area.

After a warskating session, I have discovered that both of these data types can be extracted into an xml file and opened in Google Earth, where you can then see each node plotted on a map. The last stretch of my project is going to focus on making device maps like these, and I hope to include them in my final presentation.

### Outcomes Thus Far

From my warskating sessions so far, I have been able to see a huge amount of data from WiFi networks and Bluetooth devices alike, including traffic coming from cars. I haven't quite been able to make my data maps  yet, but I'm confident in my ability to visualize them in Sprint IV. 

In terms of cars, I believe I can find some interesting and useful things about the signals being transmitted by modern vehicles. I've already found Chevrolet MAC addresses in my logs, and I was even able to pick up Bluetooth data from cars passing by my aunt's house a few weeks ago. 

- Modern cars often come equipped with Bluetooth systems for hands-free calling, audio streaming, and other features.
- Kismet may detect the wireless signals transmitted by Tire Pressure Monitoring Systems (TPMS) in modern cars.
- Some advanced car models feature keyless entry and ignition systems that use wireless signals. Kismet can potentially detect and analyze these signals.

Comprehensive analysis of car-related wireless signals may require specialized tools, equipment, and expertise. Additionally, it is crucial to consider privacy and legal considerations when monitoring wireless signals from vehicles. 

I can think of so many uses for a technology like this, such as criminal profiling and vehicular forensics. Wireless data surrounding cars has been one of my biggest discoveries from Sprint III, and I am eager to explore this more during the last few weeks of the semester.

***
## More Details in my [Kanban Board](https://github.com/users/LilPest0/projects/2/views/1)

## [References](https://github.com/LilPest0/CAPSTONE-PROJECT-Benji-Gifford-Warskating/wiki/References)