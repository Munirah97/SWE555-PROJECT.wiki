# Software Requirements Specification for Visitors Management System

**Prepared by**
* Munirah Ahmed Al Shehab - g202208940
* Ahmed Jawad Alsaeed - g201536270
* Hadi Ibraheem Almansour - g201558130

King Fahd University of Petroleum & Minerals
Embedded Software Engineering (ICS - 555)


## Revision History
| Name  | Date | Changes |
| ----- | ---- | ------- |
| Ahmed | 3/25/2023 | Review assumptions and dependencies |
| Munirah | 3/26/2023  | Review references and document style |
| Hadi| 3/27/2023  | Reviewing grammatical errors |

## 1. Introduction

### 1.1 Purpose 

The aim of this system is to provide the operators with a smart tool to manage visitors’ arrival or departure, and to ensure they have a good and safe experience on their visit. This system is considered as part of smart building solutions. 
The scope of this project includes identifying the requirements and implement a sample of the defined functionalities in a simulated environment for proof of concept.
The released system’s number for this project will be 1.0 as it will be the first implementation of the idea for the development team.

### 1.2 Document Conventions
This document follows MLA Format. Double-space the text of the papers. Highlighting is to point out words in the glossary. Use font (Times New Roman) with size of 12 pt. and the margin of the document is 1 inch on all sides.

### 1.3 Intended Audience and Reading Suggestions
The SRS has been organized in order to increase specificity for the reader. The target audience can be classified into stakeholders, business analysts, development team, testing team, maintenance and support team.  
The stakeholders should focus on product scope, user classes and characteristics, and functional requirements section to get a clear vision about the system usage and to ensure that the system will meet their needs. 
The business analyst’s role is to bridge between the stakeholders and development team. Therefore, in addition to the sections that should be covered by the stakeholders, the business analyst needs to read the assumptions and dependencies to be able to bridge the gaps -if any- between the expected outcome and intended outcomes. 
The development team should mainly focus on the product scope, design and implementation constraints, and functional requirements to be able to meet the stakeholders’ expectation.
The testing team should carefully read the risk definition, functional requirements, and non-functional requirements to ensure that the system works as it supposed to do.
The maintenance and support team should be aware each part of the SRS to have a full understanding of how the system has to work and to be able to give the right action or instruction when needed.

### 1.4 Product Scope
In the current being, most of the buildings that are expected to have diverse visitors are being monitored manually, such as having security men at the gates and mentors in different spots of the building to guide the visitors especially when we are talking about a building that is used for holding official events or government buildings.  This approach has lack of monitoring and in some conditions a bad visitor’s experience.
The main purpose of this product is to facilitate the management of visitors of a building and to enhance their experience of by providing several solutions within one product to solve the weaknesses of the traditional approach of visitors monitoring.
The SRS will discuss multiple functionalities that can be included in the product. However, the implementation of the product will cover only three of the discussed ones. 

### 1.5 Risk Definitions
The risk of implementing this product can be defined as following: 
*** Users’ learning curve.**
Since this product is about replacing the traditional approaches that focus on human intervention, it is moving towards smart solutions which will interact humans with sophisticated hardware and computers. This will require special knowledge from the target employees and the visitors themselves. If the learning curve is high (which indicates that the users took a long time to learn how to use it), this might affect the product goal to enhance visitors' experience. 
*** Equipment failure**
The major components of this product are connectivity and database reach since its facility and IoT solution. Failing to connect various components can be a catastrophe since users may have horrible experiences as the system will not be able to function at all. However, there are also concerns regarding traditional technologies such as elevators getting stranded.


## 2. Overall Description

### 2.1 User Classes and Characteristics
The visitor’s management system is mainly provided for:
* Building’s Visitor
A visitor can book an appointment and receive an electronic access badge for the facility gates, navigation instructions through the facility to reach the targeted office/room, and access to the required facilities (such as check-in system and elevator system) to acquire his needs. 

* Security Department
The security department can have a full view on the facility visitors through the dashboard such as un-authorized access attempt, number of expected visitors within a period of time, and reported issues.
 
