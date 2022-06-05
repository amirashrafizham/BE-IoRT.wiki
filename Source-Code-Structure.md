![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

## :hammer_and_wrench: Tech Stack

| Technology          | Remarks                                                                                          |
|---------------------|--------------------------------------------------------------------------------------------------|
| .NET Web API        |  Backend API logic  built with .NET 5                                                            |
| RaspberryPi         |  Server to host the Backend API logic and to host the Azure DevOps agent for CICD                |
| Docker              |  Containerization platform to host the Backend API logic                                         |
| Azure DevOps        |  Continuous Integration/Continuous Deployment platform                                           |
| Pi-Top Robotics Kit |  Hardware to maneuver the robot by Pi-Top - Pi-Top OS is used to integrate with the peripherals  |
| SenseHat            |  Hardware to capture IoT sensor data             


## :computer: Code Structure

![CodeStructure](https://user-images.githubusercontent.com/59201954/157164860-2238caa9-8f78-46bb-87c9-271151f7e003.png)

### Pattern

The project follows the Repository pattern, where C# classes called Services will be instantiated into the Controller using Dependency Injection

### Modules

1. RobotWheel - This is the service to manoeuvre the robot  
2. PiSenseHat - This is the service to retrieve the Iot sensor data

### Libraries
 
1. IoT.Device.Bindings
2. Pi-Top
3. Pi-Top.MakerArchitecture
4. System.Device.Gpio


![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)