Welcome to the FAEM: Identify missing code for java - wiki!
Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Plea se consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [Use cases](#Use)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [How to use Bat File](#Bat)  
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Version](#VR)
- [Release Notes](#RN)

## **Introduction**
Automation Tool for Finding Missing Source files from delivered source code(Java/J2EE Based Application).
This tool provides a list for all missing source file. It manages the following aspects:
Give the details list of all file names those are missing from delivered source code and packaging failing due to that.

In what situation should you use this tool?
Packaging having warnings due to missing source code

<a name="use"></a>
## Use cases
This tool provides the following support:

Provide all file lists not present in source delivery folder.
<a name="AIPcompatibility"></a>
## CAST AIP compatibility
This extension is tested on 8.3.5

<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   


CAST AIP release	CSS	Oracle	Microsoft
All supported releases	Supported		
<a name="Configuration"></a>
## Configuration instructions
1. Extension should be downloaded as per standard documentation mentioned here : https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP.
2. Need to complete analysis, and log file should get generated properly.
3. This extension can be execute as part of standard Extension. In this case , apply the extension through 
               managed server and run the analysis. the xsl file will generated after the analysis completed and will be 
               stored under LISA Folder.
      
<a name="Bat"></a>
## How to use Bat File
Points to check before using bat tool.
1. Bat tool will be available in the same extension which has been downloaded from the CASTEXTEND/Extension Downloader with the name of "com.custsoftware.findMissingSource".
2. Need to Pass the KB Name and App Name in the Batch file.(findmissingsource.bat) 
3. Right click and open in notepad++.
4. Provide the required details and then Run findmissingsource.bat from cmd prompt
5. xsl file should generated will be stored under LISA Folder.
<a name="Operation"></a>
## Operation instructions
Source preparation and analysis configuration instructions FP supported license key to be used

<a name="Analysis"></a>
### Analysis processing
The tool will work at analysis completion level when log files generated.

<a name="Checks"></a>
###  Checks to be performed upon analysis
The output will be shown in "execute" tab of CMS in "Reports and Logs" section with a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?
One file will be generated :

xsl file get generated which having list of all missing Java file names.

<a name="KnownIssues"></a>
## Known issues
* none reported. Please report the issues to tooling team
<a name="Limitations"></a>
## Limitations and potential enhancements
add any if known enhancement
<a name="VR"></a>
## Versions
1. Version 1.0.0 Release Notes - Initial Release
1. Version 1.0.2 - Introduce Batch File
1. Version 1.0.3 - Implementation of Logic to execute the extension through Standard Extension

<a name="RN"></a>
## Release Notes
First public version