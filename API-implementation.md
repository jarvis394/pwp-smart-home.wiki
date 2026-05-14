# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---


|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented | Class name |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|:-----------:|
| Authentication | /api/auth/ | Handles user authentication which includes user registration, user login, logout, generating authentication and refresh tokens | <ul><li>POST <code>/api/auth/register</code><li> POST <code>/api/auth/login</code> <li> GET <code>/api/auth/refresh</code><li> GET <code>/api/auth/logout</code> </ul> | Yes | AuthController |
| User | /api/user/ | Handles User profile, and updates to user information and Avatar | <ul><li>GET, PUT <code>/api/user/{user_id}</code><li> POST, PUT, DELETE <code>/api/user/{user_id}/avatar</code></ul> | Yes | UserController |
| Apartment | /api/apartments/ | Handles the management of user apartments such as creating, updating, deleting and listing apartments | <ul><li>GET, POST <code>/api/user/{user_id}/apartments</code><li> GET, PUT, DELETE <code>/api/user/{user_id}/apartments/{apartment_id}</code> </ul> | Yes | ApartmentsController |
| Rooms | /api/rooms/ | Handles the management of rooms in an apartments such as creating, updating, deleting and listing rooms | <ul><li>GET <code>/api/user/user_id/rooms/?apartment={apartment_id}&location={city}</code>. Note that apartment_id and city are filters and optional<li> GET, PUT, DELETE <code>/api/user/{user_id}/rooms/{room_id}</code></ul> | Yes | RoomsController |
| Devices | /api/devices | Handles the management of devices in an room such as creating, updating, deleting, listing and toggling devices on and off | <ul><li>GET <code>/api/user/{user_id}/devices/?room={room_id}</code>. Note that room_id is a filter and is optional<li> POST <code>/api/user/{user_id}/devices</code><li> GET, PUT, DELETE <code>/api/user/{user_id}/devices/{device_id}</code><li> GET <code>/api/user/{user_id}/favorites/</code><li> PUT <code>/api/user/{user_id}/devices/{device_id}/favorite</code><li> PUT <code>/api/user/{user_id}/devices/{device_id}/state?toggle=on\off</code> </ul> | Yes | DevicesController |
| Scenarios | /api/scenarios | Handles device scenario operations such as listing, creating, updating and deleting device scenerios | <ul><li>GET, POST <code>/api/user/{user_id}/scenarios</code><li> GET, PUT, DELETE <code>/api/user/{user_id}/scenarios/{scenario_id}</code><li> PUT <code>/api/user/{user_id}/scenarios/{scenario_id}/state?active=true\false</code> </ul> | Yes | ScenariosController |
---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
With the functional tests, we were able to fix issues with incorrect HTTP methods which caused some errors such as 404 and 401 errors even though they were supposed to be valid with either 200 or 201 reponse code.  

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

The Smart Home API meets the following REST principles:

* **Addressability:** Each of the resources in the smart home API is exposed using its URI making each resource addressable. Although, due to user privacy and the nature of the system, the URI can not be directly acessed without a JSON Web Token (JWT), hence a client will need to access the unique URI along with the access token in the header.<br/><br/>For Example: The Authentication Resource(<code>/api/auth</code>). Sending a POST method to the URI<code>/api/auth/register</code> creates a user account and generates an access token for the user to authenticate them while using the Smart API and a refresh token to get new access token when the previously generated access token expires. <br/><br/>Similarly, with the apartment resource <code>/api/user/{user_id}/apartments</code>, sending a GET method to the URI along with the access token displays all apartments of a user and sending a POST method with access token creates a new apartment<br/>

* **Uniform Interface:**The Smart Home API uses the standard uniform interface  provided by HTTP to act over all the resources. The resources use the same methods with the same meanings. <br/><br/>These are: <br/>GET: retrieve resources<br/>POST: Create resources<br/>PUT: Update resources<br/>DELETE: Remove resources.<br/><br/>For Example: GET <code>/api/user/{user_id}/devices</code> retrieves a list of devices owned by user_id, sending a POST method to the same URI creates a new device. Sending PUT or DELETE method to the URI <code>/api/user/{user_id}/devices/{device_id}</code> updates or deletes a device respectively.<br/>

* **Statelessness:** The Smart Home API is stateless because every HTTP request happens in complete isolation. Although, due to the security nature of the system, there is a need for Authentications which is handled by the JWT token in each request, the server validates this token and the request is processed independently. The server does not store any session data neither cookie at any stage since user_id is included in the URI to execute direct call.<br/>

* **Connectedness:** The resources are connected by relations, for example, the system reflects heirarchichal relationship between users and their smart home entities. apartment resource is connected to the room resource, room is connected to device resource and device resource is connected to scenarios resource which are all associated with a specific authenticated user. <br/><br/>For instance GET <code>/api/user/{user_id}/rooms/?apartment={apartment_id}</code> shows connectivity by enabling users to view all the rooms in an apartment. The resources lacks hypermedia part because it is outside the scope of this project. 


---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

The Smart Home API does not make use of URL converters specifically because all the "UUID" (Identifiers) that are used in the system are treated as string and not integer therefore no explicit numeric URL converters were necessary.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

This API design implements class-validators across all DTO (Data Transfer Objects) classes to verify request bodies. The validators *@IsString()* and *@IsNotEmpty()* are used along all the string fields to obtain valid objects and restrict null inputs. In case of optional input, the validators *@IsString()* and *@IsOptional()* indicate that the fields are not mandatory. For the Scenario DTO's, the validator *@IsObject()* ensures that only JSON objects are accepted. For the email field, the validator *@IsEmail()* verifies the input format. The use of class validators guaranteed that bad requests get a 400 Bad Request status before reaching the service layer.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

Caching is done with cache-manager and keyv library, which both have integration with NestJS. All GET methods have their contents cached. Keys for the cache include user ID so other users cannot accidentally get other users data. Cache's TTL is unlimited as usually there are no rapid changes in the system. Cache for the key invalidates in every POST request.

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

This application implements JWT (JSON Web Token) based authentication, which requires all endpoints to have a valid token in the authorization header. This is obtained when a user logs in using *"/api/auth/login"* . The token encodes the user's ID and email address, and then expires after a certain period. A refresh token is implemented to allow user to get new access tokens without logging in again. All of the application endpoints for Apartments, Rooms, Scenarios and Devices implement JwtAuthGuard, which enforces that only authenticated users can access or modify these resources. In the case of */api/user/{user_id}/apartments*, an owner obtains a list of the apartments that they own. For  deleting an apartment, as seen in */api/user/{user_id}/apartments/{id}*, this option is restricted only to the owner of said apartment. Authentication endpoints are of public access by design, as they are used to obtain credentials to access the application.

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Worked on Wiki & part of the API testing|Ibrahim Odetunde|4hrs| 
|Implemented caching and fixed some flaky tests|Vladislav Ekushev|6hrs| 
|Worked on part of the module / endpoint and implemented tests before caching|Jessica Suarez|6 hrs| 
|Worked on Wiki to fix updates based on the new backend update|Ibrahim Odetunde|4hrs| 
|||| 


