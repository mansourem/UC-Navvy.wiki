Google Map Embedding
**TO EMBED MAP INTO HTML**
1. Go to Google Cloud Console
2. Enable the Google Maps Java Script API.
3. Generate an API Key

**TO ADD THE MAP TO THE WEBSITE**

In the HTML File, we will add the following script (Or something similar - This is the example I cross-referenced with Copilot)
       - <script src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&callback=initMap" async defer></script>
       - Replace the YOUR_API_KEY with the actual key.

***For this, you can also go to Google maps, click Share -> Embed Map and it will show the HTML link that is able to be copied.

Add the <div element where the map will be displayed (Example Code)
       - <div id="map" style="height: 500px; width: 100%;"></div>

In JavaScript, initialize the map (Example Code): 
       - function initMap() {
    var map = new google.maps.Map(document.getElementById("map"), {
        center: { lat: 37.7749, lng: -122.4194 }, // Example coordinates
        zoom: 12
    });
}

Add the **Google Maps Marker** Function to place icons:
       - var marker = new google.maps.Marker({
    position: { lat: 37.7749, lng: -122.4194 },
    map: map,
    icon: "https://maps.google.com/mapfiles/ms/icons/red-dot.png" // Custom icon
});

Use the **Google Maps Polyline** Function to Draw Paths: 
       - var walkPath = new google.maps.Polyline({
    path: [
        { lat: 37.7749, lng: -122.4194 },
        { lat: 37.7849, lng: -122.4094 }
    ],
    geodesic: true,
    strokeColor: "#FF0000",
    strokeOpacity: 1.0,
    strokeWeight: 2
});
walkPath.setMap(map);

For Notifications, we can use WebSockets or Firebase

*We can do most of these operations solely with Google Maps API, But we can embed others. Like the Waze Transport SDK (Allows integration with Waze's Real time traffic Data) Firebase/Websockets (For construction reports and notifications)*


**LINKS FOR RESOURCES AND SUPPORT**

https://developers.google.com/maps/documentation/javascript/add-google-map

https://www.youtube.com/watch?v=KIC0OK9nKXY


