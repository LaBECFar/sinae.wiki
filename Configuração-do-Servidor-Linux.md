# Instalar o Ubuntu (19.10 recomendado)

## Install Docker
Short writeup from the [documentation](https://docs.docker.com/install/)

The following steps will work on ubuntu. See [docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/) for Ubuntu documentation.


**1. Update packages**
`
$ sudo apt-get update
`

**2. Install packages to allow apt to use a repository over HTTPS:**
```
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
```
    
**3. Add Docker’s official GPG key:**
```
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

**Verify fingerprints**

Verify that you have a key with fingerprint `9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88`<br/>
```
$ sudo apt-key fingerprint 0EBFCD88
```

**4. To install the stable repository**
<br/>(x86_64 / amd64)
```
$ sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```


## Install Docker Compose
Short writeup from the [documentation](https://docs.docker.com/compose/install/).

**1. Run this command to download the current stable release of Docker Compose:**
```
$ sudo curl -L "https://github.com/docker/compose/releases/download/1.24.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
**2. Apply executable permissions to the binary:**
```
$ sudo chmod +x /usr/local/bin/docker-compose
```

**Test installation:**
```
$ docker-compose --version
docker-compose version 1.24.1, build 1110ad01
```

## To enable the API do it

- 1 - Navigate to /lib/systemd/system in your terminal and open docker.service file 
```
sudo vi /lib/systemd/system/docker.service
```
- 2 - Find the line which starts with  ExecStart and replace to 
```
ExecStart=/usr/bin/dockerd -H=fd:// -H=tcp://0.0.0.0:2375
```
- 3 - Save the Modified File
- 4 - Reload the docker daemon: 
```
sudo systemctl daemon-reload
```
- 5 - Restart the container: 
```
sudo service docker restart
```
- 6 - Rest if it is working by using this command, if everything is fine below command should return a JSON
```
curl http://localhost:2375/images/json
```