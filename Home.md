LightBuildServer
================

LightBuildServer for building rpm and deb packages, using linux containers.
It can also be used for any other repetitive task, which can be started from a shell script.

LightBuildServer is developed as Open Source software under the BSD 3-Clause License.

This is still work in progress! [see below](#still-missing) for missing features.

Goals
-----
The goal is to have a light weight build server, that can be easily installed on any Linux operating system, and allows people to quickly build packages for all supported Linux distributions.

This project will be kept simple, by using linux containers (lxd) or alternatively Docker for building on various Linux distributions, and using Github (or any other git repo server) for managing the package sources.

The goal is to have a simpler version of the [OpenBuildService](http://openbuildservice.org/), which is quite complex to setup, and does not like uptodate debian package conventions, etc.

Not the goal
------------
The goal is not to create a replacement for the [openSUSE Build Service](https://build.opensuse.org/): This project aims towards people compiling their own packages on their own instance of the LightBuildServer.

Implementation
--------------

The web interface and the server itself are being implemented in Python3 with Django. The main reason for this is that LXC has some Python3 bindings...

The server is configured via config files, where users and projects get defined, and also will store build queues and states in files. This makes it very easy to install and to maintain and to backup.

The generated packages are delivered from the server directly, via apt or yum repositories.

We are using LXD and/or Docker to build the packages.

We are focusing on Ubuntu as the hosting operating system. We also work on packages for Fedora. 
We currently support the building of packages for Ubuntu, Debian, CentOS Stream and Fedora.

Still missing
-------------
There are some non-critical features on the issues list: https://github.com/SolidCharity/LightBuildServer/issues?state=open

Help and contributions are definitely welcome!

More documentation
------------------
* [[Installation]]

Discussion of topics:
* [[Web Server]]
* [[LXC notes]]