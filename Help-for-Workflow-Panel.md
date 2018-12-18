# Workflow Panel

The 'main' panel for an Experiment is the Workflow panel.
This is where the process workflow is displayed:

![Experiment Page Workflow Panel](images/help/experiments/02.0.Workflow.png)

This section covers some general notes on what is meant by 'workflow' and how it might be used, and detail of the controls to set up and manipulate the workflow.

The other panels of the Experiments Page, are covered in [[another section|Help for Other Panels on Experiment Page]].

There are two views of the Workflow panel, the first, shown above is a graph view. The graph view shows the processes in the workflow as they relate by the samples which they process. The other view is the outline view (shown immediately below, in the section of Setting up a Workflow).

# Setting up a Workflow

First you will see a brief tutorial on how to set up a workflow. This is followed by notes on editing and augmenting a workflow with files. Finally, we will discuss publication of a workflow and its artifacts.

## What is a Workflow in Materials Commons?

In the Materials Commons project site, the 'process' parts of an Experiment is represented as a workflow diagram and outline. A description for each Process is created (using a Template) and the process will embody some aspect of the experiment: a 'thins do to, or with, a sample'. In laboratory experiments, the Sample is a manufactured or created material artifact originating in a 'Create Sample' process which then undergoes an series of measurements (e.g. Scanning Electronic Microscope) and/or transformations (e.g. Low Cycle Fatigue) which are recorded as process steps. During these processes various descriptive data (settings, parameters and results) are collected and recorded. In computational simulations the 'samples' are material models and they also undergo computational steps that correspond (at least metaphorically) to transformations and measurements. The workflow can be represented in a graph or outline as a series of process steps linked by the sample(s) that those processes interact with over time. Here is the outline form: 

![Image of Workflow Panel showing an the process outline](images/help/experiments/02.1.WorkflowOutline.png)

## How Do I Set Up a Workflow?

When you set up a new Experiment, the workflow is (initially) empty. You initialize a workflow by selecting one of the Create Samples processes. In this example, we choose the simplest such, the process called 'Create Samples'. 

### Set up one or more Samples

For a material sample, you select the Create Sample process, which represents the manufacture, acquisition, and allocation of a particular sample to the experimental process. To illustrate this process we will start with a new experiment that has no workflow processes. Click on '+ ADD' in the Workflow Control Bar (upper left of workflow panel):

![Image of Workflow Panel showing Add button](images/help/experiments/workflow/01.Add.png)

Then search for and find the "CREATE SAMPLES" template in the resulting Process Selection popup; search by starting to type title, type, or part of description of any process template; e.g. Create (1). Locate the template (2) and click on it:  

![Image of Workflow Panel showing Add button](images/help/experiments/workflow/02.CreateTemplates.png)

With the selection of the CREATE SAMPLES template, you will get an Add Process panel, positioned on the SET UP part:

![Image of Workflow Panel showing Create Process details](images/help/experiments/workflow/03.AddDetails.png)

Fill in any relevant details for the Create Samples Process; for example you can change the name from the default setting; as shown above. Optionally, you can set the properties of the samples as obtained: Manufacture name, Production Method, Manufacture Date, and Supplier name. Then switch to the Samples option to add and label one or more samples:

![Image of Workflow Panel showing Create Process samples](images/help/experiments/workflow/04.AddSamples.png)

As shown, type the name(s) of the sample(s) that you which to create, hitting Return between names to expose a new slot. Note that the names will automatically reorder in alpha-numeric ordering. Then switch to Composition and select the base composition, Al, in this case:

![Details of Composition adding base element](images/help/experiments/workflow/05.1.CompositionBase.png)

Add additional elements, first Zn shown here, proportions by weight: 

![Details of Composition adding Zn](images/help/experiments/workflow/05.2.CompositionZn.png)

Click +ADD to add each element, scrolling down as needed:

![Details of Composition adding other element](images/help/experiments/workflow/05.3.CompositionRest.png)

And, finally, click the ADD COMPOSITION button to add the composition to the process (which sets the composition for all the samples 'produced' by this Create Samples process). Once you have finished with setup, samples, and composition, click DONE, lower right of the dialog, which will return you to the workflow panel. In the panel you will see the single "Create Sample" process, displaying the name that you gave it:

![Workflow Panel image with single node](images/help/experiments/workflow/06.SamplesNode.png)

