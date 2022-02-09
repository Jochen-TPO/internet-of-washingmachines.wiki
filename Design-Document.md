# Goal
Within the Internet of Washing machines project, Edgise will design the initial hardware and software to monitor a washing machine with the goal of detecting anomalies and advising the user and technician on maintenance and repair tasks that need to be performed.
The design goals for the Edgise team are thus:
1. Design a basic hardware and software platform
1. Allow for hardware extensions to be added (e.g. additional sensors, serial port)
1. Allow for data stream processors to consume the output of the software platform
1. Documentation and device hardware and software source material
This approach should allow UCLL researcher and student teams to look into the ways to develop the final product. Potential research topics are:
* Add a different communication channel (e.g. LoRa - UCLL lab)
* Test (and add sensors to) washing machines before and after repair (e.g. kringwinkel)
* Explore a built-in version of the device (e.g. Vanden Borre)
* Add machine learning to the data stream (e.g. washing program classification, anomaly detection - UCLL lab)
# Architecture
![IoW system architecture](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/IoW_architecture.png)
# Processes
## Overview
![Overview of IoW processes](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/Overview.png)
## Device onboarding
![Sub process: onboarding of device on the portal](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/Onboarding.png)
## Register washing cycle
![Sub process: storing washing cycle measurements on server](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/Monitor%20washing%20machine.png)
## Add data stream processor
![Sub process: add data stream processor to the server](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/Add%20data%20stream%20processor.png)
## Get data dump
![Sub process: get sensor data dump of washing cycles](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/Get%20data%20dump.png)
## Get washing events
![Sub process: receive event updates each time a washing cycle ends](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/Get%20Washing%20events.png)
# Hardware design
## Requirements
### Input
* Power consumption
* Water flow
* Temperature / humidity / pressure sensor
* Accelerometer (vibration sensor)
* Terminals / connectors for additional sensors
### Connectivity
* WiFi
* Serial output
### Processing
* ESP32 or Raspberry Pi Zero W
### Software / firmware
* Read sensors
* Send event updates to cloud platform
* Output event updates to serial port
* Process for connecting to WiFi
* Process for onboarding to cloud platform (including brand and model of washing machine)
## Selected hardware
### Processing unit
As the processing unit we’ve chosen a Raspberry Pi Zero W. These are the factors that where taken into consideration:
* Price: A Raspberry Pi Zero W is available for as little as 10€ - 13€. The final solution does not need to use a raspberry pi (even cheaper ESP32 or other based devices can be used when entering the commercialization phase).
* Software development: the Raspberry Pi will allow for easier prototyping and development of the software. Software can be developed (or updated) directly on the device. There is also a large library of standard software (e.g. access point mode during device setup as user)
* Hardware development: many standard hardware modules are available to easily connect sensors to the raspberry pi. In this case we can pair the Raspberry Pi up with a Groove Base Hat: [Groove Base HAT](https://www.seeedstudio.com/Grove-Base-Hat-for-Raspberry-Pi-Zero.html) . This allows for connecting the 4 base sensors and 4 additional sensors during the UCLL research phase.
![Raspberry Pi Zero W](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/RaspberryPiZeroW.png)
![Groove HAT](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/GrooveHAT.png)

### Sensors
Following the choice of the Raspberry Pi Zero and Groove Base Hat, these 4 sensors have been selected:
* [Environmental Sensor](https://www.seeedstudio.com/Grove-BME280-Environmental-Sensor-Temperature-Humidity-Barometer.html) 
* [Power Sensor](https://www.seeedstudio.com/Grove-Electricity-Sensor.html)
* [Vibration Sensor](https://www.seeedstudio.com/Grove-Piezo-Vibration-Sensor.html)
* [Water Flow Sensor YF-B5](https://www.seeedstudio.com/Water-Flow-Sensor-YF-B5-p-2882.html) or [Water Flow Sensor YF-B6](https://www.seeedstudio.com/Water-Flow-Sensor-YF-B6-p-2883.html)
![Environmental Sensor](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/TemperatureSensor.png)
![Power Usage Sensor](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/PowerUsageSensor.png)
![Vibration Sensor](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/VibrationSensor.png)
![Water Flow Sensor](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/WaterFlowSensor.png)
# Hardware installation
 
Exact design of housing, mounting and connecting of devices is still TBD, perhaps after the basic electronics have been assembled.
The vibration sensor and main IoW modules can be mounted on the washing machine using double-sided sticky foam. The water tube of the washing machine is connected to the flow sensor and an extra tube is placed between the tap and flow sensor.
The IoW device will have to come with some kind of extension cord going through the housing (to accommodate the power sensor) or a housing with power socket needs to be selected.
# Software design (cloud platform)
## Requirements
* Onboarding of new devices
* Management of existing devices
* Reception and storage of event updates
* Onboarding and management of data consumers (API key)
* Access for admins and users (= citizen scientists)
## Program query
Each time a new washing cycle is detected, the user (= citizen scientist) is asked to select the program that was started. This is necessary during the POC / research phase to collect this information because it can not be determined automatically at this stage.
As soon as the device detects the start of a new washing cycle, the user is sent an email with a link to fill out a form. The information from this form will be added to the washing cycle dataset.
This form will include:
* Program name
* Temperature
* Centrifuge speed
* Additional settings
Once a combination of parameters has been submitted, the use will be able to select these from a “presets” drop-down list for future use. At a later stage (when an AI model has been trained) this model can detect the washing program and ask the user to confirm or correct. At an even later stage, when the AI model makes almost no mistakes, these queries can be eliminated.
## Screen designs
### Onboarding
![Onboarding screen design](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/OnboardingScreen.png)
### Programma selecteren
![Program selection screen design](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/ProgramSelection.png)
### Progrogramma bevestigen
![Program selection screen design](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/ProgramSelection.png)
### Foutmelding toevoegen
![Add error screen design](https://github.com/Jochen-TPO/internet-of-washingmachines/blob/main/doc/images/AddError.png)
## User roles
4 user roles have been defined for this project:
* Operator-Administrator: manages users, devices, device status, overall system administration on the portal, can add users or service-user accounts, ...
* End-user: owner of a measuring device, can monitor their own devices and make some basic changes to their own data
* Service-user: reseller of devices / hosehold appliances or service technicians who can monitor devices of their customers, create end-users, ...
* Data-user: can access a data pool of measurements, get measurement updates, provide dashboards or notifications
### User access matrix

| Right - access | Administrator | End user | Service user | Data user |
| --- | --- | --- | --- | --- |
| Create users | Yes | No | Yes | No |
| Edit users | Yes | Own account (limited) | Own customers (limited) | Own account (limited) |
| Create API keys | Yes | Yes, own data only | Yes, own customers only | Yes, filtered data only (filter set by administrator) |

# Messages / API
## Onboarding
### Overview

| | |
| --- | --- |
| **Name** | onboarding |
| **Description** | Allows a device to be onboarded on the IoW portal so it can start sending data. |
| **Direction** | device → portal |
| **When** | After device has connected to the wifi |
| **Protocol** | HTTP POST |
| **Format** | JSON |

### Data

| Name | Direction | Optional | Data type | Description |
| --- | --- | --- | --- | --- |
| hwId | request | required | String | The hardware ID of the device (TBD: CPU serial, MAC address, …) |
| machineInfo | request | required | MachineInfo | Specific information relating to the washing machine model and make |
| deviceID | response | required | UUID | The device ID (unique key) in the IoW portal database |

**MachineInfo**

| Name | Direction | Optional | Data type | Description |
| --- | --- | --- | --- | --- |
| brand | request | required | String | The machine brand |
| model | request | required | String | The machine model number |
| installationDate | request | optional | Date | The date the machine was bought / installed |
| refurbishmentStatus | request | optional | Enum | One of: "new" (new machine), "refurbished" (refurbished machine) |
| zipCode | request | required | Number | The zip code where the washing machine is installed |

### Errors

| Error code | Name | Description |
| --- | --- | --- |
| | deviceExists | Device was already added to the portal. Is this a good idea? Maybe overwrite previous data? |

### Example
`TBD`
## Log data
### Overview

| | |
| --- | --- |
| **Name** | data |
| **Description** | Send a record of sensor data to the IoW portal |
| **Direction** | device → portal |
| **When** | Regular interval or after data change  TBD |
| **Protocol** | HTTP PUT |
| **Format** | JSON |

### Data

| Name | Direction | Optional | Data type | Description |
| --- | --- | --- | --- | --- |
| deviceID | request | required | String | Device id received during onboarding |
| timestamp | request | required | Datetime | Timestamp of measurements |
| current | request | required | Number | Current usage in A |
| waterflow | request | required | Number | Water usage in l/min |
| envTemperature | request | required | Number | Environmental temperature (external to machine) in °C |
| envHumidity | request | required | Number | Environmental humidity (external to machine) in % |
| envPressure | request | required | Number | Environmental air pressure (external to machine) in hPa |
| vibration | request | required | Number | Vibration of the machine (externally measured) in   |
| userParameters | request | optional | UserParameters | Extra measurement information (of additional sensors) |

**UserParameters**

| Name | Direction | Optional | Data type | Description |
| --- | --- | --- | --- | --- |
| userParameter | request | 1..n | UserParameter | List of extra measurements |

**UserParameter**

| Name | Direction | Optional | Data type | Description |
| --- | --- | --- | --- | --- |
| name | request | required | String | Name of the parameter being measured |
| unit | request | required | String | Unit of the parameter |
| value | request | required | Number | Value of the parameter |

### Errors
| Error code | Name | Description |
| --- | --- | --- |
		
### Example
`TBD`
## Register Callback
### Overview

| | |
| --- | --- |
| Name | registerCallback |
| Description | Registers a callback URL (webhook) which will receive washing data each time a washing cycle has ended |
| Direction | Data stream processor → portal |
| When | Depends on data stream processor |
| Protocol | HTTP PUT |
| Format | JSON |

### Data

| Name | Direction | Optional | Data type | Description |
| --- | --- | --- | --- | --- |
| apiKey | request | required | String | The api key received from the IoW platform administrator |
| webhook | request | required | URL | The url to the webhook that will receive the washing cycle data  TBD: could be a service bus or any other kind of messaging platform |
| filter | request | optional | EventFilter | Filter parameters to select which data to receive |

**EventFilter**

| Name | Direction | Optional | Data type | Description |
| --- | --- | --- | --- | --- |
| brand | request | optional | String | The machine brand |
| model | request | optional | String | The machine model number |
| from | request | optional | Datetime | From time |
| to | request	optional | Datetime | To time |
| refurbishmentStatus | request | optional | Enum | One of: "new" (new machine), "refurbished" (refurbished machine) |
| zipCode | request | optional	Number | The zip code where the washing machine is installed |
| washingProgram | request | optional | Enum or String | Selection criterium for which program was started. Format TBD |

### Errors
| Error code | Name | Description |
| --- | --- | --- |
		
### Example
`TBD`
## Data download
### Overview

| | |
| --- | --- |
| Name | download |
| Description | Allows a data mining application to download data sets |
| Direction | Data mining application → portal |
| When | Depends on data mining application |
| Protocol | HTTP GET |
| Format | Request: URL parameters |

### Response
Zip file download

### Data

| Name | Direction | Optional | Data type | Description |
| --- | --- | --- | --- | --- |
| apiKey | request | required | String | The api key received from the IoW platform administrator |
| brand | request | optional | String | The machine brand |
| model | request | optional | String | The machine model number |
| from | request | optional | Datetime | From time |
| to | request | optional | Datetime | To time |
| refurbishmentStatus | request | optional | Enum | One of: "new" (new machine), "refurbished" (refurbished machine) |
| zipCode | request | optional | Number | The zip code where the washing machine is installed |
| washingProgram | request | optional | Enum or String | Selection criterium for which program was started. Format TBD |

### Response

The response will consist of a zip file data stream. The zip file will contain one CSV file per washing cycle within the query criteria. This CSV file contains time-series data as received from the IoW device.
Additionally a JSON file will be added with metadata for each washing cycle (brand, model, program, additional sensors, ...)

### Errors

| Error code | Name | Description |
| --- | --- | --- |
		
### Example
`TBD`
## Washing event
### Overview

| | |
| --- | --- |
| **Name** | washingEvent |
| **Description** | Allows a device to be onboarded on the IoW portal so it can start sending data. |
| **Direction** | portal → Data stream processor |
| **When** | After each washing cycle ends |
| **Protocol** | HTTP PUT |
| **Format** | JSON |

### Data

| Name | Direction | Optional | Data type | Description |
| --- | --- | --- | --- | --- |
| hwId | request | required | String | The hardware ID of the device (TBD: CPU serial, MAC address, ...) |
| machineInfo | request | required | MachineInfo | Specific information relating to the washing machine model and make |
| deviceID | response | required | UUID | The device ID (unique key) in the IoW portal database |

**MachineInfo**

| Name | Direction | Optional | Data type | Description |
| --- | --- | --- | --- | --- |
| brand | request | required | String | The machine brand |
| model | request | required | String | The machine model number |
| installationDate | request | optional | Date | The date the machine was bought / installed |
| refurbishmentStatus | request | optional | Enum | One of: "new" (new machine), "refurbished" (refurbished machine) |
| zipCode | response | required | Number | The zip code where the washing machine is installed |

### Errors

| Error code | Name | Description |
| --- | --- | --- |
| | deviceExists | Device was already added to the portal. Is this a good idea? Maybe overwrite previous data? |

### Example
`TBD`
