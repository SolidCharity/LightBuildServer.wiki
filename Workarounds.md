### container keeps running after a failed build
This usually only happens when you develop on the LBS code itself. Next time you want to use the container, it cannot be used because it is still running. To stop the container manually, run this command:
`sudo lxc-stop -n mybuild01.lbs.solidcharity.com`