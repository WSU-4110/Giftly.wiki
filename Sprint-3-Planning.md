### Sprint 3 Planning
_March 25, 2023_

### **Attendance:**
Everyone

### **Sprint Goals:**
* Polish UI 
* Finish Core Features
* Implement location features
* Implement multiple event types

### **Dates:**
Sprint Start: 3/25/2023
Sprint End: 4/18/2023

### Capacity: 
* No issues at this time

### **Discussion:**
* UI Needs
* Backend Needs
* Stability

### **Task Breakdown:**

Matt:
* Font Color Is a PITA to change
* Profile Picture placement
* Connect Edit Profile UI to Fire store with Firebase Client function
* Add reference to firebase Storage Image to User Documents in Firestore

Cayden:
* Event Screen Doesn’t always update when joining/Creating Event
* Allow Firebase Client commands to be Event agnostic by moving all event editors to the event class
* Different Event Types
	* Convert Event to interface.
	* Implement the three event types
	* Gift Network
	* Single Recipient
	* Secret Santa

Luis: 
* Settings Screen Implementation
	* Layout – settings screen functionality
	* Have HomeScreen call interface: ListBuilder
	* Implement GridBuilder
	* Implement ColumnBuilder
	* Call dynamically from layout setting
* 	Implement the three event types in the UI
	* Single Recipient

Hannah:
* Implement Location Feature Middle End
	* Save location Longitude/Latitude to firebase from UI (Convert from address)
	* Have clicking the map in view-event send a GeoURI intent to be opened by a map software
* Bugs:
	* Can’t Scroll down if View-Event Screen is too long – Similar problem with home screen
* Implement the three event types in the UI
	* Secret Santa

Noura:
* Grid Layout Button Width changes with title
* Layout - switch between List/Grid view. Create linear layout
* UI Flow for viewing participant profile
	* Add Button for viewing participant profile on viewGiftList Screen
	* View Participant Profile Screen
* Leaving an Event
	* Ui Button on view event screen for leaving event, brings up confirmation popup












