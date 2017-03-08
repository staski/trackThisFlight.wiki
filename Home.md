# Welcome to the trackThisFlight wiki!

trackThisFlight allows you to review your flight using google maps. It allows you to analyze certain aspects of a flight, like steep turns. Pressing the button 'toggle display steep turns' will highlight all steep turns during the track (i.e. loops closed within 90 seconds). Hovering over these loops, displays additional information. 
Inspecting landings in a similar way is on the wish list.

To use the program, download ttfGpx.js, ttfGpxUI.js, ttf.cs, trackThisFlight.html (or simply download the zip from GitHub)to any directory of your local PC. Then open trackThisFlight.html with your favorite browser. Or simply try it at  <http://www.venus-flytrap.de/fly/trackThisFlight.html>
You may then select any locally stored flight track (.gpx File) from the file dialogue.  


### Caveats
* Not much attention has been spent on error handling or sanity checks and some simplifications have been made that may make the program fail

* The program has only been tested with track data from SkyDemon's IOS version with an external GPS-tracker and the Android version with GPS-data from a Samsung Galaxy S5

* The only server requests being made are calls against google maps API and loading some js libraries. No track data is transferred somewhere else




