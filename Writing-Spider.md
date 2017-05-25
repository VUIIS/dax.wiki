
### Table of Contents:
1. [Naming conventions for Spider](#naming-conventions-for-spider)
2. [How to write a spider?](#how-to-write-a-spider)
3. [GenerateSpiderTemplate or GenerateAutoSpider](#generatespidertemplate-or-generateautospider)
4. [Spider class methods](#spider-class-methods)
   1. [init method](#init-method)
   2. [download method](#download-method)
   3. [upload methods](#upload-methods)
   4. [Parse_args](#parse_args)
5. [Auto Spider](#auto-spider)
   1. [Inputs.csv](#inputs.csv)
   2. [Outputs.csv](#outputs.csv)
   3. [Call](#call)
   4. [InitAutoSpider](#initautospider)
------

## Naming conventions for Spider

------

Any spider should be name: "__Spider_ProcName_vX_Y_Z.py__" where the ProcName will refer to the process you are running. 

Example: Spider_dtiQA_v2_0_0.py for dtiQA process, version X=2 Y=0 Z=0.

The assessor label on XNAT are named with the ProcName and version X like: Project-x-subject-x-session-x-scan-x-dtiQA_v2, in this case, dtiQA_v2 is the proctype.

To understand the versioning system X_Y_Z, you can follow this webpage http://semver.org .
* X is for major version when you make incompatible API changes.
* Y is for minor version when you add functionality in a backwards-compatible manner.
* Z is for patch version when you make backwards-compatible bug fixes.

__What does that mean?__

This means that any new spider with a version X different will be a new assessor on XNAT. Any changes on Y or Z will not create a new assessor. You will need to rerun the assessor if you want to have the new changes. You can specify the version of the spider in the processor.

Use X=0 for development and go to version X=1 for production. "1.0.0" is the first version for production mode. If no _vX_Y_Z, we assume that it's "1.0.0".

------

## How to write a spider?

------

A spider was originally a python script crawling on a XNAT project and running a process. With time, it evolved to a python script to execute a process on one session or one scan from XNAT. Now, it's a class derived from the class programmed in DAX (Scan Spider or Session Spider). It possesses different methods that will be listed at the end of this tutorial. With time, we upgraded the spider and we created the AutoSpider that simplified the process of creating a spider. You only have to worry about the process to run. Downloading and uploading to XNAT is much simpler.

Regular spiders are divided in three parts:

* download inputs data from XNAT
* run a process (matlab/ants/niftireg/...)
* save the output to be upload to XNAT

The first spiders were putting all the code in the main function. Since August 2014, the spider are following a specific template. Each spider was divided into three functions:

* pre_run()
* run()
* finish()

where: 
* pre_run() downloads the data from XNAT. Use XnatUtils methods to interact with XNAT.
* run() runs the process (matlab or others)
* finish() copies the data from your output folder to a Upload folder specify in your configuration file (.bashrc). To upload, you will need to use dax_upload. An other solution is to use Xnatupload and create the proper csv.

The easiest way to start your spider is to use the executable GenerateSpiderTemplate from DAX. See below for more explanations.

For AutoSpider, check the end of the tutorial.

------

## GenerateSpiderTemplate or GenerateAutoSpider

------

__GenerateSpiderTemplate__ or __dax_generator spider__ is an executable present in DAX package under dax/dax_tools or old_tools. You can call it from the terminal to generate the template of your future spider. See below for the help and the options:

```
     XXXXX@XXXXX:~$ GenerateSpiderTemplate -h
     usage: make_preview_xnat [-h] -n NAME -v VERSION -a AUTHOR -e EMAIL -p PURPOSE
                              [-c] [-d DIRECTORY]

     Generates snapshots/preview for the scans for all subjects in a project.

     optional arguments:
       -h, --help    show this help message and exit
       -n NAME       Name for Spider. E.G: fMRIQA.
       -v VERSION    Spider version (format: X.Y.Z). E.G: 1.0.0
       -a AUTHOR     Author name.
       -e EMAIL      Author email address.
       -p PURPOSE    Spider purpose.
       -c            Use Scan type Spider.
       -d DIRECTORY  Directory where the spider file will be generated. Default:
                     current directory.
```

From the template, you can fill the different functions to finalise your spider.

__GenerateAutoSpider__ or d__ax_generator autospider__ is an executable present in DAX package under dax/dax_tools or old_tools. You can call it from the terminal to generate your AutoSpider. It will require to pass a inputs.csv file defining your inputs, outputs.csv file defining the outputs, and a code file corresponding to the code that needs to run in your spider. See below for the help and the options:

```
XXXXX@XXXXX:~$ GenerateAutoSpider --help
Deprecated executable. Use dax_generator autospider instead.
usage: GenerateAutoSpider [-h] -n NAME -v VERSION -i INPUTS_FILE -o
                          OUTPUTS_FILE -c CODE_FILE [-d DIRECTORY]

Generate your Spider .py following the dax template for spider

optional arguments:
  -h, --help       show this help message and exit
  -n NAME          Name for Spider. e.g. fMRIQA
  -v VERSION       Spider version, format: X.Y.Z, e.g. 1.0.0
  -i INPUTS_FILE   Path to inputs file
  -o OUTPUTS_FILE  Path to outputs file
  -c CODE_FILE     Path to code template file
  -d DIRECTORY     Directory where spider file will be written
```

------

## Spider class methods:

------

### init method:

"______init______" method to initialise the parameters for the class:

* param spider_path: spider file path
* param jobdir: directory for temporary files
* param xnat_project: project ID on XNAT
* param xnat_subject: subject label on XNAT
* param xnat_session: experiment label on XNAT
* param xnat_host: host for XNAT if not set in environment variables
* param xnat_user: user for XNAT if not set in environment variables
* param xnat_pass: password for XNAT if not set in environment variables
* param suffix: suffix to the assessor creation

Scan spider class possesses one more parameter:

* param xnat_scan: scan ID on XNAT (if running on a specific scan)

When you create your own "______init______" function, you will start with those parameters and you can add several new ones depending on your need.

------

### download method:

To download data from XNAT, you can use the build in method "__download__" that will take the obj_label (scan ID or assessor label), the resource name, and a folder where the data will be download. It will return a python list with the file paths of all the files downloaded.

    download(self, obj_label, resource, folder):
    """
       Return a python list of the files downloaded for the resource on the scan
       example:
          download(scan_id, "DICOM", "/Users/test")
         or
          download(assessor_label, "DATA", "/Users/test")
   
      :param obj_label: xnat object label (scan ID or assessor label) 
      :param resource: folder name under the xnat object
      :param folder: download directory
      :return: python list of files downloaded
    """

------

### upload methods:

#### upload

To upload data from XNAT, you can use the build in method "__upload__" that will take the path to your folder or file and the resource name under which the data will be upload.

    upload(self, fpath, resource):
    """
       upload files to the queue on the cluster to be upload to XNAT by DAX pkg
       E.g:
          spider.upload("/Users/DATA/", "DATA")
          spider.upload("/Users/stats_dir/statistical_measures.txt", "STATS")
       
       :param fpath: path to the folder/file to be uploaded
       :param resource: folder name to upload to on the assessor
    """

WARNING: when it says upload, it will copy the data to the queue folder for dax. You can then use dax_upload to upload the data.

#### upload_dict

You can also use the second build in method "__upload_dict__" that will take a python dictionary to define the path to your folder or file and the resource name associated under which the data will be upload.

    upload_dict(self, files_dict):
    """
       upload files to the queue on the cluster to be upload to XNAT by DAX pkg
       following the files python dictionary: {resource_name : fpath}
       E.g:
           fdict = {"DATA" : "/Users/DATA/", "PDF": "/Users/PDF/report.pdf"}
           spider.upload_dict(fdict)
       
       :param files_dict: python dictionary containing the pair resource/fpath
    """

WARNING: when it says upload, it will copy the data to the queue folder for dax. You can then use dax_upload to upload the data.

------

### Parse_args

The last thing to discuss is the "__parse_args()__" function in your spider file. From the GenerateSpiderTemplate, in the file that it generated, you should see this function:

    def parse_args():
        '''
        Argument parser for the spider input variables
        by default:
            -p       : proj_label
            -s       : subj_label
            -e       : sess_label
            -d       : temp_dir
            --suffix : suffix
            --host   : host
            --user   : user
            -c       : scan_label

        :return: argument parser object created by parse_args()
        '''
        from argparse import ArgumentParser
        ap = spiders.get_scan_argparser("fMRIQA", "Perform a QA on fMRI data using spm and matlab.")

        #
        # ADD YOUR OTHER OPTIONS FOR THIS SPECIFIC SPIDER 
        # example to add one options:
        # ap.add_argument("--option", dest="option_id", default=None, help="Option description.", required=True)
        #
        
        return ap.parse_args()

The method "__spiders.get_scan_argparser__" will add all the default arguments you need for a scan spider. If you create a session spider, you will have "__spiders.get_session_argparser__". You can add after this like in the example different arguments that your spider will need.

The default arguments for the spider are listed below:

* proj_label: project label using the option -p
* subj_label: subject label using the option -s
* sess_label: session label using the option -e
* temp_dir: temporary directory for data using the option -d
* suffix: suffix for the assessor name (by default nothing using the option --suffix
* host: host for the XNAT server if not set in your .bashrc using the option --host
* user: username for the XNAT if not set in your .bashrc using the option --user

In the case of a scan spider, you will have as well the following argument:

* scan_label: scan label using the option -c

------

## AutoSpider

------

### Inputs.csv

Inputs.csv is one of the inputs for the __GenerateAutoSpider__ or __dax_generator autospider__ script. It defines the inputs for your spider. Those inputs will be translated into variables and parse_arguments for your spider. For example, below is an inputs.csv file:

```
t1,FILE,MPRAGE/T1 File to process with GIF
dbt,PATH,gif-based database xml file
gif,PATH,Path to Gif python script perform_gif_propagation.py
omp,STRING,number of core use by reg_aladin,F
working_dir,PATH,working directory for temp files,F
```

Each line represents an input:
* first value = variable name. It will be used as the argument for the options in your spider parser as well as the value in your code file.
* second value = type of input. There are 5 types.
```
FILE   : full path to the input file to copied. XNAT path or local path.
DIR    : full path to a directory that will be copied.
PATH   : full path for an executable or a resource. Won't be copied.
STRING : regular string
INT    : regular integer
```
* third value is the definition of the input for the arg_parser
* if there is a fourth value set to F, the input is not required.

------

### Outputs.csv

Outputs.csv is another of the inputs for the __GenerateAutoSpider__ or __dax_generator autospider__ script. It defines the outputs for your spider. Those outputs need to be present in your job directory. For example, below is an outputs.csv file for a pipeline named GIF:

```
GIF_parcellation.pdf,FILE,PDF
*bias_corrected.nii.gz,FILE,BIAS_COR
*brain.nii.gz,FILE,BRAIN
*labels.nii.gz,FILE,LABELS
*prior.nii.gz,FILE,PRIOR
*seg.nii.gz,FILE,SEG
*tiv.nii.gz,FILE,TIV
*volumes.csv,FILE,STATS
```

Each line represents an output:
* first value = path of the file in the job dir.
* second value = type of input. There are 2 types.
```
FILE : full path to the input file to copied. XNAT path or local path.
DIR  : full path to a directory that will be copied.
```
* third value is the name of the resource where it will be uploaded on XNAT assessors.
* if there is a fourth value set to F, the outputs is not required, meaning if it does not exist, the spider won't give you an error.

------

### Call

call.{EXT} is the last inputs for the __GenerateAutoSpider__ or __dax_generator autospider__ script. It defines the process to execute in your spider. It can be a matlab file (EXT=.m), a python file (.py), a bash file (.sh), or a ruby file (.rb). For example, below is a call.py file for a pipeline that calls an executable:

```
import os
import glob
from dax import spiders, XnatUtils


JOB_DIR = '${temp_dir}'
GAD_FILE = '${gad}'
VESSEL_FILE = '${vessel}'
NIFTYPIPE_EXE = '${exe}'
OPENMP_CORE = '${omp}'
WORKING_DIR = '${working_dir}'
EXE_CMD = '''{exe_path} \
--ref {gad} \
--vessels {vessels} \
--output {output} \
--no_qsub \
--remove_tmp \
--n_procs 1 \
{omp} \
{wdir}'''
OMP = '''--openmp_core {number_core}'''
WDIR = '''--working_dir '{working_dir}' '''


def main():
    """ Main function."""
    if WORKING_DIR != 'None' and not os.path.exists(WORKING_DIR):
        os.makedirs(WORKING_DIR)

    if XnatUtils.executable_exists(NIFTYPIPE_EXE):
        _omp = ''
        _wd = ''
        if OPENMP_CORE is not None and OPENMP_CORE != 'None':
            _omp = OMP.format(number_core=OPENMP_CORE)
        if WORKING_DIR is not None and WORKING_DIR != 'None':
            _wd = WDIR.format(working_dir=WORKING_DIR)

        cmd = EXE_CMD.format(exe_path=NIFTYPIPE_EXE,
                             gad=GAD_FILE,
                             vessels=VESSEL_FILE,
                             output=JOB_DIR,
                             omp=_omp,
                             wdir=_wd)
        os.system(cmd)
        make_pdf()
    else:
        raise Exception("Error: executable %s not found" % (NIFTYPIPE_EXE))


def make_pdf():
    """Method to make the PDF for the spider.

    :return: None
    """
    # PDF pages:
    pdf = os.path.join(JOB_DIR, 'vessels2gad.pdf')

    # Images outputs:
    images = [GAD_FILE]
    images.extend(glob.glob(os.path.join(JOB_DIR, '*.nii.gz')))

    labels = dict()
    for ind in range(len(images)):
        if ind == 0:
            labels[str(ind)] = 'Reference'
        else:
            labels[str(ind)] = 'Vessel {0}'.format(str(ind))

    spiders.plot_images(pdf, 1, images, 'Vessel to Gad Registration Pipeline',
                        image_labels=labels)


if __name__ == '__main__':
    main()
```

The variables defined at the beginning of the script come from the inputs.csv and are set using: ${word} where word will be the variable name in your inputs.csv 

When the three files are created, you can call __GenerateAutoSpider__ or __dax_generator autospider__ to create the Spider file.

------

### InitAutoSpider

To facilitate the creation of those files, we added an exectuable to dax called __InitAutoSpider__. This exe will generate all those files in a folder as well as a genspider.sh and a test.sh to generate the spider and test it. You will need to write down the code file and the test.sh file to finalize the spider. 

The command __sh genspider.sh__ will generate your AutoSpider.

See below for the help on __InitAutoSpider__:

```
InitAutoSpider --help
usage: InitAutoSpider [-h] -n NAME [-v VERSION] [-d DIRECTORY]
                      [-e {bash,python,matlab,ruby}]

Start a folder for a new Spider using AutoSpider template and create all the
files needed.

optional arguments:
  -h, --help            show this help message and exit
  -n NAME               Name for Spider. e.g. fMRIQA
  -v VERSION            Spider version, format: X.Y.Z. Default: 1.0.0
  -d DIRECTORY          Directory where the folder will be created.
  -e {bash,python,matlab,ruby}
                        Type of programming language for executable.
```