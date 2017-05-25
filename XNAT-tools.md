
### Table of Contents:
1. [List of the tools](#list-of-the-tools)
   1. [XnatCheckLogin](#xnatchecklogin)
   2. [Xnatquery](#xnatquery)
   3. [Xnatinfo](#xnatinfo)
   4. [Xnatcheck](#xnatcheck)
   5. [Xnatdownload](#xnatdownload)
   6. [Xnatupload](#xnatupload)
   7. [Xnatreport](#xnatreport)
   8. [XnatSwitchProcessStatus](#xnatswitchprocessstatus)
   9. [Xnatsessionupdate](#xnatsessionupdate)

------

## List of the tools

------

Each tool has a help and some examples on how to use the tools (except XnatCheckLogin and Xnatinfo).
You can call each tool with no arguments to see the help.

------

### XnatCheckLogin

XnatCheckLogin allows the user to check that  environment variables are set appropriately.
It will let you know in few seconds if your logins are good or not.

------

### Xnatquery

Xnatquery is a tool to query objects on XNAT for each level.
You can see which projects you have access to and see the hierarchy of data on your project. 

Examples:

* Show all the projects you have access to: Xnatquery --me
* Show all projects: Xnatquery --all
* Query a specific level (example scan/assessors for a session): Xnatquery -p PID -s 109873 -e 109873
* Query a specific level with all objects under it : Xnatquery -p PID -s 109873 --all

------

### Xnatinfo

Xnatinfo is the tool to get fast statistics information on a project (number of subjects/sessions/scans/assessors and the status of the assessors).

There is only one way to call Xnatinfo :

    Xnatinfo ProjectID

Examples:

* Xnatinfo VUSTP

### Xnatcheck

------

Xnatcheck is a quick and easy way to check what exists on your project (subjects/sessions/assessors/scans/resources).
You can apply various filters and specify the output format.

Examples:

* See format variables: Xnatcheck --printformat
* See filter variables: Xnatcheck --printfilters
* Get list of T1,DTI scans that have a resource called NIFTI: Xnatcheck -p PID --filters type=T1,DTI assessor_res=NIFTI
* Get list of fMRIQA assessors that have a resource called PDF: Xnatcheck -p PID --filters proctype=fMRIQA assessor_res=PDF
* Get list of assessors except fMRIQA that have a resource called PDF : Xnatcheck -p PID --filters proctype!=fMRIQA assessor_res=PDF
* Get list of project sessions that do not have a resource called testing: Xnatcheck -p PID --filters session_label=VUSTP1a,VUSTP2b,VUSTP3a session_res!=testing
* Get list of project fMRIQA and VBMQA that used more than 45mb and less than 1hour: Xnatcheck -p PID1,PID2 --filters proctype=fMRIQA,VBMQA procstatus=COMPLETE "memused>45mb" "walltimeused<1:00:00" --format assessor_label,procnode,memused,walltimeused

### Xnatdownload

------

Xnatdownload provides bulk download of data from XNAT with specific filters applied. It provides options to narrow your download to only what you need. This tool will generate a folder per project in your -d directory with two files: download_commandLine.txt and download_report.csv with the description of what you downloaded.

Examples:

* Download all resources for all scans/assessors in a project: Xnatdownload -p PID -d /tmp/downloadPID -s all --rs all -a all --ra all
* Download NIFTI for T1,fMRI: Xnatdownload -p PID -d /tmp/downloadPID -s T1,fMRI --rs NIFTI
* Download only the outlogs for fMRIQA assessors that failed: Xnatdownload -p PID -d /tmp/downloadPID -a fMRIQA --status JOB_FAILED --ra OUTLOG
* Download PDF for assessors that Needs QA: Xnatdownload -p PID -d /tmp/downloadPID -a all --qcstatus="Needs QA" --ra OUTLOG
* Download NIFTI for T1 for some sessions : Xnatdownload -p PID -d /tmp/downloadPID --sess 109309,189308 -s all --rs NIFTI
* Download same data than previous line but overwrite the data: Xnatdownload -p PID -d /tmp/downloadPID --sess 109309,189308 -s all --rs NIFTI --overwrite
* Download data described by a csvfile (follow template) : Xnatdownload -d /tmp/downloadPID -c  upload_sheet.csv

### Xnatupload

------

Xnatupload provides bulk upload of data to a project on XNAT.

You need to provide a specific CSV file with the following header:

* object_type,project_id,subject_label,session_type,session_label,as_label,as_type,as_description,quality,resource,fpath

where:

* as_label corresponds to assessor or scan label
* as_type corresponds to proctype or scantype
* as_description corresponds to procstatus or series description for the scan
* quality corresponds to qastatus or quality for scan

Warning: the project must already exist on XNAT. You can add a new project via the XNAT web GUI.

Examples:

* See Session type: Xnatupload --printmodality
* Simple upload: Xnatupload -c upload_sheet.csv
* Upload everything with a session type: Xnatupload -c upload_sheet.csv --sess PET
* Check the upload: Xnatupload -c upload_sheet.csv --report
* Force upload: Xnatupload -c upload_sheet.csv --force
* Upload with delete resource before uploading: Xnatupload -c upload_sheet.csv --delete
* Upload with delete every resource for the object (SCAN/ASSESSOR) before uploading: Xnatupload -c upload_sheet.csv --deleteAll

------

### Xnatreport

Xnatreport gives a report on one or more projects. It provides a report for the full project. No filters are applied in this tool. You can specify and output format to only print a subset of fields.

Examples:

* Report of a project: Xnatreport -p PID
* Report with a specific format: Xnatreport -p PID --format object_type,session_id,session_label,age
* print the format available: Xnatreport --printformat
* Save report in a csv: Xnatreport -p PID -c report.csv 

------

### XnatSwitchProcessStatus

XnatSwitchProcessStatus is one of the most powerful and used of the Xnat_tools. It allows the user to switch/set the procstatus (job status) for a specific proctype (type of assessor) in a project.

Examples:

* See status managed by DAX: XnatSwitchProcessStatus --printstatus
* Set all fMRIQA to a specific status Error for a project: XnatSwitchProcessStatus -p PID -s Error -t fMRIQA
* Set all Multi_Atlas that have the status JOB_FAILED to NEED_TO_RUN to have the processes run again: XnatSwitchProcessStatus -p PID -f JOB_FAILED -t Multi_Atlas -s NEED_TO_RUN
* Set all VBMQA to NEED_TO_RUN for a project and delete resources: XnatSwitchProcessStatus -p PID -s NEED_TO_RUN -t VBMQA -d
* Set all VBMQA to NEED_TO_RUN, delete resources, and set linked assessors fMRI_Preprocess to NEED_INPUTS: XnatSwitchProcessStatus -p PID -s NEED_TO_RUN -t VBMQA -d -n fMRI_Preprocess
* Set all dtiQA_v2 qa status to Passed for a project: XnatSwitchProcessStatus -p PID -s Passed -t dtiQA_v2 --qc
* Set FreeSurfer for a specific project/subject to NEED_INPUTS: XnatSwitchProcessStatus -p PID --subj 123 -s NEED_INPUTS -t FreeSurfer

------

### Xnatsessionupdate

Xnatsessionupdate resets the last update date on XNAT on a session. It will force DAX update scripts to update the session. This tool is for advanced user and manager of projects on XNAT.

Examples:

* Reset all sessions: Xnatsessionupdate -p PID --all
* Reset some sessions : Xnatsessionupdate -p PID -s 109374,109348
* Reset for the sessions that have assessors NEED_INPUTS: Xnatsessionupdate -p PID -n
