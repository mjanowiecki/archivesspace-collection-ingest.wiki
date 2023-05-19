Some of the fields in ArchivesSpace objects only accept values from controlled lists. In the staff interface of ArchivesSpace, these controlled lists are found at System -> Controlled Value lists. 

In order to reduce typos and errors in our objects, our scripts verify many of these values against the export of these lists (available by clicking Download CSV on the Controlled Value list page). Therefore, in order to run these scripts you must have this CSV (which we renamed enumerations.csv) from your repository in the directory where you are running your scripts. 

If your controlled lists are updated in ArchivesSpace, simply replace the CSV with a newer export and rename it as enumerations.csv. You do not have to make any changes to the CSV data itself.