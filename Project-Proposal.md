# Contents of the Project Proposal

## Purpose of the proposed system
The purpose of the proposed system is to visualize GPS tracking data in a simple and effective manner in order to make it more accessible to users. It will accept GPX tracks and clearly display the data in the form of an animated path. 

## Stakeholders
Users:
* Bikers, drivers, runners, and other travelers who want to track their routes; such travelers shall be referred to as "bikers" throughout this document.

Other stakeholders:
* Family and friends of the travelers who want to look at the traveler's route for entertainment purposes

## System context
Your software will generally exist in a context of other software, hardware, and human systems. This might include:
* For a video game: Hardware and software platforms (e.g, Xbox, Occulus Rift, Unity) on which the game will run, or distribution through Steam.
* For a web application: Hosting platform, either specifically (e.g., Digital Ocean, AWS, Heroku) or the characteristics that your hosting platform must have (e.g., support for Python 3 and SQLite).
* For any application that uses an external service or API like the Google Maps API: What information your application sends to the API or service and what it receives.


## Behavioral requirements

* The user will be able to upload a GPX file, and the system will visualize the tracks on the map by showing paths that corresponds to the paths in the GPX file. 
* There will be a scroll bar which controls the time variable, and the path shall move forward and backwards in accordance with the position of the time bar.
* For more potential functionalities, see "Future versions" section.


A requirement like “when the user pushes the red button, the wheels fall off the cart” is behavioral. A requirement like “the system can easily be reconfigured for extraterrestrial navigation” is non-behavioral. (The common term “non-functional requirements” is not quite the same as non-behavioral, and in fact is not very well defined, but often covers some of the same properties.

Organize behavioral requirements into use cases. Each use case involves at least one user attempting to perform some action (e.g., request a ride) to meet some goal. More than one behavioral requirement may be grouped under one use case, and sometimes a single behavior may be part of more than one use case. Factor appropriately so that a behavioral requirement is described only once even if it is referenced in more than one use case.

## Other requirements
Many requirements of a software system may not be described as required behaviors for particular use cases. This includes in particular certain negative or restrictive requirements, such as Only authorized dispatchers may view ride requests other than their own. In addition, non-behavioral requirements may include properties about the development, build, or deployment processes, which are not directly visible to users of the system.


## Value
Why is the system you plan to build worthwhile? What is its value to the stakeholders described above? For a SafeRide app, this would be a short explanation of how the application will benefit riders and dispatchers. For a game, it would be a short explanation of what will be attractive and unique about the game.


## Design Concept
Consider this a brief argument that your project is feasible given your resources, including time available. Usually this will include:
* Architectural design sketch. By “sketch” I do not necessarily mean a diagram, although a diagram may be useful. With or without a diagram, there should be a brief textual description of what the major components of your system are, and how you plan to build them (e.g., you might say that a data store will be implemented as a module wrapping an interface to MySQL).
* Main dependencies. These may be at the level of subsystems and major components, but usually they will be most useful at the level of features or capabilities of those components (feature X of component C requires capability Y of component D), because dependencies at this level help determine potential build orders.
* Roughly assessment of the work and risk of each major component. Where there is most risk, it may be useful to break down the work and risk by feature (e.g., “we are confident of building a basic 2D scatter plot quickly, but consider the 3D holographic display a risk for completion in the second week”).