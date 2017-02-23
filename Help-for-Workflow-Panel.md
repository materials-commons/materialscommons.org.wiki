# Setting up a Workflow

First you will see a brief tutorial on how to set up a workflow. This is followed by notes on editing and augmenting a workflow with files. Finally, we will discuss publication of a workflow and its artifacts.

## What is a Workflow in Materials Commons?

In the Materials Commons project site, the 'process' part of an Experiment is represented as a workflow diagram and outline. Processes descriptions are created (using Templates) that embody 'things do to, or with, a sample'. In laboratory experiments, the Sample is a manufactured or created material artifact originating in a 'Create Sample' process which then undergoes an series of measurements (e.g. Scanning Electronic Microscope) and/or transformations (e.g. Low Cycle Fatigue) which are recorded as process steps. During these processes various descriptive data (settings, parameters and results) are collected and recorded. In computational simulations the 'samples' are material models and they also undergo computational steps that correspond (at least metaphorically) to transformations and measurements. The workflow can be represented in a graph or outline as a series of process steps linked by the sample(s) that those processes interact with over time. In the context of an experiment multiple workflow 'tracks' can be represented as different top-level entries in the outline: 

![Image of Workflow Panel showing an outline with several 'tracks'](images/help/experiments/ExperimentWorkflowFullOutline.png)

## How Do I Set Up a Workflow?

When you set up a new Experiment, the workflow is (initially) empty. You initialize a workflow by selecting one of the Create Samples processes. In this example, we choose the simplest such, the process called 'Create Samples'.

![Workflow Panel image](images/help/experiments/ExperimentWorkflowPanel1A.png)

### Set up one or more Samples

For a material sample, you select the Create Sample process, which represents the manufacture, acquisition, and allocation of a particular sample to the experimental process. Click on 'Create Samples +' to open the list, and then scroll down and click on the Create Samples process to bring up the dialog for the process: shown here being filled out for single sample of a Magnesium Alloy, a sample of manufactured WE43:

![Workflow Panel image](images/help/experiments/ExperimentWorkflowCreateSample.png)

Then to set the composition of the samples in this Create Samples process, scroll down to the Composition Property interface, 

![Workflow Panel image](images/help/experiments/ExperimentWorkflowSampleComposition.png)

This results in a display of the Create Samples process on the network or in the process outline. The Network view is shown here.

![Workflow Panel image](images/help/experiments/ExperimentWorkflowSampleNetwork.png)

You can also create samples using the Samples section of the experiment. NOTE: currently, this only works in the experiment’s sample page (known bug). With the experiment open, click on Samples (1) and then on ‘+ NEW SAMPLE’ (2) and this will open the same new sample popup panel as in the case above.

### Add the steps of processing and Measurement

For the Sample (or Samples) that you set up, you will now create a number of processing and measurement steps. Processing steps for material samples are usually Transformations. For example, if your sample is to be subjected to low cycle fatigue, you would click on the 'Transformation +' process category button and select the Low Cycle Fatigue process. After filling in the parameters for that process, you would click the Add Sample button in the dialog for the process and select the WE43-Sample01 associated with the Create Samples process. This will add that sample as input to the Low Cycle Fatigue process; the output of that process will be a new version of the sample WE43-Sample01. Further supposing that we wanted to make a Scanning Electronic Microscope probe of both the original sample and the fatigued sample, then you would cycle through the following steps for both Samples: open the 'Measurement +' list, select the SEM process, fill in the parameters of that process, and add (as an input sample to that process) the output sample from the appropriate process step (either Create Samples, or Low Cycle Fatigue). The resulting graph will look something like this (you can reposition the nodes by clicking on then and dragging them):

![Workflow Panel image](images/help/experiments/ExperimentWorkflowFullNetwork.png)

The workflow can also be viewed as an outline, by clicking on the outline icon ![Image of Icon](images/help/experiments/ExperimentOutlineIcon.png) just above the Process Categories list. A screenshot of the outline view was shown at the beginning of this page.

## How Do I Augment or Modify a Workflow?

The "nodes" in the workflow graph (and lines in the workflow outline), which represent the process steps, are clickable. When you click on the Process node (of outline entry) a version of the original parameter dialog will open and you can set/reset any of the values of those parameters.

In addition, you can delete nodes from the graph. Current only "leaf" nodes can be deleted; that is nodes with now "outgoing" arrows. To delete an node that is not a leaf node, delete the outermost leaf node, by chaining through the arrows in the graph until you come to a node that has no outbound arrow. That node can be deleted, and then you repeat that process until the node you want to delete is a leaf node.

To add nodes to the graph, simple create a new process and then select as its input sample the output sample of another process in the graph.
 
