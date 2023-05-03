I started developing this project with the MVC architecture pattern.

1. The first step was to create a GitHub repository. Then create a Unity project(HDRP) and add it to the GitHub repository.
2. Set up ArcGIS SDK for unity according to ArcGIS maps guidelines.(https://developers.arcgis.com/unity/get-started/)

## Making the UI.
   Create a Head bar(a panel) containing a combobox(dropdown menu) with predefined locations and showing altitude, longitude, latitude, and time. Also 
   a slidebar to change the time of day, changing the sun's position.


## Classes
### MapCreator
   This is the main class with contains all of the functionalities of ArcGIS Map SDK. 
   (https://developers.arcgis.com/unity/maps/tutorials/display-a-map-api/)
   
   **SetGeoPosition(double longitude, double latitude, double altitude)** function
   This function is called by the MapController class. When the User select a location as input text or by the dropdown menu, the longitude, latitude 
   and altitude values of that location are passed to this method and then set it on map functionalities.
   
   `public void SetGeoPosition(double longitude, double latitude, double altitude)//Set Geo position according to the user inputs
    {
        ArcGISPoint geographicCoordinates = new ArcGISPoint(longitude, latitude, altitude, ArcGISSpatialReference.WGS84());
        cameraLocationComponent.Position = geographicCoordinates;
        Debug.Log("##MAPCREATOR FUNCTION>> Altitude :" + altitude + "Longitude :" + longitude + "Latitude :" + latitude);
    }`

   **CheckGeoPositionChanges()** function
   This function is called by the Update() function, Check whether there are any changes of location by a user action(move the map). If there are any 
   changes, then update those changes by displaying values(latitude, longitude, altitude) on the header bar. 
   
   `public void CheckGeoPositionChanges()
    {//Check whether there are any changes of location by a user action(move the map).
    //If there are any changes, then update those changes on displaying values(latitude,longitude,altitude) on headbar.

        if (((cameraLocationComponent.Position.X != longitude)||(cameraLocationComponent.Position.Y != latitude))|| (cameraLocationComponent.Position.Z != altitude))//(cameraLocationComponent.Position.Y != latitude) || (cameraLocationComponent.Position.Z != longitude)
        {
            double longitudeLocal = cameraLocationComponent.Position.X;
            double latitudeLocal = cameraLocationComponent.Position.Y;
            double altitudeLocal = cameraLocationComponent.Position.Z;
            bool t = (cameraLocationComponent.Position.X != longitude);
            mapController.UpdateGeoPosition(MapController.DataUpdater.MapCreator, longitudeLocal, latitudeLocal, altitudeLocal);
           
            longitude = cameraLocationComponent.Position.X;
            latitude = cameraLocationComponent.Position.Y;
            altitude = cameraLocationComponent.Position.Z;

            
        }
    }`
  

### MapController
### UIManager
### DataManager
### SunController
### Location


