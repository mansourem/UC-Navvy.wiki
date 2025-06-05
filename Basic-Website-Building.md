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
* Start and end points are defined at marker objects (waypoints):
```JavaScript
L.Routing.control({
  waypoints:[
    L.latLng(startLat, startLong),
    L.latLng(endLat, endLong),
  ]
}).addTo(Map);
```
* Calculates distance, time, and displays step-by-step directions
* This has so much built-in functionality. If we can use this, it would make our lives so much easier.
* Can drag and drop start/end points and automatically re-routes

## [Leaflet Map Routing JavaScript App (video)](https://www.youtube.com/watch?v=F8dnYNTncoU)
* Sounds similar to Routing Machine. I'll have to research more before deciding which is better
* The video walks though building the app from scratch, which is valuable

## [Leaflet from Basic to Advanced (crashcourse playlist)](https://www.youtube.com/playlist?list=PLyWyQBSWLw1NH1wsA0wkSMTlQ45P0AqCj)
* 29 videos. Has videos on Routing Machine, GeoJSON

<br><br>
# API Basics
## [REST API vs GraphQL vs SOAP (GeeksForGeeks)](https://www.geeksforgeeks.org/rest-api-vs-graphql-vs-soap/)
* REST=Representational State Transfer, most common
* Let's not use SOAP. Firebase uses a REST-like structure under the hood

## [What is an API? (podcast episode)](https://hot-girls-code.com/podcast/68-what-is-an-api)
* APIs are how different software and apps "talk" to each other. APIs are little messengers
* Analogy: You go to a restaurant and read the menu. What you see on the menu is not the actual meal, and the menu does not cook the food, it just tells you what the options are and how to customize (extra cheese, spicy scale, etc.). The menu is API documentation. When you decide on your order, you do not walk to the kitchen and tell them; you tell the server what you want. The server is the API and tells the kitchen (the backend system). When done, the server brings your meal back to you (API returns result)

<br><br>
# HTML Basics
HTML stands for "hypertext markup language." A markup language describes layout. It is not "run" like a Python or C++ script. HTML is what ALL browsers read and use the render pages. Every single website is HTML.

## [HTML Tutorial (W3Schools)](https://www.w3schools.com/html/default.asp)
* [Basic examples](https://www.w3schools.com/html/html_basic.asp)
* I think this is one of the best resources for learning HTML basics
* [HTML Divs](https://www.w3schools.com/html/html_div.asp) are very important
* [Styles](https://www.w3schools.com/html/html_styles.asp) are how we define how an element (a header, for example) looks. Allows us to change color, font, size, etc. Color, font, and size are all CSS properties.
* [HTML Styles - CSS](https://www.w3schools.com/html/html_css.asp)
* Some more [advanced examples](https://www.w3schools.com/html/html_examples.asp)

## [HTML in 100 Seconds (video)](https://www.youtube.com/watch?v=ok-plXXHlWw&list=PL0vfts4VzfNiI1BsIK5u7LpPaIDKMJIDN&index=92)
* Tag text to describe what it is (header1, header3, body, etc.)
* Children (other HTML elements) can be nested inside

<br><br>
# CSS Basics
CSS stands for "cascading style sheets." They are where you can control element styles in one place! (Like a variable)

## [CSS Tutorial (W3Schools)](https://www.w3schools.com/css/default.asp)
* CSS is the language we use to style an HTML document
* Tutorials/examples just like HTML one above

## [CSS in 100 Seconds (video)](https://www.youtube.com/watch?v=OEV8gMkCHXQ&list=PL0vfts4VzfNiI1BsIK5u7LpPaIDKMJIDN&index=94)
* CSS makes websites pretty
* CSS and HTML are besties for life

<br><br>
# React
React is a JavaScript library used for building interactive user interfaces

## [Please explain React like I'm 5 (Reddit)](https://www.reddit.com/r/learnprogramming/comments/8yi54n/please_explain_what_react_is_like_im_5/)
* Answered a LOT of questions I had (and ones I didn't have).
* DOM = Document Object Model. A page's DOM is a tree-structured, in-memory representation of an HTML document. It's not the HTML itself, it's a live object-oriented API
* "Let's say I have many web pages, and on each web page I have the same table but with different values. It's going to get tedious real quick. It would be great if there were a way to build the layout of the table once instead of writing this markup over and over again. Enter React."
* React lets you make UI objects (called "components")

## [React Documentation - Quick Start](https://react.dev/learn)
* React components are JavaScript functions that return markup:
``` JavaScript
function MyButton() {
  return (
    <button>I'm a button</button>
  );
}
```
* Now that you’ve declared MyButton, you can nest it into another component:
``` JavaScript
export default function MyApp() {
  return (
    <div>
      <h1>Welcome to my app</h1>
      <MyButton />
    </div>
  );
}
```
* Fabulous resource. Has embedded, interactive windows to try it yourself
* [Build Tic-Tac-Toe tutorial](https://react.dev/learn/tutorial-tic-tac-toe)

## [React in 100 Seconds (video)](https://www.youtube.com/watch?v=Tn6-PIqc4UM)
* JS functions return HTML
* States and hooks, current state, reactive state
* The magical part of React, is not React itself, but the HUGE community of users. There are plugins for SO MANY things!

<br><br>
# Bootstrap
Bootstrap is a popular open-source front-end framework that provides prebuilt HTML, CSS, and JavaScript components. It saves you a lot of work building components from scratch. It also provides a responsive functionality, but I need to learn more about it...

## [What is Bootstrap? (Reddit)](https://www.reddit.com/r/learnprogramming/comments/5mdp0a/what_is_bootstrap/)
* Great house building analogy
* Many describe it as a "CSS framework" or "CSS made easy"

## [Bootstrap Documentation - Get Started](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
* Not the most beginner-friendly/readable...

<br><br>
# Miscellaneous
## [How I'd Learn Web Development If I Could Start Over (video)](https://www.youtube.com/watch?v=TG6XSFeOT3g)
* Ehh not that valuable. He just talks about courses/mindset, not actual tools...

## [100+ Web Development Things you Should Know (video)](https://www.youtube.com/watch?v=erEgovG9WBs)
* Easy watch, highly recommend
* Starts from the basics, what is internet?




