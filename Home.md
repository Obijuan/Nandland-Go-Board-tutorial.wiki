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

### Step 3: Build the hello world example

### Step 4: Upload the hello world example into the FPGA