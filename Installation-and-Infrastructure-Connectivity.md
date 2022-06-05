![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

## :fireworks: Installation
### Hardware 

The following hardware is required prior to installing the software
1. RaspberryPi 4B+ 
2. Pi-Top Robotics Kit
3. SenseHat

### Software

1. Install Docker engine on the RaspberryPi
2. Install .NET 5 / .NET 6 on the RaspberryPi
3. Download the docker image : `amirashrafizham/be-iort`
4. Run the following docker command : `sudo docker run --privileged -p 5000:80  --name be-iort --detach --restart unless-stopped amirashrafizham/be-iort`


## :artificial_satellite: Connectivity

To access the Swagger API, simply point the IP address of the RaspberryPi with port 5000 and the extension /swagger/index.html

<img width="955" alt="Screenshot 2022-06-05 at 10 15 54 PM" src="https://user-images.githubusercontent.com/59201954/172054980-3b1f7f64-2b70-4556-ac82-4d0b7290a88b.png">

![SwaggerScreenshot](https://user-images.githubusercontent.com/59201954/157164825-41b3da22-946e-4c94-9de7-0b5e4365a102.png)

![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)