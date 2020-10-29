# Welcome to the WeatherKit wiki!

WeatherKit is easy to use, lightweight, flexible application to view weather forecasts. Its continuous integration helps know the weather of any location(s) at any time in different units and formats.

## Scope 

WeatherKit provides an easy way to access weather from anywhere using any device with the access of internet and a browser. WeatherKit is free to use and does not require any login. It stores the user preferences on the device, making it easy for future usage. 

WeatherKit uses OpenWeatherMap and Weatherbit APIs, a combination of the best API’s to enhance user experience and functionality of WeatherKit. WeatherKit found many customers are used to a temperature unit and prefer to know temperature in same unit, despite another unit may be used locally. To facilitate this, WeatherKit provides a unique optional feature to show temperature in Celsius and Fahrenheit.  

In the next version, WeatherKit will store data centrally making it easy for users to login from any device synchronizing the preferences.

## Project Details 

### User Narrative: 

**WeatherKit** is a way for users to check the weather forecast and other details in respect to the location. Temperature will be shown in Celsius and Fahrenheit along with rise and set time of sun and moon and other details. 

Assumptions: 

1. User has a device (computer/laptop/mobile/tablet/etc)  
2. User device has access to a web browser 
3. User device’s browser has access to internet  

User wants to check the weather forecast of current and other cities. On visiting the WeatherKit website, weather details of the current location are displayed. User can type any location name or zip code and select a preferred location from the drop-down of matching list. Weather details of that selected location will be displayed. User can request for any valid location and the weather details will be shown up. User can Add Locations to access weather easily at any given time without searching for location. User can set Settings/Preferences for preferred location, different units, time, and more formats. 

## Use Case Scenario 

add img

## List of Steps 
1. Check internet is connected 
2. Launch the application
ADD STEPS

## Tests 

<table>
   <thead>
     <th><strong>ID</strong></th>
     <th><strong>System Requirements</strong></th>
     <th><strong>ID</strong></th>
     <th><strong>Tests</strong></th>
   </thead>
   </tbody>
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
<td>Design Layout</td>
         <td>2.1.1</td>
         <td>Ensure all elements are placed and visible appropriately as per screen</td>
      </tr>
      <tr>
         <td>3.3</td>
<td>Design Layout</td>
         <td>2.1.1</td>
         <td>Ensure all elements are placed and visible appropriately as per screen</td>
      </tr>
      <tr>
         <td>3.4</td>
<td>Design Layout</td>
         <td>2.1.1</td>
         <td>Ensure all elements are placed and visible appropriately as per screen</td>
      </tr>
      <tr>
         <td>3.5</td>
<td>Design Layout</td>
         <td>2.1.1</td>
         <td>Ensure all elements are placed and visible appropriately as per screen</td>
      </tr>
         <td>4</td>
<td>Design Layout</td>
         <td>2.1.1</td>
         <td>Ensure all elements are placed and visible appropriately as per screen</td>
      </tr>
      <tr>
         <td>5</td>
<td>Design Layout</td>
         <td>2.1.1</td>
         <td>Ensure all elements are placed and visible appropriately as per screen</td>
      </tr>
      <tr>
         <td>5.1</td>
<td>Design Layout</td>
         <td>2.1.1</td>
         <td>Ensure all elements are placed and visible appropriately as per screen</td>
      </tr>
      <tr>
         <td>5.2</td>
<td>Design Layout</td>
         <td>2.1.1</td>
         <td>Ensure all elements are placed and visible appropriately as per screen</td>
      </tr>
      <tr>
         <td>5.3</td>
<td>Design Layout</td>
         <td>2.1.1</td>
         <td>Ensure all elements are placed and visible appropriately as per screen</td>
      </tr>
      <tr>
         <td>5.4</td>
<td>Design Layout</td>
         <td>2.1.1</td>
         <td>Ensure all elements are placed and visible appropriately as per screen</td>
      </tr>
      <tr>
         <td>5.5</td>
<td>Design Layout</td>
         <td>2.1.1</td>
         <td>Ensure all elements are placed and visible appropriately as per screen</td>
      </tr>
   </tbody>
</table>

## Activity Diagram of the app: 

add img

On fulfilling successful requirements for the launch, 

add img

## Class Diagrams 

## Sequence Diagram of the app: 

add img

[Team Charter](Team-Charter)


