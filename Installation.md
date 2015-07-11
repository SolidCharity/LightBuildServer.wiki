Goal
====
In the end, we want to build LightBuildServer packages for Ubuntu and for Fedora, so that the server can easily be installed: the server builds itself, so to speak :)

Current situation
======
We only support CentOS7 and Ubuntu 14.04 as hosts for the build containers at the moment. More Linux distributions might follow if there is enough interest.

For the control server, we are working on an UWSGI based setup for Fedora 22. This does not work yet.
At the moment, it only works to run the bottle server directly. lbs.solidcharity.com runs on Ubuntu 14.04.

CentOS 7 as host of the build containers
=============
```
yum install yum-utils epel-release
# causes http 416 error?
#yum-config-manager --add-repo https://download.solidcharity.com/repos/tpokorra/lbs/centos/7/lbs-tpokorra-lbs.repo
wget https://download.solidcharity.com/repos/tpokorra/lbs/centos/7/lbs-tpokorra-lbs.repo -O /etc/yum.repos.d/lbs-tpokorra-lbs.repo
yum install lxc-scripts
systemctl enable libvirtd
systemctl start libvirtd
/usr/share/lxc-scripts/initLXC.sh
/usr/share/lxc-scripts/initIPTables.sh
```

Ubuntu 14.04 as host of the build containers
=========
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

Fedora 22 as host of the build containers
=============
```
dnf install 'dnf-command(config-manager)'
dnf config-manager --add-repo https://download.solidcharity.com/repos/tpokorra/lbs/fedora/22/lbs-tpokorra-lbs.repo
dnf install lxc-scripts
systemctl enable libvirtd
systemctl start libvirtd
/usr/share/lxc-scripts/initLXC.sh
/usr/share/lxc-scripts/initIPTables.sh
```

Fedora 22: install the control server 
========
```
yum install yum-utils
yum-config-manager --add-repo https://download.solidcharity.com/repos/tpokorra/lbs/fedora/22/lbs-tpokorra-lbs.repo
yum install lightbuildserver
# when asked for a password, leave it empty! this key will be used to connect to the hosts for the build containers
/usr/share/lightbuildserver/init.sh
systemctl enable uwsgi
systemctl start uwsgi
systemctl enable nginx
systemctl start nginx
```
At the moment, the website will only run on http://localhost. Please insert the hostname in `/etc/nginx/conf.d/lightbuildserver.conf`  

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
