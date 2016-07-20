
- Get VCP Drivers at [the FTDI page](http://www.ftdichip.com/Drivers/VCP.htm).

- Check if the sources needed for Driver Installation is in the folder shown below.
 - Linux source directory : /usr/src/linux-xx.yy.zz/
 - Temporary directory for Driver source build

 - See your Linux Kernel version by the command : `cat /proc/version`

- Install the Driver 
 - Copy the files to /usr/src/ftdi_sio directory.
   ```bash
   /usr/src/linux-xx.yy.zz/drivers/usb/serial/ftdi_sio.h
   /usr/src/linux-xx.yy.zz/drivers/usb/serial/ftdi_sio.c
   /usr/src/linux-xx.yy.zz/drivers/usb/serial/usb-serial.h
   ``` 
 
 - Set the response speed to 1 msec.
 
  - Modify `/usr/src/ftdi_sio/ftdi_sio.c`
    Add "define" to the first part of @@ ftdi_sio.c file
    ```c
    #define FTDI_LATENCY_TIMER_DEFAULT 1
    ```

  - Modify `/usr/src/ftdi_sio/ftdi_sio.c`
    Find `ftdi_sio_port_probe()` function, and then add the comment attached codes
    The first part of @@ `ftdi_sio_port_probe()` function
    ```c
    static int ftdi_sio_port_probe(struct usb_serial_port *port)
    {
        struct ftdi_private *priv;
        struct ftdi_sio_quirk *quirk = usb_get_serial_data(port->serial);
        struct usb_device *udev; // +
        int rv;                  // +
        char buf[1];             // +
        dbg("%s", __func__);
        udev = port->serial->dev;   //
        priv = kzalloc(sizeof(struct ftdi_private), GFP_KERNEL);
        if (!priv)
        {
            dev_err(&port->dev, "%s- kmalloc(%Zd) failed.\n", __func__,
            sizeof(struct ftdi_private));
            return -ENOMEM;
        }
    ```
 
    Add the highlighted part with bold letters under create_sysfs_attrs(port) on the last part of @@ ftdi_sio_port_probe() function

    ```c
    usb_set_serial_port_data(port, priv);
    ftdi_determine_type(port);
    create_sysfs_attrs(port);

    rv = usb_control_msg(udev, usb_sndctrlpipe(udev, 0),               // +           
    FTDI_SIO_SET_LATENCY_TIMER_REQUEST,                                // +
    FTDI_SIO_SET_LATENCY_TIMER_REQUEST_TYPE,                           // +
    FTDI_LATENCY_TIMER_DEFAULT, priv->interface, buf, 0, WDR_TIMEOUT); // +
 
    if (rv < 0)                                                        // +
    {                                                                  // +
        dbg("Unable to write latency timer: %i", rv);                  // +
        return -EIO;                                                   // +
    }                                                                  // +
```

 - Create Makefile in the /usr/src/ftdi_sio directory as below.
   The path name of KDIR must be changed to Linux Source directory.
   It is written as below since this example uses /usr/src/linux-2.6.28/.
   Write as below and save as "Makefile" using proper small and capital letters.

     ```bash
     obj-m := ftdi_sio.o
     KDIR := /usr/src/linux-2.6.28/                // +
     PWD := $(shell pwd)
     all:
     $(MAKE) -C $(KDIR) SUBDIRS=$(PWD) modules
     clean:
     rm -rf *.ko
     rm -rf *.mod.*
     rm -rf *.o
     rm -rf Modules.symvers
     rm -rf .tmp_versions
     rm -rf .ftdi_sio*
     ```
 
 - Type "make" to build the source
 
 - Register Module

    Connect USB2Dynamixel to PC.
 
    Check if the Driver is changed.
 
 - Erase the existing driver.
   ```c
   # rmmod ftdi_sio
   ```

 - Install new-built driver.
   ```c
   # insmod ftdi_sio.ko
   ```
 
 - It must be reloaded by insmod command after rebooting.



-----------------------------------------------------------------------------------

## Port Settings

**[Setting in Windows](#setting-in-windows)**

**[Setting in Linux](#setting-in-linux)**


##### Setting in Windows

Response speed should be reset to make USB2Dynamixel and Dynamixel respond faster. Follow below.


- If you go to `Control Panel - System - Device Manager`, you can find USB Serial Port as below. Get to the properties.


![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/DynamixelSDK/2.HardwareSettings/Response%20Time/timesetting1.png)

- Click **Advanced** button in **Port Settings** tab.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/DynamixelSDK/2.HardwareSettings/Response%20Time/timesetting2.png)

- Set the Response Time to `1` in **BM Option - Latency Timer (msec)**, then click "Confirm" button.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/DynamixelSDK/2.HardwareSettings/Response%20Time/timesetting3.png)


##### Setting in Linux

- See how much your latency timer of the USB port is by:

`cat /sys/bus/usb-serial/devices/ttyUSB0/latency_timer`

- To change it to 1ms, for example, type below:

`echo 1 > /sys/bus/usb-serial/devices/ttyUSB0/latency_timer`