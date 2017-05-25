A short explanation on how to install and use Docker (and Docker-Compose) can be found here.

# Installation:

## Ubuntu: 

https://docs.docker.com/engine/installation/linux/ubuntu/#install-using-the-repository

Execute the comments in the correct order. If everything went well, `docker -v` should output `Docker version 17.04.0-ce ...`

Next step is to install docker-compose (which requires docker-ce):

`sudo curl -o /usr/bin/docker-compose -L "https://github.com/docker/compose/releases/download/1.13.0/docker-compose-$(uname -s)-$(uname -m)"`

`sudo chmod +x /usr/bin/docker-compose`

The command `docker-compose -v` should output `docker-compose version 1.13.0, build ...`


## Windows:

### Docker for Windows

You need Windows 10 Pro with Hyper-V enabled in order for this to work. Licenses can be found as cheap as $6 on Amazon or alternatively free of charge from Microsoft Dreamspark for eligible students.

Visit https://store.docker.com/editions/community/docker-ce-desktop-windows and download the stable msi installer.
Wait for the installation to finish, wait for docker to start up, open a cmd or powershell window and confirm your installation with the commands `docker -v` and `docker-compose -v`. This should show docker version 17.0.3 and docker-compose version 1.11.2 or higher.

### Docker Toolbox

Visit https://www.docker.com/products/docker-toolbox, download the installer and go through the installation.

After installing Docker Toolbox, you have to change the default VM to accomodate for Elasticsearch RAM requirements.
In order to do so we first remove the default VM:

`docker-machine rm default`

Afterwards create a new default VM (with 2gb ram, 2 cpus and 10gb disk space):

`docker-machine create -d virtualbox --virtualbox-memory=2048 --virtualbox-cpu-count=2 --virtualbox-disk-size=10000 default`

It might get stuck trying to connect to the IP, in that case CTRL + C the process, use:

`docker-machine env default`

Execute the commands (export ...) one after another. Docker should be able to connect to the new VM now.

# Usage:

The usage is the same for Ubuntu and Windows, Windows however requires docker engine to start up before you can use it. This should be in your autostart, otherwise you can use Cortana to find `Docker for Windows` or `Docker Toolbox` and start it. In the case of Docker Toolbox, use the quickstart shortcut to open the mingw64 terminal (instead of cmd).

Navigate to the top folder of your repository directory of knex in cmd/terminal.
If you did not download it yet, use git and pull from master.

To build the project use the command `docker-compose build`.
To run the container use the command `docker-compose up`.

The docker-compose.yml file defines which containers should be built and under which names the services run. If you want to use a service running on port 1234 inside docker, you must connect to it using "servicename:1234" instead of "localhost:1234". We generally name services by their official name, so "elasticsearch" for elasticsearch, "mongodb" for mongo, etc.