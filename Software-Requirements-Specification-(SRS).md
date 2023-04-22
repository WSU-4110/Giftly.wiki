Assignment 2: Software Requirements Specification (SRS)

Team: Giftly Dev Team

Project Title:  Giftly 

Members:  
1. Cayden Koweck 
2. Luis Plaza 
3. Matthew McGowan 
4. Hanna Bulinda
5. Noura Alaboudi 

<html>
<body>
<!--StartFragment-->

Meetings date | Participants
-- | --
26/01/2023 | Cayden, Luis, Matt, Hanna, Noura
28/01/2023 | Luis, Matt, Hanna, Noura

<!--EndFragment-->


<!--StartFragment-->

Stakeholders | Requirement
-- | --
Users | FR1: User Login and Sign Up<br>FR2: Exiting to Menu<br>FR3: Join New Event with Code<br>FR4: Gift Signup<br>FR5: Change User Profile<br>FR6: Change App Settings<br>FR7: Create New Event<br>FR8: Change Event Settings<br>FR9: Join New Event with LinkFR<br>10: Invite Users Through App 
Server | FR11: Display List of Joined Events<br>FR12: Display Event Details<br>FR13: Display Event Participant Profile<br>FR14: Store User Information<br>FR15: Provide User Information 
All | NR1: Achieve %99.97 Uptime<br>NR2: The User Count Will Only Be Limited By The Server<br>NR3: The Program Will Run On *Most Android Devices<br>NR4: User Should Not Require Special Instruction<br>NR5: Information Security Should Follow ISO27001 

<!--EndFragment-->


<!--StartFragment-->

FR1. User Login and Sign Up | FR2. Exiting to Menu
-- | --
Goal: System will allow new and current users to login. | Goal: Allow users to leave current page and go to main menu.
When a user first opens the app, they will be greeted with a signup/login option. The app will ask for an email and password for the user's account. | This is a function given to the user offered on every screen for the app. This will allow them to go back to the main menu from anywhere.
Origin: Functionality Diagram Made for Initial Presentation | Origin: Meeting With Giftly Dev Group
Version 1.2 \| Date: 01/24/2023 \| Priority: 2 | Version 1 \| Date: 01/26/2023 \| Priority: 1

<!--EndFragment-->


<!--StartFragment-->

FR3. Join New Event with Code  | FR4. Gift Signup 
-- | --
Goal: Allow users to join an existing event with a given code.  | Goal: Allow users to select gift they want to get for host. 
For any given event code that a user receives, they will be able to join another user's event by entering an event code. An event code will be generated once an event has been established.  | This is a function that allows a user to be able to upload the gift that they want to get for an event. This is so that other user's involved in the same event will be able to view the uploaded gifts. 
Origin: Functionality Diagram Made for Initial Presentation  | Origin: Functionality Diagram Made for Initial Presentation 
Version 1.1 \| Date: 01/24/2023 \| Priority: 1 | Version 1 \| Date: 01/24/2023 \| Priority: 2

<!--EndFragment-->


<!--StartFragment-->

FR5. Change User Profile  | FR6. Change App Settings 
-- | --
Goal: Allow users to view and edit their information.  | Goal: Allow users to change app settings and other accessibilities. 
When the user opens up the profile settings, they are able to edit their user name, profile picture, and edit a list of gift ideas/interests.  | User will be able to change various settings such as font size, event list layout, and other accessibility options. 
Origin: Functionality Diagram Made for Initial Presentation  | Origin: Functionality Diagram Made for Initial Presentation 
Version 1.1 \| Date: 01/24/2023 \| Priority: 2 | Version 1.2 \| Date: 01/26/2023 \| Priority: 1

<!--EndFragment-->


<!--StartFragment-->

FR7. Create New Event  | FR8. Change Event Settings 
-- | --
Goal: Allows users to create an event with templates and other customization tools.  | Goal: Allows users to edit their events. 
In the process of creating an event, user will have choices of templates, modify it with settings, and generate/display an invite link.  | This function will allow users to change event settings. This can include, event times, event dates, the type of event and whether the event will include anonymity. 
Origin: Functionality Diagram Made for Initial Presentation  | Origin: Meeting With Giftly Dev Group 
Version 1.1 \| Date: 01/24/2023 \| Priority: 2 | Version 1 \| Date: 01/26/2023 \| Priority: 3

<!--EndFragment-->


<!--StartFragment-->

