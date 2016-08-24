Before you start to read this section, I suppose you've built your Docker-War image.
From this section, I'll explain how to use the image to start hosting your CTF playground. I highly recommend to deploy the platform with [Rancher orchestration](https://github.com/rancher/rancher/).

# Install Rancher
You can just follow this [guide](http://docs.rancher.com/rancher/latest/en/installing-rancher/installing-server/) to set up the Rancher.

# Installing Rancher Server With SSL
Docker-War has some features that requires Rancher to be configured to SSL Server. Follow [here](http://docs.rancher.com/rancher/latest/en/installing-rancher/installing-server/basic-ssl-config/).

After finishing installing Rancher Server, you must not forget to create an account and add your computer as a host. You should finally see your host pop up on the Hosts screen within a minute.
