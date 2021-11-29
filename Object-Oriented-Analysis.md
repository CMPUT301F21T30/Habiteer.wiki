The following object classes are used within the Habiteer app:
* Habit
* Habit Event
* User
* Locations
## UML Diagram
Located at https://lucid.app/documents/embeddedchart/58baf286-df94-4f35-9b44-9397d34745d6?invitationId=inv_cec64906-08f9-46ac-968f-c1ba4a64c583#
## CRC Cards
As of 2021-11-29, See [Google Doc](https://docs.google.com/document/d/1ZQ1Z3-517NrsejuAzd5bU76pHmzSbDPGnX8KA1wcHIw/edit) for attribution:



CRC Cards


<table>
  <tr>
   <td colspan="2" >Class: Habit
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Holds the habit details; title, reason and start date

<li>Has a plan for what days of the week it should regularly occur

<li>Can be edited and deleted

<li>Provides a progress indicator to show how closely a habit is being followed
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>ProfileFragment

<li>User

<li>Habit Event
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: HabitEvent
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Maintaining and editing the details of completed habits

<li>Delete habit event

<li>Comment on the event

<li>Can add a picture

<li>Can hold a Location object

<li>View Habit details

<li>Edit Habit details
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>Habit

<li>Location
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: User
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Uniquely identify each user

<li>Hold the user’s information

<li>Hold the habits set by that user

<li>Hold the habit events set by that user

<li>Hold the record of the followers of the user

<li>Hold the record of the people the user is following

<li>record the people that the user has blocked
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>Habit

<li>HabitEvent

<li>ProfileFragment

<li>Session
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: ProfileFragment
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Show the user’s information
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>Habit

<li>User
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: Location
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Record where the habit took place
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>HabitEvent
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: MainActivity
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Handles activities of the app

<li>Displays login screen
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>Habit

<li>HabitEvent

<li>User

<li>Location

<li>ProfileFragement

<li>Session
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: LoginActivity
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Handles user login 

<li>Displays login screen
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>SignupActivity

<li>User
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: SignupActivity
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Handles signup of the user

<li>Displays login screen
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>User

<li>LoginActivity
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: ViewHabitActivity
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Handles View habit

<li>Users can view their habit details
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>Habit

<li>User

<li>Session
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: ListHabitViewModel
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Handles viewing the list of habits
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>Habit

<li>User

<li>ListHabitFragment

<li>Session
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: AddEditHabitActivity
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Gives the user an option to add a habit
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>Habit

<li>User

<li>Session
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: AddEditHabitModel
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Allows the user to choose a start and end date when adding a habit
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>Habit

<li>User

<li>Session
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: AddHabitEventActivity
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Directs user to the add habit event activity where they can add an event
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>Habit

<li>HabitEvent

<li>User

<li>Session
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: AddHabitEventModel
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Setting the title for the activity

<li>Sets the framework of the design
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>Habit

<li>HabitEvent

<li>User

<li>Session
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: Session
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Creates a new sedition every time a user logs in.

<li>Retrieves the users data from Firebase
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>Habit

<li>HabitEvent

<li>User
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: FollowingList
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Shows the list of followers of a particular user
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>Habit

<li>User

<li>Session
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: View_others_habits
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Shows the public habit of a user and their progress indicator
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>Habit

<li>User
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: SearchUserFragment
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Shows the search page and displays  the result of the search 
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>User

<li>Session
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: FollowUserActivity
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<ul>

<li>Shows the profile of the searched user

<li>Allows the user to send a request to the searched user
</li>
</ul>
   </td>
   <td>Collaborators:
<ul>

<li>Habit

<li>User

<li>Session

<li>FollowingList
</li>
</ul>
   </td>
  </tr>
</table>

