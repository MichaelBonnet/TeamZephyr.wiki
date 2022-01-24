# Hardware Parts Lists
* 1 x [S550 Hexacopter Frame](https://www.amazon.com/FPVDrone-Hexacopter-6-Axis-Unflodable-Landing/dp/B082V45KHH)
* 6 x [920KV Brushless Motors](https://www.amazon.com/Readytosky-Brushless-Motors-Phantom-Quadcopter/dp/B075DD16LK/ref=pd_lpo_1?pd_rd_i=B075DD16LK&psc=1)
* 6 x [40A Brushless ESCs](https://www.amazon.com/Readytosky-Electronic-Controller-Helicopter-Quadcopter/dp/B09G5S9YYG/ref=sr_1_4?keywords=readytosky+esc&qid=1642980745&sr=8-4)
* 6 x [10 inch Propellers](https://www.amazon.com/Readytosky-6Pairs-Propeller-Quadcopter-Multirotor/dp/B0823NNTKD/ref=pd_bxgy_img_2/133-0596881-0078703?pd_rd_w=XCFX0&pf_rd_p=c64372fa-c41c-422e-990d-9e034f73989b&pf_rd_r=FYHQ85MCE9QRBPJHKRFJ&pd_rd_r=c67b7200-0fbe-46fd-9ba8-ef6211d10d29&pd_rd_wg=nXw0W&pd_rd_i=B0823NNTKD&psc=1)
* 1 x [4S 14.8V 6000mAh Lipo Battery](https://www.amazon.com/Zeee-Battery-Quadcopter-Airplane-Helicopter/dp/B096DSRSNX/ref=sr_1_10?crid=3TA9BTXUTEY9L&keywords=4s+lipo+battery&qid=1642981654&s=toys-and-games&sprefix=4s+lipo+battery%2Ctoys-and-games%2C155&sr=1-10)
* 1 x [FlySky FS-i6X RC Transmitter](https://www.amazon.com/Flysky-FS-i6X-Transmitter-FS-iA6B-Receiver/dp/B0744DPPL8)
* 1 x [FS-iA6B RC Receiver](https://www.amazon.com/Flysky-FS-i6X-Transmitter-FS-iA6B-Receiver/dp/B0744DPPL8)
* 1 x [Pixhawk 2.4.8 Kit including:](https://www.amazon.com/Controller-Wireless-Telemetry-Quadcopter-Multirotor/dp/B07NRMFTXL/ref=sr_1_4?crid=3F2JEK1LMU5S2&keywords=pixhawk&qid=1642980896&s=toys-and-games&sprefix=pixhawk%2Ctoys-and-games%2C116&sr=1-4)
  * 1 x Pixhawk 2.4.8
  * 1 x Safety / Arming switch
  * 1 x Shock Absorber for Flight Controller
  * 1 x NEO-M8N GPS
  * 1 x Power Module  T-plug type
  * 1 x 3DR radio Data Transmission Module(915mHZ) (TELEMETRY)
  * 1 x GPS bracket
  * 1 X Buzzer
  * **THE FOLLOWING ARE INCLUDED BUT NOT USED**
    * ~~1 x PPM module~~
    * ~~1 x Pixhawk-I2C Splitter Expand board~~
    * ~~1 x mini USB cable~~
    * ~~1 x mini OSD~~
    * ~~1 x SD adapter~~


# Software
The flight controller is loaded with [ArduPilot's](https://ardupilot.org/ardupilot/index.html) CopterV4.1.3 Firmware through [Mission Planner](https://ardupilot.org/planner/). ArduPilot is an open-source platform used to build autonomous and unmanned vehicles systems for almost any application. One drawback is that mission planner is a window's based software and not available on Mac or Linux.

## Flashing And Configuring The Firmware
Flashing the firmware on to the pixhawk is done through [Mission Planner](https://ardupilot.org/planner/). 
1. Open Mission Planner
2. Connect to the pixhawk by clicking "Connect" in the top right hand corner  
_*Make sure the COM port is the correct one, mission planner will usually automatically configure this_
3. Go to the "Setup" tab in the top left
4. Go to "Install Firmware" on the left side
5. Choose the correct vehicle, in our case it is the hexa-copter
6. After clicking a pop up should appear ensuring you want to install this, click "yes"
7. The install should begin, after finishing unplug the pixhawk from your computer for 5+ seconds to reboot
8. Plug the pixhawk back in
9. Redo step 2. to connect the pixahwk again
10. Go back to the "Setup" tab 
11. Go to ">> Mandatory Hardware" on the left side
12. For each piece of hardware that is applicable calibrate it in our case we did the acceleromters, ESCs, compass/magnometers, and radio  
_*For any issues in calibrating please refer to the ArduPilot documentation_


# Flying

## Before Flying
- Do not fly in tight enclosed spaces. 
- Wear safety goggles while flying, often time plastic parts (especially those that are 3D printed) will shatter from crashes. 
- Check the B4UFLY app to ensure there are no restrictions where you are flying
- Make sure you have access to your FAA TRUST Exam Certficate
- Make sure the registration number of the drone is visible 

## How To
1. Plug in the battery to the drone
2. Turn on your RC Transmitter
3. Arm the drone by holding down the arming switch until it is solid red  
_*If the drone does not allow you to arm there is an error preventing you and should be troubleshooted_
4. Hold the throttle on your RC Transmitter all the way down and to the right until you hear the drone's buzzer go off
5. Your drone should now be armed and ready to fly!

## Trouble Shooting
Trouble shooting the drone can happen for many reasons such as refusing to arm or failing during flight. ArduPilot gives great information when errors are happening which makes it fairly easy to troubleshoot and figure out the cause.

### LEDs
The LEDs on your flight controller will tell you the current status of your drone and have easy to decipher meanings through the colors and flash rate. Here is the [link to ArduPilot LED status meanings.](https://ardupilot.org/copter/docs/common-leds-pixhawk.html#:~:text=LED%2FBuzzer%20Meanings&text=Flashing%20blue%3A%20Disarmed%2C%20no%20GPS%20lock%20found.&text=Flashing%20green%3A%20Disarmed%20(ready%20to,should%20have%20better%20position%20estimate).)

### Messages
LEDs are helpful to gauge that an error is happening but don't tell what error it is. Messages can be much more useful in helping decipher _why_ your vehicle isn't arming. You can **only see messages when connected to the drone** on mission planner either through the usb port or telemetry radio. 
1. When connected go to the "Data" tab on the top left hand side
2. Here you will see different windows of the drone such as "Quick", "Actions", "Messages", and more. **Click on "Messages"** to see real-time status updates of your drone.

### Logs
We have not implemented the use of logs but ArduPilot does support them. You can learn more [here.](https://ardupilot.org/copter/docs/common-downloading-and-analyzing-data-logs-in-mission-planner.html)


# FAQ
- **What do I do if I crash?**  
Crashing happens often, however we have noticed that it can be dangerous to fly directly after a crash. The most common occurance is a mistiming of the ESCs and has happened after every major crash. This is easy to tell because when armed your ESCs will randomly "stall". You will hear the whining of them go in and out randomly as the motors are spinning. **DO NOT FLY** if this is happening. Re-flash and recalibrate all of your sensors to fix this.
- **Why ArduPilot?**  
ArduPilot is completely Open Source and respected by many Aeronautical Engineers who tinker with vehicles. It is easy to use and well supported doucmentation making it a no brainer.
- **What if a part breaks?**  
Many parts are 3D printable on this drone making it very cost effective and fast to fix when a crash happens. 