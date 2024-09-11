# Welcome to the Computing wiki! 

On this page, you will get an overview of the steps, skills, and conceptual framework needed to get started with computing for microbiology and computational biology needs at UW-Madison. 

The purpose of this wiki page is to outline the general steps that researchers in the Department of Bacteriology can follow to take advantage of high-throughput computing at UW-Madison. While such servers provide immense computing power, they can have steep learning curve before one can be able to run analyses on these servers, depending on the researcher’s prior knowledge. This document some of the general steps that I can walk you through, and the order in which different topics can be learned. 

While this guide assumes using CHTC's High Throughput Computing Servers for running analyses. However, a lot of the information in this guide applies to how to run analyses on any server, for example, the bigger picture, having the right software on your laptop to facilitate your workflow, and a basic understanding of how to use the command-line terminal to interact with programs. 

In terms of how to run analyses, understanding how environments (conda) and containers (docker, singularity, apptainer) work is useful whether you’re hoping to run analyses on your laptop or any remote server because they allow for reproducibility. 

Overall table of contents:
* Planning a computational project
* Getting set-up with softwares to improve your workflow
* Learning how to use the command line
* Getting started with CHTC
* Learning how to move data between your computer, ResearchDrive and CHTC
* Learning how to run your first job on CHTC
* Learning how to install bioinformatics software on CHTC
* Share file system: the Bacteriology Databases on CHTC's /projects folder
* Learning how to scale up your jobs
* Learning how to manage data after your project is completed
* Links to additional learning at UW-Madison

# Overview
Before starting with your bioinformatics project, it is helpful to think about your project as a whole. The research lifecycle includes planning, collecting data, analyzing and visualizing data, publishing/communication findings, and finally, closing the project. The website researchdata.wisc.edu is a resources for you to learn more about options at UW-Madison. 

Like any project, you will have to start with planning:
* What is your research question?
* What data do you need to answer your question?
* What data will you be gathering? How much?
* What are the steps of your bioinformatics workflow?
* What data will you get getting out of that?
* What are your post-project data management plan?
* Do your funders have data policy in place?
* Do you work with sensitive data (HIPAA, Select Agent, etc.)?

Thinking about the answers to these questions will not only inform your project generally, but will help you identify the computational resources needed to bring your project to completion. Sometimes, the success of a project is not only dependent on great ideas, but also on resources, mentoring, training available to bring it to completion. Talk to you PI, lab, peers, and colleagues. You are also welcome to come talk to us about your ideas, and we can walk you through some specific questions/brainstorming about how to complete your project. 

To bring us to the topic of research computing, we will discuss what types of data you need, and break down your anticipated methodology into a series of steps. You can think of these steps in your workflow as “steps” to bring your raw data into the “result”, whether this is a figure, a table, or something else that is interpretable and relevant.

## Your computing options at UW-Madison

Many bioinformatics tasks in (micro)biology require large amounts of diskspace, memory or cpus, which often are not available on a personal laptop, or even practice to run on a single lab computer. 

Examples include: performing genome assembly, performing read mapping, binning metagenomics, performing multiple sequence alignments of thousands of sequences, creating phylogenetic trees, performing simulations of 3D protein structures, and more. 

To make these a possibility, you can access different computational resources.

Computing options at UW-Madison, and in the Department of Bacteriology are summarised here: https://bioinformatics.bact.wisc.edu/computing-resources/ 

In summary, some of the main questions to ask yourself are:

1.  What are your computing needs?
* You might be able to do everything on your laptop
* Web servers like UseGalaxy.org, Kbase.com or nmdc-edge.org might work well for you (limited by pre-installed software, most beginner-friendly)

2. You might need more advanced computing power:

> 2.1. High-throughput computing(HTC) : CHTC : https://chtc.cs.wisc.edu/ 

> 2.1.1. dHTC: distributed HTC: similar to HTC, but using a “pool” of available servers distributed geographically across the country, for example the Open Science Grid (OSG) pool: https://osg-htc.org/ 

> 2.2. High-performance computing(HPC): CHTC: https://chtc.cs.wisc.edu/ 

