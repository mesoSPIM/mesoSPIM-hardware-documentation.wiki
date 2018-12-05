# Preparing the Zoom Servo

The mesoSPIM uses a Robotis Dynamixel MX-28R Robot Servo for the zoom knob (of MVX-10?)

It's needed to change the default Setting; to "multi-turn-mode".

[Documentation](http://emanual.robotis.com/docs/en/dxl/mx/mx-28/)

## Necessary parts and tools
* 1x Robotis Dynamixel MX-28R Robot Servo
* RoboPlus Software -> dynamixel wizard
* USB to RS485 Adaptor [e.g.YF USB  RS485 Adapter](https://www.play-zone.ch/de/yf-usb-zu-rs485-adapter.html)
* Cable from Aaptor to Servo
* Powersupply connected to Servo (12V, 1 or 2A)

## Connection
1. USB-COM Adaptor       
2. ![All necessary components](images/robotis_servo/IMG_20180425_155622_1024.jpg)
2. Servo Cable      
3. ![All necessary components](images/robotis_servo/IMG_20180425_102746_1024.jpg)
3. Mounting       
4. ![All necessary components](images/robotis_servo/IMG_20180424_164633_1024.jpg)

## Configuration 

1. Choose the right USB-COM Port           
 ![All necessary components](images/robotis_servo/1_comport.jpg)

2. Open Port and do a Search             
 ![All necessary components](images/robotis_servo/2_comport.jpg)

3. Choose the right Servo ID:001 MX-28             
 ![All necessary components](images/robotis_servo/3_device.jpg)

4. Set to Multi Turn              
 ![All necessary components](images/robotis_servo/4_multiturn.jpg)

5. Test:Type in a new Value and confirm, the Servo should move
 ![All necessary components](images/robotis_servo/6_test.jpg)





 


 





 


