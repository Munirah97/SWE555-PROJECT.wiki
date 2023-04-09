# 1. Use Case Diagram
The following diagram illustrates the user interaction with the system functionalities. Several actors are defined in the diagram where each has its own function among the system.

![use_case_diagram drawio (2)](https://user-images.githubusercontent.com/48042169/230794192-35359541-f7b5-482f-b960-f6d541053931.png)

# 2. Use Case Description & Activity Diagrams
Use Case Description – Enter the Facility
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