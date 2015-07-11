Goal
====
In the end, we want to build LightBuildServer packages for Ubuntu and for Fedora, so that the server can easily be installed: the server builds itself, so to speak :)

current situation
======
We only support Ubuntu 14.04 and Fedora 22 at the moment. More Linux distributions might follow if there is enough interest.

Fedora: install one or more containers
=============
```
dnf install 'dnf-command(config-manager)'
dnf config-manager --add-repo https://download.solidcharity.com/repos/tpokorra/lbs/fedora/22/lbs-tpokorra-lbs.repo
# for lxc container:
dnf install lxc-scripts
systemctl enable libvirtd
systemctl start libvirtd
/usr/share/lxc-scripts/initLXC.sh
/usr/share/lxc-scripts/initIPTables.sh
# for docker container:
dnf install docker-scripts
systemctl enable libvirtd
systemctl start libvirtd
/usr/share/lxc-scripts/initIPTables.sh
```
Fedora: install the control server 
========
```
yum install yum-utils
yum-config-manager --add-repo https://download.solidcharity.com/repos/tpokorra/lbs/fedora/22/lbs-tpokorra-lbs.repo
yum install lightbuildserver
/usr/share/lightbuildserver/lightbuildserver-init.sh
systemctl enable uwsgi
systemctl start uwsgi
systemctl enable nginx
systemctl start nginx
```
At the moment, the website will only run on http://localhost. Please insert the hostname in `/etc/nginx/conf.d/lightbuildserver.conf`  

Create the ssh key for the containers:

```
mkdir -p /var/lib/lbs/ssh
# leave the passwort empty!
ssh-keygen -t rsa -f /var/lib/lbs/ssh/container_rsa
```

Upload the public key to the container:

```
container="build02.lbs.solidcharity.com"
echo "put /var/lib/lbs/ssh/container_rsa.pub" | sftp root@$container
ssh root@$container -C "mkdir -p .ssh; chmod 700 .ssh; echo >> .ssh/authorized_keys; chmod 700 ssh/authorized_keys; cat container_rsa.pub >> .ssh/authorized_keys; rm container_rsa.pub; passwd -d root"
```

Getting started
====
See [[config files]] for details how you can configure your LightBuildServer!

See [[Project and Package Layout]] how you can define how packages should be built!

Ubuntu: install one or more containers 
=========
Remove the consolekit because it only takes resources away and will not be needed on this machine:
 
    apt-get remove consolekit

Add the PPA for lxc to get a more recent version from https://launchpad.net/~ubuntu-lxc/+archive/lts

```
apt-get install software-properties-common apt-transport-https
add-apt-repository ppa:ubuntu-lxc/lts
```

Now add the repository for the lxc scripts that are needed for configuring the containers:

    echo 'deb https://lbs.solidcharity.com/repos/tpokorra/lbs/ubuntu/trusty/ /' >> /etc/apt/sources.list

Now install:

    apt-get update
    apt-get install lxc cgroup-lite python3-lxc lxc-scripts
    /usr/share/lxc-scripts/initLXC.sh
    /usr/share/lxc-scripts/initIPTables.sh