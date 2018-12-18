In the case that you wish to build an experiment description without upload files you can use the Drag and Drop upload potion of the Web User Interface. 

Go to the materials commons site and log in. Find or create the project in which you wish to create the experiment. (In our demo case, here, we will start a new project: Demo Project). Open the project:

![Screenshot of the new project](images/help/etl/OpenDemoProject.png)

Click on the button "New Experiment from Excel File ETL", and make sure that the "DRAG AND DROP" tab is selected (note the reminder: this is the case that files will not be uploaded, even if they are specified in the spreadsheet).

![Screenshot of using drag and drop panel](images/help/etl/UsingDragAndDropInputPanel.png)

Fill in the Experiment name (required) and description if you wish (optional), then drag and drop the excel file into the drop area on the user interface. Or, if you wish, you can click in the box and use the system file dialog to open the Excel file.

![Screenshot of completed drag and drop panel](images/help/etl/CompletedDragAndDropInputPanel.png)

Click "UPLOAD" and wait. Note, at the time of writing out this documentation the upload using Drag and Drop is synchronous, that is there is no intermediate status, and you will see the "Loading..." message throughout the upload. If the upload takes too long, it will time out, and you will have to switch to [[using a preloaded spreadsheet|ELT-New-Experiment]] for upload. If the upload is successful, you will see the following ETL - Message pop-up:

![Screenshot of drag and drop success message](images/help/etl/SuccessDragAndDropInputPanel.png)

Click the "DISMISS" button and then click the Sync button in the left-side panel to see the new experiment in the list of experiments.

![Screenshot of new experiment in list](images/help/etl/ExperimentFromDragAndDropInput.png)