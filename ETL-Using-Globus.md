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

Now that you have a Globus Connect Endpoint setup and some portion of it is sharable, the next task is to create a shared endpoint

## Use your endpoint to build an Experiment with files