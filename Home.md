Welcome to the FAEM: Identify missing code for java - wiki!
Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Plea se consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license

# Table of content
* Introduction

* Use cases

* CAST AIP versions compatibility

* Supported DBMS servers

* Configuration instructions

* Operation instructions

* Analysis processing
* Checks to be performed upon analysis
* What results can you expect?

* Known issues

* Limitations and potential enhancements

* Release Notes

# Introduction
Automation Tool for Finding Missing Source files from delivered source code(Java/J2EE Based Application).
This tool provides a list for all missing source file. It manages the following aspects:
Give the details list of all file names those are missing from delivered source code and packaging failing due to that.

In what situation should you use this tool?
Packaging having warnings due to missing source code

# Use cases
This tool provides the following support:

Provide all file lists not present in source delivery folder.

# CAST AIP compatibility
This extension is tested on 8.3.5


# Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

CAST AIP release	CSS	Oracle	Microsoft
All supported releases	Supported		

# Configuration instructions
1. Extension should be downloaded as per standard documentation mentioned here : https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP.
2. Need to complete analysis, and log file should get generated properly.
3. The extension can execute in two ways:
	a. This extension can be execute as part of standard Extension. In this case , apply the extension through managed server and run the analysis. the xsl file will generated after the analysis completed and will be stored under LISA Folder.
	b. This extension can be execute through batch file. In this case, the following steps need tpo follow:
		1b.Need to Pass the KB Name and App Name in the Batch file.(findmissingsource.bat)
		2b. Run findmissingsource.bat from cmd prompt (location should be the same on Extension folder , inside extension as for example: 
			C:\ProgramData\CAST\CAST\Extensions\com.custsoftware.findMissingSource)
		3b. xsl file should generated will be stored under LISA Folder.

# Operation instructions
Source preparation and analysis configuration instructions FP supported license key to be used


# Analysis processing

The tool will work at analysis completion level when log files generated.

Checks to be performed upon analysis
The output will be shown in "execute" tab of CMS in "Reports and Logs" section with a link to open the report directly along with the path information.


# What results can you expect?
One file will be generated :

xsl file get generated which having list of all missing Java file names.


Known issues
none reported. Please report the issues to tooling team

Limitations and potential enhancements
add any if known enhancement

# Versions
Version 1.0.0 Release Notes - Initial Release
Version 1.0.2 - Introduce Batch File
Version 1.0.3 - Implementation of Logic to execute the extension through Standard Extension


# Release Notes
First public version(1.0.0) - - Initial Release
Version 1.0.2 - Introduce Batch File
Version 1.0.3 - Implementation of Logic to execute the extension through Standard Extension
