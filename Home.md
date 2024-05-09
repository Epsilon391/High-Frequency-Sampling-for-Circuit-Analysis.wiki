# What Is The Goal Of The Project
The goal is to find a method for circuit sampling that can produce usable data. This data is then compared with a model of the circuit to access component health. Since this is intended to be implemented in a power system, it should be able to sample high-frequency signals.

# What Has Actually Been Accomplished
We built a device that can measure the ripple current at the output of a buck converter.

# How To Use
## Overall Circuit Diagram

![image](https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/assets/85028735/bf5dc3c0-9d6d-4712-908e-45927a6820ea)

## Buck Converter
### How It Works
A DC-DC Buck converter is also known as a step-down converter because it reduces an input DC voltage to a lower DC voltage output. This is accomplished by using a transistor to switch between a high V and 0 V, and using a capacitor to slow the response down. By adjusting the duty cycle, you can control the output as seen below, where a 24 V signal is converted to 11.5 V.

![image](https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/assets/85028735/1dfc8ad4-2659-46d2-a521-450546926b45)

Because of the circuit’s design, a switching speed of 50 kHz will cause the output to oscillate with a peak to peak of about 100 mV at 50 kHz. This oscillation is what this project is aiming to detect. 
### Connections
The buck converter shown below has the 24 V input on the left, and the output on the right. The output is connected in parallel with the load and the sampling circuit.

![image](https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/assets/85028735/0bf289f8-c9e6-4931-8a58-1dbc57abcc0f)
![image](https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/assets/85028735/82fd7a08-2c03-4e03-9aa0-1111de24e979)

