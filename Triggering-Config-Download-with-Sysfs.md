Configuration Download using Sysfs Attributes
---------------------------------------------

The following command downloads the configuration to the device and backs it up to the NVM. 

Note that the configuration file is named **maxtouch.cfg**.

    echo maxtouch.cfg > /sys/bus/i2c/drivers/atmel_mxt_ts/1-004a/update_cfg

On Linux systems, the file should be placed in the _/lib/firmware_ directory.

On Android systems, the file should be placed in the _/system/vendor/firmware_ directory.

The following is an example of the configuration download messages:

    echo maxtouch.cfg > /sys/bus/i2c/drivers/atmel_mxt_ts/1-004a/update_cfg

    atmel_mxt_ts 1-004a: Found configuration file: maxtouch.cfg
    atmel_mxt_ts 1-004a: Config CRC 0x4FD6D1: does not match file 0x5FD6D1
    atmel_mxt_ts 1-004a: Config CRC in file inconsistent, calculated=4FD6D1, file=5FD6D1
    atmel_mxt_ts 1-004a: Resetting device
    atmel_mxt_ts 1-004a: Config successfully updated

The configuration will not download if the file and chip configuration CRCs are the same.

Additional Notes:

The **maxtouch.cfg** is a renamed version of a configuration in .raw format.  
All T objects must be present in the .raw format to work with the _update_cfg_ logic in the driver.
