LightBuildServer
================

LightBuildServer for building rpm and deb packages, using linux containers.

LightBuildServer is developed as Open Source software under the LGPL v2.1 or later.

This is still work in progress! [see below](#still-missing) for missing features.

Please join the [discussion on the mailing list](Discussion on Mailinglist)!

Goals
-----
The goal is to have a light weight build server, that can be easily installed on any Linux operating system, and allows people to quickly build packages for all supported Linux distributions.

This project will be kept simple, by using linux containers (lxc) for building on various Linux distributions, and using Github (or any other git repo server) for managing the package sources.

The goal is to have a simpler version of the [OpenBuildService](http://openbuildservice.org/), which is quite complex to setup, and does not like uptodate debian package conventions, etc.

Not the goal
------------
The goal is not to create a replacement for the [openSUSE Build Service](https://build.opensuse.org/): This project aims towards people compiling their own packages on their own instance of the LightBuildServer.

Implementation
--------------

The web interface and the server itself are being implemented in Python3. The main reason for this is that LXC has some Python3 bindings...

The server is configured via config files, where users and projects get defined, and also will store build queues and states in files. This makes it very easy to install and to maintain and to backup.

The generated packages are delivered from the server directly, via apt or yum repositories.

We are using LXC to build the packages. We are mounting network shares to reduce the amount of downloading required packages.

We are focusing on Ubuntu as the hosting operating system. We currently support the building of packages for Ubuntu, Debian, CentOS (5 and 6) and Fedora (Fedora 19, 20 and Rawhide), and hopefully soon for OpenSUSE as well.

Still missing
-------------
The following critical features are planned, but currently not implemented yet:
* resolve dependancies between packages. at the moment you can only trigger the build for each package individually (https://github.com/SolidCharity/LightBuildServer/issues/5)
* build on external containers. at the moment the build works only on the local machine (https://github.com/SolidCharity/LightBuildServer/issues/29)
* support for building OpenSUSE on Ubuntu host (https://github.com/SolidCharity/LightBuildServer/issues/4)
* support building packages for ARM architecture (https://github.com/SolidCharity/LightBuildServer/issues/32)

There are more non-critical features on the issues list: https://github.com/SolidCharity/LightBuildServer/issues?state=open

Help and contributions are definitely welcome!

More documentation
------------------
* [[Installation]]

Discussion of topics:
* [[Web Server]]
* [[LXC notes]]