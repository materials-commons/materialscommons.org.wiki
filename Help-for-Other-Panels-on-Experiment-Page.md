# Experiment Page

When you create a new experiment you are brought to the experiment page, details panel:

![Experiment page landing view](images/help/experiments/ExperimentLandingPage.png)

Before covering the [[Detail Panel|Help-for-Experiment-Pages#detail-panel]], seen here, lets look at the other parts of the page. The two control-and-status bars at the top of the page, are project-related and were discussed in detail on the [[Project Summary Page|Help for Project Summary Page]]. The only new control bar is the one on the side:

<span style="float:left;margin:0 10px 10px 0" markdown="1">
![The Experiment Control Panel](images/help/experiments/ExperimentControlPanel.png)
</span>

These controls each select the indicated panel (discussed below): [[Details|Help-for-Experiment-Pages#detail-panel]], [[Tasks|Help-for-Experiment-Pages#tasks-panel]], [[Notes|Help-for-Experiment-Pages#notes-panel]], [[Datasets|Help-for-Experiment-Pages#datasets-panel]], [[Samples|Help-for-Experiment-Pages#samples-panel]], [[Files|Help-for-Experiment-Pages#files-panel]], and [[Workflow|Help-for-Experiment-Pages#workflow-panel]]. Click on the control button to see the panel. We will talk about the panels in order, starting with the Detail panel, in the next section.

A general comment about saving changes in the UI for this site: if you do not see a save or enter button, then the changes are saved automatically as you type. So, in general, type or click the checkbox or radio button and the changes are saved as indicated by the UI.

## Detail Panel

At this panel, shown [[above|Help-for-Experiment-Pages]], you can set the details of the experiment: state, title, and description. You can also add one or more pieces of additional metadata: goal(s), collaborator(s), funding source(s), working paper(s), publication(s) and citation(s). And, finally, in addition, you can annotate the experiment with Notes using the Note edit panel. All of the fields, except the experiment-state radio buttons are standard text-input forms. The experiment-data "buttons" (for example '+ ADD GOAL') will add the form for the indicated item, and you simple type the information. The backing data is updated as you type - there is no need to take any additional action (there is no "Enter" or "Submit" button, it is not needed).

The experiment state radio button, where it says Active Completed and On Hold, sets the state of the experiment. This setting determines which list the experiment appears in on the project's [[Project Summary Page|Help for Project Summary Page]].

## Tasks Panel

![Tasks Panel image](images/help/experiments/ExperimentTasksPanel.png)

In this panel, you can define experiment tasks to annotate tasks performed, and track tasks needed. Actions that are not directly part of a [[Workflow|Help-for-Experiment-Pages#workflow-panel]], but (never the less) need to be articulated are candidates for these annotations. Each task has a title and notes. A task can also also have an associated template; and there are several task attributes that effect how tasks are show and filtered for selection in viewing. You see the title by typing in the space where "Untitled Task..." appears. There is no need to save what you type, it is automatically saved as you type. For the notes associated with the task, you just type in the notes space; anything typed in the notes space is also automatically saved. 

Create a new task by clicking the Add Task button. Delete a task by clicking the red X in the task 'card' in the task list.

A task can be flagged (the flag icon), marked for notice (the star icon), or marked as done (the checkbox). The 'hamber' icon on the left end of the task card supports re-ordering of the tasks; click-hold on the icon and drag the task card to it's new position in the list, releasing the mouse to 'drop' the card in place.

Tasks that are flagged, starred, or marked done can be used to filter which tasks are viewed. By default the tasks viewed in the list are all those marked as not done. By default tasks marked as done are not show in the list. 

The task list can be filtered by clicking the icons in the 'Filter By: ' icons in the task-list banner. Clicking the star icon, means that the filter will be on showing the tasks that have been starred. Clicking the flag icon shows the tasks that have been flagged. If both start and flag are clicked the the list shows cards with either a flag, a star, or both. Clicking the checkbox icon shows the (normally hidden) tasks that have been checked as done, while hiding the (normally visible) undone tasks. The start and flag filters will filter either the done or the un-done list.

Clicking the Quick Note button will pop up a note entry panel, through which you can create an experiment note which is added to the [[Notes|Help-for-Experiment-Pages#notes-panel]] Panel, described below.

## Notes Panel

![Notes Panel image](images/help/experiments/ExperimentNotesPanel.png)

In the Notes Panel, you enter documenting notes for the experiment. These are free-form, formatted notes. Each note is editable in a flexible editor panel. When you create a new note (with the Add Note button) it will be added to the end of the list. Notes can be reordered by click-drag-drop within the list.

The Quick Tasks button, pops up a add task panel to add a task to the [[Tasks|Help-for-Experiment-Pages#tasks-panel]] Panel, as above.

Currently there is no way to delete a note.

## Datasets Panel

![Datasets Panel image](images/help/experiments/ExperimentDatasetsPanel1.png)

This panel allows you to create a dataset for publication. A dataset is intended to embody the parts of the experiment and it's accompanying data and documentation that are of interest in the context of publication (or pre-publication) for public viewing. A published dataset is made part of the Materials Commons public data site. 

A dataset is a collection of parts of the experiment, and it can include processes (see workflow, below), samples, and files. But it can be limit to only part of the experiment, allowing you to select the processes, samples, and files that are included. By default when you select a process for addition to the dataset all the files, samples, and other processes associated with the that (selected) process are also included. Individual process, files and samples can then be deleted from the dataset.

The process of creating a dataset will be documented soon...

## Samples Panel

![Samples Panel image](images/help/experiments/ExperimentSamplesPanel1.png)

This panel list all the samples associated with the experiment. You can click on any sample in the list to see the timeline of the processes that have affected the sample. 

## Files Panel

![Files Panel image](images/help/experiments/ExperimentFilesPanel1.png)

This panel lists all the files associated with experiment. Click on any file's link in the table to see the details associated with the file. The file is also rendered in a thumbnail image if it is at all visualizable.

## Workflow Panel

![Workflow Panel image](images/help/experiments/ExperimentWorkflowPanel1.png)

This panel supports the creation, review, editing, and manipulation of workflows: action or measurement process diagrams showing the transformation or measurement of sample during the experiment. The detail of setting up and using a workflow are covered in a [[separate page|Help-with-Workflow-Setup]].
