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
