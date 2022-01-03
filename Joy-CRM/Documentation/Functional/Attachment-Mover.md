# Dynamics 365 Attachment Mover User Manual

## Contents

1.	Purpose..............................................................................................	2

2.	System Requirements...................................................................	2

3.	Approaches .......................................................................................2

4.	Azure Blob Approach.................................................................... 3

5.	Intermediate Staging Entity Approach.................................. 6
6.    Sharepoint Approach................................................................... 9

	

















 # 1. Purpose 
Dynamics 365 “Attachment Migrator” is a tool that helps migrates files from local folder to Dynamics 365 (CE) as notes attachment using 3 approaches that are:

- Azureblob Storage : Local files will be moved to Azure blob from where using Power Automate flow it will be moved to Dynamics
- Staging Entity:Local files will be moved to a staging entity in CRM from where using Power Automate Flow it will be moved to Dynamics entity.
- Sharepoint: Local files will be moved to a folder in Sharepoint from where using Power Automate workflow it will be moved to Dynamics.
 # 2. System Requirements
1. The local folder should contain a single json file which has the metadata containing the entity logical names, unique identifier of all the records (technically called as GUID), file name, isannotation and filefield name.

1. The documents will be uploaded based on the isannotation field:-
**a**. if the condition is “**True**”, the file will be uploaded to the CRM entity.



    **b**. if the condition is “**False**”, the content of the documents will be stored in the filefieldname i.e., specified in the metadata to the record an entity.

3. The user should have an active storage account in their Azure subscription.
# 3. Approaches

|**Title**|**Brief Internals**|
| :- | :- |
|Azure Blob|<p>We are uploading a file from the local folder to a storage account in Azure container using desktop tool for the console application (command prompt).</p><p>After files are moved to the azure storage account, the power automate flow will be triggered which will transfer files from azure storage container to the specific record of the entities in Dynamics 365 (CE) based on the isannotation value(True/False).</p>|
|Intermediate Staging Entity|In this approach, we are moving files from local folder to the staging entity(Document Attachments) in Dynamics 365(CE) as records using the desktop tool for console application (Command Prompt).<br>On the trigger of power automate flow, retrieve the notes from each record and move the attachments or store the file content in a file field to the respective record guid in an entity based on the isannotation value(True/False)|
|Sharepoint|<p>We are moving files from a Local folder to Sharepoint library (Documents) using the desktop tool console application (Command Prompt).</p><p>Then the Power Automate flow is triggered to move the files from Sharepoint to respective records of the entity based on the isannotation field in the json to Dynamics.</p>|

Below is the step by step guide of the approaches:
 # 4. Azure Blob Approach:
1. Create a local folder and add the files which must be moved to azure storage container. It should contain a json file which will have the metadata of the record.
` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.001.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.001-e5650b9e-3632-41ce-a2b3-c3b61be18d5d.png)</center>

   The json file should have the logical name of the record and a unique identifier which will move to the Azure container when the desktop tool is run.

   The files will be moved to the CRM entity based on the annotation present in the json file **(True/False)**
&nbsp;a. If the isannotation is **“True”**, the documents will be attached to the notes entity under each record based on the entity logical name and guid.

   &nbsp;b. If the isannotation is **“False”**, only &nbsp;the content of the document will be passed to the field in an entity record based on the filefield name, entity logical name and guid.


1. User should have a Azure storage account which will store the files in its storage container.
` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.002.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.002-0bbab0b1-9f38-4f28-890c-efe4192afd18.png)</center>

