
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
