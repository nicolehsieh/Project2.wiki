# Scope of Project

## 2.1 Version
This is the first version for the system. Version 1.0 will be a minimum viable product. 

## 2.2 Vision
The vision for the system is to have an app that allows users to visualize their progress on a animated map and be able to share with family and friends.

## 2.3 Overview

### 2.3.1 Goal:
The goal of this project is to create a web-based application to visualize GPX tracks on a map.

### 2.3.2 GPX Upload
User can upload a GPX file and be able to map out the path they took based on the longitudes and latitudes points recorded in the GPX file. 


## 2.4 Development time frame: 4 weeks

Week 1: Project plan and design

Week 2: Front-end upload page, displaying data on map

Week 3: Data extraction and animations

Week 4: Modules integrations


## 2.5 Minimum Viable Product: basic system requirements

#### 2.5.1 User-Interface

a. Navigation Bar <br>
b. Grids  <br>
c. Mobile Compatibility <br>

### 2.5.2 File Upload Page:
a. File upload form <br>
b. Accept GPX files<br>
c. Server safely upload files before storing file directly on the filesystem <br>
d. Store the uploaded files into the UPLOAD_FOLDER <br>
e. Submit button - sends data for secure storage and manipulations <br>

### 2.5.3 Display GPX Track
a. Display uploaded GPX track<br>
b. Play Button - start/play animation<br>
c. Pause Button - pause animation, when click Play Button track will continue from where it paused <br>
d. Stop Button - end animation, when click on Play Button track will begin from the start of the path. <br>
<br>

### 2.5.4 Back-end
a. Flask web microframework <br>

### 2.5.5 Libraries
a. Bootstrap<br>
b. Google hosted jQuery<br>
c. Leaflet.js<br>
d. Python gpxpy<br>
e. Python arrow<br>


### 2.5.6 Languages 
a. Python<br>
b. HTML<br>
c. JavaScript<br>
d. CSS<br>
