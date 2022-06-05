![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

## :hammer_and_wrench: Tech Stack

| Technology          | Remarks                                                                                          |
|---------------------|--------------------------------------------------------------------------------------------------|
| .NET Web API        |  Backend API logic  built with .NET 5                                                            |
| RaspberryPi         |  Server to host the Backend API logic and to host the Azure DevOps agent for CICD                |
| Docker              |  Containerization platform to host the Backend API logic                                         |
| Azure DevOps        |  Continuous Integration/Continuous Deployment platform                                           |
| Pi-Top Robotics Kit |  Hardware to maneuver the robot. Pi-Top OS is used to integrate with the peripherals             |
| SenseHat            |  Hardware to capture IoT sensor data                                                             | 
| DJI Tello           |  Hardware to maneuver the drone                                                                  |

## :computer: Code Structure

<img width="960" alt="Screenshot 2022-06-05 at 10 16 32 PM" src="https://user-images.githubusercontent.com/59201954/172055107-1460dcbd-3893-482e-8110-0625db0d8646.png">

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