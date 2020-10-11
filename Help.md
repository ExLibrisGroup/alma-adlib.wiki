## Table of Contents
- [Introduction](#introduction)
- [Configuration](#configuration)
  * [Server](#server)
  * [Mapping](#mapping)
- [Creating Adlib Records](#creating-adlib-records)
  * [Selecting PO Lines](#selecting-po-lines)
  * [Confirming](#confirming)
  * [Results](#results)
- [Getting Help](#getting-help)

## Introduction
The Alma-Adlib Connector app allows users to create records in the [Axiell Adlib](https://www.axiell.com/solutions/product/adlib/) system based on an Alma PO Line and the accompanying bibliographic record and invoice.

## Configuration
Before it can be used for the first time, the app must be configured by a user with the Alma General Administrator role. To access the configuration screen, click the 3 dots and then select the config icon:

![Config Button](images/adlib-config-button.png)

To save the configuration, click the *Save* button.

### Server
The details of the Adlib server with which the app will communicate, including the following fields:
* _API Server URL_: The URL of the Adlib webservice, including the host and path.
* _Database name_: The name of the Adlib database
* _Authentication details_: Username and password to authenticate with the API. The values will not be displayed- to change the saved value, enter a new username and password and save the configuration.

![Config Server](images/adlib-config-server.png)

### Mapping
The details of the mapping from Alma to the fields in Adlib, including the following fields:
* _Mitchell Number_: A regular expression to determine which PO line note to use for the Adlib Mitchell Number (specific to the State Library of New South Wales)

![Config Mapping](images/adlib-config-mapping.png)

## Creating Adlib Records
To create Adlib records with the app, start by navigating to a list of PO lines.

### Selecting PO Lines
The app will display a list of PO lines that are displayed in Alma. Select the PO Line(es) for which you are interested in creating records in Adlib. You can page through results in Alma and the app will remember your selections. 

When you are ready, click the *Process* button.

![Select PO Line](images/adlib-select-po-line.png)

### Confirming 
The app collects the relevant details from Alma and will display a confirmation message with the titles of the records which are ready to be sent to Adlib. In the *Details* section you can view the data collected. When you are ready to send the data to Adlib, click the *Create* button.

![Review Record](images/adlib-review-record.png)

### Results
After the app communicates with the Adlib server, the results will be displayed. If the objects where successfully created in Adlib, the Adlib ID (priref) number will be displayed. 

![Success](images/adlib-success.png)

![Error](images/adlib-error.png)

## Getting Help
If you need help with this app, you can open an [issue in Github](https://github.com/ExLibrisGroup/alma-adlib/issues).