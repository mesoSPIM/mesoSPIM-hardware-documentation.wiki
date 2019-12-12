# Preparing the Zoom Servo

The mesoSPIM uses a Robotis Dynamixel MX-28R Robot Servo for the zoom knob (of MVX-10?)

It's needed to change the default Setting; to "multi-turn-mode".

[Documentation](http://emanual.robotis.com/docs/en/dxl/mx/mx-28/)

## Necessary parts and tools
* 1x Robotis Dynamixel MX-28R Robot Servo
* RoboPlus Software -> dynamixel wizard
* USB to RS485 Adaptor [e.g.YF USB  RS485 Adapter](https://www.play-zone.ch/de/yf-usb-zu-rs485-adapter.html)
* Cable from Adaptor to Servo
* Powersupply connected to Servo (12V, 1 or 2A)

## Connection

### Overview
![All necessary components](images/robotis_servo/conn.jpg)
Before proceeding, double-check polarity of the power with a multi-meter! 
Double-check the cable orientation with respect to the socket's position on the servo: the socket on the far side of that shown in the image has ground on the shaft side!
Even if you have the adaptor shown  in the image, you may need to reverse D+ / D- (which go to A / B) in order to get a connection. 
No Ground needed on data wires. 
NOTE: you might need to wire the *data* wires the opposite way to that shown in the diagram. 
Do this if the connection fails. 

####  1. USB-COM Adaptor
![All necessary components](images/robotis_servo/IMG_20180425_155622_1024.jpg)
#### 2. Servo Cable      
![All necessary components](images/robotis_servo/IMG_20180425_102746_1024.jpg)
#### 3. Mounting
Here, a Robotis FR07-S101K Side Bracket is attached to the servo and
mounted to a Thorlabs TR100/M post via a custom adaptor plate. This
adaptor plate is not strictly necessary and can be replace with a
M6 washer and a M6 flathead screw. If the zoom servo is mounted upwards as in the picture, the default values from the config file templates can be used. 

![All necessary components](images/robotis_servo/IMG_20180424_164633_1024.jpg)

## Configuration
#### 1. Choose the right USB-COM Port           
If necessary, use the Windows Device Manager while plugging/unplugging the USB to RS485 Adaptor to identify the COM port.       
Set this COM port in the Dynamixel Wizard program ("find it in the "Expert Tab").
![All necessary components](images/robotis_servo/1_comport.jpg)

#### 2. Open Port and do a Search
Probably your servo will connect with Baud 57142
![All necessary components](images/robotis_servo/2_comport.jpg)

#### 3. Choose the right Servo ID:001 MX-28             
![All necessary components](images/robotis_servo/3_device.jpg)

#### 4. Set to Multi Turn              
![All necessary components](images/robotis_servo/4_multiturn.jpg)

#### 5. Test:Type in a new Value and confirm, the Servo should move
![All necessary components](images/robotis_servo/6_test.jpg)

#### 6. Set baud rate to 1000000. 
Then hit Apply. Disconnect and try reconnecting to confirm it works. 
Disconnect again. You're done!
