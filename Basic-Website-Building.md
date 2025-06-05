# Leaflet
## [Leaflet Documentation](https://leafletjs.com/reference.html)
* Open-source JS library for mobile-friendly interactive maps
* Create a map object in a div (params: coordinates, zoom level)
* Place on map polygons (highlight an area), popups (pins, indicate start/end), alerts (small window to display building name/hours/etc.)
* [FABULOUS tutorials!](https://leafletjs.com/examples.html)
* Map tiles are the small square images (like puzzle pieces) that make up the background image. They get loaded as you move or zoom. A tile layer is a collection of map tiles. These will come from a tile provider (Google Maps)
* [Overlays](https://leafletjs.com/examples/overlays/) may be used for adding building drawings/outlines/shapes. 3 types of overlays: `ImageOverlay`, `VideoOverlay`, and `SVGOverlay` (for vectors)

## [Using GeoJSON with Leaflet](https://leafletjs.com/examples/geojson/)
* GeoJSON is a format for encoding a variety of geographic data structures, GeoJSON objects are added to the map through a GeoJSON layer
* Can map points! Sounds promising...
* [Example](https://leafletjs.com/examples/geojson/example.html)
* Custom [map planes](https://leafletjs.com/examples/map-panes/) may be helpful for avoiding clutter when displaying hazard zones, buildings, and paths all at once. Lets us control visibility and drawing order 

## [Leaflet Routing Machine (video)](https://www.youtube.com/watch?v=VVj1LeHDd8U)
* Plugin for routing between start and end points!! HELL YEAH
* [GitHub repo](https://github.com/perliedman/leaflet-routing-machine)
* Start and end points are defined at marker objects (waypoints)
* 
```Javascript
L.Routing.control({
  waypoints:[
    L.latLng(startLat, startLong),
    L.latLng(endLat, endLong),
  ]
})```



