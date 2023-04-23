Giftly Meeting Minutes

_April 4, 2023_

**Attendance:** 
Cayden, Luis, Hanna, Noura, Matthew

**Meeting Goals:**
* Upcoming deadlines
* Merging design patterns

**Discussion:**
* Deadlines:
	* Github Repo (Readme, Build instructions ect.) Due by April 24th
        * Last Pull Req. April 15
        * Sprint 3 (last day of lab): April 18, 2023
        * Last day of lecture April 24th
        * Anything done after the 24th will not count


* Project Rubric:
        * Bug Repo – Use bug flag in github repo
        * Build Requirements – Done during CI Assignment
        * Readme – Need to review
 
**Scrum Meeting**
* Noura:
	* Have done:
	    * Created a grid in XML file. Tried to connect it to database – only displayed certain amount of boxes 
            * Wouldn't generate new boxes for events. Fixed grid issues using the Java file.
	    * Fixed caps first letter of every word in the event name
	    * Created leave event button on view event screen, created confirmation UI popup 
            * Light mode & dark mode theme implemented
            * Made sure the observer design pattern works for these new themes
        * Plan on:
            * Doing other tasking – add button for viewing participant profile on viewGiftList screen and view participant profile screen
            * Work on linear layout for home screen to hook up with settings
            * Refresh functionality for add event function
        * Any issues:
            * N/A

* Cayden:
	* Have done:
	    * Refactored Event system to rely on interface with separate implementation for each event type
	    * Implemented Gift Network Event
	    * Added Event type to event document structure
	    * Modified Google Security Rules
        * Plan on:
            * Input sanitization 
        * Any issues:
            * Fire store is funny, stores number as long, int, double interchangeably and calls it all number.
	    * Factory method is difficult to refactor too.
            * Waiting for pull request

* Luis:
	* Have done:
	    * Font size bug
            * Sign-in screen bug
            * Layout help
        * Plan on:
            * Event type: single recipient
        * Any issues:
            * Don’t know how to start the single recipient code, and will have to read code on how its structured.
* Matt:
	* Have done:
	    * Customizations for the profile screen
        * Plan on:
            * Unsure at this time
        * Any issues:
            * Debugging
* Hanna:
	* Have done:
	    * Started working on code for saving long/lat values
            * Made each page scrollable for pages that have displays longer than screen size  
            * Made minor fixes to XML code
        * Plan on:
            * Focus on implementing location features, and looking into geocoding and how it works.
            * Work on clickable map feature.
            * Continue to work on retrieving lat/long values from database

        * Any issues:
            * How to gather coordinates for mapping feature. 

* Next Steps: 
	* Continue to work on individual assignments