FR9. Join New Event with Link  | FR10. Invite Users Through App 
-- | --
Goal: Allow users to invite other users with a link.  | Goal: Allow users to invite other users through the app. 
This function will allow users to invite other users by providing a URL. This URL will send the invited user to the app and allow them to join the event they were invited to. This is to allow users to be able to be invited that may not already have the app.  | Host of events will be allowed to invite other users to their hosted event. They will be allowed to do this when they set up the event and are given different options to invite other users. 
Origin: Meeting With Giftly Dev Group  | Origin: Meeting With Giftly Dev Group 
Version 1.3 \| Date: 01/26/2023 \| Priority: 3 | Version 1.4 \| Date: 01/26/2023 \| Priority: 1

<!--EndFragment-->


<!--StartFragment-->

FR11. Display List of Joined Events  | FR12. Display Event Details 
-- | --
Goal: System will display users all events on main screen.  | Goal: System will display event details to the users. 
When a user opens the app, it should display a list of all events the user is currently a participant in.  | When a user clicks an event while on the main screen, the app will display a list of all participants in that event, along with basic details like the name, and date of the event. 
Origin: Functionality Diagram Made for Initial Presentation  | Origin: Functionality Diagram Made for Initial Presentation 
Version 1 \| Date: 01/24/2023 \| Priority: 1 | Version 1 \| Date: 01/24/2023 \| Priority: 2

<!--EndFragment-->


<!--StartFragment-->

FR13. Display Event Participant Profile  | FR14. Store User Information 
-- | --
Goal: System will be able to retrieve and display profile of any participant of current event.  | Goal: System will store certain user information. 
When a user clicks a participant while in an event, the app will display the participants details like their interests, gift history’s, and the current gifts they are receiving for that event.  | When a user clicks a detail on their profile, they will be able to change it. After they close their profile the app will store this information on the server 
Origin: Functionality Diagram Made for Initial Presentation  | Origin: Meeting With Giftly Dev Group 
Version 1.2 \| Date: 01/24/2023 \| Priority: 1 | Version 1.1 \| Date: 01/26/2023 \| Priority: 1

<!--EndFragment-->


<table>
  <tr>
    <td>FR15. Provide User Information </td>
  </tr>
  <tr>
    <td>Goal: System will be able to retrieve and display user information. </td>
  </tr>
  <tr>
    <td>The app will be able to retrieve a user’s profile when they click their profile Icon. </td>
  </tr>
  <tr>
    <td>Origin: Meeting With Giftly Dev Group </td>
  </tr>
<tr>
    <td>Version 1.1 \| Date: 01/26/2023 \| Priority: 3</td>
  </tr>
</table>


<!--StartFragment-->

NR1. Achieve %99 Uptime  | NR2. The User Count Will Only Be Limited By The Server 
-- | --
Goal: System will strive to achieve a 99% Uptime.  | Goal: System will determine and limit the user count. 
2Users will be able to connect to Giftly %99 of the time.  | The capacity of the server should be the only thing limiting the amount of users that can access giftly. 
Origin: Meeting With Giftly Dev Group  | Origin: Meeting With Giftly Dev Group 
Version 1.1 \| Date: 01/26/2023 \| Priority: 2 | Version 1.1 \| Date: 01/26/2023 \| Priority: 1

<!--EndFragment-->


<!--StartFragment-->

NR3. The Program Will Run On *Most Android Devices  | NR4. User Should Not Require Special Instruction 
-- | --
Goal: The program should be able run on most Android devices.  | Goal: The program should be easy to use for all types of users. 
The program should be able to run on any android phone newer that 5 years old.  | App should be usable enough that anyone with a basic understanding of android phone can use it without assistance. 
Origin: Meeting With Giftly Dev Group  | Origin: Meeting With Giftly Dev Group 
Version 1 \| Date: 01/26/2023 \| Priority: 2 | Version 1 \| Date: 01/26/2023 \| Priority: 3

<!--EndFragment-->


<table>
  <tr>
    <td>NR5. Information Security Should Follow ISO27001 </td>
  </tr>
  <tr>
    <td>Goal: The program should follow the ISO27001 security standard. </td>
  </tr>
  <tr>
    <td>The method of sending user information to and from the server should follow ISO<br> (International Organization for Standardization) guidelines for Information Security. </td>
  </tr>
  <tr>
    <td>Origin: Meeting With Giftly Dev Group </td>
  </tr>
<tr>
    <td>Version 1.3 \| Date: 01/26/2023 \| Priority: 0</td>
  </tr>
</table>



</body>
</html>








