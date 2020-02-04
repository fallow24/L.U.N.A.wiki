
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
