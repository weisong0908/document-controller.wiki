# 1: Introduction
This project aims to build a document control system to ensure existence of controlled processes and practices for the creation, review, modification, issuance, distribution, and accessibility of documents.

## 1.1: Background
Before this project, the documents are controlled in an inefficient and ineffective manner:
1. A document version update is documented in a **hard-copy** *Document Change Request* form before authority approvals are obtained.
2. The change is recorded in an Excel spreadsheet. For each document, **only the information of latest version** is captured.
3. The new version of any document has to be placed in various locations in the company shared drive at the same time **manually** while the obsolete version is to be archived.
4. The update has to be announced to the requestor and relevant staff by **email** which is **typed manually**.

The project has the following features to improve the above-mentioned process:
1. A **soft-copy PDF form** will be used for signature. The form field can be read by the program directly.
2. A **relational database** will be used to offer a one-to-many relationship between documents and document versions.
3. The **update of documents** in shared locations can be performed **automatically**.
4. The **update email** can be sent to relevant staff **automatically**.

In short, the following table provides an overview of improvement:

|Function|Without Document Controller|With Document Controller :smiley:|
|:-|:-|:-|
|Request form|Hard-copy|Soft-copy|
|Data keeping|Excel spreadsheet|Relational database|
|Update of document file|Manual|Automatic|
|Announcing of document change|Manual|Automatic|

## 1.2: Icon
The project icon is made by <a href="https://www.flaticon.com/authors/geotatah" title="geotatah">geotatah</a> from <a href="https://www.flaticon.com/" title="Flaticon">www.flaticon.com</a> is licensed by <a href="http://creativecommons.org/licenses/by/3.0/" title="Creative Commons BY 3.0" target="_blank">CC 3.0 BY</a>.

## 1.3: License
This project belongs to the intellectual property of Curtin Singapore and shall not be in any means reproduced or distributed without permission of the owner.

# 2: Project Structure
The project consists of both front and back ends in a multi-layer architecture. Due to the restriction of company policy, both project front and back ends are combined together in one *WPF Windows Form application*.

|Front/back end|Layer|Language/tools|Remarks|
|:-|:-|:-|:-|
|Front end|Presentation layer|<ul><li>C#</li><li>XAML</li></ul>|This is the *views* of the MVVM design pattern. Data binding is used to bind the displayed data with *view models*.|
|Front end|Application/service layer|C#|This is the *models* of MVVM design pattern. The service classes are used to interact with data from back ends|  
|Front end|Business logic layer|<ul><li>C#</li><li>AutoMapper</li></ul>|This is the *view models* of MVVM. AutoMapper is used to convert domain model objects to view model objects that are suitable for display to users.|
|Back end|Data access layer|<ul><li>C#</li><li>.NET Framework Data Provider for OLE DB</li></ul>|The NET Framework Data Provider for OLE DB for Microsoft Access is used to access data from .mdb file.|
|Back end|Database layer|Microsoft Access database (.mdb)|There is no plan to have a full server, therefore the viable option is to use the Microsoft Access which is pre-installed in every staff computer. Migration to use SQL Server or PostgreSQL can be easy done as the layers are dependent on abstraction.|

# 3: Manual
## 3.1: Installation
### 3.1.1: Minimum System Requirement
Microsoft Windows OS with .NET Framework 4.6.1 installed.
### 3.1.2: Installation Steps
1. Obtain the installation file from IT or Quality and Compliance department.
2. Double click **```setup```** to install the application.

3. In the **```Application Install - Security Warning```** dialog, click **```Install```** to begin the installation.

4. The main window shows up upon application launch.

## 3.2: Basic Features
The basic features are available to all users with read permission.

### 3.2.1: Search for Document
At the application launch, the main window shows the list of all controlled documents. Searching for documents can be made by keying in document title and document number (if any) on the **```document search bar```**.

For example, to search for a document called *Excel Student Contract Generation File*, you may type "contract gen" and the search results come out in real time as you type.

### 3.2.2: Obtain Document and Document Version Information
Select the document in the list to get the information about any document. 

For example, to get the information about the document *Excel Student Contract Generation File*, click to select the document on the list. The information such as full document title, document type, current latest version and its effective date, and department which owns it is shown at the **```Document Information```** section.

Double click on the selected document in the list or **Document > Edit Version** to navigate to the secondary window for document version list. In this **```Edit Document Version -*```** window, you also see a list of all previous and current document versions. Select any document version to see its information. The information includes version number, effective date, progress, requestor, and description of change.

### 3.2.3 New Document Change Request
To automatically generate a Document Change Request (DCR) form based on a certain document, first go to **```Edit Document Version -*```** window of the selected document and click **Version > New DCR**. Choose a location to save the new DCR form and it will be opened by default for any further editing.

## 3.3: Advanced Features
The advanced features are available to users with read and write permissions only.
### 3.3.1: Add Document Version Information
To add a new document version, click **Version > New Version** on the **```Edit Document Version -*```** window.

Optionally, to import a new document version from Document Change Request Form (DCR), click **Version > New from DCR** on the **```Edit Document Version -*```** window and select the DCR form to import. Upon successful import, the necessary information will be displayed in the corresponding fields.

The information section on the right will go blank to allow you to key in new information. Click **Version > Save Version** to save the changes.

### 3.3.2: Remove Document Version Information
To remove a document version, click **Version > Remove** on the **```Edit Document Version -*```** window.

Click **Version > Save Version** to save the changes.

### 3.3.3: Update Document Version Information
To update a document version, select the document version which you want to make changes to, make the necessary changes on the information section on the right on the **```Edit Document Version -*```** window.

Upon completion, click **Version > Save Version** to save the changes.

### 3.3.4: Upload Document Files
To upload the files to the Shared Drive to be accessible to all staff, click **Tool > Upload document**. Several windows of file explorer will show up to show you the documents in their correct places for reference.

Uploading document does the following tasks:
1. Remove the PDF version of the document from the public folder.
2. Remove the editable (.docx, .xlsx, etc.) version of the document from the public folder.
3. Move the PDF version of the document from backup folder to obsolete folder.
4. Move the editable version of the document from backup folder to obsolete folder.
5. Copy the PDF version of the document from working folder to public folder.
5. Copy the editable version of the document from working folder to backup folder.
5. Copy the PDF version of the document from working folder to public folder.
5. Copy the editable version of the document from working folder to backup folder.

# 4: Releases
[Click here for the release note in details](/weisong0908/document-controller/wiki/Release-Note)

|Version Number|Release Number|Release Date|Remarks|
|:-|:-|:-|:-|
|1.4.0|14|23/4/2019|New feature|
|1.3.0|12|3/4/2019|Remove feature|
|1.2.0|10|13/3/2019|New feature|
|1.1.0|7|1/2/2019|New features on document and several bug fixes|
|1.0.2|6|14/12/2018|Bug fixes|
|1.0.1|5|26/11/2018|Bug fixes|
|1.0.0|2|23/11/2018|First release for several basic features|