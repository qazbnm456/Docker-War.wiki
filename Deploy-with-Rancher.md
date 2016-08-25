Before you start to read this section, I suppose you've built your Docker-War image.
From this section, I'll explain how to use the image to start hosting your wargame playground. I highly recommend to deploy the platform with [Rancher orchestration](https://github.com/rancher/rancher/).

# Install Rancher
You can just follow this [guide](http://docs.rancher.com/rancher/latest/en/installing-rancher/installing-server/) to set up the Rancher.

# Installing Rancher Server With SSL
Docker-War has some features that requires Rancher to be configured to SSL Server. Follow [here](http://docs.rancher.com/rancher/latest/en/installing-rancher/installing-server/basic-ssl-config/).

**_!!After finishing installing Rancher Server, you must not forget to create an account and add your computer as a host. You should finally see your host pop up on the Hosts screen within a minute.!!_**

# Create a Stack
You can add a stack to manage your wargame playground, ex:
<img src="http://i.imgur.com/CVo6jc3.png" />

**_!!I use another MySQL container to handle data storage, which will be a better way to restrict the accessibility of database.!!_**

Of course, you'll have to add your Docker-War container to that stack too. Following screenshot shows you a sample config, and you are supposed to take care of database connection.
<img src="http://i.imgur.com/D2l2Ypn.png" />
<img src="http://i.imgur.com/6jH6kHp.png" />
