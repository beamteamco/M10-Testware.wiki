# DIC Setup

The _M10-Testware_ supports DIC imaging with up to 4 cameras simultaneously. The imaging frequency and saving options are user defined within the software, but some external setup is needed before DIC can be used. The included DIC imaging controller supports Basler GigE and USB cameras. Setting up the DIC involves modifying the included `M10_Imaging_Controller_config.txt` file. This file specifies both the type of camera and serial number to identify it. The file is outlined with the following example:

    cameraL1_type=GigE
    cameraL1_serialNum=21719335
    cameraR1_type=GigE
    cameraR1_serialNum=21494786
    cameraL2_type=USB
    cameraL2_serialNum=21830745
    cameraR2_type=USB
    cameraR2_serialNum=21830722

The parameters `cameraL1_type`, `cameraL2_type`, `cameraR1_type`, `cameraR1_type` specify the 4 camera types respectively. The camera types are either `GigE` or `USB` depending on your camera.

The parameters `cameraL1_serialNum`, `cameraL2_serialNum`, `cameraR1_serialNum`, `cameraR3_serialNum` specify the serial numbers of the cameras respectively.

An example file is included within the software, and just needs to be modified for your particular setup.