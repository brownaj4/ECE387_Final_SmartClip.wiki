Smart Clip Final Project:

Introduction:
    For the gym setting, I decided to make a device that was meant strength performance athletes. I wanted to have a device that was able to show the user quantifiable data to show whether they were progressing in the deadlift. The deadlift is one of the most important lifts for competitive lifters as it demonstrates the explosive power of the individual. Being able to show the actual bar acceleration of the movement would give the lifter a good idea as to how they are performing or improving.

Design:
   My design was to have an accelerometer measure the acceleration of the bar and be able to display that number on the individual's phone. Initially, I wanted to display the average velocity but after a lot of research, that is not possible with an accelerometer and the materials I have access to. Integrating the data from the accelerometer over time produces a lot of error, called drift, and would not be possible for my application.
    I decided to use a Raspberry Pi 3 B+ to read the sensor over i2c, calculate the average acceleration and then send it over Bluetooth serially to the android device using a Bluetooth serial monitor app. The Pi is coded to wait until a ready signal is sent by the smartphone by having the user type "ready" into the serial monitor. The Pi reads when the accelerometer is experiencing increasing acceleration in the Z direction and then takes the average of those values. The Pi also displays a graph of the movement using the Matplotlib library for Python. 

How to Implement yourself:
    Part List:
        1. Accelerometer (preferably not LIS3DH, I will mention why later)
        2. Raspberry Pi 3 w/ Rasbian 
        3. Wires

    Libraries:
        1. LIS3DH library from https://github.com/mattdy/python-lis3dh 
        2. Matplotlib 
        3. Bluetooth software
        4. Bluetooth Serial App (Android Device)
        5. Serial library
        
    Connection:
        1. Vcc of the sensor to pin 1(3.3V) of Pi
        2. GND of the sensor to pin 6(GND) of Pi
        3. SDA of the sensor to pin 3(SDA) of Pi
        4. SLA of the sensor to pin 5(SLA) of Pi
    Downloads:
        1.Matplotlib
            Type the following into Pi command line:
                git clone https://github.com/matplotlib/matplotlib
                cd matplotlib
                python3 setup.py build
                sudo python3 setup.py install
        2. LIS3DH
            Clone https://github.com/mattdy/python-lis3dh
            Run lis3dh.py and use its functions to read the axises 
        3. Bluetooth
            Connect your android smartphone using bluetooth to the Pi
            Go to the Pi's preferences and make sure it is discoverable 
            Connect and type the following into the terminal
                sudo rfcomm watch hci0
            On the smartphone, connect to Pi using the Bluetooth Serial App found on the Play Store
        4. Serial
            Type in terminal
                sudo pip install pyserial
            Import into code and use library

Pictures:
![](https://drive.google.com/open?id=12QxmY_3kDJ3ZVi-e7CWoyAvkd4FhdjK2)
![](https://drive.google.com/open?id=1NkCZebUfDxEOTlwZad-pVCRYKh9EPbUp)









Problems:
    The main problem I experienced during my design was the accelerometer itself. The LIS3DH accelerometer does not work well with a Raspberry Pi and must be connected directly to the Pi. I initially tried using the accelerometer connected through a breadboard and having it pass data wirelessly through a transmitter/receiver chips. However, I found out that the sensor would not work unless it was connected directly to the GPIO of the Pi.
    The sensor is also very sensitive and can throw I/O errors easily if it experienced rough movement. This made it so I was unable to demo it with an actual barbell.





