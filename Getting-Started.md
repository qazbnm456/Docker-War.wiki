# Prerequisites
* Git
* Docker, Compose, and Rancher Compose

# Setup
### Installing Git

1. `$ sudo apt-get install git`
2. Clone the Github repo, `$ git clone git://github.com/qazbnm456/Docker-War`
3. Switch into the repo directory, `$ cd Docker-War`

### Installing Docker, Compose, and Rancher Compose

1. `$ sudo curl -fsSL https://get.docker.com/ | sh`
2. Verify if docker is installed correctly, `$ sudo docker run hello-world`
3. `sudo -i` first, ``$ curl -L https://github.com/docker/compose/releases/download/1.8.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose``, then `$ exit`
4. `$ sudo chmod +x /usr/local/bin/docker-compose`
5. Head for https://github.com/rancher/rancher-compose/releases, and download the one that compatible with your host environment. Don't forget to append it to $PATH.

### Build the Image

1. `$ cd script/ && sudo ./setup.sh && cd ..`, and filling in fields it requires.
2. `$ sudo docker-compose build` and you can take a cup of coffee.

### Optional configuration

1. When you enter the comtainer at the first time, you can type `$ rake db:migrate:seeds database:convert_to_utf8mb4` to change database settings.
2. Config file of **letsencrypt** is located at **config/config.sh**. You can tune it by yourself :)

Next: [Deploy with Rancher](https://github.com/qazbnm456/Docker-War/wiki/Deploy-with-Rancher)
