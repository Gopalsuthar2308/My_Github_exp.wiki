## I2C  (Inter Integrated Circuit)

I2C is serial communication and synchronous protocol, that allows a master to initiate communication with a slave device.  
I2c connect many peripherals which is work as slow speed, its normally used for short distance communication means communication within same circuit board.


![basic_i2c](https://user-images.githubusercontent.com/110448382/215161279-772dc9cf-ac97-42cf-ac49-fb8c64da4534.png)  

                         Figure 1: Basics of I2C communication protocol


I2C is a Bi-directional bus, meaning the master can both write to the slave and read from the slave.  
it is have two serial bus lines between master and slave, serial clock (SCL) and serial data (SDA). 
I2C is multi-master multi-slave.
it is half duplex (either master or slave can send data at same time through SDA line). either read or write operation possible via bus at a single time. 


Block Diagram: 
![diagram_i2c](https://user-images.githubusercontent.com/110448382/215161366-b939f561-fb2a-4e80-bab1-8fbc83b4268b.png)  

                         Figure 2: Diagram of I2C communication protocol



here in block diagram 5 device connected to the same I2C bus.
R1 and R2 are the pull-up register which required for I2c devices to communicate properly.  
If address width is 7-bit then we can have 128 slave addresses or if 10-bit then we can have 1024 slave addresses.

**SCL :** clock signal line (serial clock used for all data communication)  
**SDA :** data signal line (serial data)


**I2c communication speed :**  

-> Standard Mode : 100 Kbps  
-> Fast Mode : 400 Kbps  
-> Fast Mode Plus : 1 Mbps  
-> High-Speed Mode : 3.4 Mbps  
-> Ultra Fast Mode : 5 Mbps  
