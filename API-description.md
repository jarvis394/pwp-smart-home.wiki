# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

The SmartHome REST API provides a centralized way to manage IoT devices and smart homes from any location. While this sounds large, the API focuses on three main things – managing homes, rooms and devices. It abstracts interactions with those and hides the complexities of underlying hardware communication by providing a clean RESTful interface that allows external applications to interact with home automation. The API acts as the primary gateway for user interactions, letting them register new devices, retrieve device lists, and change their states (e.g., turning a smart bulb on and off). Additionally, it supports user-specific preferences, such as marking frequently used devices as "favorites" for quick access. Devices live inside Rooms, which in turn exist in Homes; this makes it possible for a user to have multiple locations under the SmartHome control. All operations are authenticated, ensuring that only authorized users can access or control their specific set of devices. For now, SmartHome does not collect history data or show energy distribution (water usage, electricity, etc.), it only focuses on managing devices. And it makes it easier with a thoughtful type schema definition for them – base device schema can be extended with many capabilities (on/off, RGB, temp., video_stream, etc.) and the client only needs to support each type of those capabilities rather than support a never ending list of devices.

SmartHome API belongs within a larger smart home ecosystem, acting as a bridge between client apps and the hardware layer. It uses an external Device Protocol Gateway that would handle low-level hardware signals (Zigbee/Matter protocols) and an Event Log system that would be responsible for pushing critical notifications to users when sensors detect some anomalies.

![Diagram of the architecture](uploads/architecture_schema.png)

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The API permit users to control their smart home appliances (devices) from any location. The Smart Home API contains a list of users, their apartments and the smart devices in these apartments.

A user has a profile with their basic information and may have one or more homes/apartments in the system. Each home/apartment may have one or more rooms which contains basic information about the home/apartment for proper identification (for the user) such as the location (or alias) of the home/apartment. Each room in the apartment may have one or more smart devices installed. The devices installed contains information about the device such as the device category, device model and current state of the device. Users can control (Change the state) of the smart devices in any of their apartment's room at any time from anywhere and can read the device event log. The device event log contains historical information about the operations that has been performed on the device.

![Diagram of Main concepts and relation](uploads/PWP_DIAGRAM.png)


---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality.
</bloquote>

</details>

---


#### Description:

The smart home API uses a **Microservice Message Pattern** architecture. It uses command-based patterns like *"toggle on / toggle off"* to change device states, while also following Yandex's approach of *"capabilities.onoff"* to check for valid state changes. A main use of this API is the *"Data Abstraction"* serialized complex data into an *"IDevice"* interface, and only getting relevant info such as id, userid, capabilities, state, type and so on. This microservice only focuses on the *Device Resource*, and other high-level organizational logic like "Homes" and "Rooms" are handled by external components. Specific endpoints like *"getDevices"* and *"getFavoriteDevices"*  are used to send a JSON list of all available devices of the Smart Home, based on the *"userId"*.

#### Client Use Case (MyHome)
MyHome is a mobile application for end user that provides a visual interface for everyday management and operation of devices in different user homes.

*How it uses the Smart Home Web API*
* Authentication: The app uses JWT to get bearer token to use the Web API.
* Dynamic User Interface: Once logged in, the app calls some GET methods to load all the user's apartments, rooms and devices in each room.
* Device interaction: For a user to add a new device in a room, it will be added by sending a POST method to an endpoint. When a user wants to interract with a device, for example a user clicks on a light switch icon in a room (for example, living room), the app sends a PUT command to the device state to switch off or on the light and to delete the device, the DELETE method is sent to an endpoint with the device ID.


#### Service Use Case (NightWatch)
NightWatch is an automated background service that schedule routines without human intervention.

*How it uses the Smart Home Web API*
* Routine execution: The service manages scenarios. At a particular time, say 11pm, it identifies a "sleep" scenario and calls a GET scenario method to execute all actions in that "sleep" scenario
* Device Discovery & Audit: The service periodically calls GET devices to get a full list of devices across all apartments for auditing purposes.

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---
### 1. Yandex API
SmartHome API was heavily inspired by Yandex API for its smart homes with smart assistant Alice: https://yandex.ru/dev/dialogs/smart-home/doc/en/reference/resources

Its logic drives from the basic idea that device manufacturer only needs to support the open device management protocol and develop a "skill" for the device (like turning it on/off).

![Diagram of Main concepts and relation](uploads/smart-home-scheme.svg)

