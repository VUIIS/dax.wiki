

### Table of Contents:
1. [What is dax_setup?](#what-is-dax_setup)
2. [Setting up XNAT credentials](#setting-up-xnat-credentials)
3. [DAX setup](#setting-up-dax-for-the-cluster)
   1. [Admin section](#admin)
   2. [Cluster section](#cluster)
   3. [Redcap section](#redcap)

------

## What is dax_setup?

Dax package contains different executables that we separated in three categories: dax-tools, xnat-tools and freesurfer-tools. Each of them are related respectively to DAX (run the cluster executables), XNAT (download/upload data, interaction with XNAT), and Freesurfer (working with freesurfer xsitype developped by Vanderbilt). 

Dax requires some variables to be set on your computer, depending on the purpose you want to use it for. If you only want to have access to the Xnat-tools and FreeSurfer-tools, you can set dax to the default setup. If you want to use it for the cluster, follow the tutorial bellow that will explain each section in the setup and each variables.

## Setting up XNAT credentials

You will need to setup your credentials to be able to use the different executables and connect to XNAT via Rest API calls. __XnatCheckLogin__ will help you to set your XNAT information into a NETRC file. Several XNAT Host can be set but only one username can be saved per host. Follow the instruction provided by the executable to save your data. It will ask if you want to save your XNAT HOST as default HOST. If you do so, it means that the script will set XNAT_HOST env variable in your bashrc/profile to the host selected. You won't need to use --host option for the different Xnat_tools.

## Setting up Dax for the cluster

If you follow this tutorial, it means you want to use Dax to run pipelines on your XNAT instance(s) from a cluster. All the processes you want to run will be submitted to your cluster and results will be copied back to XNAT. To develop pipelines, you can refer to other pages on this wiki. At this point, you must have installed the datatypes required by DAX (at least the proc:genProcData assessor). Follow the tutorial in Installation to do so. When you run any executables, it will ask you to run dax_setup if you haven't done it already. If you don't use the default settings, you will have three sections of questions that you will answer.

### ADMIN

Admin section regroups information on the admin user of dax. They are 6 questions that will prompt:

1) "Please enter your home directory."   -> It will set the folder you want to use as default for home folder on your computer. By default, it will use you computer home folder. It will define where you want the templates for the cluster to be written ({USER_HOME}/.dax_templates/) and the results folder for DAX.

2) "Please enter email address for admin. All emails will get sent here :"   -> The email address set served for report by all the executables. If you have any warning/error when you build your project or when running the upload, it will be send to this email address.

3) "Please enter an email address where emails should be sent from :"   -> To send emails about warnings and errors, we need an email address to be the sender. This will represent the sender's email address.

4) "Please enter the SMTP host associated with email address xxx :"   -> We need the stmp host for sending the email, if you use gmail, it should be: smtp.gmail.com.

5) "Please enter the password associated with email address xxx "   -> of course, the password is needed to enable the connection to the stmp server to send the email from your email address.

6) "Please enter the xsitypes you would like DAX to access in your XNAT instance :"   -> Xsitypes in XNAT terminologie is the type of data you are using. In our case, it's the assessor type of data installed and used by dax. Right now, we have two solutions: proc:genProcData or fs:fsData. You can specify the two solutions by separating them by a comma: proc:genProcData,fs:fsData

### CLUSTER

