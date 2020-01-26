Welcome to the com.castsoftware.labs.apache.hbase wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides 1 blackbox file defining NoSQL methods as target for **Avoid NoSQL injection** for flaw searche performed by the Security Analyzer since AIP 8.3.15.     

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application uses Apache HBase API to store or request unstructured or semi-structured data.          

How can one notice such a configuration is required ?       
Looking at the Maven dependencies, or looking at Security Analyzer's log for methods having no implementation nor definition.        

List of supported libraries and classes (partial support) for the last release :    

| Library name             | namespace or class               | promoted in AIP since V. |
| -------------------------|:-------------------------------- |:------------------------ |
| Apache HBAse             | methods of class org.apache.hadoop.hbase.client.Get    | not yet |
| Apache HBAse             | methods of class org.apache.hadoop.hbase.client.Delete | not yet |
| Apache HBAse             | methods of class org.apache.hadoop.hbase.client.Put    | not yet |
| Apache HBAse             | methods of class org.apache.hadoop.hbase.client.Scan   | not yet |

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.15** and above, and will be also in future versions.

| CAST AIP Release        | has previously worked          | in version of extension           |
|:------------------------|:------------------------------:|:---------------------------------:|
| 8.3.x, x>=15 | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | 2.1.0 | 



<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox file named **`Apache_HBase_NoSql.blackbox_2.1.0`** (version will vary) have been loaded correctly as follow:              

2019-12-10 23:33:08,924 [1] INFO  Load blackbox files in active extension folders     
2019-12-10 23:33:08,925 [1] INFO  Adding blackbox  
 C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.labs.apache.hbase.2.1.0\configuration\blackboxes\JEE_Apache_HBase_NoSql.blackbox.xml     
2019-12-10 23:33:08,926 [1] INFO  Validating Apache_HBase_NoSql.blackbox_2.1.0     
2019-12-10 23:33:08,930 [1] INFO  Adding blackbox   

...    TO BE UPDATED     


2) Check that the search **Process flaw 21 of 23: NoSQL injection** has couple of entrypoints (the number of calls to target methods). This is the number of flaw searches.     
**`Tested= 0 entrypoints, Found= 0 flaws`**     would be the sign that either the application does not use Apache HBase API directly, or that the blackbox did not apply correctly.


<a name="expect"></a>
# What results can you expect?

Flaw search for QR "NoSQL injection" will be enabled for JEE applications using Apache HBase.         
    

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- perform deeper study of the API and try to detect more methods        


## Release Notes

## Version 2.1.0 Release Notes
* Initial publication     
* Defines 4 target methods for NoSQL injection  




