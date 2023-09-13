# Topic Decomposition: Warskating

![image](https://github.com/LilPest0/CCC410F22/assets/90120192/f2cac820-34ff-438c-adba-d4be45b2fc61)

https://atlas.mindmup.com/2023/09/0ef4632051e211eea15001386b46fb52/warskating_wardriving_skateboard_/index.html

The idea of this project is to build a skatebaord that can scan for wifi networks as you roll down the street. Using a Raspberry Pi or an old Android smartphone fixed to the bottom of the deck, the board will probe for networks and upload them to WiGLE, creating a network map of Burlington.

## Hardware
* Raspberry Pi 3: Device to run WiGLE on, possibly with Kali Linux as the host operating system. This device will require location services.
* Samsung Galaxy S10E: Smartphone used to run WiGLE as an alternative to the Raspberry Pi.
* Skateboard: Hardware can be fixed to the bottom of the deck.

## Software
* Kali Linux: Operating system that we could run on the Raspberry Pi, and then use for pentesting/vulnerability assessment after.
* WiGLE: Wigle (also known as WiGLE or Wireless Geographic Logging Engine) is a popular online service and mobile app that allows users to conduct wardriving and contribute to a global database of Wi-Fi network information.
* WiGLE App for Android: This app is available on the [Google Play](https://play.google.com/store/apps/details?id=net.wigle.wigleandroid&pli=1) store and is designed specifically for wardriving. 
* Fing: Fing is a mobile app used for scanning wireless networks for devices, router/firewall information, and security status.

## Implications
* Security Audits: We can use the information gathered during wardriving to identify vulnerable or unprotected networks in small businesses downtown. We can then notify the business owners and recommend improvements.
* Penetration Testing: A free penetration test could be offered to a local business.
* Decreasing Interference via Channel Assignment: After scanning a campus environment, we could find weak access points and then log into them via default passwords. Then, we could change the channel assignment to reduce interference in the area, allowing for better service in a wireless deployment.
* Public WiFi Mapping: Make a map of free-to-use and public Wi-Fi networks around Burlington for visitors and tourists.
* Wireless Site Surveys: Make a map of free-to-use and public Wi-Fi networks around Burlington for visitors and tourists.




