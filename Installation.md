Goal
====
In the end, we want to build LightBuildServer packages for Ubuntu and for Fedora, so that the server can easily be installed: the server builds itself, so to speak :)

Current situation
======
We only support CentOS7 and Ubuntu 14.04 as hosts for the build containers at the moment. More Linux distributions might follow if there is enough interest.

For the control server, there is now an UWSGI based setup for Fedora 22. If there are volunteers, feel free to contribute packages for other distributions as well!

CentOS 7 as host of the build containers
=============
```
yum install yum-utils epel-release
yum-config-manager --add-repo https://download.solidcharity.com/repos/tpokorra/lbs/centos/7/lbs-tpokorra-lbs.repo
yum install lxc-scripts
systemctl enable libvirtd
systemctl start libvirtd
/usr/share/lxc-scripts/initLXC.sh
/usr/share/lxc-scripts/initIPTables.sh
# only if you are using lxc
/usr/share/lxc-scripts/tunnelport.sh 5 22
# for switching from lxc to docker, do this: 
  iptables -t nat -D PREROUTING -d <hostip>/32 -i p10p1 -p tcp -m tcp --dport 2005 -j DNAT --to-destination 10.0.3.5:22
  iptables -t nat -A PREROUTING -d <hostip>/32 -i p10p1 -p tcp -m tcp --dport 2005 -j DNAT --to-destination 127.0.0.1:2005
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

Please note: currently it does not work for CentOS 7 containers: https://github.com/tpokorra/lxc-scripts/issues/15

Fedora 22: install the control server 
========
```
dnf install 'dnf-command(config-manager)'
dnf config-manager --add-repo https://download.solidcharity.com/repos/tpokorra/lbs/fedora/22/lbs-tpokorra-lbs.repo
dnf install lightbuildserver
# when asked for a password, leave it empty! this key will be used to connect to the hosts for the build containers
/usr/share/lightbuildserver/init.sh
```
At the moment, the website will only run on http://localhost. Please insert the hostname in `/etc/nginx/conf.d/lightbuildserver.conf`  

Upload the public key to the container:

```
container="build02.lbs.solidcharity.com"
echo "put /etc/lightbuildserver/container/container_rsa.pub" | sftp root@$container
ssh root@$container -C "mkdir -p .ssh; chmod 700 .ssh; echo >> .ssh/authorized_keys; chmod 700 ssh/authorized_keys; cat container_rsa.pub >> .ssh/authorized_keys; rm container_rsa.pub; passwd -d root"
```

Getting started
====
See [[config files]] for details how you can configure your LightBuildServer!

See [[Project and Package Layout]] how you can define how packages should be built!