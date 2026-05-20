# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
:pencil2: *Write here your application description*

The **Smart Home** app is a web-based client for managing smart home devices through a RESTful API. The primary goal of the application is to provide a user-friendly interface to control and monitor smart devices in multiple rooms/homes. Devices include smart bulbs, sensors, and cameras.

Users will find this application useful for its convenience, open-source and privacy-focused nature. Instead of relying on apps like Google or Xiaomi Home (don't be evil!), users can manage their entire smart home from a single, unified self-hosted dashboard. The app allows users to create automations, organize devices into rooms and favorites and also monitor their home environment remotely.

The implemented client uses almost all of the API functionality, except for rooms deletion and some other small features (like reordering devices on a dashboard). The most best implemented device is a smart light bulb – you can control brightness, color temperature and on/off state.


---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

```mermaid
flowchart LR
    User(("🏠 User"))

    subgraph Auth["Authentication"]
        UC1["Register <br> <small>POST /api/auth/register</small>"]
        UC2["Login <br> <small>POST /api/auth/login</small>"]
        UC3["Logout <br> <small>GET /api/auth/logout</small>"]
    end

    subgraph Profile["User profile"]
        UC4["Update profile <br> <small>PUT /api/user/{user_id}</small>"]
        UC5["Delete account <br> <small>DELETE /api/user/{user_id}</small>"]
        UC6["Upload / Update avatar <br> <small>PUT /api/user/{user_id}/avatar</small>"]
    end

    subgraph Devices["Device management"]
        UC7["List devices <br> <small>GET /api/user/{user_id}/devices</small>"]
        UC8["Add device <br> <small>POST /api/user/{user_id}/devices</small>"]
        UC9["Update device <br> <small>PUT /api/user/{user_id}/devices/{device_id}</small>"]
        UC10["Delete device <br> <small>DELETE /api/user/{user_id}/devices/{device_id}</small>"]
        UC11["Control device state <br> <small>PUT /api/user/{user_id}/devices/{device_id}/state</small>"]
        UC12["Toggle Favorite <br> <small>PUT /api/user/{user_id}/devices/{device_id}/favorite</small>"]
        UC13["View Favorite Devices <br> <small>GET /api/user/{user_id}/favorites</small>"]
    end

    subgraph Apartments["Apartment management"]
        UC14["List apartments <br> <small>GET /api/user/{user_id}/apartments</small>"]
        UC15["View apartment <br> <small>GET /api/user/{user_id}/apartments/{apartment_id}</small>"]
        UC16["Create apartment <br> <small>POST /api/user/{user_id}/apartments</small>"]
        UC17["Update apartment <br> <small>PUT /api/user/{user_id}/apartments/{apartment_id}</small>"]
        UC18["Delete apartment <br> <small>DELETE /api/user/{user_id}/apartments/{apartment_id}</small>"]
    end

    subgraph Rooms["Room management"]
        UC19["List rooms <br> <small>GET /api/user/{user_id}/rooms</small>"]
        UC20["Create room <br> <small>POST /api/user/{user_id}/rooms</small>"]
    end

    subgraph Scenarios["Scenario management"]
        UC21["List scenarios <br> <small>GET /api/user/{user_id}/scenarios</small>"]
        UC22["View scenario <br> <small>GET /api/user/{user_id}/scenarios/{scenario_id}</small>"]
        UC23["Create scenario <br> <small>POST /api/user/{user_id}/scenarios</small>"]
        UC24["Update scenario <br> <small>PUT /api/user/{user_id}/scenarios/{scenario_id}</small>"]
        UC25["Delete scenario <br> <small>DELETE /api/user/{user_id}/scenarios/{scenario_id}</small>"]
        UC26["Toggle scenario active state <br> <small>PUT /api/user/{user_id}/scenarios/{scenario_id}/state</small>"]
    end

    User --- UC1 & UC2 & UC3
    User --- UC4 & UC5 & UC6
    User --- UC7 & UC8 & UC9 & UC10 & UC11 & UC12 & UC13
    User --- UC14 & UC15 & UC16 & UC17 & UC18
    User --- UC19 & UC20
    User --- UC21 & UC22 & UC23 & UC24 & UC25 & UC26
```

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

See Figma file here: https://www.figma.com/design/MvGjORWrJuM69ohxR0XKdo/PWP-Smart-Home

![Figma mockups](uploads/figma.png)

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>

</details>

---

![Flow](uploads/flow.png)

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

Preview of the client:

<div style="display: flex; gap: 16px;">
  <img src="uploads/screenshot1.png" alt="Screenshot 1" style="width: 200px;" />
  <img src="uploads/screenshot2.png" alt="Screenshot 2" style="width: 200px;" />
</div>

---


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---
The implemented Auxiliary service is a **Device Activity Monitor**.  It is a standalone auxiliary service that runs with the smart home platform  to obbservce and record device related activity acrosee the system in real time.

The goals of the service includes:
* To provide a system-level audit of all device operations for debugging purpose, platform monitoring and security
* To separate event logging from the main API so that the API can remain stateless
* To act as an independent observer that can be started and stopped without affecting the main API

**Why have this as a separate service and not included in the main API?**

Writing logs synchronously inside the API service on every device operation will add latency to every request. Also, to make sure the API remain stateless, it is better to have the persistent event log as a separate service.

**How Device Activity Monitor interacts with the API**

The device activity monitor does not directly interract with the client and does not make any calls to the API. Instead, it runs in background passively listening on a dedicated RabbitMWQ queue `auxiliary_queue` for events emitted by the devices microservice whenever a device operation occurs. The service is purely event-driven consumer and is fuully separated from the rest of the system.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

![Auxiliary service diagram](uploads//auuxiliary.png)

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---


# Use of AI

---

* Gemini was used as coding assistant and debugging errors during development
* No AI was used for Wiki

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Worked on Auxiliary service with Jess|Ibrahim Odetunde|6hrs| 
|Client implementation and fixes for API|Vladislav Ekushev|24hrs| 