1. To move files from local folder to Azure storage container, open the command prompt to run the console application and give the command (AttachmentMover.exe) and click enter to run the application.
` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.003.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.003-4c8aa416-0f73-4f05-879a-5eed971ca979.png)</center>

3. After running the command type “Y” and click enter to run
1. Now open the azure storage and go to azure blob storage and refresh. You can view the files which are uploaded.

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.004.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.004-7b5b7db0-3975-4932-a400-04a59edc6635.png)</center>

6. Open Power apps and trigger the Power Automate flow “Moving attachment from Azuer to Dynamics”

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.005.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.005-04e9809b-71fe-48cc-b421-40328f836b22.png)</center>

   After the Power Automate flow is triggered, based on the isannotation key which is in the json file, If it is **“True”** the document will be attached to the notes based on the entity logical name and guid in Dynamics, as shown below:

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.006.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.006-9c38d83b-d115-4a83-93c5-0c2941d8bb89.png)</center>

If the isannotation is “False” the contents of the document will be displayed in the field present as “Filefieldname” in the record of the entity.
` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.007.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.007-cdb6be13-1d8b-45ae-975a-25d673a7910f.png)</center>



# 5. Intermediate Staging Entity Approach:

1. Create a local folder which will store the files along with the json file which will be moved to the staging entity in Dynamics 365.

   Json file will have Json Array which has the metadata as shown below :

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.008.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.008-63a47f5c-b588-445b-91d2-19e2c13ab41d.png)</center>

2. Open the desktop tool and select the second approach.

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.009.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.009-b77d425a-9337-478d-85ac-f6f25940a2d6.png)</center>

3.  Type “Y” and click enter to run

4.  Documents will be moved into the staging entity of dynamics and the records are created as shown below.

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.010.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.010-eccd18a4-00d1-411c-9e62-eb2738509402.png)</center>

5. Each record in staging entity has the moved attachments and other fields are updated as shown below

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.011.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.011-ebea4e8e-28cc-416d-ad5d-0a3b89a62e0d.png)</center>

6. Open Power apps and trigger the specific Power Automate flow.

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.012.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.012-09770a96-5655-4ab8-8992-ed5fe9072d55.png)</center>

7. On the trigger of Power Automate Flow,the notes will be retrieved from each record and based on the isannotation in the json file, if the condition is “True” the document will be attached to the notes in the specific entity.

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.013.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.013-280d18e5-5779-4d2f-91f6-a648f5453972.png)</center>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The documents is attached to the entity as shown below:

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.014.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.014-55b58feb-5704-4987-854d-0f9e344d266f.png)</center>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If the condition is “False” the contents of the document will be displayed in the field present as “Filefieldname” in the record of the entity.

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.015.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.015-af3fb27a-a941-41a6-9176-8accfbe4cbda.png)</center>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;As per the below picture, the contents of the file is present:

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.007.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.007-61f81a10-0879-4635-b3d5-21f0417a450b.png)</center>

# 6. Sharepoint Approach:

In this approach the files will be moved from a local folder to a Sharepoint folder and then using the power automate flow the file will be migrated to the CRM entity.

1. Create a local folder which contains the files to be migrated to the CRM entity along with a json file which contains the metadata of all the files.

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.016.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.016-43fe19db-1c4e-4f37-afdd-131bd29dab38.png)</center>

2. Next open the console app and run proper command to fetch the items from local folder to the Sharepoint. 

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.017.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.017-dc358c43-2915-4f7a-b280-4aab52472445.png)</center>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;After the program runs successfully, the documents will be viewed in the Sharepoint folder like shown below.
` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.018.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.018-b852fddd-0683-4eff-9999-2a641e424541.png)</center>

3. Open the Power Apps and trigger the Power automate flow. After flow runs successfully, the files will be moved to the specific entity in the CRM.
` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.019.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.019-77eb0924-9b9f-41cb-afe5-ade598fc3b88.png)</center>

4. Based on the isannotation present in the json, if the condition is “True” the attachments will be moved to the notes, shown below:

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.020.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.020-c6272c29-2e0b-42d3-94f8-10ada90093e7.png)</center>

5. If the condition is “False” then the content of the file is moved to the file field present in the entity, as shown below:

` `<center>![Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.007.png](/.attachments/Aspose.Words.9395d063-8df9-4917-9c85-dbdf86e3e9af.007-4b0d085c-13a5-4142-b7a0-0aa48e49b507.png)</center>


