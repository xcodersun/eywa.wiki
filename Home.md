**Eywa** is essentially a connection manager that keeps track of connected devices. More than just connecting devices, it is also capable of sending control commands, collecting data from them, providing query interfaces that can be used for data visualization. Eywa lets the teams of embedded system developers to forget about reinventing the backend services and provides commonly used protocols: http, websocket, mqtt etc. to make real-time communication easily achievable.

If you find any issues/bugs or have specific feature requests please <a href="mailto:seayo@vivowares.com">report to us</a>. Our [forum](https://groups.google.com/forum/#!forum/goeywa) is also open for all related discussions.

Table of Contents
-----------------

* [Get Started](https://github.com/vivowares/eywa/wiki/Get-Started)
  * [Install Eywa](https://github.com/vivowares/eywa/wiki/Get-Started)
    * [Run with Docker](https://github.com/vivowares/eywa/wiki/Get-Started#run-with-docker)
    * [Install different components separately](https://github.com/vivowares/eywa/wiki/Get-Started#install-different-components-separately)
  * [Configuration Details](https://github.com/vivowares/eywa/wiki/Configuration-Details)
    * [Configuration File](https://github.com/vivowares/eywa/wiki/Configuration-Details#configuration-file)
    * [Dynamic Configs via API](https://github.com/vivowares/eywa/wiki/Configuration-Details#dynamic-configs-via-api)
* [Basic Concepts](https://github.com/vivowares/eywa/wiki/Basic-Concepts)
* [Connect to Eywa](https://github.com/vivowares/eywa/wiki/Connect-to-Eywa)
  * [via HTTP](https://github.com/vivowares/eywa/wiki/Connect-to-Eywa#via-http)
    * [Push Data to Eywa](https://github.com/vivowares/eywa/wiki/Connect-to-Eywa#push-data-to-eywa)
    * [Long Polling from Eywa](https://github.com/vivowares/eywa/wiki/Connect-to-Eywa#long-polling-from-eywa)
  * [via WebSocket](https://github.com/vivowares/eywa/wiki/Connect-to-Eywa#via-websocket)
    * [Pinging the Server](https://github.com/vivowares/eywa/wiki/Connect-to-Eywa#pinging-the-server)
    * [Message Types](https://github.com/vivowares/eywa/wiki/Connect-to-Eywa#message-types)
  * [QoS of Messaging](https://github.com/vivowares/eywa/wiki/Connect-to-Eywa#qos-of-messaging) 
* [Query Eywa](https://github.com/vivowares/eywa/wiki/Query-Eywa)
  * [Basic Syntax](https://github.com/vivowares/eywa/wiki/Query-Eywa#basic-syntax)
  * [Query for Field Value](https://github.com/vivowares/eywa/wiki/Query-Eywa#query-for-field-value)
  * [Query for Time Series](https://github.com/vivowares/eywa/wiki/Query-Eywa#query-for-time-series)
  * [Query for Raw Data](https://github.com/vivowares/eywa/wiki/Query-Eywa#query-for-raw-data)
* [RESTful API's](https://github.com/vivowares/eywa/wiki/RESTful-API's)
  * [Admin Endpoints](https://github.com/vivowares/eywa/wiki/RESTful-API's#admin-endpoints)
  * [API Endpoints](https://github.com/vivowares/eywa/wiki/RESTful-API's#api-endpoints)
* [Command Line Tool](https://github.com/vivowares/eywa/wiki/Command-Line-Tool)
* [Performance](https://github.com/vivowares/eywa/wiki/Performance)
* [Road Map](https://github.com/vivowares/eywa/wiki/Road-Map)
* [Setup for Dev/Test](https://github.com/vivowares/eywa/wiki/Setup-for-Dev-and-Test)
* [FAQ](https://github.com/vivowares/eywa/wiki/FAQ)
  * [Change Username and Password](https://github.com/vivowares/eywa/wiki/FAQ#change-username-and-password)
  * [Change AES Credentials](https://github.com/vivowares/eywa/wiki/FAQ#change-aes-credentials)
  * [Use SSL](https://github.com/vivowares/eywa/wiki/FAQ#use-ssl)
