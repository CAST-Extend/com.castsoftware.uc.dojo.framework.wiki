Welcome to the com.castsoftware.uc.dojo.framework wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [REASTEasy versions compatibility](#compatibility)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
   - [List of quality rules - per technical criteria](#rulespertc)
- [Known issues](#knownissues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#releasenotes)

<a name="introduction"></a>
# Introduction 
This extension adds support for Dojo Toolkit framework.    

<a name="situation"></a>
# In what situation should you install this extension?
When your web application makes usage of Dojo Toolkit Javascript framework. This extension will **analyze the javascript source files** and create Web service objects, that will be linked to REST Operation by the Web Service Linker, allowing end to end transaction identification.


<a name="compatibility"></a>
# RESTEasy versions compatibility

This extension is compatible with following versions of JBoss RESTEasy :

| Dojo version | Date | Supported | Comment                                                                         |
|:------------:|:----:|:---------:|:--------------------------------------------------------------------------------|
| v4.0  | 2018 |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | dojo.xhrGet removed ? |
| v3.0  | 2018 |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | dojo.xhrGet removed ? |
| v2.0  | 2018 |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | dojo.xhrGet removed ? | 
| v1.8.0 to 1.14.0  | 2012 to 2018 |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | dojo.xhrGet deprecated but still used|
| v1.0.0 to 1.7.5  | 2007 to 2013 |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) |           |


<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.2.0 to 8.3.8, and will be also in future versions.

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 & 3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)    | 

<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of an HTML5/Javascript analysis.


* Edit Dashboard Service
* Import Assessment Model

If installed on a fresh triplet, a unique **Import Assessment Model** is sufficient (AIP 8.2.x).        
For AIP 8.3.x, this is no more required.

<a name="operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
none.        

<a name="analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
* This extension will run on the selected Javascript source code, and save web service objects in the Analysis Service.
  * This task writes in the HTML5/Javascript analyzer log file, accessible from CMS GUI, and important to check.            
     
    
Sample AU content:




<a name="expect"></a>
# What results can you expect?

Custom objects will be created in Analysis Service as follow:

<a name="objects"></a>
## List of custom objects

no custom object, but this extension creates resource service objects (belonging to HTML5/Javascript metamodel):      
 

| ID          | icon     | Standard object type               |  Comment              | 
| ------------|:--------:|:-----------------------------------|:----------------------|
| 1020113     | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.dojo.framework/master/CAST_HTML5_GetXMLHttpRequestService.ICO" width="32" height="32">        |HTML5 Get XMLHttpRequest service    | dojo.xhrGet           |
| 1020115     | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.dojo.framework/master/CAST_HTML5_PostXMLHttpRequestService.ICO" width="32" height="32">         |HTML5 Post XMLHttpRequest service   | dojo.xhrPost          |
| 1020114     | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.dojo.framework/master/CAST_HTML5_UpdateXMLHttpRequestService.ICO" width="32" height="32">         |HTML5 Update XMLHttpRequest service | dojo.xhrPut           |
| 1020116     | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.dojo.framework/master/CAST_HTML5_DeleteXMLHttpRequestService.ICO" width="32" height="32">         |HTML5 Delete XMLHttpRequest service | dojo.xhrPost          |

## List of links created
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| calllink        |  Javascript xxx   |  HTML5 CRUD XMLHttpRequest service    |                                         |

<a name="graphical"></a>
## Sample graphical view in Enlighten


New quality rules will be visible in CAST Dashboards.

<a name="rules"></a>
## List of quality rules

no quality rule yet.

| ID          | Quality Rule name                                                                                       | 
| ------------|:--------------------------------------------------------------------------------------------------------|
| XXXXXXX     |                                                               |



<a name="knownissues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements

- Support of annotations    
- Support of Dojo 1.8, 2.0 and above for Ajax call with request.get and request.post.
- Support of dojo.io for other transports (such as hidden IFrames)    
- Support of Templating     

<a name="releasenotes"></a>
# Extension versions Release Notes

## Version 1.0.0
Initial public version.