Next, Yandex Smart Home will talk to the device by a pure REST API (in v1), consisting of 5 handles:

|Method|Resource|Description|
|---|---|---|
|HEAD|`/v1.0/`|Checking the provider's Endpoint URL availability|
|POST|`/v1.0/user/unlink`|Notification of unlinked accounts (device unlink)|
|GET|`/v1.0/user/devices`|Information about user's devices|
|POST|`/v1.0/user/devices/query`|Information about the states of user devices|
|POST|`/v1.0/user/devices/action`|Change device state|

In v2, API is implemented via JSON-RPC -- only available with Yandex Cloud Functions.

|Method|Description|
|---|---|
|`unlink`|Notification of unlinked accounts (device unlink)|
|`discovery`|Information about user's devices|
|`query`|Information about the states of user devices|
|`action`|Change device state|

Afterwards, Yandex has an API for user applications, which allows developers to create custom clients for Yandex Smart Home systems. It allows managing homes, rooms and linked devices, as well as managing specific devices' skills (capabilities) and scenarios. This API in v1 looks like a CRUD REST system, here are some routes it exposes:

|Method|Resource|Description|
|---|---|---|
|DELETE|`v1.0/devices/{device_id}`|Deletes user's device|
|POST|`v1.0/user/info`|Request for getting full information about the entities of the user's smart home|
|POST|`v1.0/scenarios/{scenario_id}/actions`|Runs a user scenario using the scenario ID passed|

...and more (https://yandex.ru/dev/dialogs/smart-home/doc/en/concepts/platform-protocol).

Yandex Smart Home API is utilized by its official app – Home with Alice (https://alice.yandex.ru/smart-home)

It uses the API internally to manage the smart home. It authorizes the user through Yandex's OAuth2 and then, after obtaining a token with required scopes, sends requests to the API to follow users command. It transforms boring capabilities (like turning on/off a lamp) to fast and beautiful experiences inside the app.

### 2. Homey API

#### Homey Web API
The Homey Web API is the primary  interface for external applications to communicate with Homey Pro and Homey Cloud. Homey acts as a central hub that exposes its own API for clients to control user's home.

Documentation: (https://athombv.github.io/node-homey-api/)

#### Functionality
The Homey Web API provides control over the smart home system through several managers. It's core functionality includes:
* Device Control: This includes the management of device capabilities for example, dimming a light
* Automations (Flows): This is the aility to list trigger and modify "Flows"
* User Management: This part of its functionality is abble to track who is at home managing uuser permissions.
* Reports: This part of its functionality makes insights possible with the ability of accessing historical sensor data.
* Real-time synchronization: Ability to utilize WebSockets to push state changes to clients instantly.

#### API Classification
The Homey Web API is classified primarily as a CRUD REST API but implemented the use of WebSockets for real-time synchronizations.
For example:
* Create: `POST /api/manager/flow/flow` is used to create a new automation login in the system
* Read: `GET /api/manager/devices/device/{id}` is used to fetch the current state and meta data of a specific device by device id
* Update: `PUT /api/manager/devices/device/{id}/capability/{capability_id}` changes the state of a device
* Delete: `DELETE /api/manager/zones/zone/{id}` removes a room by id from the home system

#### Client Example
The official Homey Web App (https://my.homey.app) is an example of clients that uses the Homey Web API.

*How It works*
* Authentication: The app uses OAuth2 to obtain a bearer token and check the user's Homey Pro hubs via a cloud-discovery service.
* State Loading: After launch, it performs some GET requests to the REST API to load the initial user interface
* Command Execution: When a user clicks a button to perform any activity, the Web App sends PUT request to the specific device's capability.
* Real-time updates: If a physical button is pressed in the house, the hub sends a message via WebSockets to the Web App which creates an events and update the device state on the app to make sure the physical device remains in sync with the app.

---

# Use of AI

---

* Gemini was used to generate a name (NightWatch) for the service use case
* No AI was used in the other sections.
---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Wrote the "Main Concepts and Relations" section|Ibrahim Odetunde|2hrs| 
|Wrote the first section ("Overview") and the last ("Related work")|Vladislav Ekushev|1hr| 
|Wrote "API uses" and usecase descriptions|Jessica Suárez|1hr| 
|Based on First Meeting, Fixed the API uses section and Added Homey to related works |Ibrahim Odetunde|3hrs| 