The Center for High Throughput Computing, CHTC, specializes in HTC, but also has HPC available. They serve the whole campus research community and is a great resource if you need computational power. 
https://chtc.cs.wisc.edu/uw-research-computing/index.html 

HTC is suited for multiple tasks that can be run independently from each other. An example in biology would be performing mapping of 20 samples against the same reference genome. This can be split up into 20 individual tasks, or “jobs”

HPC is suited when each task is computationally connected to the other tasks. Usually, HPC jobs require a large amount of memory to run. It is possible to run high-memory and high-cpu (~20) job on the HTC as well.

This [project worksheet](https://osg-htc.org/school-2024/materials/htcondor/HTC-List-Of-Jobs.pdf) can be helpful for you to think about your project, how to break it down into the smaller steps, and identify whether HTC or HPC is more suitable for you.

Most bioinformatics jobs scale well up to 20 CPUS, but performance does plateau with increased CPUS (40 or more), but it all depends on the software. For most cases, CHTC's HTC is suitable. While each job is run independently, there are some folders, like the `/staging` folder that are accessible from all machine, "simulating" an shared file system experience. More on the topic of file storage later.

3. What department are you in?

4. Which school/college are you in?

5. Do you work with sensitive data?


## Rest of the guide

The rest of this wiki page assumes that you are running analyses on a HTC system, via CHTC. We chose this as an example for the guide because it is a computing system that is available to all our researchers. However, a lot of the content here is applicable to researchers who are connecting remotely to external servers using ssh. The major steps of learning how to use the command line, transferring data between systems, and submitting jobs using a job manager (more on this later) are very common skills to be known regardless of if you are working on CHTC’s HTC system or others. For example, many of the researchers in our department have access to or use the GLBRC’s Compute Cluster, “scarcity”, which also uses the HTCondor manager to submit jobs. Each computer cluster has its policies in place regarding usage, so please visit the official documentation from each service to learn more.

# Getting started with all necessary software and accounts.

Many third-party tools can be downloaded onto your computer to facilitate your life.

For moving files (you only need one of these)
* Cyberduck: https://cyberduck.io/ 
or
* Filezilla: https://filezilla-project.org/ 

For accessing servers off-campus (you will need this)
* Global VPN: https://it.wisc.edu/services/wiscvpn/ 

For accessing servers, and edit files all in one application (this is optional)
* Visual Studio Code: https://code.visualstudio.com/ 

For a simple text editor that will recognize (color) different coding languages (optional, you only need one of these)
* BBEdit: https://www.barebones.com/products/bbedit/ (Mac)
* Notepad++: https://notepad-plus-plus.org/ (windows)

To get started, create an account on CHTC (necessary):
https://chtc.cs.wisc.edu/uw-research-computing/form.html 

Read through the CHTC guidelines (necessary): 
https://chtc.cs.wisc.edu/uw-research-computing/user-expectations.html 

# Learning how to use the command line

Learning how to use the command, or `bash` scripting will allow you to do basic tasks on the servers. The first reasons is because these servers do not have an "interactive" point-and-click interface. You will need to `ssh` (secure shell connection) to the servers, and use commands such as `mv`, `mkdir`, `cp`, `cd` to do task. 
I recommend this asynchronous workshop from the Carpentries "Intro to the Unix Shell" : https://swcarpentry.github.io/shell-novice/

You can practice these commands on your own laptop's terminal. 
If you have access to CHTC, I encourage you to login into the access point (e.g. `ap2001.chtc.wisc.edu` or `ap2002.chtc.wisc.edu`) and try to create folders, files, and move things around in your home directory (`/home/netID`).

Here are some common commands:
* `ssh` : connect to the server: usage: ssh [netID]@ap2002.chtc.wisc.edu
* `mkdir`: make a directory
* `ls`: list the contents of a directory
* `pwd`: get the path to the working directory
* `cd` : change directory by moving to a directory
* `mv` : moving a folder or file to a new location. can also be used to rename files
* `cp` : copy files into a new location, or copy a file and name it something else
* `cd ..` : move up a folder
* `nano` : opens a text editor

# Getting started with CHTC: HTC

Now that you have access to an access point on CHTC, let's learn how to run a first job.
To run a job, you will need a `.sh` (bash file extension, also called an executable file) , and a `sub` file. 
The `.sh` file contains intructions, line by line, of your analysis.
The `.sub` file contains information about how much resources you need to run your job. For example, how many cpus, memory or disk space will be needed.

Another concept to understand is the "job scheduler", in this cased, named HTCondor. HTCondor is a software whose purpose is to take in requests from user (you), look at the requirements (what you wrote in your submit file), and find a remote machine that matches those requirements (the working node) to run your jobs on. The machine will run your jobs, not HTCondor. That said, HTCondor will be in charge of transferring any output files from the machine to your access point (`/home/username`) once it's done with the job. HTcondor will also write `.log`, `.err` and `.out` files, which can be helpful for troubleshooting.

To learn about the basics of submitting a job, follow this tutorial: 
https://chtc.cs.wisc.edu/uw-research-computing/htcondor-job-submission

In this example, above, you are submitting 3 jobs that say "hello world". In a real bioinformatics projects, we will need specialized software. The next section will tell you about how to install software on CHTC. 

General htcondor commands to know:

* `condor_submit <file.sub>` : to submit a file
* `condor_submit -i <file.sub>` : to submit a file interactively
* `condor_q` : to look at the submitted jobs' statuses (e.g. hold, running, idle, jobID)
* `condor_ssh_to_job <job.ID>` : to "enter" into the execute node that your job is running on, can use commands like `ls`, `cd`, etc. to view how the job is doing. please type `exit` to exit out of the machine.
* `condor_tail <job.ID>`: prints to the screen the last few lines of the `.out` file associated with your job
* `condor_rm <job.ID>` : removes a job from the queue (cancels it)
* `condor_submit --batch-name <name> <file.sub>` : if using a submit file that submits multiple jobs at once, you can give an informative name to the batch. For example, if you run FASTQC on multiple samples, name it `fastqc` so that when you type `condor_q` you can tell what the jobs refer too. 

# Managing data

Data organization is essential in bioinformatics. Since we are working with multiple files, scripts, outputs, and reports, and also on multiple machines, we need to find a way to keep track of everything. 

The first thing to know is what "storage" locations we have access to, and what their purposes are. Some of them are for active jobs, while others are are archiving data. Some are more suited for day to day analysis (such as your laptop). 

1. CHTC's `/home/netID` (less than 50GB): this is the home folder on your access point. It is where your `.sh` and `.sub` files live. This is also where your HTcondor `log`, `err` and `out` files are:
2. CHTC's `/staging/netID` (depends on amount requested): this is a folder that needs to be requested. https://chtc.cs.wisc.edu/uw-research-computing/file-avail-largedata It is provided based on needs. This is a location to put your large input files (e.g. fastq.gz), output files, and where `.sif` container images are. As mentioned in the guidelines, please remove any input or output files as your jobs completes, because this location is not backed up, and should not be used as a storage space.
2. Your Laptop (probably around 250GB, 500GB, 1TB or 2TB): 
3. Research Drive (25TB): This would be a good place to keep copies of your raw input and output files that are large, and result from your computational analyses. Each PI has a folder with 25TB. Most PIs organize it so that each student in the lab have a subfolder within the ResearchDrive. You can move data directly between CHTC /staging and the ResearchDrive using Globus.
4. S3 Storage Object:

## Moving data between these locations

At multiple points in your research, you will need to move data around. You can use the command line (e.g `scp` command) to quickly transfer files between your laptop and chtc. You can also use FileZilla or Cyberduck, mentioned in the Software Section above, if you prefer a drag-and-drop method.

However, if you are moving very large files (e.g. hundreds of GBs), you can learn how to use Globus. We use Globus to transfer large files because otherwise, if the internet goes down, or your laptop automatically sleeps/closes, you file transfer can be "corrupted" (in other words, didn't transfer fully and there are errors).  

_Additional Resources:_
* https://it.wisc.edu/services/researchdrive/
* https://it.wisc.edu/services/globus/
* https://it.wisc.edu/services/storage-object-s3/
* Moving files between CHTC and Research Drive: https://chtc.cs.wisc.edu/uw-research-computing/globus
* Moving files between CHTC and your Computer: https://chtc.cs.wisc.edu/uw-research-computing/transfer-files-computer



# How to use software on CHTC







