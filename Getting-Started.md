# Dependencies
To get started with working on Helios, you first need to install [git](https://git-scm.com/) and [Docker](https://docs.docker.com/get-docker/). Git is a source control manager, you'll use it to check out the source code from github, and Docker is a container manager. See the container overview below for information about Docker.

# Container Overview
If you already know about containers, you can jump to [Running the app](#running-the-app)

Docker is a container manager. A container is an isolated environment which bundles a bunch of pre-installed dependencies for specific program.
Docker can be used to manage multiple container services that work together to implement an application.
Thanks to containers, I can provide a file which describes the necessary containers needed to run Helios, and you can spin up the application with one command.

Helios uses Docker to run 4 containers which manage your development environment. The containers consist of a mysql database, a python API, a web server, and a javascript bundler. You can technically run each process manually and run the application that way, there are instructions in the README for this, but it's much simpler and faster to use docker.

# Running the app
Once you have docker installed, it should be available in your command prompt. Open up a command prompt and enter the following:
```bash
git clone https://github.com/Helioviewer-Project/helios.git
cd helios
docker compose -f compose.devel.yaml up
```
- `git clone` will download the source code for Helios into a folder named `helios`
- `cd helios` makes your command prompt enter that folder
- `docker compose -f compose.devel.yaml up` will start up the necessary containers to run Helios.

The first run may take some time while docker creates the containers. Later runs will startup much faster.
Wait for docker to finish starting up the containers, and then go to [localhost:8000](http://localhost:8000).

You should see Helios load up, running out of the containers and source code on your PC.

At this point you can review the [[Development Guide]] to get an idea of how the application is implemented.