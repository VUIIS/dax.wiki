# Latest documentation is now on readthedocs:
# [https://dax.readthedocs.io/en/latest/](https://dax.readthedocs.io/en/latest/)

[[https://github.com/VUIIS/dax/blob/master/docs/images/dax_logo.png]]
***

# DAX: Distributed Automation on XNAT - tutorials

## What is DAX?

Distributed Automation on XNAT (DAX) is a python package developed at Vanderbilt University, Nashville, TN, USA. It's available on github at the address: https://github.com/VUIIS/dax . See the different tutorials bellow to learn more about this package and how to use it.

Dax has three purposes or three types of users:
* Users that want to use the [Xnat_tools](XNAT-tools) executable developed in this package to download, upload, manage data on XNAT.
* Python developers that want to interact with XNAT via Rest API calls and python (pyxnat). A lot of useful functions are available in [XnatUtils](XnatUtils).
* Users that want to run pipelines on a cluster via DAX and store results on XNAT.

WARNING: most of the code in the pipeline assume that you have the two data types installed on your instance. Please follow the link bellow to install the data types to your Xnat.

## Tutorials
Installation:
* [Install the data types on XNAT](DAX-XNAT-Data-types-Installation)
* [Get Started with XNAT and DAX](DAX-installation)

Set-up:
* [Set-up dax for cluster use](DAX-Set-up)

Executables and tools:
* [DAX executables: how it works?](DAX-Executables)
* [Xnat tools in DAX](XNAT-tools)

Writing python files used by DAX:
* [Writing a spider.py](Writing-Spider)
* [Writing a processor.py](Writing-Processor)
* [Writing a module.py](Writing-Module)
* [Writing a settings file](Writing-Settingsfile)

## Documentation:
* [XnatUtils methods](XnatUtils)