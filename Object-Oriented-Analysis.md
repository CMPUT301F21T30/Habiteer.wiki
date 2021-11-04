The following object classes are used within the Habiteer app:
* Habit
* Habit Event
* User
* Locations
Android classes (for now):
* MainActivity
* ProfileFragment

## CRC Cards
As of 2021-10-14, See [Google Doc](https://docs.google.com/document/d/1ZQ1Z3-517NrsejuAzd5bU76pHmzSbDPGnX8KA1wcHIw/edit) for attribution:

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
   <td colspan="2" >Class: Habit Event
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

<li>Habits

<li>HabitEvent

<li>ProfileFragment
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

<li>Habits

<li>User
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" >Class: Locations
   </td>
  </tr>
  <tr>
   <td>Responsibilities:
<p>
Record where the habit took place
   </td>
   <td>Collaborators:
<ul>

<li>Habit events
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

<li>Habits

<li>Habit Event

<li>User

<li>Locations

<li>ProfileFragement
</li>
</ul>
   </td>
  </tr>
</table>

