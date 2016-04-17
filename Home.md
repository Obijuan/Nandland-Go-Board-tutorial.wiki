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
apio, version 0.1.0.1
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

In order to take effect, it is necesary to reboot the computer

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

### Step 4: Upload the hello world example into the FPGA