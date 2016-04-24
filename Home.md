TODO

# Apio

## Ubuntu 15.10

### Step 1: Installation

* **Install apio**:

```
$ sudo apt-get install pip
$ sudo pip install apio
```
* **Check** it is correctly installed, and the get its version number:

```
$ apio --version
apio, version version 0.1.0.5
```

* **Install the apio subpackages**

These subpackages allow us to perform all the apio operations: check the usb, synthesize hardware, upload configuration into the FPGA and so on

```
$ apio install
```
* **Install the driver**

```
$ apio install driver
```

In order to take effect, it is necessary to reboot the computer

### Step 2: Checking the FPGA boards

**Connect the FPGA board** to the USB and execute the **apio system lsftdi** command. If you have connected the nandland go board, you should see this message:

```
$ apio system lsftdi
Number of FTDI devices found: 1
Checking device: 0
Manufacturer: FTDI, Description: Dual RS232-HS
```

When the board is **not connected**, the messages is:

```
$ apio system lsftdi
Number of FTDI devices found: 0
```

### Step 3: Build the hello world example

* Create a folder for making some tests:

```
$ mkdir test
$ cd test
```
* Get the leds example with the following command:

```
$ apio examples -c leds
```

* Enter into the leds folder

```
$ cd leds
$ ls
leds_on_tb.gtkw  leds_on_tb.v  leds.pcf  leds.v
```

* Have a look at the leds.v example. Open the file with an editor (like gedit)

* Edit the leds.pcf file for assigning the nandland go board leds

```
set_io LED0 56
set_io LED1 57
set_io LED2 59
set_io LED3 60
```

**NOTE**: It is necessary to add the -P vq100 option into the SContruct file in order for it to synthesize correctly

* Build the example:

```
$ apio build
```

### Step 4: Upload the hello world example into the FPGA

Upload the bitstream into the FPGA with this command:

```
$ apio upload
```

# Platformio

* Install platformio:

```
$ sudo pip install -U platformio
```
* Install platformio-fpga

TODO

* Configure platformio

```
$ pio platforms install lattice_ice40
```
* Create a new proyect for the icestick or compatible boards

```
$ pio init --board=icestick
```

* Get the leds examples from apio

```
$ rm -r src
$ apio examples -c leds
$ mv leds src
```

* Build the example and upload to the FPGA board

```
$ pio run
$ pio run --target upload
```

