![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

## :rocket:	CICD
Due to the limitation of the 32-bit Pi-Top OS as of Apr 2022, the project will be built using .NET 6 on local machine and configured to .NET 5 on the server. These are the steps to build and release the code to the RaspberryPi Server

1. From local machine, push the latest code update to Github
2. Azure Pipelines will automatically trigger the CI pipeline
3. The CI pipeline will download .csproj and Dockerfile.stg hosted on Azure DevOps secure file. These files are configured for .NET5
4. Overwrite .csproj and store Dockerfile.dev from $(Agent.TempDirectory) to $(Build.Repository.LocalPath)
5. Build and containerize the code using Dockerfile.stg. The Dockerfile has the following main commands
   - `docker stop` old image
   - `docker remove` old image
   - `docker run` new image with privileged access, detached mode, restart-unless-stop and point to port 5000
6. Push to Dockerhub for backup
7. Azure Pipelines will then automatically trigger the CD pipeline with the following main commands
   - `docker stop` old image
   - `docker remove` old image
   - `docker run` new image with privileged access, detached mode, restart-unless-stop and point to port 5000
   - `docker remove` images on the server with <None> label `<none>`

![Screenshot 2022-03-07 232948](https://user-images.githubusercontent.com/59201954/157065033-29a79063-0592-4e24-925d-caf14222b8eb.png)

![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)