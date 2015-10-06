# Dax Executables 

### Table of Contents:
1. [DAX package](#dax-package)
 1. [How does it work?](#how-does-it-work)
 2. [dax settings](#dax-settings)
 3. [How to write a ProjectSettings.py file](#how-to-write-a-projectsettings-file)
2. [DAX executables documentation](#dax-executables-documentation)
 1. [dax_build](#dax_build)
 2. [dax_update_tasks](#dax_update_tasks)
 3. [dax_launch](#dax_launch)
 4. [dax_upload](#dax_upload)
 5. [dax_manager](#dax_manager)

------

## DAX package

------

We have been developing a high throughput pipeline processing and quality assurance environment based on Washington University’s XNAT platform. This system has been deployed as the primary data archival platform for all VUIIS studies. This pipeline has been implemented in a python package called Distributed Automation for XNAT (DAX). Data processing occurs on the Vanderbilt Advanced Computing Center for Research and Education (ACCRE). DAX has been developed with a series of settings making the package portable on any batch scripting system. Each customized module is a spider that performs an image processing task using a variety of open source software.

DAX is available on github at https://github.com/VUIIS/dax and be installed with "pip install dax".

------

### How does it work?

DAX consists of three main executables that communicates with an XNAT system to process and archived imaging data. XNAT has an object implemented as a child of a session that is called an Assessor that corresponds to processed data. By reading the database on a project basis, the different executables will generate the assessors, check for inputs, run the scripts on the cluster as a job, check on the status of the jobs, and upload data back to XNAT. DAX will also maintain data on REDCap. DAX uses a settings files to specify various customizations of the DAX installation and to specify which processes each project should run and any customizations to the processes. 

------

### DAX settings

Inside the package DAX, there is a dax_settings.py file. This file contains variables that can be set by the user such as the commands used by your cluster, the different paths (the upload directory, root job, etc...), email settings, or REDCap settings for dax_manager. 

By default, the package is set to use the settings used by Vanderbilt University. It's set for SLURM cluster.

------

### How to write a ProjectSettings file

Two of the DAX executables will need a ProjectSettings.py file to run. This file is a python script providing the description of each modules/processors that need to run for a project or a list of projects. You can learn on how to write a ProjectSettings.py file here: [Writing a settings file](writing_settingsfile).

------

## DAX executables documentation

------

The main executables in the DAX package are:
* dax_build
* dax_update_tasks
* dax_launch
* dax_upload
* dax_manager

See image below to understand the role of each executable:

![XNAT_task_state2015-05-08](https://cmiclab.cs.ucl.ac.uk/CMIC/XNAT/uploads/285bd1c6dab008a75f13378ef68d43ae/XNAT_task_state2015-05-08.jpg)

------

### dax_build

__dax_build__ will build all the projects in your ProjectSettings.py file. It will check each sessions of your project and run the different modules to generate raw images (e.g: converting dicom to nifti, generating preview, extracting physlog, etc...) and generates the assessors from the processors set in the ProjectSettings.py file.

------

### dax_update_tasks

__dax_update_tasks__ is looking only into assessors for all the projects in your ProjectSettings.py file. It will get the list of all the assessors that are "open", meaning with a status from the list below and update each assessors status. 

Open assessors status:
* NEED_INPUTS
* UPLOADING
* JOB_RUNNING
* READY_TO_COMPLETE
* JOB_FAILED

------

### dax_launch

It will submit jobs to the cluster for each assessors that have the status NEED_TO_RUN. 

------

### dax_upload

Each job on the cluster will not upload data directly to XNAT but copies the data to a temporary folder on the computer (configured in DAX_settings.py).

__dax_upload__ will read each processed data from this folder and will upload them on XNAT under an assessor that was previously created by dax_build

------

### dax_manager

__dax_manager__ is a last feature of the package that allows users to manage multiple projects from REDCap (https://redcap.vanderbilt.edu). It will automatically generate a ProjectSettings.py file from the REDCap database and will run dax_launch/dax_update/dax_launch from those files.

On the REDCap project, each record corresponds to a project. Each libraries is a module or a processor that can be enabled and customized by the user.