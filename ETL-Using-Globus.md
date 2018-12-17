NOTE: this page is awaiting an update! It is current based on an old user interface and an old method of using globus. It is no longer relevant to  the user interface of the current release.

In general, and especially, to upload a process a large spreadsheet or any spreadsheet with attached data, you will be using Globus in connection with Materials Commons Excel-file ETL.

This section contains:
* a general description of installing and setting up Globus for the uninitiated (mostly links to well documented processes on the Globus site)
* a description, of how to set up a shared Globus **endpoint** for Excel ETL in conjunction with the Materials Commons web interface, and
* a description of how to use that endpoint to create an experiment and upload data for that experiment using the Excel file spreadsheet format described in the [[previous section|Excel Spreadsheet Preparation]].

The overall flow is this: (1) once you have set up a Globus Personal Endpoint, you can (2) create a shared endpoint, shared with the Materials Commons upload client, and (3) instruct Materials Commons, through the web interface, to create a new Experiment description from the workflow in an Excel spreadsheet file on that shared endpoint, which (in turn) will upload data files from that same endpoint.

## Links for installing a Globus Personal Endpoint

The details of setting up a globus endpoint are best left to the experts. In this case, I recommend reading and following the instructions on the Globus site:
* First, if you do not already have a Globus account set up or obtain a Globus account - https://auth.globus.org/p/login -- and login
* Second, if you do not already have one create a Globus personal connect endpoint - https://www.globus.org/app/endpoints/create-gcp -- and additional details...
  * Mac OsX - https://docs.globus.org/how-to/globus-connect-personal-mac/
  * Windows - https://docs.globus.org/how-to/globus-connect-personal-windows/
  * Linux - https://docs.globus.org/how-to/globus-connect-personal-linux/
* Third, make sure that your Globus Personal Connect endpoint has the correct access configuration. For Mac OsX and Windows, see the section entitled "Configuration" in the set instructions above. For Linux: see this note - https://docs.globus.org/faq/globus-connect-endpoints/#how_do_i_configure_accessible_directories_on_globus_connect_personal_for_linux

Please note, in the third step above, that by default your Globus Connect Endpoint will show only your home directory and **it will not be sharable**. This is likely not what you want. If you have no idea how you might want to configure your directories for Globus, then we recommend setting up a special directory, either in your home directory or in some other convenient location on a disk on your machine. Permit it and remove you home directory. Give it a meaningful name you can remember like: globusTransferBase, and make it, or a subdirectory within it sharable. You will need a sharable directory to create a shared endpoint (see the next sub-section).

This is very similar to what your Globus Connect Personal Endpoint will look like when you first log in.

![Screenshot of Globus Connect Personal Endpoint web interface](images/help/etl/GlobusPersonalEndpoint.png)

## Sharing a Shared Endpoint with Materials Commons

Now that you have a Globus Connect Endpoint setup and some portion of it is sharable, the next task is to create a shared endpoint. In the left side of the Globus web interface for "Transfer Files" click at the location (see above) that says "Start here..." - This will open a panel of endpoint names; click on "Administered by Me" and in that list click on the one that you just set up. If you are in doubt, you can see more details by clicking on the "Endpoints" option in the menu (on the right) just below the blue header bar. This will bring up an additional display of endpoints. Again, click on the "Administered by Me" option, and you will see an endpoint that is labeled "Globus Connect Personal". This will correspond to the directory that you set of as the default when you did the configuration.

