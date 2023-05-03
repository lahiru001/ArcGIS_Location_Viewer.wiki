I started developing this project with the MVC architecture pattern.

1. The first step was to create a GitHub repository. Then create a Unity project(HDRP) and add it to the GitHub repository.
2. Set up ArcGIS SDK for unity according to ArcGIS maps guidelines.(https://developers.arcgis.com/unity/get-started/).
3. Wireframe created on Figma. https://www.figma.com/file/9xg9Yc0RrSQCprdmXhpVIv/ArcGIS-Map---wireframe?node-id=0-1

## Making the UI.
   Create a Head bar(a panel) containing a combobox(dropdown menu) with predefined locations and showing altitude, longitude, latitude, and time. Also 
   a slidebar to change the time of day, changing the sun's position.


## Classes
### MapCreator
   This is the main class with contains all of the functionalities of ArcGIS Map SDK. 
   (https://developers.arcgis.com/unity/maps/tutorials/display-a-map-api/)
   
   **There are two functions created additionally on this class**

   **SetGeoPosition(double longitude, double latitude, double altitude)** function
   This function is called by the MapController class. When the User select a location as input text or by the dropdown menu, the longitude, latitude 
   and altitude values of that location are passed to this method and then set it on map functionalities.
   
   `public void SetGeoPosition(double longitude, double latitude, double altitude)//Set Geo position according to the user inputs`
    `{`
        `ArcGISPoint geographicCoordinates = new ArcGISPoint(longitude, latitude, altitude, ArcGISSpatialReference.WGS84());`
        `cameraLocationComponent.Position = geographicCoordinates;`
        `Debug.Log("##MAPCREATOR FUNCTION>> Altitude :" + altitude + "Longitude :" + longitude + "Latitude :" + latitude);`
    `}`

   
   **CheckGeoPositionChanges()** function
   This function is called by the Update() function, Check whether there are any changes of location by a user action(move the map). If there are any 
   changes, then update those changes by displaying values(latitude, longitude, altitude) on the header bar. 
   
   `public void CheckGeoPositionChanges()`
    `{//Check whether there are any changes of location by a user action(move the map).`
    `//If there are any changes, then update those changes on displaying values(latitude,longitude,altitude) on headbar.`

        `if (((cameraLocationComponent.Position.X != longitude)||(cameraLocationComponent.Position.Y != latitude))|| (cameraLocationComponent.Position.Z != altitude))//(cameraLocationComponent.Position.Y != latitude) || (cameraLocationComponent.Position.Z != longitude)`
        `{`
            `double longitudeLocal = cameraLocationComponent.Position.X;`
            `double latitudeLocal = cameraLocationComponent.Position.Y;`
            `double altitudeLocal = cameraLocationComponent.Position.Z;`
            `bool t = (cameraLocationComponent.Position.X != longitude);`
            `mapController.UpdateGeoPosition(MapController.DataUpdater.MapCreator, longitudeLocal, latitudeLocal, altitudeLocal);`
           
            `longitude = cameraLocationComponent.Position.X;`
            `latitude = cameraLocationComponent.Position.Y;`
            `altitude = cameraLocationComponent.Position.Z;`

            
        `}`
    `}`
  

### MapController
   This class act as the Controller in the MVC pattern. 
   **UpdateGeoPosition(DataUpdater dataUpdater, double longitude, double latitude, double altitude)** function.
   This function is called on both UIManager and MapCreator classes to update the location date. If the data comes from UIManager class, then the data is updated on MapCreator class, If the data comes from MapCreator class, then the data is updated on UIManager class.

 `public void UpdateGeoPosition(DataUpdater dataUpdater, double longitude, double latitude, double altitude)`
    `{`
        `if (dataUpdater == DataUpdater.UI && mapCreator!=null)`
        `{//If geo position updates come from UIManager class (user input), update geo position values of MapCreator Class`
            `Debug.Log("UpdateGeoPosition 1");`
            `mapCreator.SetGeoPosition(longitude, latitude, altitude);`
        `}`
        `else if (dataUpdater == DataUpdater.MapCreator && uiManager != null)`
        `{//If geo position updates come from MapCreator Class (user input), update geo position values of UIManager class`
            `Debug.Log("UpdateGeoPosition 2");`
            `uiManager.SetGeoValues(longitude, latitude, altitude);`
        `}`

    `}`



### UIManager
This class acts as the view of the MVC pattern and is used for Managing all of the functionalities of the UI.
 
**ReadValuesFromInput()** function
This function is called when the user input longitude, latitude and altitude values manually

`public void ReadValuesFromInput()`
    `{   //Read input and call UpdateLatitude function;`

        `mapController.UpdateGeoPosition(MapController.DataUpdater.UI, double.Parse(longitudeInput.text), double.Parse(latitudeInput.text), double.Parse(altitudeInput.text));`
    `}`

**OnDropdownValueChanged(int index)** function
This is executed when any changes of the dropdown menu.

`private void OnDropdownValueChanged(int index) //Execute when any changes of dropdown menu`
    `{`
        `Location selectedLocation = locations[index];`
        `double longitude = selectedLocation.longitude;`
        `double latitude = selectedLocation.latitude;`
        `mapController.UpdateGeoPosition(MapController.DataUpdater.UI, longitude, latitude, double.Parse(altitudeInput.text));`
    `}`

**SliderOnOffTimerExecution()** function
This function is used to turn off the slider when there are no changes within 5 seconds. It runs on the Update method.

`private void SliderOnOffTimerExecution()`
    `{`
        `if (timerStarted)`
        `{`
            `timer += Time.deltaTime;`
            `if (timer >= updateAfterSeconds)//After 5 seconds the timer is off and slider is deactive`
            `{`
                `//reset timer`
                `timer = 0;`
                `timeMovingSliderPanel.SetActive(false);`
            `}`
        `}`
    `}`

**StartTimer()** function
This is user to reset and start the timer for the slider

 `public void //Reset and start timer`
    `{`
        `timerStarted = true;`
        `timer = 0f;`
 `}`

**MoveAndDisplayTimeWithSun(float sliderValue)** function
This is used to change to the time and sun position according to the slider input.

`public void MoveAndDisplayTimeWithSun(float sliderValue) `
    `{`
        `//move and display the time`
        `float displayTimeInSec = sliderValue * 86400; //Here 86400 comes from >> 24 x 60 x 60 which is 24hours in seconds`
        `TimeSpan timeSpan = TimeSpan.FromSeconds(displayTimeInSec);`
        `String formattedTime = timeSpan.ToString(@"hh\:mm\:ss");`
        `timeDisplayingText.text = formattedTime; // display the time on headbar`

        `//move the sun`
        `mapController.SunTransform(displayTimeInSec);`
    `}`

### DataManager
This class is used to store a few predefined location data.

### SunController
This class used to control the sun's transform

**MoveTheSunAccordingToTime(float time)** function
This function used to rotate sun according to the given time

`public void MoveTheSunAccordingToTime(float time)``
    `{`
        `//To rotate(Sun) 1 degree, time should move 240 seconds ### (360/86400) = 1/240`
        `float gap = -90f;`
        `float movement = (1f / 240f) * time + gap;`
        `transform.rotation = Quaternion.Euler(movement, 0f, 0f);`
        `//transform.Rotate(movement, 0f, 0f, Space.Self);`
        `Debug.Log("MoveTheSunAccordingToTime time: "+ time + " movement "+ movement);`
    `}`

### Location
This is the Class of the Location Object.



