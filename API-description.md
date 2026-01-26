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

#### Use cases:

A human that owns one (or more apartments) wants to turn on all the lights simultaneously. The client opens the application, which sends an API request to the *"getDevices"* endpoint and filters the results by *"DeviceType.light_bulb"*. When the user hits the toggle button, the client sens a *"toggleOnOffDevice"* command, which now turns all the lights of the room on. The client application is in charge to handle the *"debounce  time"* to avoid causing backend flooding. In the case of *"Machine-To-Machine"* use, this talks directly to the Devices microservice and sends a JSON payload with the *"userId"*. The service then fetches a serialized list of device capabilities, achieving a pure system-to-system exchange.

|Component|Type|API Focus|
|---|---|---|
|SmartHomeWeb|Human Client|UI/UX, Local Filtering, State Visualization|
|Devices Service|M2M Service|CRUD, DB, Permission Logic|
|Yandex Adapter|M2M Service|Cloud sync|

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

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Wrote the "Main Concepts and Relations" section|Ibrahim Odetunde|2hrs| 
|Wrote the first section ("Overview") and the last ("Related work")|Vladislav Ekushev|1hr| 
|Wrote "API uses" and usecase descriptions|Jessica Suárez|1hr| 
