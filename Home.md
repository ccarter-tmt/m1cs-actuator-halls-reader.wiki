Welcome to the m1cs-actuator-halls-reader wiki!

The purpose of this MATLAB script is to enable the reading of the M1CS Actuator Snubber, Offloader and Output Encoder Hall Sensor position sensors. Two single-ended voltage values, proportional to incident magnetic flux from a target magnet, are read and presented as an automatically-updating composite plot. A second plot presents concurrently-updated estimated position values derived from these two voltages.

A hardware interface based on the [LabJack T4](https://labjack.com/products/t4) is required.