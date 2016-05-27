<TABLE  CELLPADDING=5>
    <TR> 
        <TH COLSPAN=5>Week 6</TH>     
    </TR>
    <TR> 
        <TH ROWSPAN=2>Jenny</TH> 
        <TD><b>Goals</b></TD> 
        <TD>Research basic concepts for project, gain understanding about necessary steps for implementation and how to divide up the project among team members</TD> 
    </TR> 

    <TR> 
        <TD><b>Accomplished</b></TD> 
        <TD>Research on Google Maps API, Google Maps in HTML and ajax, Python Flask, user-uploaded files to a webpage, and GPX display on Google Map. Created basic page with Google Map display, basic html file upload form, and tried (unsuccessfully) to create GPX track overlay in ajax </TD> 
    </TR> 
    <TR> 
        <TH ROWSPAN=2>Julie</TH> 
        <TD><b>Goals</b></TD> 
        <TD>(1) Help team outline Project Architecture, (2) realize personal, technical limitations for completing the project, (3) rent Garmin Unit from SSIL Lab to create small gpx files for testing</TD> 
    </TR> 

    <TR> 
        <TD><b>Accomplished</b></TD> 
        <TD>(1) In-class presentation of general project concept, (2) noted limited knowledge of Flask, Git, and Github Organization, (3) SSIL does not have Garmin units available for individual student rental (at least this week), needs to search in other places for test gpx files</TD> 
    </TR>  
    <TR> 
        <TH ROWSPAN=2>Nicole Hsieh</TH> 
        <TD><b>Goals</b></TD> 
        <TD>Research on related areas for projects
        </TD> 
    </TR> 

    <TR> 
        <TD><b>Accomplished</b></TD> 
        <TD>Research about Google Maps API. Other founds on research are posted on Home Page Wiki. 
        <BR>Tested on ix with a simple google map display to familiarize myself with the environment. 
        <BR><a href="http://ix.cs.uoregon.edu/~nhsieh/Project2/google_maps.html">Link</a> to example.</TD> 
    </TR> 
</TABLE>

