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


