The driver controls touch acquisitions by altering parameters in the Power Configuration T7 object.

When the Linux OS starts the driver probe process to pair hardware components with their supporting drivers, the
running configuration in the maXTouch device is cached.

When the system is stopped, a zero configuration is written to the active and idle times parameters. This puts the
maXTouch device into a deep sleep mode.

During driver probe, a reset of approximately 100 ms is performed. Note that the maXTouch device’s RESET line is
active low, so a `gpiod_set_value` system call of 1 to the `reset_gpio` variable will set the RESET line low. The
driver code is as follows:

    #define MXT_RESET_INVALID_CHG 100 /* msec */

    if(!(IS_ERR(data->reset_gpio))) {
    dev_info(&client->dev, "Resetting chip\n");
    msleep(MXT_RESET_GPIO_TIME);
    gpiod_set_value(data->reset_gpio, 1);
    msleep(MXT_RESET_INVALID_CHG);
    gpiod_set_value(data->reset_gpio, 0);
    }