# Overview
In order to run Docker behind a firewall it will be necessary to have a plan for getting both third party and project
container images onto the Docker server.  The following is a short discussion of some of the testing that was done
while determining the requirements for deploying to a Docker server.

The 'air gap' testing consisted of the following:

* [Docker Gap Testing Test Application](Gap-Testing-Testapp "Docker Gap Testing Test Application")  
Nginx test application consisting of an nginx container and a web app container.  
* [Private Registry](Private-Registry "Private Registry")  
A private docker registry provides image repositories for the container images used by the docker site.
* Saved the images to TAR files and then reloaded them into Docker using the docker commands (save/load).  See below.
* Ran the Docker application and containers from a YAML file using docker-compose while disconnected from the Internet 
to prevent access of dockerHub.



## Save / Load Images

 
