# Welcome to Smart Home Thermostat
***
## Architecture Overview

This system follows a hybrid agent architecture, separating responsibilities
 between the edge device (thermostat) and the cloud decision layer. The edge
  layer is responsible for collecting real-time inputs such as indoor
   temperature and user preferences, and for executing control actions on the HVAC system.
    The cloud layer performs data enrichment and decision-making by combining sensor inputs
     with external weather forecasts.

The agent operates using a Sense–Think–Act loop. 
Sensor data is transmitted from the device to the cloud, where the Data Ingestion Layer preprocesses and aggregates inputs. 
The Decision Engine applies a ReAct-based logic model to iteratively evaluate environmental conditions and determine the optimal heating or cooling action. 
The resulting command is returned to the device, which executes it through the HVAC system. 
This separation enables low-latency control at the edge while leveraging scalable and adaptive reasoning in the cloud.

## Task
TODO - What is the problem? And where is the challenge?

## Description
TODO - How have you solved the problem?

## Installation
TODO - How to install your project? npm install? make? make re?

## Usage
TODO - How does it work?
```
./my_project argument1 argument2
```

### The Core Team
- Khagendra Adhikari

<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt="Qwasar SV -- Software Engineering School's Logo" src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>
