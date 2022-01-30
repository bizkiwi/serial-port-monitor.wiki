# Serial Port Monitor Wiki

## Introduction

### Overview

The Serial Port Monitor is an Arduino-based device capable of monitoring and non-invasively intercepting data sent between a PC and a thermal printer connected via RS-232 serial cable. The device firmware parses intercepted text data for preset keywords to locate positioning of text characters of interest. Successful parsing and reading triggers writing of data to an LCD module and the USB port which connects the device to a second PC as USB host.

The Serial Port Monitor was originally designed as a hardware addon improvement to the **[Made Order Advisor](https://github.com/bizkiwi/made-order-advisor/)** for automating the previously manual process of Pick Slip barcode scanning when orders are completed. However, the device has other potential applications, such data collection as part of a customer loyalty programme.


### Original Method for Serving an Order

![Original Method for Serving and Order](https://github.com/bizkiwi/serial-port-monitor/blob/main/docs/original-method-for-serving-an-order.jpg)


### Improved Method for Serving an Order

![Improved Method for Serving and Order](https://github.com/bizkiwi/serial-port-monitor/blob/main/docs/improved-method-for-serving-an-order.jpg)


## Development Process

### Prototype V1: Breadboard Circuit

![Prototype V1: Breadboard Circuit](https://github.com/bizkiwi/serial-port-monitor/blob/main/docs/prototype-v1-breadboard-circuit.jpg)

![Prototype V1: With Enclosure](https://github.com/bizkiwi/serial-port-monitor/blob/main/docs/serial-port-monitor-prototype-v3-in-enclosure.jpg)


### Prototype V2: With LCD Module and Enclosure

![Prototype V2: Making Serial Port Monitor Prototype V2](https://github.com/bizkiwi/serial-port-monitor/blob/main/docs/making-serial-port-monitor-prototype-v2.jpg)

![Prototype V2: Assembled Device](https://github.com/bizkiwi/serial-port-monitor/blob/main/docs/serial-port-monitor-assembled-device.jpg)


### Prototype V3: With Custom PCB

![Prototype V3: Components ready for Assembly](https://github.com/bizkiwi/serial-port-monitor/blob/main/docs/serial-port-monitor-prototype-v3-components.jpg)

![Prototype V3: Making Serial Port Monitor Prototype V3](https://github.com/bizkiwi/serial-port-monitor/blob/main/docs/making-serial-port-monitor-prototype-v3.jpg)

![Prototype V3: Two Tested Devices](https://github.com/bizkiwi/serial-port-monitor/blob/main/docs/serial-port-monitor-2-tested-prototype-v3-units.jpg)


## References

This project was originally completed by Stephen Julian as part of his Bachelor of Engineering Technology (Electrical) studies. This GitHub repository delivers on intentions to publish the project work under the **MIT Licence**.

While this wiki summarises the project, the complete original project documentation is available in Adobe PDF format below:

**Julian, Stephen (30/11/2018). [Project Report for a Wireless Temperature Monitoring Device.](https://drive.google.com/file/d/1ZjSyXbNijEwYDbYS0D6dacefCjDXCIp1/view?usp=sharing)** (~58MB PDF, 59 pages)


![Serial Port Monitor Project Poster](https://github.com/bizkiwi/serial-port-monitor/blob/main/docs/serial-port-monitor-project-poster.jpg)

**[Comparison of Old System vs New System](https://drive.google.com/file/d/1pQdPBn4heP2tWoWr_QLsQ7ECWvxVQVrX/view?usp=sharing)** (~6MB PDF, 5 pages)

**[Building a Series of Prototypes](https://drive.google.com/file/d/1zIY08Cw1rOjD8Ep5TPsi30DC0ga_er2r/view?usp=sharing)** (~12MB PDF, 4 pages)

**[Project Report](https://drive.google.com/file/d/15fwXZiWurL8Bj4Hp4djAh-f6TK9udDMX/view?usp=sharing)** (~22MB PDF, 36 pages)