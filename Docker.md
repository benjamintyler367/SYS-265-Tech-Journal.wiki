# Overview 

This Docker lab focuses on containerization using Docker on an Ubuntu server. It involves setting up a new Ubuntu VM, configuring its network settings with a static IP, hostname, and DNS records, and creating a named sudo user with appropriate permissions. The lab then guides you through installing Docker and Docker Compose, running basic Docker commands like "hello-world" and pulling Docker images to run applications such as a simple web app and WordPress. 

The exercises include confirming the Docker service is running, verifying the sudo user can access Docker, and exploring Docker networking by forwarding ports to access containerized applications from a management host. The lab also covers running an Arch Linux-based Docker image, inspecting kernel versions inside and outside the container, and finally, deploying a Dockerized WordPress installation accessible via hostname. The final deliverable requires a tech journal entry reflecting on networking configurations, sudo user management, and frequently used Docker commands.


# Lab

## Networking and Initial Setup

add it to the dns

1. Go into `/etc/netplan/00-installer-config.yaml`

2. Configure your network, here is my config: 

![image](https://github.com/user-attachments/assets/c4123175-d220-4dc9-bbc6-0ff255c1c96f)

3. Update your box and install nmtui.

4. Once you do that run `nmtui` and change your systems hostname to docker01-yourname. 

5. change your accounts password and make a new sudoers account. 

* sudo passwd champuser

* sudo adduser username

* sudo usermod -aG sudo username 

* groups username

6. SSH into this box from the mgmt01 machine. 


## Installing Docker

Go on this [site](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04) and follow steps 1-3. 


## Installing Docker Compose 

Go to this [site](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04) and follwo only step 1.


## Installing and Networking the Docker Web Image

1. Run `docker rn -d -P docker/getting-started

2. Run `docker ps` to see what port the web server container is running on.

3. Modify the firewall to allow that port through, run the following

* `sudo ufw enable`

* `sudo ufw allow _your-port_/tcp

* `sudo ufw reload`

* `sudo ufw status`

4. access your web interface through your systems ip/hostname and the port. 

5. here is how to stop this test service: 

![image](https://github.com/user-attachments/assets/92161a9f-1c5f-461b-8433-ca5e01b89b03)


## Docker Wordpress Site

1. Run `wget https://raw.githubusercontent.com/docker/awesome-compose/refs/heads/master/wordpress-mysql/compose.yaml`

2. Run `docker compose up -d`

3. access it through the web browser with the hostname 


## Frequently used Docker commands 

    docker run: Creates and starts a new container from an image

    docker pull: Downloads an image from a registry (e.g., Docker Hub)

    docker ps: Lists running containers (use -a to show all containers)

    docker stop: Stops one or more running containers

    docker start: Starts one or more stopped containers

    docker build: Builds an image from a Dockerfile

    docker images: Lists locally available Docker images

    docker exec: Runs a command in a running container

    docker logs: Fetches the logs of a container

    docker rm: Removes one or more containers

    docker rmi: Removes one or more images

    docker network: Manages Docker networks

    docker volume: Manages Docker volumes

    docker inspect: Returns low-level information on Docker objects

    docker compose: Manages multi-container Docker applications
