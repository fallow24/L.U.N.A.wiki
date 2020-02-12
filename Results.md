
## Results
Results for Rolling:
in Videos:  60% Power. 
[![Roll 1](https://res.cloudinary.com/marcomontalbano/image/upload/v1581005771/video_to_markdown/images/youtube--4A9AdD9eoiU-c05b58ac6eb4c4700831b2b3070cd403.jpg)](https://youtu.be/4A9AdD9eoiU "Roll 1")
[![Roll 2](https://res.cloudinary.com/marcomontalbano/image/upload/v1581005862/video_to_markdown/images/youtube--cJOBozcbXv8-c05b58ac6eb4c4700831b2b3070cd403.jpg)](https://youtu.be/cJOBozcbXv8 "Roll 2")
Notice: When stopping the Motors a backwards motion is forced because of the negative momentum because the wheels slow down.
Due to the movement being introduced by the acceleration, a complete Stop of the wheels is useful when doing multiple tests.


Other measurements resulted in the following maps of a closed room (roll-test and mapping test in separate Envoirements):

![First Scan Without Rolling, Without Top](https://github.com/fallow24/L.U.N.A/blob/master/Media/FirstDecentMap.png)
A scan without major movement and without top shell. 

![Test Scan without Rolling, With top on](https://github.com/fallow24/L.U.N.A/blob/master/Media/testScanWithTop.png)
Test without rolling but with top shell. The inhibitions due to the plastic shell become obvious.

![Scan when rolling the Sphere by Hand](https://github.com/fallow24/L.U.N.A/blob/master/Media/RollingTestMap.png)
Test with rolling and top shell. You can see the  blocked points of the laserscanner and the synchronization issues as points below the ground are detected.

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
