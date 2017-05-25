
### Table of Contents:
1. [DAX package](#dax-package)
      1. [How does it work?](#how-does-it-work)
      2. [dax settings](#dax-settings)
      3. [How to write a ProjectSettings.py file](#how-to-write-a-projectsettings-file)
2. [DAX executables documentation](#dax-executables-documentation)
      1. [dax_build](#dax_build-or-dax-build)
      2. [dax_update_tasks](#dax_update_tasks-or-dax-upload)
      3. [dax_launch](#dax_launch-or-dax-launch)
      4. [dax_upload](#dax_upload-or-dax-upload)
      5. [dax_test](#dax_test-or-dax-test)
      6. [dax_setup](#dax_setup-or-dax-setup)
      7. [dax_manager](#dax_manager)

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

We merged all those executables recently into one executable called dax. If you print the help, you will see:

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

See image below to understand the role of each executable:

![XNAT_task_state2015-05-08](https://cmiclab.cs.ucl.ac.uk/CMIC/XNAT/uploads/285bd1c6dab008a75f13378ef68d43ae/XNAT_task_state2015-05-08.jpg)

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

__dax_setup__ will set dax on your computer. It will allow you to change your dax_settings that are saved in ~/.dax_settings.ini. It will also allow you to edit the settings for your cluster (SGE, SLURM, etc...).

The dax_settings.ini files is divided into sections defined below:

```
;dax_settings.ini contains all the variables to set dax on your system.
;It contains 4 sections define by [].

;The first one is [admin] defining the High level admin information.
; E.g. email address. xsitype_include needs to define the datatypes for DAX
; (Default: proc:genProcData).

;The second is [cluster] for deep information about the cluster.
; This should include commands that are grid-specific to get job id,
; walltime usage etc. Additionally, there are several templates that
; needed to be specified. See readthedocs for a description.

;The third one is [code_path] for Python script extension information.
; To import in dax all the spiders, processors and modules from those folders.
; You don't have to set a path if you don't want to give those paths.

;The fourth and last one is [dax_manager] that defines the REDCap
; infrastructure (options). Dax_manager uses REDCap to automatically generate
; settings for project. This section will help you set the API for your redcap
; project and all the variable on REDCap. If you don't know anything about it
; Leave all attributes to defaults value.

[admin]
user_home = /Users/byvernault
admin_email =
smtp_host =
smtp_from =
smtp_pass =
xsitype_include = proc:genProcData

[cluster]
cmd_submit = qsub
prefix_jobid = Your job
suffix_jobid = ("
cmd_count_nb_jobs = /Users/byvernault/.dax_templates/cmd_count_nb_jobs.txt
cmd_get_job_status = /Users/byvernault/.dax_templates/cmd_get_job_status.txt
queue_status = qw
running_status = r
complete_status =
cmd_get_job_memory = /Users/byvernault/.dax_templates/cmd_get_job_memory.txt
cmd_get_job_walltime = /Users/byvernault/.dax_templates/cmd_get_job_walltime.txt
cmd_get_job_node = /Users/byvernault/.dax_templates/cmd_get_job_node.txt
job_extension_file = .pbs
job_template = /Users/byvernault/.dax_templates/job_template.txt
email_opts = a
gateway = cmic-ben-laptop
root_job_dir = /tmp
queue_limit = 400
results_dir = /Users/byvernault/RESULTS_XNAT_SPIDER
max_age = 14
launcher_type = xnatq-combined
skip_lastupdate =

[code_path]
processors_path = /Users/byvernault/home-local/code/git/atom-dev/ucl_processing/ucl_processors/
spiders_path = /Users/byvernault/home-local/code/git/atom-dev/ucl_processing/ucl_spiders/
modules_path = /Users/byvernault/home-local/code/git/atom-dev/ucl_processing/ucl_modules/

[dax_manager]
api_url =
api_key_dax =
project = dax_project
settingsfile = dax_settings_full_path
masimatlab = dax_masimatlab
tmp = dax_tmp_directory
logsdir = dax_logs_path
user = dax_cluster_user
gateway = dax_gateway
email = dax_cluster_email
queue = dax_queue_limit
priority = dax_proj_order
email_opts = dax_job_email_options
dax_build_start_date = dax_build_start_date
dax_build_end_date = dax_build_end_date
dax_build_pid = dax_build_pid
dax_update_tasks_start_date = dax_update_tasks_start_date
dax_update_tasks_end_date = dax_update_tasks_end_date
dax_update_tasks_pid = dax_update_tasks_pid
dax_launch_start_date = dax_launch_start_date
dax_launch_end_date = dax_launch_end_date
dax_launch_pid = dax_launch_pid
max_age = dax_max_age
admin_email = dax_email_address

```

If you don't use __dax_manager__, you can forget about this section.
You can also forget about __code_path__ section since it's not fully operational. 

------

### dax_manager

__dax_manager__ is a last feature of the package that allows users to manage multiple projects from REDCap (https://redcap.vanderbilt.edu). It will automatically generate a ProjectSettings.py file from the REDCap database and will run dax_launch/dax_update/dax_launch from those files.

On the REDCap project, each record corresponds to a project. Each libraries is a module or a processor that can be enabled and customized by the user.