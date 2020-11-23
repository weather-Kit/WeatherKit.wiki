# Welcome to the WeatherKit wiki!

WeatherKit is easy to use, lightweight, flexible application to view weather forecasts. Its continuous integration helps know the weather of any location(s) at any time in different units and formats.

## Table of Contents
- [Scope](#scope)
- [User Narrative](#user-narrative)
- [Use Case Scenario](#use-case-scenario)
- [System Technical Specification](#system-technical-specification)
- [List of Steps](#list-of-steps)
- [Test Plan](#test-plan)
- [Activity Diagram](#activity-diagram)
- [Class Diagrams](#class-diagrams)
- [Sequence Diagram](#sequence-diagram)
- [Entity Relationship Diagram](#entity-relationship-diagram)
- [State Diagram](#state-diagram)
- [Class Collaborator Responsibilities (CRC)](#class-collaborator-responsibilities-diagrams)
- [Task Object Responsibilities (TOR)](#task-object-responsibilities-diagram)
- [System Technical Requirements](#system-technical-requirements)
- [API Calls](#api-calls)
- [Models](#models)
- [Preliminary Interface Designs](#preliminary-interface-designs)

## Scope 

WeatherKit provides an easy way to access weather from anywhere using any device with the access of internet and a browser. WeatherKit is free to use and does not require any login. It stores the user preferences on the device, making it easy for future usage. 

WeatherKit uses OpenWeatherMap, one of the best weather API’s to enhance user experience and functionality of WeatherKit. WeatherKit found many customers are used to a temperature unit and prefer to know temperature in same unit, despite another unit may be used locally. To facilitate this, WeatherKit provides a unique optional feature to show temperature in Celsius and Fahrenheit.  

In the next version, WeatherKit will store data centrally making it easy for users to login from any device synchronizing the preferences.

## Project Details 

### User Narrative

**WeatherKit** is a way for users to check the weather forecast and other details in respect to the location. Temperature will be shown in Celsius and Fahrenheit along with rise and set time of sun and moon and other details. 

Assumptions: 

1. User has a device (computer/laptop/mobile/tablet/etc)  
2. User device has access to a web browser 
3. User device’s browser has access to internet  

User wants to check the weather forecast of current and other cities. On visiting the WeatherKit website, weather details of the current location are displayed. User can type any location name or zip code and select a preferred location from the drop-down of matching list. Weather details of that selected location will be displayed. User can request for any valid location and the weather details will be shown up. User can Add Locations to access weather easily at any given time without searching for location. User can set Settings/Preferences for preferred location, different units, time, and more formats. 

## Use Case Scenario 

<ol>
  <li>Select Location</li>
  <li>View Weather Forecast</li>
  <li>Add Location</li>
  <li>Select Location</li>
</ol>
<br>
[[img/UseCase-diagram.jpg|alt=use case scenario image]]

## System Technical Specification

\#|Requirement|Test
--|-----------|----
1|When the WeatherKit URL receives a request for the app, the system responds with the app entry point.|App homepage is displayed when request is received
2|The system presents weather details for the current location|Weather details are displayed on home page
3|The system presents a way to enter location information|Location input fields displayed on home page
4|The system presents weather details for a user-specified location|Weather details are displayed when new location selected
5|The system presents a way for the user to save location information for future visits|Save location button displayed on page
6|System presents a way for the user to set preferences for location and units.|Options panel displayed on page

## List of Steps

<ol>
    <li>Check internet is connected</li>
    <li>Launch the application 
        <ol>
            <li>Interface
                <ol>
                    <li>Design Layout</li>
                </ol>
            </li>
            <li>Launch Screen
                <ol>
                    <li>Establish secure connection to the remote server</li>
                    <li>Retrieve location
                        <ol>
                            <li>Retrieve if any preferred location is set by the user</li>
                            <li>If not, if location access is permitted retrieve the current location</li>
                            <li>If location access is not permitted, user provides permission to the app to access location and/or sets the location</li>
                        </ol>
                    </li>
                    <li>API call is made to access weather details for the location</li>
                </ol>
            </li>
            <li>Design layout with weather details passed by API</li>
        </ol>
    </li>
    <li>Select Location
       <ol>
           <li>Enter zip code or city name as location</li>
           <li>Matching options listed as a drop-down</li>
           <li>Select location from the available drop-down options</li>
           <li>API call is made to access weather details for the location</li>
           <li>Weather details are displayed</li>
       </ol>
    </li>
    <li>Add Location
       <ol>
           <li>Enter zip code or city name as location</li>
           <li>Matching options listed as a drop-down</li>
           <li>Select location from the available drop-down options</li>
           <li>Save the location for easy access to view weather details</li>
       </ol>
    </li>
    <li>Settings
       <ol>
           <li>Preferred location</li>
           <li>View Temperature in C, F, or both</li>
           <li>Units in Imperial (F, mph, in), Metric (C, km/h, mm), or Hybrid (C, mph, mm)</li>
           <li>Wind Direction Cardinal (N, S, E, W), or Degrees (0 – 360)</li>
           <li>Time Format (12/24 hr)</li>
       </ol>
    </li>
    <li>Close app</li>
</ol>

## Test Plan

<table>
   <thead>
     <th><strong>ID</strong></th>
     <th><strong>System Requirements</strong></th>
     <th><strong>ID</strong></th>
     <th><strong>Tests</strong></th>
   </thead>
   <tbody>
       <tr>
         <td>1</td>
         <td>Check internet is connected</td>
         <td>1</td>
         <td>Successfully internet connected</td>
       </tr>
       <tr>
         <td>2</td>
         <td>Launch the application</td>
         <td>2</td>
         <td>Ensure the application is launched successfully</td>
      </tr>
      <tr>
         <td>2.1</td>
         <td>Interface</td>
         <td>2.1</td>
         <td>Retrieve locally stored settings data</td>
      </tr>
      <tr>
         <td>2.1.1</td>
         <td>Design Layout</td>
         <td>2.1.1</td>
         <td>Ensure all elements are placed and visible appropriately as per screen</td>
      </tr>
      <tr>
         <td>2.2</td>
         <td>Launch Screen</td>
         <td>2.2</td>
         <td></td>
      </tr>
      <tr>
         <td>2.2.1</td>
         <td>Establish secure connection to the remote server</td>
         <td>2.2.1</td>
         <td>Successfully connected to the remote server</td>
      </tr>
      <tr>
         <td>2.2.2</td>
         <td>Retrieve location</td>
         <td>2.2.2</td>
         <td>Ensure a location is available to make the API call</td>
      </tr>
      <tr>
         <td>2.2.3</td>
         <td>API call is made to access weather details for the location</td>
         <td>2.2.3</td>
         <td>Post details are successfully retrieved and parsed</td>
      </tr>
      <tr>
         <td>2.3</td>
         <td>Design layout with weather details passed by API</td>
         <td>2.3</td>
         <td>Ensure details are placed in respective elements</td>
      </tr>
      <tr>
         <td>3</td>
         <td>Select Location</td>
         <td>3</td>
         <td>Ensure weather details of a selected valid location is displayed</td>
      </tr>
      <tr>
         <td>3.1</td>
         <td>Enter zip code or city name as location</td>
         <td>3.1</td>
         <td>Search all matching locations on user entry via the API call</td>
      </tr>
      <tr>
         <td>3.2</td>
         <td>Matching options listed as a drop-down</td>
         <td>3.2</td>
         <td>Ensure the search locations are shown in the drop-down element</td>
      </tr>
      <tr>
         <td>3.3</td>
         <td>Select location from the available drop-down options</td>
         <td>3.3</td>
         <td>Retrieve the location selection from the drop-down</td>
      </tr>
      <tr>
         <td>3.4</td>
         <td>API call is made to access weather details for the location</td>
         <td>3.4</td>
         <td>Post details are successfully retrieved and parsed</td>
      </tr>
      <tr>
         <td>3.5</td>
         <td>Weather details are displayed</td>
         <td>3.5</td>
         <td>Ensure details are placed in respective elements</td>
      </tr>
         <td>4</td>
         <td>Add Location</td>
         <td>4</td>
         <td>Ensure a location can be added for weather retrieval with ease</td>
      </tr>
      <tr>
         <td>5</td>
         <td>Settings </td>
         <td>5</td>
         <td>Set default values for ease of operations and store locally</td>
      </tr>
      <tr>
         <td>5.1</td>
         <td>Preferred location</td>
         <td>5.1</td>
         <td>Ensure using Select Location, a preferred location can be set</td>
      </tr>
      <tr>
         <td>5.2</td>
         <td>View Temperature in C, F, or both</td>
         <td>5.2</td>
         <td>Ensure the temperature is displayed in appropriate unit(s)</td>
      </tr>
      <tr>
         <td>5.3</td>
         <td>Units in Imperial (F, mph, in), Metric (C, km/h, mm), or Hybrid (C, mph, mm)</td>
         <td>5.3</td>
         <td>Ensure the weather details are displayed in selected units</td>
      </tr>
      <tr>
         <td>5.4</td>
         <td>Wind Direction Cardinal (N, S, E, W), or Degrees (0 – 360)</td>
         <td>5.4</td>
         <td>Ensure wind direction details are displayed in proper pattern</td>
      </tr>
      <tr>
         <td>5.5</td>
         <td>Time Format (12/24 hr)</td>
         <td>5.5</td>
         <td>Ensure time is shown in the set format</td>
      </tr>
   </tbody>
</table>

## Activity Diagram

[[img/ActivityDiagram - Part1.png|alt=activity diagram image]]


<br>On fulfilling successful requirements for the launch, 

<br>
[[img/ActivityDiagram - Part2.png|alt=activity diagram image after fulfilling launch requirements]]

## Class Diagrams

[[img/weatherKitLibrary-ClassDiagram.jpg|alt=library class diagram image]]

[[img/weatherKitLibraryModels-ClassDiagram.jpg|alt=library models class diagram image]]

## Sequence Diagram

[[img/weatherApp-sequence-diagram.jpeg|alt=sequence diagram image]]

## Entity Relationship Diagram

[[img/ERD Diagram.png|alt=entity relationship diagram image]]

## State Diagram

[[img/StateDiagram.PNG|alt=state diagram image]]

## Class Collaborator Responsibilities Diagrams

<table>
<tr>
  <th align="center" colspan="2">ILocationService</th>
</tr>
<tr>
  <td align="center">Responsibilities</td>
  <td align="center">Collaborators</td>
</tr>
<tr>
  <td>Finds matching locations<br>Adds location</td>
  <td>Location</td>
</tr>
</table>

<table>
<tr>
  <th align="center" colspan="2">Location</th>
</tr>
<tr>
  <td align="center">Responsibilities</td>
  <td align="center">Collaborators</td>
</tr>
<tr>
  <td>Holds the current location (name, zipcode)</td>
  <td>ILocationService<br>IWeatherService</td>
</tr>
</table>

<table>
<tr>
  <th align="center" colspan="3">WeatherDTO</th>
</tr>
<tr>
  <td align="center">Responsibilities</td>
  <td align="center">Collaborators</td>
</tr>
<tr>
  <td>Holds weather details to display</td>
  <td>IWeatherService</td>
</tr>
</table>

<table>
<tr>
  <th align="center" colspan="3">ILocalDbOperations</th>
</tr>
<tr>
  <td align="center">Responsibilities</td>
  <td align="center">Collaborators</td>
</tr>
<tr>
  <td>Reads settings from local store<br>Writes settings to local store</td>
  <td>Settings</td>
</tr>
</table>

<table>
<tr>
  <th align="center" colspan="3">Settings</th>
</tr>
<tr>
  <td align="center">Responsibilities</td>
  <td align="center">Collaborators</td>
</tr>
<tr>
  <td>Holds current settings for weather display<br>(Unit type, temperature, time format, preferred location)</td>
  <td>ILocalDbOperations<br>ILocationService</td>
</tr>
</table>

<table>
<tr>
  <th align="center" colspan="3">IWeatherService</th>
</tr>
<tr>
  <td align="center">Responsibilities</td>
  <td align="center">Collaborators</td>
</tr>
<tr>
  <td>Gets locations from API<br>Gets weather from API</td>
  <td>Location<br>WeatherDTO</td>
</tr>
</table>


## Task Object Responsibilities Diagram

|Task|Object|Responsibility|
|-----|-------|--------------|
|Find matching locations|findLocations(locationInput)|Search for location, return location details|
|Add location|addLocation(locationInput)|Add location to local data|
|Read settings from local store|readSettings()|Reads cookies, returns user settings|
|Write settings to local store|writeSettings(Settings)|Writes/updates cookies|
|Gets locations from API|getLocations()|Queries API for locations, returns json list|
|Gets weather from API|getWeather(location)|Queries API for location’s weather, returns json object representing weather|


## System Technical Requirements

**Technology used:** .Net Core 3.1, JavaScript, HTML, CSS,  <br/>
**IDE:** Visual Studio, <br/>
**Pre-Requisite:** Internet connection, browser (supports Chrome, Firefox, Edge) <br/>
**Min RAM:**  <br/>
**Local Data:** Cookies   <br/>

## API Calls

There are four different possible API calls that can be made by WeatherKit. Which one is used depends on what information is gathered from the user.<br>Sample JSON response and fields can be found here: [(link)](https://openweathermap.org/current#current_JSON).<br>
If geolocation data can be gathered from the user's browser or mobile device, a call can be made requesting the weather for the given longitude and latitude:<br>
`api.openweathermap.org/data/2.5/weather?lat={lat}&lon={lon}&appid={API key}`<br><br>
If the user enters a zip code into the input form, a call will be made requesting the weather for the given code:<br>
`api.openweathermap.org/data/2.5/weather?zip={zip code}&appid={API key}`<br><br>
If the user opts to enter a city and state instead:<br>
`api.openweathermap.org/data/2.5/weather?q={city name},{state code}&appid={API key}`<br><br>
If the user enters only a city and nothing else, then a query can still be made, but it may not be accurate if there are multiple cities by that name. This is not preferred, and may not be supported in the future (unless a search function is later implemented):<br>
`api.openweathermap.org/data/2.5/weather?q={city name}&appid={API key}`<br>

## Models

[[img/applicationModels.PNG|alt=application Models image]]

## Preliminary Interface Designs

[[img/Interface 1.png|alt=home page design]]
[[img/Interface 2.png|alt=weather page design]]