Cluster section regroups information about your cluster. They are 19 fields that will need to be filled. Either you can select a default settings that we created for three cluster type we use: 1.SGE, 2.SLURM, or 3.MOAB. You might need to review them if needed especially in the templates that you can find in {USER_HOME}/.dax_templates/*.

#### Default templates:
First, you will have to answer the following question:

"Do you want to download default templates file from DAX? [yes/no] "   -> YES - It will let you use the templates present in DAX package under dax/templates/. It will copy the files over to {USER_HOME}/.dax_templates/ and you won't have to answer the questions in the User template section below.

Then, it will ask you about:

1) "Please enter the hostname of the server to run dax on."   -> It's to specify what is the name of the node you are running dax on (computer you are using right now). It's not important except if you use dax_manager with REDCap. Just press Enter if you don't.

2) "Please enter where the data should be stored on the node."   -> It's the folder use on the node to store temporary data for your job. By default, we will use /tmp. It needs to be a folder accessible by each node separately.

3) "Please enter the maximum number of jobs that should run at once."   -> It's the number of jobs you want to submit at the same time. By default, we will set it up to 600.

4) "Please enter directory where data will get copied to for upload."   -> It's the folder where we store all the results before uploading them to XNAT. It's the queue for dax_upload. By default, it's using the user home folder specify in ADMIN and adding the name: RESULTS_XNAT_SPIDER. It needs to be a folder accessible by each node separately.

5) "Please max days before re-running dax_build on a session."   -> Dax will build your session to create assessors. If the session was updated less than the number of days specify in this variable, it will skip the session and will not build it again. By default, we are setting the value to 7 for seven days.

#### User template:

In the case you want to use your own templates, you can write them on different files. You will need to write six files for your cluster settings (use echo '' when you don't have a command on your cluster):

 - cmd_count_nb_jobs.txt to specify the bash command on your cluster to count the nb of jobs. 
   E.g: expr `qstat -u $USER | wc -l` - 2
 - cmd_get_job_status.txt to specify the bash command on your cluster to get the job status.
   E.g: qstat | grep ${jobid} | awk {'print $5'}
 - cmd_get_job_memory.txt to specify the bash command on your cluster to get the job memory used at the end of a job.
 - cmd_get_job_walltime.txt to specify the bash command on your cluster to get the job walltime used at the end of a job.
 - cmd_get_job_node.txt to specify the bash command on your cluster to get the node used to run the job.
 - job_template.txt to specify the PBS template to use for the job submission.
   
E.G: 

    #!/bin/bash
    #$ -S /bin/sh
    #$ -M ${job_email}
    #$ -m ${job_email_options}
    #$ -l h_rt=${job_walltime}
    #$ -l tmem=${job_memory}M
    #$ -l h_vmem=${job_memory}M
    #$ -l tscratch=10G
    #$ -o ${job_output_file}
    #$ -pe smp ${job_ppn}
    #$ -j y
    #$ -cwd
    #$ -V
    uname -a # outputs node info (name, date&time, type, OS, etc)
    export ITK_GLOBAL_DEFAULT_NUMBER_OF_THREADS=${job_ppn} #set the variable to use only good amount of ppn
    export XNAT_HOST=${xnat_host}
    SCREEN=$$$$$$$$
    echo 'Screen display number for xvfb-run' $SCREEN
    echo 'Setting HOST for XNAT to: ' $XNAT_HOST
    xvfb-run --wait=5 -a -e /tmp/xvfb_$SCREEN.err -f /tmp/xvfb_$SCREEN.auth --server-num=$SCREEN --server-args="-screen 0 1920x1200x24 -ac +extension GLX" ${job_cmds}

After generating those files, you can answer the following questions in dax_setup:

1) "What command is used to submit your batch file? [e.g., qsub, sbatch] : "   -> Specify the command you use to submit a job on the cluster. E.g: qsub

2) "Please enter a string to print before the job id after submission."   -> Prefix in the string print by your cluster with the job ID. E.g: "Your job XXXXXX (", so the prefix will be "Your job "

3) "Please enter a string to print after the job id after submission."   -> Suffix in the string print by your cluster with the job ID. E.g: "Your job XXXXXX (", so the prefix will be "("

4) "Please enter the full path to text file containing the command used to count the number of jobs in the queue : "   -> file path for cmd_count_nb_jobs.txt

5) "Please enter the full path to text file containing the command used to check the running status of a job : "   -> file path for cmd_get_job_status.txt

6) "Please enter the string the job scheduler would use to indicate that a job is 'in the queue' :"   -> string used by the cluster for in the queue jobs.

7) "Please enter the string the job scheduler would use to indicate that a job is 'running' :"   -> string used by the cluster for running jobs.

8) "Please enter the string the job scheduler would use to indicate that a job is 'complete' :"   -> string used by the cluster for complete jobs.

9) "Please enter the full path to the text file containing the command used to see how much memory a job used :  "   -> file path for cmd_get_job_memory.txt

10) "Please enter an extension for the job batch file."   -> Extension for the job file submitted to your cluster. E.g: .pbs

11) "Please provide the options for the email notification for a job as defined by your grid scheduler :"   -> email options use by default in your jobs for your cluster. E.g: bae

After the question above, you will need to answer the question described in the previous chapter starting by the gateway.

### REDCAP

REDCap section regroups information about REDCap in the case you want to use dax_manager. Two fields will be asked to be enter:

1) "Please enter your REDCap API URL : "   -> API URL for your REDCap

2) "Please enter the key to connect to the DAX Manager REDCap database : "   -> API KEY for your project used for dax_manager

All the fields then will be set by the default value used by Vanderbilt. You can edit .dax_settings.ini to change the fields name.

You should be set to use dax and all it executables on your cluster or local computer.