On you desktop, in this directory, make sure that there is a subdirectory that contains both the spreadsheet that you wish to use and the data directory containing the files that you want to upload. In this example, I will use a directory called **/~/Dropbox/ForGlobus/Test/** - as shown here:

![Screenshot of Globus Web UI, showing content of test folder](images/help/etl/GlobusDropbox.png)

For the sake of exposition, note the Excel file workflow.xlsx, and the folder data. Files describe in the excel file are in the data folder. We will make a shared folder of this location, as follows:
1. Click on share. A new display comes up (first screenshot, below)...
   * The host endpoint will be the name of your original endpoint "WeymouthDesktopDropbox" in this case
   * The Host Path is the path with respect to host endpoint, e.g., "/~/Dropbox/ForGlobus/Demo/"
   * Add a Share Display Name, we will use: Share For Upload Demo
   * Description and keywords are optional, not filled in here
   * Click "Create Share"
2. In the Sharing tab of this new endpoint (displayed after the above)
   * We will be sharing our share endpoint with **MaterialsCommonsTest-ConfClient**; a special user that represents the actions of the Materials Commons Web interface.
   * Create a Share entry by starting copying and pasting MaterialsCommonsTest-ConfClient in the Identity/E-mail slot (towards the bottom) - hit the search button
   * you should see **d8eba3ad-fdd9-468d-95a1-d5c4ff91de3f@clients.auth.globus.org** as the match for that search
   * select that user
   * Uncheck the Send Email box
   * Leave the Permissions at read-only
   * Click "Add Permission" (see the second screenshot, below)
   * If you make a mistake you can delete the share entry and redo it

Screenshots of setting up shared endpoint, first we define the endpoint, (1) above

![A screenshot showing the results of defining the shared endpoint](images/help/etl/DefineShareEndpoint.png)

Then we create a share of the endpoint with **d8eba3ad-fdd9-468d-95a1-d5c4ff91de3f@clients.auth.globus.org**, (2) above

![A screenshot showing the results of sharing the endpoint](images/help/etl/ResultsOfShare.png)

At this point, we have a shared endpoint that holds our Excel file with the spreadsheet, **workflow.xlsx** and the data directory with the files and directories referenced in that spreadsheet. We are ready to use the upload interface to define a new experiment with this workflow and data.

## Use your endpoint to build an Experiment with files

To create the experiment and upload the files, we first need a way to identify the endpoint to materials commons. With that, and the location of the excel file and data folder within the endpoint, we can initiate the upload.

We start by getting the identity of shared endpoint. Returning to your Globus Personal endpoint, bring up the web interface and click on the "Endpoints" tab (on the left side, under under the blue header bar). Click on "sharable by me" and find the endpoint that you created for sharing, in this demo case that is the endpoint **Share For Upload Demo". Click on it. And you will see an "Overview" panel, scroll down until you see the UUID entry for the endpoint and copy that entry (note the "copy" button). In our demo case, this is 6a0b54a6-5302-11e8-9060-0a6d4e044368. This is the id of the endpoint.

Next go to the materials commons site and log in. Find the project in which you wish to create the experiment. (In our demo case, here, we will start a new project: Demo Project). Open the project:

![Screenshot of the new project](images/help/etl/OpenDemoProject.png)

Click on the button "New Experiment from Excel File ETL", and make sure that the "USING GLOBUS" tab is selected:

![Screenshot of using globus panel](images/help/etl/UsingGlobusInputPanel.png)

Click on the "Start Upload" button. After a short verification step, you will either see an error panel (which you can dismiss to correct the problems)...

![Screenshot of upload error panel](images/help/etl/GlobusErrorPanel.png)

Or the "New Experiment..." button will have changed to "Check Status of excel File ETL" and clicking on that button will yield a status panel like the following, which shows that the upload is still in progress:

![Screenshot in-progress status panel](images/help/etl/InProgressStatusPanel.png)

Eventually, when the upload is finished the status panel will say so. The View Experiment action **does not work** (this is a known bug), hence the note that one must click "Sync" to see the results...

![Screenshot finished status panel](images/help/etl/FinishedStatusPanel.png)

So, click "Sync" to see the updated experiment list...

![Screenshot of updated experiment list](images/help/etl/UpdatedExperimentList.png)

And click on the experiment in that list to see the workflow built from the Excel file

![Screenshot of final demo experiment workflow](images/help/etl/FinalDemoExperiment.png)