## Signal Processing
Amp: [Amazon Link](https://a.co/d/e4ZOC5z)
### Why Is It Needed
The output of the buck converter has a 11.5 V offset and is oscillating at 100 mV. In order to make this design more widely applicable, we added a high-pass filter (HPF) and an amplifier. 
### Wiring
Our HPF design uses a 20 nF capacitor and a 10 kΩ resistor, yielding a cutoff frequency of 800 Hz. This makes it so that the oscillation is centered at 0V, removing the DC offset completely. We used an instrumentation amplifier to get the oscillation to range between 0 and 2 V. The wiring is shown below.

![image](https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/assets/85028735/3292ac3e-3125-4bd6-b2cc-05f7bc890b4f)

Amplifier: [Additional Info 1 | ](https://www.electroschematics.com/module/)
[Additional Info 2](https://protosupplies.com/product/ad620-instrumentation-amplifier-module/)

The amplifier has two potentiometers, one for the DC offset and one for the gain. **If the signal crosses 0, then the amp will not work**, hence the inclusion of the DC offset.

## STM32
STM32 Blue Pill: [Amazon Link](https://a.co/d/2km0XHy)
USB to ttl: [Amazon Link](https://a.co/d/2wUtLAv)
### What Is It
The STM32 is a family of microcontroller ICs from STMicroelectronics. Our project utilizes a BluePill development board with an STM32F103C8T6 IC on it that is reprogrammable, allowing users to program it for diverse applications. The chip was selected for its high processing speed, memory capacity, and peripherals such as the ADC and UART. 
### Pins
Our project was focused on utilizing the BluePill for its ADC and UART peripherals. The BluePill has two 12-bit resolution ADCs and three UART ports. 
The pins our project used are labeled in the following table: 

|  Blue Pill Pin  |      Use      |     Connected To    |
| --------------- | ------------- | ------------------- |
|        A1       |     ADC_1     |  Amp Singal Output  |
|        A2       |   USART2_TX   |    USB to TTL RXD   |
|        A3       |   USART2_RX   |    USB to TTL TXD   |
|        G        |      GND      |    USB to TTL GND   |

**Note: Make sure the Blue Pill board is also grounded to common ground at some point.**

### IOC Configuration
IOC files are CubeMX original project files that contain setting information about your system setup. They are very important and slightly tricky to get the hang of so after downloading the IDE (next section) we highly encourage you to watch some beginner's videos if you don't understand how they work before working on the code. 
<br>
A basic explanation is that the file is a user interface to select pin configurations and details for peripherals like the ADC UART and timers. It also allows you to make changes to the clock configurations. Take a look at our IOC file to see what settings we selected. Editing the IOC updates the C code and prepares it for more simple programming. 
![image](https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/assets/92696445/bd52d3a5-c412-48f6-9df0-25cf62eb3175)

**Tip: If you are updating C code and then go back to make changes to the IOC file, close out of all C files and then save the IOC so that all other files are updated properly**

### IDE
The STM32 can be programmed in the C language using the STM32 Cube IDE programmer which can be downloaded [here](https://www.st.com/en/development-tools/stm32cubeide.html#get-software). Version 1.15.0 was used to develop our code. You'll have to create a free STM32 account to connect to when you make your projects.  
### Programming the STM32
To program the STM32 a project must be created and the STLink must be connected to the Bluepill board via 4 pins. 
##### Project Creation
Note: If you plan to import our project follow steps 1-2 and go to File > Import > General > Existing Projects into Workspace to select our project from the location in your file system.

<br> If you plan to create a new project: 
1. Open STM32 Cube IDE on your computer. 
2. Login using the myST button at the top 

![image](https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/assets/92696445/57bc4bb7-68a9-41ac-be0a-e86565126904)

3. Go to File > New > STM32 Project

<img src="https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/assets/92696445/d88cf546-7820-4e21-b45a-c196ec0c7551" Alt="image" width=750px>

4. Search for the STM32F103C8T6 in the field labeled Commercial Part Number and select the device. 

<img src="https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/assets/92696445/3eb877bb-614f-4a7b-9dc1-8ca1d708b0d5h" Alt="image" width=750px>

5. Click Next
6. Create a name for your project and leave the other fields as their default. 

<img src="https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/assets/92696445/86b4eb3f-92f4-4921-9443-28e3b6b2fe88" Alt="image" width=500px>

7. Click finish and a new project will be created. The project should open your IOC file. 
<br>
<br> Note: On step 3. you can also select to create a project from an existing IOC file. This is an option you can try with our ioc file, however, we didn't have much luck with this approach.
 
##### Uploading a Completed Project to the BluePill
1. Once all code has been completed click the hammer button in the tool tray to build your project. 

<img src="https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/assets/92696445/eeb17c43-f343-4139-bf46-ce9af1219249" Alt="image" width = 50px>

2. If the project is built correctly, you will get a message similar to this one.

<img src="https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/assets/92696445/f9e2ab60-e00f-4704-9f32-ac494791bdc5" Alt="image" width = 750px>

3. Once the project is built, connect STLink pins to the corresponding pins on the Blue pill based on the following table

|  Blue Pill Pin  |  ST-Link Pin  |   
| --------------- | ------------- | 
|      SWCLK      |       2       |
|      SWDIO      |       4       |
|       GND       |       6       |
|      3.3V       |       8       |

![image](https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/assets/92696445/03caa2b2-14ac-4f46-9064-602eb531f05a)

4. Ensure the BluePill is properly grounded
5. Plug in the STLink to a USB port on your computer
6. Press the green run button in the tool tray.

<img src="https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/assets/92696445/7e30e28d-391e-4121-8607-b750cccfc6bc" Alt="image" width = 50px>

7. Leave the default settings and press ok to upload to the BluePill.

Note: If you get an error about the STLink firmware not being upgraded try the following video: [STM32GC102CB ST-Link v2 clone - How to Upgrade Firmware](https://www.youtube.com/watch?v=RDrvFFXttAE)

## Raspberry Pi
Our Raspberry Pi's purpose is to read and display the data from our collection method for later post-processing and failure identification. 
### Connections
The external connections for our setup of the RaspberryPi is as follows: 

|  Raspberry Pi   | External Connection |   
| --------------- | ------------------- | 
|    USB Port     |      keyboard       |
|    USB Port     |        mouse        |
|    USB Port     |  USB to TTL Module  |
|    HDMI Port    |  HDMI Computer Port |
|  Micro USB Port |  Computer USB Port  |

Note: The external connections for the USB to TTL module can be found in the STM32 section
### Programming
Our design features a Python script on the Raspberry Pi (ECE_449_RW_to_CSV.py) that opens a UART port and reads data as comma-separated values. This data is stored in a CSV file on the Pi board and the file's data is read and graphed to the screen. Additionally, this graph contains the simulated results from our MATLAB-created simulation, so the values can be compared.  

After the data is read, the following calculations are performed on the raw ADC values: 

$$ {ADC \ Value \over (4096.0 * 3.33 * 2 * 90.0 / 1640.0)} $$

* The value is divided by 4096.0 since the ADC has a 12-bit resolution
* The value is divided by 3.33 * 2 because the ADC expects a range of +/ 3.3 Volts
* The value is divided by 90.0 / 1640.0 to account for our amplifier gain

Running the code: 
1. Press run 
2. The user is prompted to press s on the keyboard to receive info. 
3. After sending an 's' via the keyboard, the results are processed and displayed on the screen. 

# Future Work

## Big Picture
Currently this system is capable of simulating a buck converter and it's capacitor ripple and then measure 20 samples per period. The raspberry pi can display both the simulation values and measurements. 

The future goal of this project is to create a system which can simulate many types of power conversion circuits and then compare those results with measurements from multiple types of components. The system should be capable of predicting and identifying when a circuit will fail.

### Requirements

1. Create a modular simulation which is customizable to simulate multiple types of power conversion circuits
2. Create a measuring system which can accurately sample voltages at a high frequency
3. Create a system capable of identifying and predicting failure for multiple types of components on power conversion circuits

### Potential Upgrades For The Current System

1. Upgrade the simulation to support other types of power conversion circuits
2. Improve the physical measuring circuit by using a PCB or perf board to connect the filter, high precision amplifier and STM32
3. Improve the resolution of the measuring circuit by replacing the STM32 with a board with an ADC that can sample at a higher rate
4. Improve the resolution by collecting samples from multiple periods and using a regression across all of the sampled periods
5. Create and test a system to predict circuit failure and alert the user to replace failing components



