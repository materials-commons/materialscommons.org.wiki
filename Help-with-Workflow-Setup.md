# Setting up a Workflow

First you will see a brief tutorial on how to set up a workflow. This is followed by notes on editing and augmenting a workflow with files. Finally, we will discuss publication of a workflow and its artifacts.

## What is a Workflow in Materials Commons?

In the Materials Commons project site, the 'process' part of an Experiment is represented as a workflow diagram and outline. Processes descriptions are created (using Templates) that embody 'things do to, or with, a sample'. In laboratory experiments, the Sample is a manufactured or created material artifact originating in a 'Create Sample' process which then undergoes an series of measurements (e.g. Scanning Electronic Microscope) and/or transformations (e.g. Low Cycle Fatigue) which are recorded as process steps. During these processes various descriptive data (settings, parameters and results) are collected and recorded. In computational simulations the 'samples' are material models add they also undergo computational steps that correspond (at least metaphorically) to transformations and measurements. The workflow can be represented in a graph or outline as a series of process steps linked by the sample(s) that those processes interact with over time. In the context of an experiment multiple workflow 'tracks' can be represented as different top-level entries in the outline: 

![Image of Workflow Panel showing an outline with several 'tracks'](images/help/experiments/ExperimentWorkflowFullOutline.png)

## How Do I Set Up a Workflow?

When you set up a new Experiment, the workflow is (initially) empty. You initialize a workflow by selecting one of the Create Samples processes. 

![Workflow Panel image](images/help/experiments/ExperimentWorkflowPanel1A.png)

For a material sample, you select the Create Sample process, which represents the manufacture, acquisition, and allocation of a particular sample to the experimental process. Click on 'Create Samples +' to open the list, and then scroll down and click on the Create Samples process to bring up the dialog for the process: shown here being filled out for single sample of a Magnesium Alloy, a sample of manufactured WE43:

![Workflow Panel image](images/help/experiments/ExperimentWorkflowCreateSample.png)

Then to set the composition of the samples in this Create Samples process, scroll down to the Composition Property interface, 

![Workflow Panel image](images/help/experiments/ExperimentWorkflowSampleComposition.png)

This results in a display of the Create Samples process on the network or in the process outline. The Network view is shown here.

You can also create samples using the Samples section of the experiment. NOTE: currently, this only works in the experiment’s sample page (known bug). With the experiment open, click on Samples (1) and then on ‘+ NEW SAMPLE’ (2) and this will open the new sample panel (popup)


## How Do I Augment or Modify a Workflow?

## How Do I Publish a Workflow?