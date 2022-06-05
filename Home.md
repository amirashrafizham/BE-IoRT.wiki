![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

[![Build status](https://dev.azure.com/amirashrafizham7/IoT%20RaspberryPI/_apis/build/status/Backend%20-%20IoRT%20Raspberry%20Pi)](https://dev.azure.com/amirashrafizham7/IoT%20RaspberryPI/_build/latest?definitionId=4)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=amirashrafizham_BE-IoRT&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=amirashrafizham_BE-IoRT)

![Azure DevOps builds](https://img.shields.io/azure-devops/build/amirashrafizham7/3cd2d062-7beb-450b-835a-acb34a7cc906/4)
![Azure DevOps releases](https://img.shields.io/azure-devops/release/amirashrafizham7/3cd2d062-7beb-450b-835a-acb34a7cc906/4/4)

## :thought_balloon: About
This is a .NET Backend API project and has the following features :
- Remotely maneuvre a robot through a web browser [Feb 2022 Release]
- Retrieve and monitor IoT sensor data displayed on the dashboard [Feb 2022 Release]
- Camera video streaming in real-time [Apr 2022 Release]

![MicrosoftTeams-image (4)](https://user-images.githubusercontent.com/59201954/157059323-35ff4bd5-6491-4976-825f-8644b4d21c55.png)

### Features to be added in future release  

1. **Robot Control Panel module**
   - SignalR and BackgroundService to enable real-time IoT sensor monitoring (Temperature, Humidity, Pressure)
   - Ultrasonic sensor integration to detect collision
   - Robot speed sensor integration to monitor the rover's speed
   - Battery status integration to monitor the leftover battery on the RaspberryPi
   - Camera stream integration 

2. **Weather Station module**
   - Line chart to monitor sensor trends for T-10 seconds 
   - MongoDB to store IoT sensor data

3. **DevSecOps**
   - Perform Static Code Analysis with SonarCloud :white_check_mark:
   - Perform unit testing with XUnit
   - Integrate unit testing into CI Pipeline and generate code coverage 

## :film_strip: Demo

<h6>Controlling the rover from a mobile device</h6>
   
<img src="https://user-images.githubusercontent.com/59201954/158006331-2770bfc3-a9bc-4d32-8133-aac5ad348dfb.GIF" height=100% width=100%>

![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)