* Facility Management
The facility management can monitor and control the facility needs based on the expected number of visitors or the number of arrival visitors such as the rooms temperature and the air quality.

### 2.2 Operating Environment
As a matter of fact, the implementation of the visitor management system will be simulated as proof of concept. The targeted environment shall be cisco packet tracer which is a powerful simulation tool that is used to practice networking, cybersecurity, and Internet of Things applications. It is a heterogenous software that can run on Windows, Linux, Mac, etc. Ultimately, the primary programming language will be python.

### 2.3 Design and Implementation Constraints
* The system has to function partially offline to overcome in case of internet disconnection.
* The system must be able to serve multiple users at the same instance.
* The system should restrict visitors from accessing unauthorized areas.
* Credentials of visitors are registered by any employee or visitors themselves, and it’s approved by the administrator for security concerns. 
* The design and implementation environment shall be Cisco Packet Tracer.
* The system shall be designed in accordance to the rules and protocols applied by the facilities

### 2.4 Assumptions and Dependencies
* The implementation is dependent on internet access.
* The building has security gates and elevators.
* The embedded system should be compatible with current industry equipment such as HVAC, fighter fighting systems and elevator.
* Visitors' information is available on the visitors' database before the visit. 
* The visitor shall obtain access information prior to their entry.
* The visitor has awareness and basic knowledge of how to use electronic badges.


## 3. Requirements

### 3.1 Functional Requirements
### 3.1.1 System Functional Requirements
In order to provide a useful solution for Visitors Management System, the system shall provide the following functions:
* FR-1: The system shall allow the visitor to request an access to the facility.
* FR-2: The system shall allow the security department’s employee to accept/reject the access requests.
* FR-3: The system shall send a message to the authorized visitor with an electronic access badge.
* FR-4: The system shall allow the authorized visitors to access the facility through the security gate.
* FR-5: The system shall guide the visitor to his/her destination within the facility.
* FR-6: The system shall adjust the room’s temperature based on the number of visitors inside the room.
* FR-7: The system shall restrict the elevator access based on the visitor authorization.
* FR-8: The system shall monitor the air quality within the facility.
* FR-9: The system shall provide a dashboard to display reports about the visitors.

However, the implementation product will cover 3 main functions. These three ones are FR-4, FR-6 and FR-7. The selected functions to be implemented are explained in further detail through the user stories in the next section.
 
### 3.1.2 Functions’ User Stories
US-1: As a visitor, I want to access the facility using my electronic badge, so I can save time.

**Confirmation**
* Visitors have to scan the electronic badge on the security gate reader.
* If the visitor is authorized, the gate shall open.
* If the visitor is unauthorized, he will get feedback message.
* After 3 consecutive unauthorized attempts, the security department will be alerted.

US-2: As a facility manager, I want the room temperature to automatically adjust so I can provide a great visitor experience while reducing human intervention.

**Confirmation**
* The system has to count the number of people inside the room.
* System adjusts the room temperature based on the occupancy of the room and weather condition.
* If the temperature of the room increased, the system will lower the room temperature.
* If no visitors inside the room, the room temperature will be ideal.

US-3: As a security manager, I want to restrict the visitor access for certain floors so that each floor can be accessed by only authorized visitors.

**Confirmation**
* Visitors should scan their electronic badge on the elevator reader.
* If an unauthorized visitor attempts to use the elevator, the elevator’s door will not open, and the visitor will get a feedback message.
* If access is authorized, the system should identify the destination floor based on the visitor’s information.
* The elevator will move towards the destination. 
* Once the elevator reaches the destination, the elevator’s doors will open.
* The elevator will remain idle unless it is called.

### 3.2 Non-Functional Requirements
* Usability: The system should be easy to use and navigate for visitors. It should have an intuitive interface and clear instructions.
* Security: The system should be secure and prevent unauthorized access. It should have features like data encryption to ensure data privacy and confidentiality.
* Reliability: The system should always be reliable and available.
* Scalability: The system should be able to handle an increasing number of visitors, data, and transactions without affecting its performance.
* Integration: The system should be able to integrate with other systems.
 
## Appendix A: Glossary

SRS – Software requirement specification

