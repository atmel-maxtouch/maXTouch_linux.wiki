## sysfs

The _sysfs_ interface is a virtual file system for exporting kernel objects and is a ram-based file system based on _ramfs_.  It provides a means to export kernel data structures, their attributes, and the linkages between them to userspace.

Attributes are created within the driver for direct access to a firmware flash or the configuration (for example,
_update_fw_, _update_cfg_). 

Other attributes are created to access information obtained by the driver (for example,
_fw_version_, _hw_version_, _config_crc_). 

Store and show functions are created to allow write and read access to
the attributes.

When the _sysfs_ attributes are created, they appear as files in the _/sys_ directory. The path is as follows:

    _cd /sys/bus/i2c/drivers/ddddd/b-00xx/_

where:

    ddddd = Name of the driver. For instance, "atmel_mxt_ts", "sec_touch", "maXTouch", etc.

    b = I2C Adapter

    00xx = I2C Address

For example:

    _cd /sys/bus/i2c/drivers/atmel_mxt_ts/1-004a_

The attributes created by the driver are as follows:

• _fw_version_ – Gets current firmware version of the device

• _hw_version_ – Gets the maXTouch device’s family ID and the variant ID

• _update_cfg_ – Used to update the configuration

• _config_crc_ – Used to get current configuration CRC from the device

• _debug_enable_, _debug_v2_enable_, _debug_notify_ – Attributes used to enable debug messages to be polled
from the dmesg (driver message) buffer or the maXTouch device Message Processor T5 object.

• _mem_access_ – Gives access to the I2C address space for mxt-app operation and config loading

• _mxt_debug_msg_ – Enables access to the Message Processor T5 messages from the device
