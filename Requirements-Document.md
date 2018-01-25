Aerial Drone Tracker: Requirements Document (v 1.1)

# 1.	Introduction
## 1.1 Purpose of Document
This document contains the system requirements for the Aerial Drone Tracking System. These requirements have been derived from several sources, including Metron Scientific Solutions, the project sponsors, the PSU faculty advisor, and the capstone team. This document is intended to guide the development of the Aerial Drone Tracking System. 
## 1.2	Scope of the Product
The Aerial Drone Tracking System will be a portable device that will consist of a passive sonar array, a processing device, and a user interface that indicates location of a (specific drone) in a relatively low noise and non-interfering environment.

# 2.	General Description
This section will give the reader an overview of the project, including why it was conceived, what it will do when complete, and the types of people we expect will use it. We also list constraints that were faced during development and assumptions we made about how we would proceed.
## 2.1 Product Perspective
This product is being designed for Metron Scientific Solutions. The desired system will track aerial drones by listening for the sound waves they emit.  The system will utilize a multi‐channel A2D that will digitize audio from multiple microphones, process the data, and output it to a user interface.
# 3.	Specific Requirements   
This section of the document lists specific requirements for the Aerial Drone Tracking System.    
## 3.1 User Requirements   
a.	Identify when a drone is near, locate the drone’s direction, and indicate to the user the direction the drone is located.   
b.	Portable and durable enough to be used as a demonstration model.    
c.	Accurate enough that the indicated direction is close to the actual direction of the drone.    
d.	Operate independently after initiation by the user.      
## 3.2 System Requirements   
a.	Identify when a drone is operating within 100m under suitable test conditions.   
b.	Accurately locate drone’s direction to within +/-2⁰ within range of operation.   
c.	Handle a Signal to Noise Ratio (SNR) of 60dB.   
d.	Location must be refreshed in <1sec.   
e.	Any error states must be resolved by a restart.   
f.	Durable enough to be assemble/disassembled a minimum of 10 times.   
g.	Entire system must weigh less than 20kg.   
## 3.3 Interface Requirements   
a.	Directional output must be visually intelligible to a person within 5m.   
b.	Operable by a person with basic knowledge of the system.   
c.	Only necessary user input is stop/go.   

# 4.	Release Criteria
Demonstration to the sponsors at Metron Scientific Solutions of an Aerial Drone Tracking System which meets the following minimum requirements:   
a.	Uses a passive sonar microphone array to identify when an aerial drone is present.   
b.	Utilize a multi-channel A2D to digitize the audio signals.   
c.	Possess a user interface that indicates the direction of an aerial drone.   

# 5.	Schedule   
Current to-do list available [here](https://github.com/dylanzodrow/Aerial_Drone_Tracking/projects/1).   
Gantt chart available [here](https://github.com/dylanzodrow/Aerial_Drone_Tracking/wiki/Project-Schedule).   
