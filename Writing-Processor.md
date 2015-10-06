# Writing a processor.py

------

## What is a processor?

A processor is a python class script derived from the DAX package processors.py file containing two classes: ScanProcessor and SessionProcessor. It means that a processor can be at a session level or at a scan level. The naming convention for the file is the following: "__Processor_procname.py__" with the procname corresponding to the spider that it represents. A processor.py file is defining a spider through three steps:

* which types is associated for the assessor to exist on XNAT. E.G: fMRIQA runs on a fMRI type scan. It will create an assessor if there is an fMRI scan.
* which inputs are required to run: NEED_INPUTS --> NEED_TO_RUN or NO_DATA. E.G: fMRIQA needs a NIFTI for the scan.
* what is the command line to run on the cluster for the spider: options for the spider.

Those three steps are define by the following methods:

* should_run() that will check if an assessor need to exist for a scan or a session. It should return True or False. (Return always True for a session).
* has_inputs() that will check if all inputs are present on a scan/session to switch an assessor NEED_INPUTS status to NEED_TO_RUN.
* get_cmds() that will generate the command line to print in the SLURM/PBS file.

The difference between Scan and Session processors is that a scan processor will operate on one single scan (one per scan found with the scantype given) and a session processor will operate on the full session (one per session). 

## How to write a processor.py with GenerateProcessorTemplate

GenerateProcessorTemplate is an executable present in DAX package under dax/dax_tools/. You can call it from the terminal to generate the template of your processor. One processor is associated to all spiders with the same procname. See below for the help and the options:

    XXXXXX@XXXXXXX:~$ GenerateProcessorTemplate -h
    usage: GenerateProcessorTemplate [-h] -n NAME -a AUTHOR -e EMAIL -p PURPOSE
                                     [--onScan] [-d DIRECTORY]
    
    Generate a processor.py file from the template for dax in a new file.
    
    optional arguments:
      -h, --help    show this help message and exit
      -n NAME       Name for Processor. E.G: fMRIQA.
      -a AUTHOR     Author name.
      -e EMAIL      Author email address.
      -p PURPOSE    Processor purpose.
      --onScan      Use Scan type Spider.
      -d DIRECTORY  Directory where the processor file will be generated. Default:
                    current directory.

The template generated contains comments to help you fill in the methods.
You should check XnatUtils methods to help you define your processor. There is some documentation here: [XnatUtils methods](xnatutils).