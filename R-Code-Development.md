This page describes the interface for writing a custom study to run on Arachne datanode.

A custom study is contained in a single folder and uploaded to Arachne as a zip file. At a minimum this folder needs to have one R script that Arachne will run. This script is referred to as the entry point and is often called `main.R` or `codeToRun.R` but can have any name you wish. The entrypoint file is specified in the Arachne user interface when the code runs.

The folder you pass in to Arachne will be opened and the entrypoint R script will be executed. Any files you create in that folder will be included as output and can be downloaded after execution. Any output printed to standard out or standard error will be included in a log file in the study output.

Arachne will make several environment variables available to your R session that can be used to connect to the CDM Database. In your R script, make sure you check that the environment variables you require are available and populated (i.e. not the empty string "").


# General requirements for analysis code
1. Analysis code should be written in SQL or R or combination
2. You should have a start file that will contain your starting code. 
3. It’s recommended to use OHDSI templates and project structure as you can observe in https://github.com/ohdsi-studies repository
4. SQL code should be written in OHDSI SQL dialect (OHDSI's generic SQL dialect, very similar to MS T-SQL)




