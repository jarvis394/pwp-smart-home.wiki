# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

<h4>Table 1: Users</h4>
The User table stores the basic information about the user of the Smart Home API.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|String|Primary key, not null|Uniquely Identifies a User|Unique, Random UUID| Referenced by Apartment.user_id, scenario.user_id, device.user_id|
|email|String|not null|Email address of the User|Unique|NONE| 
|password|String|not null|Password to be used for authentication on the client side|default|NONE| 
|first_name|String|not null|The First Name of the User|default|NONE| 
|last_name|String|NONE|The Last Name of the User|default|NONE| 
|avatar_url|String|NONE|The url of the account user's avatar|default|NONE| 
|refresh_token|String|NONE|JWT refresh token of the user|default|NONE| 


<h4>Table 2: Apartments</h4>
The Apartment table stores the basic information about a user's apartment. A User can have one or more apartments

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|String|Primary key, not null|Uniquely Identifies a User's Apartment|Unique, Random UUID| Referenced by Room.apartment_id|
|name|String|not null|Name, alias or label of the apartment|default|NONE| 
|location|String|not null|The apartment's location|default|NONE| 
|user_id|String|not null|The User ID of the apartment's owner|default|Foreign Key to User.id| 


<h4>Table 3: Rooms</h4>
The Room table stores the basic information about a room in a user's apartment. An Apartment can have one or more rooms

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|String|Primary key, not null|Uniquely Identifies a room in an Apartment|Unique, Random UUID| Referenced by Device.room_id|
|name|String|not null|Name, alias or label of the room|default|NONE| 
|location|String|not null|The room's location. For example, First floor|default|NONE| 
|apartment_id|String|not null|The identifier of the apartment the room is in |default|Foreign Key to Apartment.id| 


<h4>Table 4: Devices</h4>
The Device table stores the basic information about a device in a user's apartment. A room in an apartment can have one or more devices

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|String|Primary key, not null|Uniquely Identifies a device|Unique, Random UUID| Referenced by Scenario.deviceid|
|name|String|not null|The device name/manufacturer|default|NONE| 
|model|String|NONE|The device manufacturer's model|default|NONE| 
|type|String|not null|The type of the device for e.g Air conditioner, Lamp|default|NONE| 
|favorite|boolean|not null|A true or false value to check if the device is user's favorite or not|default|NONE| 
|capabilities|json|not null|This shows what the device can do and what their current value is|default|NONE| 
|state|json|not null|This represents the connection status of the device|default|NONE| 
|user_id|String|not null|The identifier of the device owner |default|Foreign Key to User.id| 
|room_id|String|NONE|The identifier of the room the device is in |default|Foreign Key to Room.id| 


<h4>Table 5: Scenarios</h4>
The Scenario table stores the basic information about the different kinds of actions different devices can perform to depict a scenario which can be triggered manually or automatically

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|String|Primary key, not null|Uniquely Identifies a User's Apartment|Unique, Auto Increment| NONE|
|name|String|not null|Name, alias or label of the scenario|default|NONE| 
|is_active|boolean|not null|A true or false value to check if the scenario is in use or not|default|NONE| 
|actions|json|not null|The actions that can be performed on devices to depict a certain scenario|default|NONE| 
|user_id|String|not null|The identifier of the user who owns the preset scenario|default|Foreign Key to User.id| 



![Entity Relationship Diagram](uploads/PWP_DIAGRAM_MODEL_N.jpg)
Fig 1: Entity Relationship Diagram

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Worked on Database Design|Ibrahim Odetunde|2hrs| 
|Worked on Database Design and Diagram|Jessica Suárez|2hrs| 
|Worked on Wiki to fix updates based on the new backend update|Ibrahim Odetunde|3hrs| 
|||| 
|||| 