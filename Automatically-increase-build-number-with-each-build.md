RPM packages
============

In the spec file, use Release: %{release}

The number will increase with every build.

For the implementation, see https://github.com/SolidCharity/LightBuildServer/blob/master/lib/BuildHelperCentos.py#L167

Debian packages
===============

In the dsc file, and in the debian/changelog file, use %{release} behind the version number eg x.y.z-%{release}

The number will increase with every build.

For the implementation, see https://github.com/SolidCharity/LightBuildServer/blob/master/lib/BuildHelperDebian.py#L177