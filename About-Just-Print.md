## About Just Print

This project was created as part of the health informatics interventions by Baobab Health Trust in Malawi. The Just print tool was written to help with direct printing from a Firefox browser to a label printer without prompting the user. 

#Requirements
The Just Print tool requires the following to work:

1. Netcat Server 
2. Ruby installation
3. Firefox
4. A persistent printer connection (The tool assumes that the path to the printer will be the same each time. In a unix system, this is achieved using udev rules).

## How It Works

The Just Print tool works by associating the label file type that is downloaded in Firefox with a print program which issues the instruction to print to the label printer through a Netcat server.

The installation of the Just Print contains the following important files:

1. netcat_server.sh : This file contains instructions to open a port associated with the label printer. This acts as a print server listing for prompts to print labels.
  
2. print.rb : This file contains instructions that issue a message to the netcat print server to print a particular label file. 

3. mimeTypes.rdf : This is a Firefox configuration file. It contains details that associate files with the ".lbl" extension with the print.rb file that issues the command to print.

4. rc.local : This is a unix configuration file. This file contains an instruction to start the netcat print server on system start up.

## Basic Debugging 

**Problem** :  Download dialog box appeared in firefox.

**Possible Causes** 

1. The mimeTypes.rdf is not part of the firefox profile being used. 

**Solution** : Copy the mimeTypes.rdf file to the Firefox profile folder (.mozilla/firefox/[profile-folder-name])

**Problem** :  File silently downloaded but did not print.

**Possible Causes** 

1. Netcat print server is not running. 

**Solution** : Check if nohup.out files exists. If it doesn't, the netcat print server is not running. If it exists, use the log to debug.

2. Print.rb file is not executable. 

**Solution** : Check file permissions for print.rb and ensure that you have ruby correctly installed. If the file is executable, you should be able to find a print_log file in the /tmp folder.
 
 
