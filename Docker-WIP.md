Docker is a tool that packages an application along with everything it needs to run (like libraries, settings, and other dependencies) into a neat, self-contained unit called a container.

***
## Setting up Docker01 on Ubuntu VM

Netplan configurations:
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160: 
      addresses:
        - 10.0.5.12/24  # Your desired static IP
      nameservers:
        search: [louis.local]
        addresses: [10.0.5.5]
      routes:
        - to: default
          via: 10.0.5.2
```
Set the hostname  

`` sudo hostnamectl set-hostname docker01-louis  ``

Make sure to set forward and reverse lookup zones in the DNS records!!

***
# Docker Install 

Sometimes I have some issues install Docker specifically on ubuntu. I resort to this method when the traditional install does not work.

```
# Download the key file
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o docker.gpg

# Manually inspect the key to verify it downloaded correctly
cat docker.gpg

# Import it to apt's trusted keyring directory
sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/docker-archive-keyring.gpg docker.gpg

# Clean up the temporary file
rm docker.gpg
```

Setting up the repository using a slightly different approach:
```
# Determine Ubuntu version codename
UBUNTU_CODENAME=$(lsb_release -cs)

# Add the repository without GPG verification in the sources.list entry
echo "deb [arch=$(dpkg --print-architecture)] https://download.docker.com/linux/ubuntu $UBUNTU_CODENAME stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
Then update and install docker
```
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```


***
## Common Docker Commands

This page provides a quick reference to frequently used Docker commands.

| Command                                    | Description                                                                 |
|---------------------------------------------|-----------------------------------------------------------------------------|
| **Image Management**                         |                                                                             |
| `docker images`                              | Lists all locally available Docker images.                                 |
| `docker pull <image_name>[:<tag>]`          | Downloads an image from a Docker registry (Docker Hub by default).         |
| `docker rmi <image_id> or <image_name>[:<tag>]` | Removes a Docker image.                                                    |
| `docker build -t <image_name>[:<tag>] <path>` | Builds a Docker image from a Dockerfile in the specified path.             |
| **Container Management**                     |                                                                             |
| `docker run [OPTIONS] <image_name>[:<tag>] [COMMAND] [ARG...]` | Creates and starts a container from an image.                                   |
| `docker ps`                                  | Lists currently running containers.                                        |
| `docker ps -a`                               | Lists all containers (running and stopped).                               |
| `docker stop <container_id> or <container_name>` | Gracefully stops a running container.                                      |
| `docker start <container_id> or <container_name>` | Starts a stopped container.                                                |
| `docker restart <container_id> or <container_name>`| Restarts a container.                                                     |
| `docker rm <container_id> or <container_name>`  | Removes a stopped container.                                                 |
| `docker exec -it <container_id> or <container_name> <command>` | Executes a command in a running container (often to get a shell).               |
| `docker logs <container_id> or <container_name>` | Fetches and displays the logs of a container.                              |
| **Volume Management**                        |                                                                             |
| `docker volume ls`                             | Lists Docker volumes.                                                       |
| `docker volume rm <volume_name>`               | Removes a Docker volume.                                                    |
| **Network Management**                       |                                                                             |
| `docker network ls`                            | Lists Docker networks.                                                      |
| `docker network rm <network_name>`              | Removes a Docker network.                                                   |


***
