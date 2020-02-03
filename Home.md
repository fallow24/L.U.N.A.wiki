![L.U.N.A. Logo](https://github.com/fallow24/L.U.N.A/blob/master/Media/luna_logo_notext.png)

# L.U.N.A. - Laser-Mapping Unidirectional Navigation Actuator
## Introduction
The L.U.N.A. sphere has a simple goal: roll into an area and create a 3D model of the environment. The design was chosen due to its multi-directional nature, however the current prototype was build to roll in one direction only.

Different application scenarios could include:
* Mapping of underground tunnels that are not accessible to humans or larger robots
* Mapping of planetary surfaces (such as lunar craters) and similar scenarios.

The project was developed within the _FloatSat_ - Module of the Julius-Maximilians-University of Würzburg by three Satellite Technology students: Fabian A., Anton B. and Jasper Z. 


***


## How to use L.U.N.A.
This section shall function as an introduction on how to reproduce the results mentioned below. The physical setup and the software structure will be explained and a simple follow on guide on how to use it will be given.

**TLDR:** Connect the power and the voltmeter. Assemble the sphere in such a way that the plastic sphere is properly shut. Tape it shut! Run the launch file `~/catkin_ws/launch/launch.py`, the nodes `pwm_commander pwm_reader`, `pwm_commander pwm_const_publisher`, `pwm_commander high_res_pwm_to_pin` on the RaspberryPi and control the throttle via `pwm_reader`. Run the node `point_cloud point_cloud` on your machine and visualize the data using 3DTK.

### Hardware
The sphere consist of four easily dissassemblable parts: The lower hemisphere, the upper hemisphere with measuring slits in the plastic, the top plate with adjustable weights and the support structure to which all other parts are attached by screws. PICTURES HERE The support structure is made of acrylic glass and is attached to the laser scanner (SICK LMS100) as a main point of attachment. The CAD files for the design can be found [here](https://github.com/fallow24/L.U.N.A/tree/master/CAD-Model).

To assemble the sphere first connect the battery to the power cable and turn on the voltmeter by plugging the battery charging port into it. Place the support structure into the lower hemisphere and place the top plate on top in such a way, that it balances the sphere. Make sure to place the support structure as centered as possible and next to the blockade found at the bottom. Now place the upper hemisphere on top with the laser scanner facing the measuring slits. It is likely that you will have to readjust the position of the support structure multiple times until the upper hemisphere fits nicely. Finally tape the sphere closed using the tape of your choice. Now you should be good to go to start the software driving the sphere.

### Software

It is required to set up the `catkin_ws_pi` on the RaspberryPi and the `catkin_ws_host` on a linux machine with a current ROS install. Make sure both workspaces are compiled without error before continuing. To start the L.U.N.A. sphere there are two options: the python start scrip via command line or the app. Both will be described.

**Start Script** 
1. Connect your Computer to the RaspberryPi on the sphere using the wireless network _ubiquityrobot3929_ using the password "_robotseverywhere_". 
2. Open a ssh connection using the command `ssh ubuntu@ubiquityrobot.local`. This will prompt you to enter a password. Enter "_ubuntu_"
3. Navigate to the launch file folder (`cd catkin_ws/launch`).
4. Execute the launch script (`./launch.py`) this will start all devices except for the motors/ESCs
5. Open three new terminals and connect them to the RaspberryPi (Step 2)
6. For each terminal do the following:
   1. Start the pwm reader `rosrun pwm_commander pwm_reader`
   2. Start the pwm constant publisher `rosrun pwm_commander pwm_const_publisher`
   3. Follow this procedure:
        1. Log in as root `su` using the password "_ubuntu_"
        2. Navigate to the catkin workspace `cd ~/catkin_ws`
        3. Source the workspace `source devel/setup.bash`
        4. Run the pwm to pin node `rosrun pwm_commander high_res_pwm_to_pin` 

**App**

Download the apk found in the [repository](https://github.com/fallow24/L.U.N.A/blob/master/LunarApp2/lunarApp.apk) and install it on your android phone. Connect your phone to the wireless network _ubiquityrobot3929_ using the password "_robotseverywhere_". Make sure your phone has no further internet connection i.e. turn off your mobile data. Open the app and and click _OPEN SSH_ and afterwards _TEST SSH_. The app should show the current time if the connection succeeded. Using the sliders you can now turn on all nodes one after another. SCREENSHOT OF APP HERE

After either one of the procedures above, all required nodes at the RaspberryPi should be running. You can double check by calling `rosnode list` in a connected terminal to see all nodes. You should be able to control the sphere using commands send to the `pwm_reader`. These commands have the following format:

 `[command] [value]`

Possible commands are:
 * `d [0 - 100]` = direct feed-through mode 
 * `s [0 - 100]` = smooth acceleration mode 
 * `v [0, 1]`    = set vibration controller to be off(0)/on(1)
 * `m [value]`   = set smoothness factor, its the the time (value*100ms) which the controller waits to increment                   or decrement the current PWM to the desired PWM, which leads to a smooth translation
 * `t [value]`   = set standard deviation upper threshold for vibration controller (the lower threshold is hard-coded. Its default value is 4.)
 
On your computer use a terminal to export the ros master URI `export ROS_MASTER_URI=http://ubiquityrobot.local:11311`. In this terminal you can now run the point cloud node (`rosrun point_cloud point_cloud`) to turn the data published by the RaspberryPi into data readable for 3DTK. 

To visualize the created data please refer to the documentation of [3DTK](http://slam6d.sourceforge.net/doc/show.html).


***


## Development History
### First Design
The main idea for the first design was to reduce movement of the laser scanner thus putting it exactly in the middle hence limiting the laser scanners movement to rotational movement and removing translation movement completely. 

A similar approach was used for the placement of the IMUs. Three IMUs arranged on the side, front and bottom are equivalent to one virtual IMU in the center of the Sphere. Taking the angular velocity of only one axis (Z-axis) for each IMU enables us to get a less noisy angular measurement as the IMUs each only rotate about that axis but experience no translation along the given axis. 

The laser scanner is the main structural block to which everything is attached. Give the different screw ports the support structure was assembled around it. The slits in the support structure were added in order to not impair the laser scanner's measurements. The two brushless motors were then each placed on the side of the support structure with spacers that leave room for the IMU underneath one of the motors. The brass weights were attached to the motor shafts using strong epoxy glue. 

The structure was then, as it was, placed inside the acrylic glass ball and the motors started to see it rolling.

The first draft for the motor controller was implemented using the WiringPi library to put a Pulse Width Modulation (PWM) signal on two of the GPIO pins of the RaspberryPi. These were the input for two ESCs that control the motors.

### Improvements

After the first design multiple improvements were made to improve the rolling capabilities and measurements of the sphere. 

**Weight Distribution** As the center of mass wasn't ideally in the middle of the sphere more angular momentum was required to rotate the sphere. Further weights were added including a movable weight on the top plate. This enabled us to move the center of mass very close to the center of the sphere thus reducing the required angular momentum.

**Added Weight for Fly Wheels** The brass weights by themselves where too light to create enough angular momentum at reasonable rpm values. Thus Multiple layers of acrylic glass was attached to the outside shell of the motors. The attachment was again done using the strong epoxy glue. IMAGE HERE

**Measurement Slits** As the laser scanner measurements were strongly inhibited by the acrylic glass ball, measurement slits were cut. These could not be continuous as that would compromise the structural stability and create an edge that would be difficult to roll over. IMAGE HERE

**Higher Resolution PWM** As wiringPi had a minimal PWM pulse length only a resolution of 10% throttle could be realized. Thus a switch to the piGPIO library was executed that enables a throttle resolution of 1%.  

**Blockades Inside Sphere** First tests showed that the support structure rotated inside the sphere. This caused the motors to create angular moments in arbitrary directions rendering the throttle useless. Therefore blockades were added to the sphere stopping the structure from rotating inside the sphere.

**Motor Controller** Unfortunately the brass weights were not drilled in the very center, causing an imbalance when rotating. The resulting vibrations inhibit the movement of the sphere thus a controller was implemented that measures the extend of the vibrations using standard deviations of the IMUs axis that are not rolled over and adjusts the throttle of the motors accordingly.
 
**Friction Granules** To increase friction in order to help the acceleration process the shell of the sphere was coated with a commonly available friction granule (table salt). This decreases slippage of the sphere. 

### Shortcomings

Unfortunately the laser scanner measurements are still very much affected by blockades due to components of the sphere. Specifically the outside shell is a strongly inhibiting factor as an object with the distance of the radius is measured at all times. This causes the resulting map to be very noisy along the path of the sphere and blank in places behind these spots.

Furthermore there are timing issues between the IMUs and the laser scanner. This causes the point cloud node to draw points at locations below the ground as a wrong orientation was assumed for the given laser scanner measurement.

***

## Results

Videos of the sphere rolling can be found [here](https://youtu.be/VkCqv2sRY0I) and [here](https://youtu.be/QX6y9i1QJd4).

The measurements resulted in the following maps:

![First Scan Without Rolling, Without Top](https://github.com/fallow24/L.U.N.A/blob/master/Media/FirstDecentMap.png)
A scan without major movement and without top. 

![Test Scan without Rolling, With top on](https://github.com/fallow24/L.U.N.A/blob/master/Media/testScanWithTop.png)
Test without rolling but with top. The inhibitions due to the plastic shell become obvious.

![Scan when rolling the Sphere by Hand](https://github.com/fallow24/L.U.N.A/blob/master/Media/RollingTestMap.png)
Test with rolling and top. You can see the  blocked points of the laserscanner and the synchronization issues as points below the ground are detected.

***

## Further Work Required

### Improving the hardware
1. We found out, that positioning the Laserscanner as centered as possible, leads to less required frame transformations, but also the laser-beams are perfectly reflected back and therefore detected. As a result placing the laser scanner as close to the sphere shell as possible should lead to better results, because the beams are still reflected, however due to the angle not directly back into the scanner.

2. The weight of the wheels were drilled manually which leads to oscillations while spinning, which is the main reason for vibrations. They should be drilled somehow more precisely (e.g. CNC).

3. Cutting a slit into the sphere for better results. Although we did this, we didn't reduce it to the minimal possible slit, but due to practical reasons the slit was wider than needed.

### Improving Environment
The sphere starts rolling reliably on rubber-underground but not on the stone/beton underground. Despite the approach of a vibration-controller and friction granules, the rubber ground was the only surface where the sphere reliably started rolling.

### Improving Software
Of course there are improvements of the software, such as better filters, more precise measurements etc. But we think the hardware improvements are much more efficient than any software improvements.
