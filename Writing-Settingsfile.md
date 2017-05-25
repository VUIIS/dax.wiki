
### Table of Contents:
1. [What is a ProjectSettingsFile?](#what-is-a-projectsettingsfile)
2. [How to write a ProjectSettingsFile?](#how-to-write-a-projectsettingsfile)
   1. [Use GenerateSettingsTemplate](#use-generatesettingstemplate)
   2. [imports](#imports)
   3. [Create modules](#create-modules)
   4. [Create processors](#create-processors)
   5. [Associate modules-processors to project](#associate-modules-processors-to-project)
   6. [Create launcher](#create-launcher)

------

## What is a ProjectSettingsFile?

------

ProjectSettings.py is a python script that describs each modules/processors that the user want to run on a project or list of projects (see tutorials [Processor](writing_processor) and [Module](writing_module) for information on module or processor). The ProjectSettings.py can be generated automatically by dax_manager if you are using REDCap to host your settings for your projects. If you don't use REDCap, you can use the executable GenerateSettingsFile to generate the template for the file and fill it following the comments (coming soon in DAX).

## How to write a ProjectSettingsFile?

------

### Use GenerateSettingsTemplate

You can call "__GenerateSettingsTemplate__" to generate a ProjectSettingsFile.py with the proper template. Use --help to show the help. The executable is part of DAX. It should be install when you installed the package.

------

### imports

First, you will need to import in your ProjectSettingsFile dax and all the files for processors or modules. You should have something like this:

    import os
    from dax import Launcher
    from Xnat_process_importer import *
    from Xnat_module_importer import *

Where Xnat_process_importer and Xnat_module_importer should be a file defining all the different imports and be present in your PYTHONPATH.

E.G: Xnat_process_importer should look like:

    # Import the processors
    from Processor_dtiQA import Processor_dtiQA
    from Processor_FreeSurfer import Processor_FreeSurfer
    from Processor_VBMQA import Processor_VBMQA
    from Processor_TbssPre import Processor_TbssPre
    from Processor_FSL_First import Processor_FSL_First
    from Processor_Tracula import Processor_Tracula
    from Processor_Bedpost import Processor_Bedpost

------

### Create modules

Second, you will implement an object for each module that you want to run on your project(s):

For example:

    VUSTP_Module_dcm2nii = Module_dcm2nii(directory="/tmp/dcm2nii_phillips")
    VUSTP_Module_Preview_NIFTI = Module_Preview_NIFTI(directory="/tmp/preview_nifti",resourcename="NIFTI")
    VUSTP_Module_Sync_REDCap = Module_Sync_REDCap(directory="/tmp/sync_redcap",api_key="API_KEY_VUSTP")

We created for VUSTP three modules that we want to run: 

* convertion of dicom to nifti
* preview generation from NIFTI resource
* sync to REDCap the metrics for each spider that provides data to sync.

------

### Create processors

Third, you will do the same than previously but for the processors: you implement an object for each processor you want to run per project.

For example:

    VUSTP_0_Processor_fMRIQA = Processor_fMRIQA()
    VUSTP_1_Processor_fMRIQA = Processor_fMRIQA(mem_mb="4096",version="2.0.0")
    VUSTP_0_Processor_TbssPre = Processor_TbssPre()
    VUSTP_0_Processor_dtiQA = Processor_dtiQA(version="2.1.1", walltime="48:00:00")
    VUSTP_1_Processor_dtiQA = Processor_dtiQA(version="3.0.1", walltime="48:00:00")

We created for VUSTP eight processors that we want to run: 
* fMRIQA for default version and also for version 2.0.0 with 4096mb memory per job.
* Tbss Preprocess using default parameters
* dtiQA for version 2.1.1 and version 3.0.1 for a walltime of 48 hours per job

------

### Associate modules-processors to project

Fourth,after creating one object per modules and processors we want to run, we create two dictionaries to link modules and processors to a project:

    #Set up modules for projects
    proj_mod = {"VUSTP":[VUSTP_Module_dcm2nii, 
                         VUSTP_Module_Preview_NIFTI,
                         VUSTP_Module_Sync_REDCap]}
    #Set up processors for projects
    proj_proc = {"VUSTP": [VUSTP_0_Processor_fMRIQA, VUSTP_1_Processor_fMRIQA, 
                           VUSTP_0_Processor_TbssPre, VUSTP_0_Processor_dtiQA, 
                           VUSTP_1_Processor_dtiQA]}

------

### Create launcher

Fifth and last step, when everything is linked betwen project and modules/processors, we can create the launcher that will be used by DAX executables. It should be something like this:

    myLauncher = Launcher(proj_proc, proj_mod, priority_project=p_order, 
                          job_email=email, job_email_options="FAIL", queue_limit=400)

where:
* proj_proc: is the dictionary associated processors to the projects.
* proj_mod: is the dictionary associated modules to the projects.
* priority_project: is a python list of projects to define the order.
* job_email: person to email in the jobs
* job_email_options: options to set in the job on the cluster
* queue_limit: maximum queue limit on the cluster

dax_launch will launch jobs until queue_limit is reached.