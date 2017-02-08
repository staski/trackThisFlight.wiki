# Welcome to the trackThisFlight wiki!

trackThisFlight allows you to review your flight using google maps. Using the chart range slider you may zoom into any detail of the track, display important data like speed, altitude and (true) track. It has been written in order to be able to analyze certain aspects of a flight, like steep turns and possibly landings. Pressing the button 'toggle display steep turns' will highlight all steep turns during the track (i.e. closed loops shorter than 2 minutes). Once you hover these highlighted loops, some information about the loop is displayed, allowing you to judge your maneuver. Displaying similar information for landings is still an open task.

To use it, download ttfGpx.js, ttfGpxUI.js, ttf.cs, trackThisFlight.html (or simply download the zip from GitHub)to any directory of your local PC. Then open trackThisFlight.html with your favorite browser. Or simply try it at  <http://www.venus-flytrap.de/fly/trackThisFlight.html>

* Not much attention has been spent on error handling or sanity checks and some simplifications have been made that will make the program fail

* The program has only been tested with track data from SkyDemon -- IOS version with an external tracker and Android version with data from a Samsung Galaxy S5

* This is basically a client program. All calculations are done within the browser. The only exceptions of course are the calls into google maps etc




