## Week 02 Reflection
Summary of Accomplishments
- Worked on the hardware side of the build 
- Attempted to fix drivers on the monitor
- Studied Raspberry Pi hardware builds

Issues Encountered
- Could not get drivers to work for monitor due to them being outdated
- I ended up ordering a new monitor off of Amazon that works via HDMI
- This monitor is actually bigger than the last one, which might end up working better than the last concept

Skills Acquired
- I definitely developed my ability to find another path when nothing I'm doing works
- I reinstalled the OS to reset everything several times this week just trying to get the monitor to work. So hopefully, I'll have better luck with the new monitor :)

Ideas for Next Week
- I can redesign the EDA schematic to better fit the new monitor, which connects through HDMI instead of GPIO pins

## Week 03 Reflection
Summary of Accomplishments
- Fixed most of the monitor issues
- Found chassis STL files that will fit my build
- Upgraded monitor

Issues Encountered
- The new monitor had some issues of its own, mostly HDMI config things that I was able to figure out through some Internet research
- The display on the screen is now shifted about 1.5" to the right, causing a bit to be cut off. I plan to spend this weekend fixing that.

![image](https://github.com/LilPest0/CCC410F22/assets/90120192/98e0c7c0-ab73-4684-946b-8e21b6564044)

Skills Acquired
- Problem solving skills
- Learned the ins-and-outs of Raspberry Pi config

Ideas for Next Week
- Reformat configs to justify the monitor
- 3D print a chassis now that I have the STLs
- Experiment with software

## Week 04 Reflection
Summary of Accomplishments
- Fixed ALL of the monitor issues
- Printed first model of chassis

![image](https://github.com/LilPest0/CCC410F22/assets/90120192/b2cc3264-7d4d-4743-8394-42e5fb6e615b)

![image](https://github.com/LilPest0/CCC410F22/assets/90120192/0c7c2557-7eaa-40c1-b264-3115a2ac4a11)

![image](https://github.com/LilPest0/CCC410F22/assets/90120192/72f05c39-794f-4425-a6c6-2c6faafc3c7f)

Issues Encountered
- Last week I was having trouble with the Pi's display being shifted offscreen. I figured out that in order to fix it, I had to delete a driver that was installed in one of the PiOS updates. Once that was done, I simply reformatted the overscan to make the screen fit.
- The case I printed will probably need some revisions

Skills Acquired
- Problem solving skills
- Learned the ins-and-outs of Raspberry Pi config
- 3D design and printing

Ideas for Next Week
- Download and configure software (GPSD, Kismet and WiGLE)
- 3D print a new chassis

## Week 8 reflection:

Summary of Accomplishments

- Over the last 5 weeks, I finished the hardware and software sides of the build. 
- I fixed the issues with the monitor
- I installed all necessary programs, drivers and daemons for wardriving
- 3D-printed a case for the device
- Acquired a new portable and rechargeable battery pack so I don’t take 1200 amps to the finger again

Issues Encountered

- It turns out Kismet was removed from the apt libraries, so I had to install it from the third party site. This process proved to be extraordinary challenging and took nearly two weeks of researching and running in circles to complete.

Skills Acquired
- Problem solving skills
- Kismet
- Installation methods through Linux CLI

Ideas for Next Week

- Try doing a sample run of Kismet to finalize the process of wardriving
- Perhaps automate this process with a bash script

## Week 9 reflection:

Summary of Accomplishments

- I spent this week of spring break in Iceland on vacation, so I did not get around to working on the physical project as I couldn't bring it with me. (I don't think TSA is into wardriving skateboard modules.)
- Once I returned to Burlington, I spent some time thinking about how I can conduct test runs to prove the project's concept.

Issues Encountered

- Travel made it hard to make much progress this week.

Skills Acquired
- Developing planning skills

Ideas for Next Week

- Try doing a sample run of Kismet to finalize the process of wardriving

## Week 10 Reflection:

Summary of Accomplishments

- This week, I had a meeting with Joe. He told me to move the scope of my project to not only detect WiFi nodes, but also Bluetooth. I'm happy to say I was able to successfully prove my ability to do both.
- I finally got Kismet to run and detect devices, such as WiFi routers, any IoT device, Bluetooth devices and even cars driving by my house. I was able to see BSSIDs and MAC addresses for all of them, and then save the logs once I was done.
- I also got the GPS system to work, so I can see my elevation, latitude and longitude and positions of devices.

Issues Encountered

- Trouble in getting the GPS to work, I fixed it by changing permissions and updating a config file.
- I was struggling to actually run Kismet itself, but I was able to fix it by changing a few configs and permissions.

Skills Acquired
- Bash scripting
- Problem solving

Ideas for Next Week

- Start warskating in parking lots to gather Bluetooth and 802.11 information from cars
- Try picking up signals from airplanes by the airport
- Start building the map

## Week 11 reflection:

Summary of Accomplishments

- Conducted some wardriving around the University Mall and the BTV airport
- Scanned for 802.11 & Bluetooth devices
- Analyzed data

Issues Encountered

- Trouble in getting the GPS to work
- Trouble in converting data from kismet logs

Skills Acquired
- Data analysis & processing
- Problem solving

Ideas for Next Week

- Do some more warskating
- Analyze data and draw conclusions from it
- Start forming a report
- Data node mapping

## Week 12 reflection:

Summary of Accomplishments

- More wardriving, this time with a car
- Prepared a presentation for the Capstone Showcase
- Reconfigured hardware to be more ergonomic

Issues Encountered

- Trouble in getting the USB enumeration to work when I rearranged the hardware. I was able to solve this pretty easily with some handiwork.

Skills Acquired
- Hardware skills
- Problem solving

Ideas for Next Week

- Finish presentation
- Form report
- Make a demo video

![image](https://github.com/LilPest0/CAPSTONE-PROJECT-Benji-Gifford-Warskating/assets/90120192/7c876964-27ce-422e-a571-65ea2fe402a3)

## Week 13 reflection:

Less than two weeks remain until the due date of the Capstone project. The construction of the THRESHER wardriving system is complete, along with the datagen. All that's left to do now is to prepare the final demonstration.

Summary of Accomplishments

- Created slideshow for presentation
- Began planning final video
- Sprint IV meeting with Eastman

Issues Encountered

- None

Skills Acquired
- Making kickass presentations
- Articulating my knowledge of wireless recon

Objectives for Next Week

- Finish presentation
- Make final video 

![image](https://github.com/LilPest0/CAPSTONE-PROJECT-Benji-Gifford-Warskating/assets/90120192/b0a97f27-14a4-474f-947a-f9a7ace3e523)

