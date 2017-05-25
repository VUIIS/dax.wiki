
### Table of Contents:
1. [DAX package](#dax-package)
      1. [How does it work?](#how-does-it-work)
      2. [dax settings](#dax-settings)
      3. [How to write a ProjectSettings.py file](#how-to-write-a-projectsettings-file)
2. [DAX executables documentation](#dax-executables-documentation)
      1. [dax and dax_generator](#dax-and-dax_generator)
      2. [dax_build](#dax_build-or-dax-build)
      3. [dax_update_tasks](#dax_update_tasks-or-dax-upload)
      4. [dax_launch](#dax_launch-or-dax-launch)
      5. [dax_upload](#dax_upload-or-dax-upload)
      6. [dax_test](#dax_test-or-dax-test)
      7. [dax_setup](#dax_setup-or-dax-setup)
      8. [dax_manager](#dax_manager)

------

## DAX package

------

We have been developing a high throughput pipeline processing and quality assurance environment based on Washington University’s XNAT platform. This system has been deployed as the primary data archival platform for all VUIIS studies. This pipeline has been implemented in a python package called Distributed Automation for XNAT (DAX). Data processing occurs on the Vanderbilt Advanced Computing Center for Research and Education (ACCRE). DAX has been developed with a series of settings making the package portable on any batch scripting system. Each customized module is a spider that performs an image processing task using a variety of open source software.

DAX is available on github at https://github.com/VUIIS/dax and be installed with "pip install dax".

------

### How does it work?

DAX consists of three main commands that communicates with an XNAT system to process and archived imaging data. XNAT has an object implemented as a child of a session that is called an Assessor that corresponds to processed data. By reading the database on a project basis, the different executables will generate the assessors, check for inputs, run the scripts on the cluster as a job, check on the status of the jobs, and upload data back to XNAT. DAX will also maintain data on REDCap. DAX uses a settings files to specify various customizations of the DAX installation and to specify which processes each project should run and any customizations to the processes. 

------

### DAX settings

Inside the package DAX, there is a dax_settings.py file. This file contains variables that can be set by the user such as the commands used by your cluster, the different paths (the upload directory, root job, etc...), email settings, or REDCap settings for dax_manager. 

By default, the package is set to use the settings used by Vanderbilt University. It's set for SLURM cluster. You can edit those settings via the executable dax setup or dax_setup.

------

### How to write a ProjectSettings file

Two of the DAX executables will need a ProjectSettings.py file to run. This file is a python script providing the description of each modules/processors that need to run for a project or a list of projects. You can learn on how to write a ProjectSettings.py file here: [Writing a settings file](writing_settingsfile).

------

## DAX executables documentation

------

The main executables in the DAX package are:
* dax_build or dax build
* dax_update_tasks or dax update
* dax_launch or dax launch
* dax_upload or dax upload 
* dax_manager
* dax_test or dax test
* dax_setup or dax setup

We merged all those executables recently into one executable called dax and all the generat* exe into dax_generator.

See image below to understand the role of each executable:

![XNAT_task_state2015-05-08](https://cmiclab.cs.ucl.ac.uk/CMIC/XNAT/uploads/285bd1c6dab008a75f13378ef68d43ae/XNAT_task_state2015-05-08.jpg)

------

### dax and dax_generator

Since we started, a lot of new executables has been implemented to dax. Instead of having several executables, we started to join them into one. Both are available but in the future, only __dax__ and __dax_generator__ will be updated.

__dax__ regroups all the main command for dax executables meaning building a project, updating a project, launching jobs as well as testing and setting up.

```
dax --help
usage: dax [-h] {build,launch,update,upload,test,setup} ...

Main python executable service for dax.

positional arguments:
  {build,launch,update,upload,test,setup}
                        dax commands
    build               Builds all sessions scans and assessors data (create
                        assessors/create inputs: e.g: generate NIFTI).
    launch              Launch all tasks that need to run (NEED_TO_RUN).
    update              Updates tasks status for open tasks
                        (NEED_INPUTS/JOB_RUNNIN/JOB_FAILED/READY_TO_COMPLETE)
    upload              Upload all processes run through dax back to XNAT from
                        the queue folder
                        </Users/byvernault/data/RESULTS_XNAT_SPIDER>
    test                Test any dax files that the user created
                        (processor.py/module.py/settings.py or yaml files for
                        AutoProcessor)
    setup               Setup dax on your computer.

optional arguments:
  -h, --help            show this help message and exit
```

Each command corresponds to the same executable dax_{command}.

For __dax_generator__, we regrouped all the __Generate*__ executables to help the user create pipelines for dax.

```
dax_generator --help
usage: dax_generator [-h]
                     {module,spider,autospider,processor,autoprocessor,settings}
                     ...

Dax executable to help generate templates for dax files:
- module
- spider
- autospider
- processor
- autoprocessor
- settings

positional arguments:
  {module,spider,autospider,processor,autoprocessor,settings}
                        dax_generator commands
    module              Generate template for module file.
    spider              Generate template for spider file (scan or session).
    autospider          Generate your Spider .py following the dax template for AutoSpider
    processor           Generate template for processor file (scan or session).
    autoprocessor       Generate your yaml file for Autoprocessor.
    settings            Generate template for settings file.

optional arguments:
  -h, --help            show this help message and exit
```

------

### dax_build or dax build

__dax_build__ will build all the projects in your ProjectSettings.py file. It will check each sessions of your project and run the different modules to generate raw images (e.g: converting dicom to nifti, generating preview, extracting physlog, etc...) and generates the assessors from the processors set in the ProjectSettings.py file.

------

### dax_update_tasks or dax update

__dax_update_tasks__ is looking only into assessors for all the projects in your ProjectSettings.py file. It will get the list of all the assessors that are "open", meaning with a status from the list below and update each assessors status. 

Open assessors status:
* NEED_INPUTS
* UPLOADING
* JOB_RUNNING
* READY_TO_COMPLETE
* JOB_FAILED

------

### dax_launch or dax launch

It will submit jobs to the cluster for each assessors that have the status NEED_TO_RUN. 

------

### dax_upload or dax upload

Each job on the cluster will not upload data directly to XNAT but copies the data to a temporary folder on the computer (configured in DAX_settings.py).

__dax_upload__ will read each processed data from this folder and will upload them on XNAT under an assessor that was previously created by dax_build

You can create a csv/json/py file to define which project you want to upload to which XNAT in case you are using several XNAT instances with different projects. Here is an example:

upload_settings.py
```
host_projects = [{'host':'http://cmic-xnat.cs.ucl.ac.uk', 'username':None, 'password':None, 'projects':['ADNI_N', 'prion', 'Prisma_upgrade', 'DIAN', 'DIAN_SP']},
                 {'host':'https://epinav-xnat.cs.ucl.ac.uk', 'username':None, 'password':None, 'projects':['IMPLAN']},
		 {'host':'https://qs-controls.cs.ucl.ac.uk', 'username':None, 'password':None, 'projects':['control_HD', 'control_DRC']},
		 {'host':'https://prostate-xnat.cs.ucl.ac.uk', 'username':None, 'password': None, 'projects': ['PICTURE', 'INNOVATE', 'VERDICT', 'HandN']}]
```

------

### dax_test or dax test

__dax_test__ allows the user to test his scripts before pushing them to production. The script can test a processo, a module, a settings file. It will run the different executable (build, launch, update to check that everything works fine.

------

### dax_setup or dax setup

__dax_setup__ will set dax on your computer. It will allow you to change your dax_settings that are saved in ~/.dax_settings.ini. It will also allow you to edit the settings for your cluster (SGE, SLURM, etc...). Look into  [Set-up dax for cluster use](DAX-Set-up). 

------

### dax_manager

__dax_manager__ is a last feature of the package that allows users to manage multiple projects from REDCap (https://redcap.vanderbilt.edu). It will automatically generate a ProjectSettings.py file from the REDCap database and will run dax_launch/dax_update/dax_launch from those files.

On the REDCap project, each record corresponds to a project. Each libraries is a module or a processor that can be enabled and customized by the user.