[[https://github.com/VUIIS/dax/blob/master/docs/images/dax_logo.png]]
***

# New Features Ideas

## Introduction

At the XNAT Workshop 2016, we saw a lot of new features really nice with XNAT 1.7. Ideas started to flow through our brains and we decided that we should write those new features down that could be nice to add into DAX.

## Ideas

### Simple Spiders / Processors

After meeting some of the folks at the workshop, we realised that people like the idea behind our package but it might be difficult to generate pipelines and especially share it with the community. We are working on a simple spiders that will allow a user to create a spider wrapper for their executable by specifying in a csv/json format the input/output for their pipeline. We are almost ready to add this feature.

==> we are currently working on editing the AutoSpider and making them more robust and easier to generate/deploy. When the branch new_auto_spider is merged, this feature will be ready. A tutorial will be added to this wiki.

Going from there, the next step will be to implement the same principle to a processor by using YAML. Same thing about settings file and dax_manager. 

### Graphical display of processor

Like Nipype introduced graphs to represent the link between the workflow/interfaces, we could generate a graph on a project bases that will display from a Settings file the processes plan running on the project. By using the processors, we could show what are the inputs/outputs of each processor on XNAT and how they are related together.

See Nipype examples of graph: http://nipype.readthedocs.io/en/latest/interfaces/generated/nipype.workflows.dmri.fsl.dti.html 

### Xnatextractstats

A lot of nice tools have been written inside dax. It took some times to create them but their are now part of all the command we run everyday to access/upload/download/manage data on XNAT.

After talking with the community at XNAT Workshop, we realised that we want to be able to store metadata to an assessor. In XNAT vocabulary, it means that we need to generate new datatypes for each pipeline that will introduce metadata (or stats like volumes), probably 80% of the pipelines. Instead of doing that, what about keeping one assessor datatype where we store a .csv file in a resource call STATS. From then, we can have a XnatExtractStats that will allow the user to specify which proctype he/she wants to download, for which project(s), for which subject(s) ... and concatenate all of them into a giant csv. Probably we can add to that which columns (name or index) he wants to keep instead of all of them. Something to think about ...

### Dockers for pipelines

After the talk at the workshop on docker, we realised that it could be a freaking tool to share the pipelines programmed for dax (spiders/processors) to the community. It's something we are eager to explore and see if it can be done. A QSUB command will look like:

docker run {docker_args} {image_on_cluser_for_pipeline}:{version} python {spider_path} {spider_args}

for example:

docker run --env-file xnatenv -v /cluster/input/T1.nii.gz:/home/input/T1.nii.gz -v /cluster/output/:/home/output/ freesurfer_doc:v2 python Spider_FreeSurfer_v2_1_1.py -i /home/input/T1.nii.gz -o /home/output/

It's just an idea for now but we are definitely going to look into this.

### Dax serially

Last thing the community asked was about running dax without a cluster. We never though about it since we are running a lot of jobs and without a cluster, it's difficult and will take a really long time. However, it seems to be something that could be nice to allow if the user wants to run N processes that takes 20mins on his computer for a project during the night. We have to think about this and probably using the dax_setup to know if we have a cluster available or not (if the user sets it up). We could also later add multi-proc (several processing running at the same time) via the python package used in dax_manager.

==> For this feature, we added some new features in the code that will check if the qsub command is present on your computer. If it is not, dax_launch will the jobs serially on your computer and waiting for one to finish before going to the next one. The next step will be to add a multi-proc options to be able for example to submit several jobs on your local computer via subprocess. 