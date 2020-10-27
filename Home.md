# Welcome to the OrderingSystem Wiki!

This ordering system is made using **Spring Boot 2.4** and other technologies used into this systems are **lombock**, **h2 database**, **thymeleaf** and **JPA**.

In developing this application I used Eclipse IDE Version: 2019-09 R (4.13.0). For the database I used an in memory database like h2 database so that no need to install or configure a new database when running this example. This database approach is frequently used in doing some test cases.

# Instructions

1. Install a Maven 3.0 and above
2. Go to Ordering System Application physical path using cmd.
3. Run "_mvn eclipse:eclipse -Dwtpversion=2.0_" to support eclipse IDE.
4. Import Ordering System Application in eclipse project.
5. Update Maven Project and tick "_Force Update of Snapshots/Release_".
6. Run "_mvn clean compile install_".
7. Run project as Java Application.

# Stopping the Spring Application in Process

1. Open cmd in windows.
2. Type command _**netstat -ano | find "8090"**_
3. Type command _**taskkill /f /pid <PID>**_

# Test Cases
1. Wrong Url Mapping