In a similar way, we can create additional nodes. That is click +ADD in the upper left of the workflow panel, select a template, use the template to create a process description, and add that process. Shown here are three additional process steps, each showing their default names, the name of the template used to create the process: Heat Treatment, As Measured, Hardness. In addition the process node have been rearranged to help with the next step, connecting the processes by the relevant sample:

![Workflow Panel multiple nodes arranged](images/help/experiments/workflow/07.AllNodes.png)

Now, if you click on the Create Sample process (shown selected already, above), a red dot appears at the top of the diagram of the process. Drag from that dot to another process (As measured, in this case), and a connection will be made from source to target using one or more of the samples output by the source. If multiple sample are available you will be asked to select the one(s) you intended to use:

![Workflow Panel multiple nodes arranged](images/help/experiments/workflow/08.PickSample.png)

![Workflow Panel multiple nodes arranged](images/help/experiments/workflow/09.Network.png)





Once you have creates any process, you can edit it's settings by right-clicking on the Process node. We illustrate this by changing the name of the Process node that we just created. Right-click on the "Create Samples" node and you will see a "Show Details" action button...

![Workflow Panel image](images/help/experiments/workflow/08.WorkflowAddSamples5.png)

If only one sample is available for output, there is no choice, and the Sample selection dialog will not appear. So using this selection of processes and dragging option it is easy to connect all the processes into a network of samples that are processes by those workflow steps:

![Workflow Panel image](images/help/experiments/09.Network.png)


Click on that and the process details popup returns, shown here with the new name filled in. Click Done (with of without changes) and the Process names, setup information and properties are set to the new values if you made changes (and the old values otherwise)...

![Workflow Panel image](images/help/experiments/02.8.WorkflowAddSamples6.png)

which in this case, results in a change to the name of the Process, show here.

![Workflow Panel image](images/help/experiments/02.9.WorkflowAddSamples7.png)

You can also create samples using the Samples section of the experiment. NOTE: currently, this only works in the experiment’s sample page (known bug). With the experiment open, in the left side (e.g. Experiment's) control bar, click on Samples (1) and then on ‘+ NEW SAMPLE’ (2) and this will open the same new sample popup panel as in the case above.

### Add the steps of processing and Measurement

For the Sample (or Samples) that you set up, you will now create a number of processing and measurement steps. Processing steps for material samples are usually Transformations. For example, if your sample is to be subjected to low cycle fatigue, you would click on the 'Transformation +' process category button and select the Low Cycle Fatigue process. After filling in the parameters for that process, you would click the Add Sample button in the dialog for the process and select the WE43-Sample01 associated with the Create Samples process. This will add that sample as input to the Low Cycle Fatigue process; the output of that process will be a new version of the sample WE43-Sample01. Further supposing that we wanted to make a Scanning Electronic Microscope probe of both the original sample and the fatigued sample, then you would cycle through the following steps for both Samples: open the 'Measurement +' list, select the SEM process, fill in the parameters of that process, and add (as an input sample to that process) the output sample from the appropriate process step (either Create Samples, or Low Cycle Fatigue). The resulting graph will look something like this (you can reposition the nodes by clicking on then and dragging them):

![Workflow Panel image](images/help/experiments/ExperimentWorkflowFullNetwork.png)

The workflow can also be viewed as an outline, by clicking on the outline icon ![Image of Icon](images/help/experiments/ExperimentOutlineIcon.png) just above the Process Categories list. A screenshot of the outline view was shown at the beginning of this page.

## How Do I Augment or Modify a Workflow?

The "nodes" in the workflow graph (and in the workflow outline), which represent the process steps, are clickable. In the outline, you click on the Details line in the Process node outline entry, and (as show above, in the case of the Create Samples Process) in the graph view, you right-click on node and select Show Details. when you do this a version of the original parameter dialog will open and you can set/reset any of the values of those parameters. Click Done when finished.

In addition, you can delete nodes from the graph. Current only "leaf" nodes can be deleted; that is nodes with now "outgoing" arrows. To delete an node that is not a leaf node, delete the outermost leaf node, by chaining through the arrows in the graph until you come to a node that has no outbound arrow. That node can be deleted, and then you repeat that process until the node you want to delete is a leaf node.

To add nodes to the graph, simple create a new process and then select as its input sample the output sample of another process in the graph.
 
