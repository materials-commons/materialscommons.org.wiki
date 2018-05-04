In order to use your spreadsheet to create an Experiment description in Materials Commons, there are a few requirements. First off, you will note, in what follows that the spreadsheet is organized, generally, into "one process-run per row" - while there are exceptions to this, described below in the example, we are assuming that data you are collecting describe a setup of the sample, followed by one or more sample "treatment" steps that express the variable conditions being studied, followed a measurement step, the "results" for the experiment. Variations on this basic pattern are easily expressed, for example measurements between additional treatment steps, or multiple (nondestructive) measurements of a sample. In general, however, the "flow" from left to right reflects the temporal flow of a sample through multiple workflow steps. An example workflow might be something like this: take a sample of a particular alloy, heat treated it to temper it, stretch it, and examine it's surface microstructure in an scanning electron microscope.

![Overview of the headers in an example spreadsheet](images/help/etl/ETLExcelHeaders.png)

Column one:
PROJ: Project name
EXP: Experiment name
NAME - (optional) row for user-specified Process name
DESCRIPTION - (optional) 
LABEL - (optional - multiple) a row with user’s personal column header(s)
BEGIN_DATA - denotes first row of data
First Row:
PROC: Process template name - in each cell that starts a process (from left to right)
Optionally (END) at the head of column after the last data column
In the header there must be two rows (second and third row) that describe column type and (for Parameters and Measurements) the value ‘attribute’
Column Types are: SAMPLES, MEAS, PARAM, IGNORE, NOTE
SAMPLES indicates sample name (in Create Samples type of process)
MEAS indicates a sample measurement
PARAM indicates either a setup or process parameter
Attribute: name (unit) - for example: composition.Al (wt%)
(Unit) required for setup parameters that have a unit selection, otherwise optional
PARAM name must match for setup parameter; otherwise the name is treated as a process parameter - see process template for setup parameter names and unit selections
Dotted name (as in example, above) indicates a hierarchical attribute  
Processes with no data are “skipped” - not in experiment workflow
Spreadsheet is "master", experiment data is regenerated each time the spreadsheet is uploaded
Process Template “library” 
All template library:  one excel file with one sheet per process-template
User-generated template excel file allows user to select templates 


