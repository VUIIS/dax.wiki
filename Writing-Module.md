
## What is a module?

A module is a python class script derived from the DAX package which contains two modules classes: ScanModule and SessionModule. It's a processing that will generate raw data on a scan or a session such as converting dicom to NIFTI, generating preview, or syncing data between XNAT and REDCap. It has four functions that are required:

* prerun() that will run at the beginning of an dax_build to generate the tmp folder to hold data and any processing that needs to happen before hand.
* afterrun() that will run at the end of an dax_build to send report or set/check any variables after hand.
* needs_run() that will check if the module needs to run on a session or scan.
* run() corresponding to the method that will be run for each session or scan to run.

## How to write a module.py with GenerateModuleTemplate

GenerateModuleTemplate is an executable present in DAX package under dax/dax_tools/. You can call it from the terminal to generate the template of your module file. A module corresponds to a process that will run on your gateway/computer when you use dax_build. See below for the help and the options:

    XXXXXX@XXXXXXX:~$ GenerateModuleTemplate -h
    usage: GenerateModuleTemplate [-h] -n NAME -a AUTHOR -e EMAIL -p PURPOSE
                                  [--onScan] [-d DIRECTORY]

    Generate a module.py file from the template for dax in a new file.

    optional arguments:
      -h, --help    show this help message and exit
      -n NAME       Name for module. E.G: dcm2nii.
      -a AUTHOR     Author name.
      -e EMAIL      Author email address.
      -p PURPOSE    Module purpose.
      --onScan      Use Scan type Spider.
      -d DIRECTORY  Directory where the module file will be generated. Default:
                    current directory.

The template generated contains comments to help you fill in the methods. You should check XnatUtils methods to help you define your processor. There is some documentation here: [XnatUtils methods](xnatutils).