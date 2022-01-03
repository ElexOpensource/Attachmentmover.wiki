
**Technical Design Document** 


<BR>

**Attachment Mover**

Integration Solutions for moving documents from LocalDrive to MS Dynamics 365 

<BR>

#Contents
**[Documentation](#_Toc91640459)**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Document Version](#_Toc91640460)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Document Purpose](#_Toc91640461)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Document Scope](#_Toc91640462)

**[Requirement summary](#_Toc91640463)**


**[Technical Environment](#_Toc91640465)**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.	Components Used for Approach1: Azure to Dynamics 365](#_Toc91640466)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.	Components Used for Approach2: Staging Entity in Dynamics CE to Dynamics 365](#_Toc91640467)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.	Components Used for Approach3: SharePoint to Dynamics 365](#_Toc91640468)

**[Technical Architecture](#_Toc91640469)**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.	Approach1: Azure to Dynamics 365](#_Toc91640470)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.	Approach2: Staging Entity in Dynamics CE to Dynamics 365](#_Toc91640471)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.	Approach3: SharePoint to Dynamics 365](#_Toc91640472)

**[Technical Flow](#_Toc91640473)**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.	Documents and JSON Metadata file](#_Toc91640474)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.	Approach 1: Moving Files from Azure to Dynamics 365](#_Toc91640475)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.	Approach 2: Moving Files from Staging Entity in Dynamics CE to Dynamics 365](#_Toc91640476)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.	Approach 3: Moving Files from SharePoint to Dynamics 365](#_Toc91640477)


<BR><BR><BR>

# Documentation

## Document Version

Document Preparation

|**Date**|**Version**|**Name**|**Role**|**Comments**|
| :-: | :-: | :-: | :-: | :-: |
|21.12.2021|0.1|Sowmya|Developer|Initial draft version – approach1|
|21.12.2021|0.2|Saleha|Developer|Initial draft version– approach2|
|27.12.2021|0.3|T K Sabapathy|Developer|Initial draft version– Merged|

Document Review

|**Date**|**Version**|**Name**|**Role**|**Comments**|
| :-: | :-: | :-: | :-: | :-: |
|27-12-2021|0.1|Surya.NV|    ||
||||||

Document Approval

|**Date**|**Version**|**Name**|**Role**|**Comments**|
| :-: | :-: | :-: | :-: | :-: |
|27-12-2021|0.1|Appusamy.S|||
||||||

<BR>

## Document Purpose
MS Dynamics 365 is a CRM application provided by Microsoft which has comprehensive suite of services enabling all in one solutions as **Integrated Solution**. 

**AttachmentMover** is a solution developed to implement the flow of moving documents from LocalDrive to Dynamics 365 using various integration connectors.

The purpose of this document is to detail the technical things involved in the Integration of automating the flow of moving documents from LocalDrive to Dynamics 365 using various integration connectors

<BR>

## Document Scope
The implementation of automating the flow of moving documents from LocalDrive to Dynamics 365 could be done by various integration approaches. 

This document is scoped to cover the below integration approaches only:

|**#**|**Integration Approach**|**Flow at high level**|
| :-: | :-: | :-: |
|1|Azure Blobs|LocalDrive >> Azure Storage Container >> Dynamics 365|
|2|Dynamics Entity|LocalDrive >> Dynamics Staging Entity >> Dynamics 365|
|3|SharePoint|LocalDrive >> SharePoint Docs Library >> Dynamics 365|
#
# Requirement summary:
Automating the flow of moving documents from LocalDrive to Dynamics 365 could be as below:
<ol>
<li> There could be a bunch of documents in a specific LocalDrive
<li> The metadata of those documents are available in JSON format in the same drive location
<ol type="a">
   <li>The metadata should have the detail of which document needs to be attached to which entity and its’ record (GUID) in Dynamics
   </ol>
<li> These documents and JSON metadata files could be archived and processed by integrating with any Microsoft cloud based services like Azure, SharePoint, OneDrive, etc.,
<li> A console application could be moving these documents and JSON metadata files from LocalDrive to Document Container of appropriate integrated services.
<li> A Power Automate App could be retrieving these documents and JSON metadata files from Document Container of appropriate integrated services and processing it to attach with the appropriate Dynamics CRM record by identifying through entityName and entityGUID mentioned in metadata
</ol>

<BR><BR><BR>

# Technical 
## Technical Environment

### 1.) Components Used for Approach1: Azure to Dynamics 365

<p>
<ol>
<li> Console Application (.Net Framework 4.7.2)
<li> Power Automate Flows 
<li> Dynamics 365 Customer Engagement 
<li> Connection Reference
     <ol type="a">
     <li>MS Dynamics 365  (Microsoft Dataverse) – Entities 
     <li>Azure Subscription 
     <ol type="a">
     <li>Resource Group
     <li>Storage Account 
     <li>Container
     </ol>
     </ol>
</p>

### 2.) Components Used for Approach2: Staging Entity in Dynamics CE to Dynamics 365

<p>
<ol>
<li> Console Application (.Net Framework 4.7.2)
<li> Model-Driven App
<li> Power Automate Flows 
<li> Dynamics365 CE
<ol type="a">
<li>Connection reference as Microsoft Dataverse.
</ol>
</ol>
</p>

### 3.) Components Used for Approach3: SharePoint to Dynamics 365

<p>
<ol>
<li> Console Application (.Net Framework 4.7.2)
<li> Power Automate Flows 
<li> Dynamics 365 
<li> Connection Reference
    <ol type="a">
    <li> MS Dynamics 365  (Microsoft Dataverse) – Entities 
    <li> SharePoint 
          <ol type="a">
            <li> SharePoint SiteURL
            <li> Document Library
          </ol>
    </ol>
</ol>
</p>

<BR>

## Technical Architecture

### 1.) Approach1: Azure to Dynamics 365
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.001.jpeg](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.001-2ddf97d6-9914-4cc1-8f05-de1635fc7ba6.jpeg)</center>

### 2.) Approach2: Staging Entity in Dynamics CE to Dynamics 365
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.002.jpeg](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.002-eadf9ca0-afba-4f13-81cd-1418471537e5.jpeg)</center>

### 3.) Approach3: SharePoint to Dynamics 365
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.003.jpeg](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.003-c1675dd9-ecd2-4d1b-82aa-d2726ea8c165.jpeg)</center>

<BR>

## Technical Flow
### 1.) Documents and JSON Metadata file
<p>
The bunch of documents and JSON metadata files will be available in a specific LocalDrive. The JSON metadata file holds metadata for multiple documents and its format is detailed below:

**JSON Metadata File:**

<ol type="a">
<li> FileName – Document name which is moved to SharePoint and Dynamics 
<li> EntityName – Entity to which the document should get attached
<li> Guid – Based on Guid, the document will be attached to the notes (annotation)
<li> FileFieldName – Given the field name of an entity 
<li> IsAnnotaion – True/False,
<ol type="i">
   <li> If True, then the document will be attached to notes(annotation) based on the record Guid of an entity 
   <li> If False, the FileFieldName key in the JSON will be given with the field name of an entity to pass the document
</ol>
</ol>
</p>

**JSON Metadata File Format**
` `<center>![json.JPG](/.attachments/json-e9cb07fd-aa0a-4f10-98e6-096aee2aea70.JPG)/center>

<BR>


### 2.) Approach 1: Moving Files from Azure to Dynamics 365
**Console Application** 

SDK’s Used for Azure

1. Azure.Storage.Blobs
1. Azure.Storage.Common

Used Console Application to move Local Drive Files to Azure Storage Container

Connections for Azure will be configured in App.config with the Connection String from access keys, Container Name from the Azure Storage Account, and local drive path to move files to Azure

**Note**: Files should contain only 1 JSON in Azure 

Consider JSON file from all the files to deserialize the metadata to update azure storage account with Logical name and Guid 

Using File Stream, files are pushed from local drive path to Azure Storage Container if files are not existing 

**Navigating to Azure Storage Account and Container** 

Once after logging in to the azure account, go to azure services and click on Storage accounts 
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.005.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.005-e010c213-c612-4ac2-a153-1d2f66677cef.png)</center>


It will be navigated to storage accounts and here the storage account name of ours is “azurefunstoraged365”
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.006.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.006-446430aa-f4e6-4f04-8961-b7fc5c9112e8.png)</center>


