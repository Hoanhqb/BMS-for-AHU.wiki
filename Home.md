# Chap1. Welcome to the BMS-for-AHU wiki!

***

##   1.1  Principle

![image](https://github.com/user-attachments/assets/e7aa8813-6aa9-4f17-9fd5-dea4505ac968)

                         figure 1.1 principle of AHU
 
![image](https://github.com/user-attachments/assets/9cf48108-e37f-4839-904e-1ca2521f9066)

                         figure 1.2 Point list AHU

![image](https://github.com/user-attachments/assets/9db7c3f3-ae91-4b8b-b86f-1d8e1b07aeb2)

                         figure 1.3 principle of SAF

![image](https://github.com/user-attachments/assets/c7a60038-6599-4f4a-81b1-98481db8b03f)

                         figure 1.4 Point list of SAF



* 1. Fan: Provides air flow through the system.
* 2. Filter: Filters the air to remove dust and pollutants.
* 3. Cooling Coil: Cools the air.
* 4. Heating Coil: Heats the air.
* 5. Humidifier: Adjusts the humidity level of the air.
* 6. Damper: Controls the amount of air entering or exiting the system.
* 7. Sensors: Temperature and humidity sensors to control the system.

## 1.2 Control Principle:

### 1.2.1 Man Mode:
Operates based on ON/OFF commands from the BMS control interface.
### 1.2.2 Auto Mode: 
Operates based on the schedule set by the BMS.
* When a start command is issued → DDC (Direct Digital Controller) calls for the AHU fan to start.
* When the room humidity > set humidity value +5%, the AHU operates in dehumidification mode.
* When the room humidity < set humidity value -5%, the AHU operates in maintenance mode.
* When a stop command is issued → close the chilled water valve and the hot water valve → DDC calls to stop the AHU fan → AHU fan stops.
* AHU fan fault → close the chilled water valve and the hot water valve → stop the AHU and send a fault alarm to the BMS.
* Filter Alarm → triggers an ALARM on the BMS.
### 1.2.3 Dehumidification Mode:
* The chilled water valve is controlled to maintain the coil temperature at the dew point (calculated from the room temperature and humidity).
* The hot water valve is controlled to maintain the room temperature at the set value.
* Temperature Maintenance Mode:

* The chilled water valve is controlled to maintain the coil temperature at the setpoint (Temp Coil Setpoint) provided by the operator.
* The hot water valve is controlled to maintain the room temperature at the set value.
## 1.3 Principle of  Air SupplyFan

* When a start command is issued → DDC (Direct Digital Controller) calls for the FFU fan to start.
* When a stop command is issued → the FFU fan stops.
* Alarm → triggers a fault alarm on the screen.

***
# Chap2. Fan Coil Unit!
## 2.1  Principle

![image](https://github.com/user-attachments/assets/9daf4c3d-d865-4f79-aef1-15fbeed68fbf)

  figure 2.1 principle

![image](https://github.com/user-attachments/assets/6e66a3da-818e-4a5d-9cf8-19ad4f7105b4)

figure 2.2 ListPoint

## 2.2 Control Principle:

* The FCUs are controlled via thermostats installed in the rooms, with three thermostats controlling three rooms.
* The FCUs in each room are connected to the control system via Modbus communication, with monitoring of their on/offline status. Users cannot control the system directly from the thermostats.
### 2.1.1 Man Mode:
The FCUs in each room are operated based on ON/OFF commands from the BMS control interface, allowing users to set the desired temperature.
### 2.1.2 Auto Mode:
* The fan speed is adjusted based on the set temperature and the room temperature.
* When a start command is issued, the thermostat of each FCU will operate the fan at the corresponding speed (LOW/MED/HIGH) according to the set FAN MODE (LOW/MED/HIGH/AUTO).
* When a start command is issued, each FCU thermostat controls the chilled water valve to maintain the room temperature (through the thermostat's internal sensor) at the set point.

# Chapter3. Chiller System

![image](https://github.com/user-attachments/assets/ccfbf9ab-03d4-4821-a191-34cfa5885117)

