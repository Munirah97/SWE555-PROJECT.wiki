# 1. Use Case Diagram
The following diagram illustrates the user interaction with the system functionalities. Several actors are defined in the diagram where each has its own function among the system.

![use_case_diagram drawio (2)](https://user-images.githubusercontent.com/48042169/230794192-35359541-f7b5-482f-b960-f6d541053931.png)


# 2. Use Case Description & Activity Diagrams

**Use Case (1) Description – Enter the Facility**
<table>
  <tr>
    <th>Use Case Title</th>
    <td>Enter The Facility</td>
  </tr>
  <tr>
    <th>Actor(s)</th>
    <td>Visitor, RFID Reader, System</td>
  </tr>
  <tr>
    <th>Related Use-Cases</th>
    <td>Read RFID, Verify Information, Alert Security</td>
  </tr>
  <tr>
    <th>Pre-Conditions</th>
    <td>
Visitor is granted authorized access to the facility
Visitor received digital access badge 
</td>
  </tr>
  <tr>
    <th>Description</th>
    <td>The use-case started whenever a visitor arrives at the facility. The visitor has to scan his access badge through the security gate reader.
</td>
  </tr>
  <tr>
    <th>Post Conditions</th>
    <td>Security gate opens</td>
  </tr>
</table>

**Activity Diagram for Enter the Facility Use Case**

![Activity Diagram for Enter the Facility Use Case drawio](https://user-images.githubusercontent.com/48042169/230794624-70f3827c-e0f2-4b7a-b187-883bfd96b6fd.png)


**Use Case (2) Description – Control Room Temperature**

<table>
  <tr>
    <th>Use Case Title</th>
    <td>Control Room Temperature</td>
  </tr>
  <tr>
    <th>Actor(s)</th>
    <td>Facility Manager, HVAC System</td>
  </tr>
  <tr>
    <th>Related Use-Cases</th>
    <td>Increase Temperature, Decrease Temperature, Vent Air</td>
  </tr>
  <tr>
    <th>Pre-Conditions</th>
    <td>No pre-conditions</td>
  </tr>
  <tr>
    <th>Description</th>
    <td>This use-case is for auto adjustment of the room temperature</td>
  </tr>
  <tr>
    <th>Post Conditions</th>
    <td>No post conditions</td>
  </tr>
</table>


**Activity Diagram for Control Room Temperature Use Case**

![Activity Diagram for Control Temperature Use Case drawio](https://user-images.githubusercontent.com/48042169/230794801-a25bdc0b-deae-4721-b28f-1465082ef558.png)


**Use Case (3) Description – Request Elevator**

<table>
  <tr>
    <th>Use Case Title</th>
    <td>Request Elevator</td>
  </tr>
  <tr>
    <th>Actor(s)</th>
    <td>Visitor, RFID Reader, System</td>
  </tr>
  <tr>
    <th>Related Use-Cases</th>
    <td>Read RFID, Verify Information, Alert Security</td>
  </tr>
  <tr>
    <th>Pre-Conditions</th>
    <td>
Visitor is granted authorized access to the facility
Visitor received digital access badge
</td>
  </tr>
  <tr>
    <th>Description</th>
    <td>This use-case for Control elevator system based on visitor authorization and destination.</td>
  </tr>
  <tr>
    <th>Post Conditions</th>
    <td>No post conditions</td>
  </tr>
</table>

**Activity Diagram for Request Elevator Use Case**

![Activity Diagram for Request Elevator Use Case drawio](https://user-images.githubusercontent.com/48042169/230794883-e411c4f2-185c-4938-8cd4-9b9a8f6db010.png)


# 3. Working Devices 
The following table explains the devices that will be used to implement the proposed system. Some of these devices/components have been selected as an alternative solution in the simulated environment.

<table>
<tr>
<th>Device Name</th>
<th>Description</th>
<th>Usage</th>
</tr>
<tr>
<td>RFID Card</td>
<td>Small devices that use radio frequencies to transfer data</td>
<td>Represent digital access card</td>
</tr>
<tr>
<td>RFID Reader</td>
<td>Device that has one or more antennas that emit radio waves and receive signals back from the RFID tag</td>
<td>For scanning digital access card</td>
</tr>
<tr>
<td>Trip Sensor</td>
<td>Type of motion detector that can detect movement across a laser beam</td>
<td>For counting visitors in a room</td>
</tr>
<tr>
<td>Alarm</td>
<td>Device that makes a flashing light for a warning of danger</td>
<td>For alarming the security department in case of unauthorized access attempt</td>
</tr>
<tr>
<td>LCD</td>
<td>Text display component</td>
<td>For displaying feedback to the visitors</td>
</tr>
<tr>
<td>Air Cooler</td>
<td>Device that decreases the temperature at the space</td>
<td>For controlling room temperature</td>
</tr>
<tr>
<td>Heating Element</td>
<td>Device that increases the temperature at the space</td>
<td>For controlling room temperature</td>
</tr>
<tr>
<td>SBC</td>
<td>Device that provides client/server interworking by performing the role of a back-to-back user agent</td>
<td>For controlling data flow within the embedded system</td>
</tr>
</table>


# 4. System Architecture
The system will be built on five layers. The layers are: data layer, application layer, server layer, network layer, and client layer.

**Data Layer:** SQL Server acts as the data layer. The relational database schema provides storage of the data required by the system. However, in the simulated environment, the data will be stored locally within the application layer.

**Application Layer:** this layer will tack care of data processing. The simulated environment will be built in Packet Tracer using python programming language.

**Server Layer:** server layer is the responsible for global storage of the data. In the simulated environment, this layer will not be included.

**Network Layer:** the network layer is taking care of all data transmission between the devices and from/to the server layer and client layer. The protocol that will be used in the system is Message Queuing Telemetry Transport (MQTT).

**Client Layer:** this layer is the one that has interaction with the users and environment. it holds on all sensors and actuators of the system. In this layer, data is being gathered (from the environment) and received (from application layer). Based on the received data, system will perform the appropriate response to the user.