<TABLE  CELLPADDING=5>
    <TR> 
        <TH COLSPAN=5>Week 7</TH>     
    </TR>
    <TR> 
        <TH ROWSPAN=2>Jenny</TH> 
        <TD><b>Goals</b></TD> 
        <TD>Create Basic working app which accepts file upload and displays google map with gpx track (taken from uploaded file) on the same page</TD> 
    </TR> 

    <TR> 
        <TD><b>Accomplished</b></TD> 
        <TD> Downloaded Flask and got it up and running. Created basic working app which accepts file upload and displays google map on the same page (file upload doesn't do anything, just exists) 
        </TD> 
    </TR> 
    <TR> 
        <TH ROWSPAN=2>Julie</TH> 
        <TD><b>Goals</b></TD> 
        <TD>Evaluate usefulness of the Google Maps API v. Leaflet for displaying GPX data, and look into other interesting map generators/geospatial calculations that can provide interesting, alternate usage of the application</TD> 
    </TR> 

    <TR> 
        <TD><b>Accomplished</b></TD> 
        <TD>Leaflet seems to be the most applicable/flexible route. Most geospatial calculations (heatmap, etc.) may be too technically advanced for the amount of time we have left.</TD> 
    </TR>  
    <TR> 
        <TH ROWSPAN=2>Nicole Hsieh</TH> 
        <TD><b>Goals</b></TD> 
        <TD>Set up Flask environment on IX and local host. Create upload html template and display gpx data.</TD> 
    </TR> 

    <TR> 
        <TD><b>Accomplished</b></TD> 
        <TD>Successfully set up Flask environment on IX and local host. Created upload.html, leaf.html - leaflet display.      
        <br>Researched on how to use jQuery with treehouse tutorials, and jQuery Documentations.
        <br>Attempted to display gpx data with jquery-showgpxtracks, GPX plugin for Leaflet, map box. However, it wasn't successful.
        <br> Have a very simple file upload page. Files can upload (save) to upload folder. And map displays when data are directly given, but not through upload. 
        </TD> 
    </TR> 
</TABLE>


<TABLE  CELLPADDING=5>
    <TR> 
        <TH COLSPAN=5>Week 8</TH>     
    </TR>
    <TR> 
        <TH ROWSPAN=2>Jenny</TH> 
        <TD><b>Goals</b></TD> 
        <TD>(Basically anything--this was the week my 415 and ARTD350 projects were due)</TD> 
    </TR> 

    <TR> 
        <TD><b>Accomplished</b></TD> 
        <TD> Ended up spending a few hours researching Leaflet.js and trying to figure out basically how it works. Got a very basic map working but didn't connect it with any other code
        </TD> 
    </TR> 
    <TR> 
        <TH ROWSPAN=2>Julie</TH> 
        <TD><b>Goals</b></TD> 
        <TD> Another group project (and being sick) took up most of the time for the week, no goals set up thus far except for clarifying previously written code from other teammates, and finally figuring out how to push/pull files from the Github repository via command line.
    </TR> 

    <TR> 
        <TD><b>Accomplished</b></TD> 
        <TD> Gained a clear understanding of current code, planned on making changes to the standard Bootstrap display for a more inviting UI. 
        </TD> 
    </TR>  
    <TR> 
        <TH ROWSPAN=2>Nicole Hsieh</TH> 
        <TD><b>Goals</b></TD> 
        <TD> - Get Leaflet gpx plugin working. 
        <br> - Path elevations. 
        <br> - Animations</TD> 
    </TR> 

    <TR> 
        <TD><b>Accomplished</b></TD> 
        <TD> Resolved flask server upload issues and got GPX map to successfully displayed.<br> <br> Experimented the path elevations, however, I don't think we will include elevation in our project anymore because it doesn't seem to be be relevant. (Note to self: discuss with others) We can add if there's enough time. 
        <BR>
        </TD> 
    </TR> 
</TABLE>


<TABLE  CELLPADDING=5>
    <TR> 
        <TH COLSPAN=5>Week 9</TH>     
    </TR>
    <TR> 
        <TH ROWSPAN=2>Jenny</TH> 
        <TD><b>Goals</b></TD> 
        <TD>Finish Animation
        <br> - Clean up webpage details 
        <br> - Documentation</TD> 
    </TR> 

    <TR> 
        <TD><b>Accomplished</b></TD> 
        <TD>Changed GPX display from Client to Server so that animation was easier--Almost got animation done
        <br> - made animation move at corresponding speeds to approximate speed of biker at each segment
        <br> - scaled total duration of animation to length of each ride 
        <br> - added Play, Pause, and Stop buttons 
        <br> - tried to add user-defined animation duration slider - incomplete (displayed slider value but did not connect to actual value. Set up the rest of the code so that if the one variable could be successfully sent, everything else would automatically work </TD> 
    </TR> 
    <TR> 
        <TH ROWSPAN=2>Julie</TH> 
        <TD><b>Goals</b></TD> 
        <TD>Figure out git, research & create a new custom stylesheet to make a better-looking application. Finish documentation, work on anything that needs to be fixed -namely, the animation duration slider- before final turn-in.</TD>
    </TR> 

    <TR> 
        <TD><b>Accomplished</b></TD> 
        <TD>Updated stylesheet, debugged navigation bar, finished Documentation and *attempted* to debug animation duration slider</TD> 
    </TR>  
    <TR> 
        <TH ROWSPAN=2>Nicole Hsieh</TH> 
        <TD><b>Goals</b></TD> 
        <TD> -Animation Finalization, <br> - testings, <br> - documentations</TD> 
    </TR>

    <TR> 
        <TD><b>Accomplished</b></TD> 
        <TD>Reorganized the GPX display method. Backend server now reads in the file in main flask app.py, then passes information along to Leaftlet.js for displays. <br>
        <br> Re-setup Flask on IX for Jenny <br>
        <br>Tested a few Leaflet animations
        <br> - Moving Markers - works <br>
          - Animated Marker - display works, animated marker moves near the line, but animations has problems from times to times. For instance, it may starts at random places, doesn't always move along line (path), sometimes marker moves diagonal to the angle. Problem is addressed in issue #6) <br>    
          - SNAKEIN - unsuccessful
        <br><br> Worked on documentations (wiki's)
        </TD> 
    </TR> 
</TABLE>