Automatically Downloading the Configuration on Driver Probe
-----------------------------------------------------------

The configuration can be loaded on driver probe. For production devices it is desirable to have the maXTouch driver
check the configuration on every boot and upload it if necessary. 

This guards against problems caused by the
configuration being changed accidentally and allows the initial configuration to be set when the firmware is updated.

To ensure that the firmware and configuration can be loaded during driver probe, the driver must be compiled as a
module. The reason for this is that the system call for loading firmware and configuration is not available until the root
file system is booted up. 

If the driver is built-in, therefore, it is not possible to load configuration and firmware during boot-up as the root file system is not ready on driver probe. 

If the driver is built as a module, however, it will be installed after the SAMA5D3 board is powered up and the root file system is loaded.  

The typical error message that is seen on boot up in the dmesg dump is the following:

    "Direct firmware load for maxtouch.cfg failed with error -2"

This message can be ignored if the touch driver is built-in to the kernel.