How to Implement yourself:
    Part List:
*         1. Accelerometer (preferably not LIS3DH, I will mention why later)
*         2. Raspberry Pi 3 w/ Rasbian 
*         3. Wires

    Libraries:
*         1. LIS3DH library from https://github.com/mattdy/python-lis3dh 
*         2. Matplotlib 
*         3. Bluetooth software
*         4. Bluetooth Serial App (Android Device)
*         5. Serial library
        
    Connection:
*          1. Vcc of the sensor to pin 1(3.3V) of Pi
*          2. GND of the sensor to pin 6(GND) of Pi
*          3. SDA of the sensor to pin 3(SDA) of Pi
*          4. SLA of the sensor to pin 5(SLA) of Pi
    Downloads:
*         1.Matplotlib
            Type the following into Pi command line:
                git clone https://github.com/matplotlib/matplotlib
                cd matplotlib
                python3 setup.py build
                sudo python3 setup.py install
*         2. LIS3DH
            Clone https://github.com/mattdy/python-lis3dh
            Run lis3dh.py and use its functions to read the axises 
*         3. Bluetooth
            Connect your android smartphone using bluetooth to the Pi
            Go to the Pi's preferences and make sure it is discoverable 
            Connect and type the following into the terminal
                sudo rfcomm watch hci0
            On the smartphone, connect to Pi using the Bluetooth Serial App found on the Play Store
*         4. Serial
            Type in terminal
                sudo pip install pyserial
            Import into code and use library

Pictures found in code repository!
