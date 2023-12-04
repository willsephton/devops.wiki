[Home](https://github.com/willsephton/devops/wiki)  

Authors:
* Will Sephton

# What is a Docker Container?
A Docker container is useful for grouping all the dependecies required to run the software. This includes all the source code, the settings, the required libraries and compilier versions. After calling the "docker build" command, it can then download all of those dependicies from one Dockerfile!

Through the use of Docker-Compose, these individual containers are able to be ran together under the same docker container network. This is incredibly useful for this application as there are containers for: the web application and the deployer, the MySQL Database, the Prometheus diagnostic tool, the MySQL exporter which translates data from the MySQL database for use in Prometheus. These containers are all connected under the same docker network.

# User Guide
Ensure Docker dameon is downloaded and running before trying to build the containers.
### How to run the web application locally:

Ensure that Java 11 is being used with your Maven installation.

1. Download the project files from the github.

2. Open PowerShell inside the project files directory on your computer (Stored locally).
![Storing the files locally](https://github.com/willsephton/devops/assets/91948192/b17b9d08-5da7-4741-873e-17978e3b39b9)

3. Enter: mvn clean install
   This will package the source code into a ".war" file ready to be deployed later.

![MVN clean install output](https://github.com/willsephton/devops/assets/91948192/553e9014-5d37-4a73-8fa8-4ccfdf6e13d9)


4. Build the docker containers by using "docker-compose -f docker-compose-deploy.yml build"
![docker-compose -f docker-compose-deploy.yml build output](https://github.com/willsephton/devops/assets/91948192/ed4c291b-b8b8-41bc-af97-e47393d3cb6e)

5. Run the docker containers by using "docker-compose -f docker-compose-deploy.yml up -d". The "-d" tag allows for the containers to run in the background so you are still able to type commands in on the same window.

![Docker Desktop Output](https://github.com/willsephton/devops/assets/91948192/bdd29a3a-e4bf-4e9f-98a2-3e8823cf730b)

6. Deploy the ".war" file prepared earlier into the docker jetty container using "mvn cargo:deploy".
![mvn cargo:deploy output](https://github.com/willsephton/devops/assets/91948192/6d52d099-fc09-4dd4-88ed-3cb2ec8a1d15)


7. Enter "localhost:8080" into your browser and enjoy the app!
![Application landing page](https://github.com/willsephton/devops/assets/91948192/ff204df2-bec9-4416-9f52-9a62d8112fc2)

### How to run the web application on an Azure VM:

1. Install Maven 3.6.3 and Java 11.

2. Install Docker and docker-compose.

3. Clone this github repo onto the VM.

4. "mvn clean install", "sudo docker-compose -f docker-compose-deploy.yml build", "sudo docker-compose -f docker-compose-deploy.yml up -d", "mvn cargo:deploy"

5. Connect to the app on "DNS Name or IP address"port :8080.
  


# Updates to Page

1. Will Sephton created the page and added information up for the 'User Guide' section on the 27/12/2023