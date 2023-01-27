## I2C  (Inter Integrated Circuit)

I2C is serial communication and synchronous protocol, that allows a master to initiate communication with a slave device.  
I2c connect many peripherals which is work as slow speed, its normally used for short distance communication means communication within same circuit board.


![Introduction-to-I2C-Single-Master-Single-Slave](https://user-images.githubusercontent.com/110448382/215074344-ddfa87dd-5762-4a2e-8f6c-566e62df37c6.png)


I2C is a Bi-directional bus, meaning the master can both write to the slave and read from the slave.  
it is have two serial bus lines between master and slave, serial clock (SCL) and serial data (SDA). 
I2C is multi-master multi-slave.
it is half duplex (either master or slave can send data at same time through SDA line). either read or write operation possible via bus at a single time. 


Block Diagram: 
![I2C-Communication-How-It-Works](https://user-images.githubusercontent.com/110448382/215074409-972b5669-fd60-4088-a24a-7211e42a4a4c.png)


here in block diagram 5 device connected to the same I2C bus.
R1 and R2 are the pull-up register which required for I2c devices to communicate properly.

SCL : clock signal loine (serial clock used for all data communication)
SDA : data signal line (serial data)


Low speed 
Max speed 5 Mbps