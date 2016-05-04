# Contents of the Project Proposal

## Purpose of the proposed system
The purpose of the proposed system is to visualize GPS tracking data in a simple and effective manner in order to make it more accessible to users. It will accept GPX tracks and clearly display the data in the form of an animated path. 

## Stakeholders
Users:
* Bikers, drivers, runners, and other travelers who want to track their routes; such travelers shall be referred to as "bikers" throughout this document.

Other stakeholders:
* Family and friends of the travelers who want to look at the traveler's route for entertainment purposes

## System context
Our application will require Google Map API and the Gmaps Heatmap plugin.
* For the Google Maps API, we will send the GPX longitude and latitude points to the API to draw the path that the bikers took. 
* For the heat map we will use the Gmaps Heatmap (gmaps-heatmap.js). Configurations options are passed to the plugin in a configuration object, such as scaleRadius, radius, and useLocalExtrema. 



## Behavioral requirements

* The user will be able to upload a GPX file, and the system will visualize the tracks on the map by showing paths that corresponds to the paths in the GPX file. 
* There will be a scroll bar which controls the time variable, and the path shall move forward and backwards in accordance with the position of the time bar.
* When no file has been uploaded, the map will still be displayed but there will be no paths, and the animation scroll bar will have no affect on the display.
* For more potential functionalities, see "Future versions" section.

## Other requirements

System must be able to handle GPX files. There will not need to be different interfaces for general users vs administrators; all users will have the same capabilities. 

[Many requirements of a software system may not be described as required behaviors for particular use cases. This includes in particular certain negative or restrictive requirements, such as Only authorized dispatchers may view ride requests other than their own. In addition, non-behavioral requirements may include properties about the development, build, or deployment processes, which are not directly visible to users of the system.]


## Value

It is worthwhile for bikers to track their progress and be able to easily see it clearly displayed for a number of reasons. First of all, they can see how far and fast they rode, which may help to inform future decisions about what routes to take in future rides, etc. In addition, this is a good foundation for a later version which could incorporate live data. Once the system handles live data, it can also be helpful for safety reasons, so others can track the biker's progress as they go.

## Design Concept
Consider this a brief argument that your project is feasible given your resources, including time available. Usually this will include:
* Architectural design sketch. By “sketch” I do not necessarily mean a diagram, although a diagram may be useful. With or without a diagram, there should be a brief textual description of what the major components of your system are, and how you plan to build them (e.g., you might say that a data store will be implemented as a module wrapping an interface to MySQL).

Main dependencies:
* path animation depends on path data
* path data display depends on working google map display
* path display depends on path data stored in SpatiaLite database

Software architecture:
* We are hoping to making this application as modular as possible so that we can independently work on each module.
* Modules:
   - Front-end Web design (Independent)
   - SpatiaLite Database (Independent)
   - Drawing the path with Google Map API
      - Will be dependent on the SpatiaLite database because it needs to load the data from the database to connect with the Google API 
      - However, basic Google Map API set up shouldn't have any dependencies.



Major Risks:
* We don't all have experience building an interactive application involving google maps, GPX data, the SpatiaLite database, heat maps, time-based animations, or file uploads onto a webpage
* We feel relatively confident about creating the web interface itself, but not confident about most of the functionality
* The size of the file being uploaded will definitely be a limitation, and we are not yet sure how that will affect the outcome of our project