On click of the storage account, we should click on containers to choose our container name and where all the files moved from local drive will be shown there
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.007.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.007-1f5ef28d-bc6d-48e9-8182-4de70f470aa1.png)</center>

Under containers, the container name of ours if “files” and initially the container is empty 
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.008.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.008-b17b7825-57af-4bf7-b8c7-34095517a914.png)</center>
`	

**Application Working** 

1. Once the Console application is started, it will give us options to choose the approach 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  1 AzureBlob 2 Staging Entity 3 Sharepoint 
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.009.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.009-ddc12d1e-f92a-455f-a895-1d25ee4131d5.png)</center>


2. Here we will choose approach 1 by typing 1 and will ask whether to continue to movie files from local drive to azure or no 

We should either type ‘y’ or ‘N’

If we type ‘N’, then 
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.010.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.010-7e62a0a8-d9be-472d-bb5c-efa3d2d78458.png)</center>

If we type ‘y’, then 

Command prompt will be closed and the files will be uploaded to the azure container and will add to the logs by mentioning the filenames which are added 
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.011.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.011-552ec747-aa33-4953-984c-24ec875c21be.png)</center>


Log File contains
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.012.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.012-24d08d4b-e78d-457c-8d71-ad537dfa06cf.png)</center>


If we try to upload files again, then the log looks like 
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.013.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.013-de8362b3-8f03-4d31-9b86-fe77dfa8ae27.png)</center>


**Power Automate Flows** 

Automation - Cloud Flow - Instant Flow which we are triggering manually 	

**Flow Name:** Moving Files from Azure to Dynamics

Used to Move files from Azure to Dynamics based on JSON File Metadata to the records based on Guid of an entity with a document under Notes (Annotation) entity.

Connections for Azure and Dynamics365 will be given in the Connection References by passing as 
<ol>
<li> Azure Connection Reference 
   <ol type="a">
   <li> Storage Name 
   <li> Access Key 
   </ol>
<li> Dynamics Connection Reference 
   <ol type="a">
   <li> User Name 
   <li> Password 	
   </ol>
<li> Environment Variables with default values 
   <ol type="a">
   <li> Storage Name
   <li> Container Name
   </ol>
</ol>
As per the application, the Storage Name is “azurefunstoraged365” and container name is “files”

![A1.png](/.attachments/A1-720ab94e-0af5-42b1-bd29-9ed4134d944f.png)

<BR>

### 3.) Approach 2: Moving Files from Staging Entity in Dynamics CE to Dynamics 365
**Console Application**:

Used Console Application to move the files from local storage to the staging entity in CE.

**Connection Details** : 

Connections for Dynamics365 is configured with AUTH Type(OAuth is used to connect with Dynamics365), Username, Password, URL (Dynamics365 environment),app Id, redirect URI, Security Protocol as TLS12 for Secure connection in App.config.

**To Register Application in Azure Active Directory (app Id):** 

1. Go to admin centre in Dynamics365 office. 

1. Click on Azure Active Directory.
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.040.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.040-8dbec208-0606-4220-8759-3e4d925e9a5f.png)</center>

1. Select App registrations 
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.041.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.041-a69f590a-2487-4660-b1f6-e0900f669822.png)</center>

1. This is how you can register an application , enter the name of the application and click on register button as shown below :
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.042.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.042-e1224295-9520-46a5-8299-c8811440bb14.png)</center>


1. Request API permissions to Dynamics 365
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.043.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.043-b506bc80-d4db-4558-a907-ff05033f348c.png)</center>

1. Add permissions and grant admin consent 
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.044.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.044-9c16f7df-2d9e-49ae-91dd-8520f6fb4a74.png)</center>


1. Go to Manifest file and set the allowPublicClient to true.           
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.045.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.045-12fe4894-2355-46dd-be69-68661659c79c.png)</center>


1. Here we already created AttachmentMoverD365 app
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.046.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.046-a736ce02-9ed1-4131-a993-a703d0de4030.png)</center>


1. Once registered you will have the generated Application( Client) ID which will be used in console application. 
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.047.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.047-688c3f0d-594d-406a-b9bb-ef7de4240e66.png)</center>


SDKs used:

Microsoft.Xrm.Sdk

Microsoft.Xrm.Tooling.Connector

System.Net

**Power Automate Flows - Instant flow:**

**Name of the Flow**: Moving Files from Staging Entity to Records

**Note**: Staging Entity has the following fields - Entity Name, Record Guid, File Name, Field Name, Is annotation

On the trigger of power automate flow, the notes will be retrieved from each record and based on annotation value. If true, the notes are moved to respective record guid in an entity and if false then the content of the file is moved to the file field given in json.


**Diagrammatic View of the Flow:**
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.048.jpeg](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.048-567c929c-a5d7-434a-b3bc-765954fbf140.jpeg)</center>


**Connections for Dynamics365 will be given in the Connection References as mentioned below**:

Dynamics Connection Reference (Microsoft Data verse)
<ol type="a">
<li> Username
<li> Password
</ol>

<BR>

### 4.) Approach 3: Moving Files from SharePoint to Dynamics 365
**Console Application** 

SDK’s Used for SharePoint

1. Microsoft.SharePoint.Client

Used Console Application to move Local Drive Files to SharePoint Document Library

Connection for SharePoint is configured in App.config as below:
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.049.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.049-b0d8532f-7a78-4cef-8a3b-696eaa756684.png)</center>


Using File Stream, files are pushed from local drive path to SharePoint Document Library 

**Verify the documents uploaded in SharePoint Document Library**

Navigate to SharePoint site URL with the credentials provided in APP.config and ensure the documents and metadata files reached SharePoint Document Library by the above step of executing the console application
` `<center>![Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.050.png](/.attachments/Aspose.Words.5bdf23a0-fa1a-411d-8b00-4757337c1d72.050-7120c0e6-f927-4b71-8ae8-aa7fdf9a4160.png)</center>

**Power Automate Flows** 

Automation - Cloud Flow - Instant Flow which we are triggering manually 	

**Flow Name:** Moving Files from SharePoint to Dynamics

Used to Move files from SharePoint to Dynamics based on JSON File Metadata to the records based on Guid of an entity with a document under Notes (Annotation) entity.

Connections for SharePoint and Dynamics365 will be given in the Connection References by passing as 
<ol>
   <li> SharePoint Connection Reference 
   <ol type="a">
      <li> SharePoint SiteURL
      <li> SharePoint Document Library
   </ol>
   <li> Dynamics Connection Reference 
   <ol type="a">
      <li> User Name 
      <li> Password 	
   </ol>
</ol>

![a3.png](/.attachments/a3-9f37d7a1-1961-48ac-ab3e-e4aeb819ee43.png)

