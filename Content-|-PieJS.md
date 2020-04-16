The following content for piejs is/has been available for 1.0+
## pie.js
*  Main pie.js file which contains combined and easy to read and interpret JS file - Recommended to use in production

## form.js
*  Easy to read and interpret JS file for form data manipulation and form behavior control.

## Included third party files
### include/jQuery-3.4.1/jQuery.js
*  Include folder contains dependencies that are needed for parts of the pie.js functionality. Inside this folder are files like JQuery(version 3.4.1 shipped along)

## Location plugins
### location/geolocation.js
*  The Geolocation plugin allows the user to provide their location to web applications. In most cases and for privacy concerns, the user is asked for permission to report location information. Geolocation is most accurate for devices with GPS and is mostly served over the https: protocol.
### location/history.js
*  The history JavaScript plugin contains URLs visited by a user a user can choose to go back or forward to previously loaded elements or URLs Important note.
The history functions can be useful in building applications that need to move back or forward in calculated single or double steps.
### location/redirect.js
*  A redirect does what it says; moves the user from the current web page in view to a new called web page.In PieJS, there are three(3) coded methods to force a page or section redirect.
**First method** is the invocation of the locationHref() function on an event which stimulates a mouse click on an object/element. 
**Second method** is the invocation of the locationReplace() function on an event which stimulates an HTTP redirect.
**Third method** is the invocation of the locationAssign() function on an event which also stimulates an HTTP redirect.
### location/reload.js
*  Contains directives to reload pages in more ways. In JavaScript, there is a reload() method that does the same as the reload button in your browser, however, there may be times when a page is preferred to reload from server and in this case, call the `reloadServerDoc()` function on an event. If however, a cache based page reload is needed, then the `reloadCacheDoc()` function should be called instead.
## PieJS Math
### math.pie.js
*  For building and running arithmetic, statistical and some financial calculations. The math.pie.js, contain directive already used in [calculator.js](https://github.com/eugyenoch/jscalculator) as developed by @eugyenoch
## Timer plugins
### timer/clockdate.js
*  This file contains the script to create a digital clock using system time and also include full date in the format(dd/mm/YYYY), when called.
To use; make sure the appropriate script – `clockdate.js` – is linked in the current web page, as so.: 
`<script src=“piejs/timer/clockdate.js"></script>`
### timer/countdown.js
*  This file contains the script to create a countdown timer to keep track of important events.
To use; make sure the appropriate script – `countdown.js` – is linked in the current web page, as so.: 
`<script src=“piejs/timer/countdown.js"></script>`
### timer/dates.js
*  This file contains the script to create a countdown timer to keep track of important events.
To use; make sure the appropriate script – `dates.js` – is linked in the current web page, as so.: 
`<script src=“piejs/timer/dates.js"></script>`

**_Note: If any PieJS file(s) was moved to a different folder, it is important to indicate the correct file path._**





