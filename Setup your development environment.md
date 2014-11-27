##### Open a terminal and use the following commands for setting up your development environment on UBUNTU:

#### 1. Install GIT
```
sudo apt-get update
sudo apt-get install git
```

#### 2. Install Atom
```
sudo add-apt-repository ppa:webupd8team/atom
sudo apt-get update
sudo apt-get install atom
```

#### 3. Install Gauke
```
sudo apt-get install guake
```
Guake might fail to launch with the following error message:
*Guake can not init!
Gconf Error.
Have you installed guake.schemas properly?*

To fix this error, run:
```
sudo mkdir /etc/gconf/schemas
cd /etc/gconf/schemas/
sudo ln -s /usr/share/gconf/schemas/guake.schemas
```

#### 4. Install Flash Player
```
sudo apt-get install flashplugin-installer 
```

#### 5. Install Nodejs
```
curl -sL https://deb.nodesource.com/setup | sudo bash -  
sudo apt-get install -y nodejs  
sudo apt-get install -y build-essential

```

###### References
* [GIT](https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-14-04)
* [Atom](http://itsfoss.com/install-atom-text-editor-ubuntu-1404-linux-mint-17/) 
* [Gauke](http://www.binarytides.com/install-guake-xubuntu-14-04/)
* [Flash Player](http://askubuntu.com/questions/341428/how-to-install-flash-player-on-ubuntu)
* [Nodejs](https://github.com/joyent/node/wiki/installing-node.js-via-package-manager)