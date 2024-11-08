<h1>Project Classes Documentation</h1>

<h2>View Layer Classes</h2>

<h3>LoginActivity</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Initializes Firebase Firestore and checks if a user exists based on device ID.</td>
    <td>FirebaseFirestore</td>
  </tr>
  <tr>
    <td>Navigates to SignUpActivity if user doesn't exist, otherwise navigates to MainActivity.</td>
    <td>MainActivity, SignUpActivity</td>
  </tr>
</table>

<h3>ProfileActivity</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays the user's profile information.</td>
    <td>topBarUtils</td>
  </tr>
  <tr>
    <td>Shows additional settings in a popup dialog when the more button is clicked.</td>
    <td></td>
  </tr>
</table>

<h3>SignUpActivity</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Provides a form for new users to sign up by inputting information.</td>
    <td>FirebaseFirestore</td>
  </tr>
  <tr>
    <td>Creates a new user in Firestore using device ID and other input fields.</td>
    <td>User</td>
  </tr>
</table>

<h3>QrOrganiserActivity</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Generates and displays a QR code for an event using event data.</td>
    <td>topBarUtils, BarcodeEncoder</td>
  </tr>
  <tr>
    <td>Configures the top bar with the title "QR Code" and back button.</td>
    <td>topBarUtils</td>
  </tr>
</table>

<h3>AdminFacilityListActivity</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays the facility list view for admins, allowing them to browse facilities.</td>
    <td>topBarUtils</td>
  </tr>
  <tr>
    <td>Sets up the top bar with a title "Browse Facilities" and hides additional settings.</td>
    <td>topBarUtils</td>
  </tr>
</table>

<h3>AdminImageListActivity</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays the image list view for admins, allowing them to browse images.</td>
    <td>topBarUtils</td>
  </tr>
  <tr>
    <td>Sets up the top bar with a title "Browse Images" and hides additional settings.</td>
    <td>topBarUtils</td>
  </tr>
</table>

<h3>AdminProfileListActivity</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays the profile list view for admins, allowing them to browse profiles.</td>
    <td>topBarUtils</td>
  </tr>
  <tr>
    <td>Sets up the top bar with a title "Browse Profiles" and hides additional settings.</td>
    <td>topBarUtils</td>
  </tr>
</table>

<h3>AvailableEventsFragment</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays available events in a RecyclerView within a fragment view.</td>
    <td>AvailableEventsAdapter</td>
  </tr>
  <tr>
    <td>Fetches events from Firebase Firestore and updates the list.</td>
    <td>EventController</td>
  </tr>
  <tr>
    <td>Handles event creation activity and processes its result to update the event list.</td>
    <td>CreateEventActivity</td>
  </tr>
</table>

<h3>YourEventsFragment</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays "Your Events" in a RecyclerView, showing events the user is part of.</td>
    <td>EventController, YourEventsAdapter</td>
  </tr>
  <tr>
    <td>Fetches and updates event data from Firebase Firestore.</td>
    <td>EventController</td>
  </tr>
</table>

<h2>Adapter Classes</h2>

<h3>AvailableEventsAdapter</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Adapter for displaying available events in a RecyclerView.</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Binds event data to views in the RecyclerView.</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles user interactions by setting click listeners to navigate to <code>EventLandingPageUserActivity</code>.</td>
    <td>EventLandingPageUserActivity</td>
  </tr>
  <tr>
    <td>Updates the event list and notifies the adapter of data changes.</td>
    <td></td>
  </tr>
</table>

<h3>EntrantListAdapter</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays a list of entrants in a RecyclerView.</td>
    <td></td>
  </tr>
  <tr>
    <td>Binds entrant data to views and handles actions like sending notifications and canceling entrants.</td>
    <td></td>
  </tr>
  <tr>
    <td>Updates the entrant list and notifies the adapter of data changes.</td>
    <td></td>
  </tr>
</table>

<h3>YourEventsAdapter</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Adapter for displaying "Your Events" in a RecyclerView.</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Binds event data to views in the RecyclerView.</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles user interactions by setting click listeners to navigate to <code>EventLandingPageOrganizerActivity</code>.</td>
    <td>EventLandingPageOrganizerActivity</td>
  </tr>
  <tr>
    <td>Updates the event list and notifies the adapter of data changes.</td>
    <td></td>
  </tr>
</table>

<h2>Controller Classes</h2>

<h3>EntrantListController</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Initializes connection with Firebase Firestore to manage entrant lists.</td>
    <td>FirebaseFirestore</td>
  </tr>
  <tr>
    <td>Adds an entrant list field for an event with empty lists for each category (e.g., Attendees, Unlucky, Declined).</td>
    <td>FirebaseFirestore</td>
  </tr>
  <tr>
    <td>Updates the entrant list in Firestore for a specific event using merge options.</td>
    <td>FirebaseFirestore</td>
  </tr>
</table>

<h3>topBarUtils</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Provides a utility method to set up the top bar with a title and button visibility.</td>
    <td>Activity</td>
  </tr>
  <tr>
    <td>Sets the banner text and manages visibility of the "more" button.</td>
    <td>TextView, ImageButton</td>
  </tr>
  <tr>
    <td>Sets up a back button to navigate back when clicked, if the activity is an instance of AppCompatActivity.</td>
    <td>AppCompatActivity</td>
  </tr>
</table>

<h3>MainActivity</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Initializes the main view for the home screen with layout elements like <code>DrawerLayout</code>, <code>ViewPager2</code>, <code>TabLayout</code>, and navigation items.</td>
    <td>ViewPager2, TabLayout, DrawerLayout, NavigationView</td>
  </tr>
  <tr>
    <td>Handles navigation to other activities based on user interactions (e.g., profile, facilities, notifications).</td>
    <td>ProfileActivity, FacilityListActivity, NotificationActivity, AdminProfileListActivity, AdminImageListActivity, AdminFacilityListActivity</td>
  </tr>
  <tr>
    <td>Sets up <code>EventsPagerAdapter</code> for managing event-related tabs (Available Events, Event Status, Your Events) in the <code>ViewPager2</code>.</td>
    <td>EventsPagerAdapter, TabLayoutMediator, AvailableEventsFragment</td>
  </tr>
  <tr>
    <td>Launches <code>CreateEventActivity</code> when the floating action button is clicked and processes results from it.</td>
    <td>CreateEventActivity</td>
  </tr>
  <tr>
    <td>Opens the navigation drawer when the profile picture is clicked, toggling visibility.</td>
    <td>DrawerLayout</td>
  </tr>
  <tr>
    <td>Launches the notification screen when the notification bell icon is clicked.</td>
    <td>NotificationActivity</td>
  </tr>
</table>

<h3>Event</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Stores attributes of an event, including name, deadline, ticket price, rules, and attendee information.</td>
    <td>EventController</td>
  </tr>
  <tr>
    <td>Provides getter and setter methods for accessing and modifying event data.</td>
    <td></td>
  </tr>
</table>

<h3>EventController</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Manages the business logic for event-related operations (create, update, delete).</td>
    <td>Event, EventStatusAdapter</td>
  </tr>
  <tr>
    <td>Coordinates interactions between the <code>Event</code> model and view components like <code>EventLandingPageOrganizerActivity</code>.</td>
    <td>EventLandingPageOrganizerActivity</td>
  </tr>
</table>

<h3>EventsPagerAdapter</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Handles event pages within a <code>ViewPager</code>, enabling swiping between different events.</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Configures and binds views for each event page, optimizing performance.</td>
    <td></td>
  </tr>
</table>

<h3>EventStatusAdapter</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Adapter for displaying event status information in a RecyclerView.</td>
    <td>Event, EventStatusFragment</td>
  </tr>
  <tr>
    <td>Manages data binding and view recycling for optimized performance.</td>
    <td></td>
  </tr>
</table>

<h3>CreateEventActivity</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Provides a user interface for creating a new event, collecting inputs like name, details, rules, and deadlines.</td>
    <td>EventController</td>
  </tr>
  <tr>
    <td>Validates user inputs and sends data to <code>EventController</code> for backend event creation.</td>
    <td></td>
  </tr>
</table>

<h3>CreateEventOptionsActivity</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Provides additional customization options for event creation, such as enabling geolocation and notifications.</td>
    <td>CreateEventActivity</td>
  </tr>
  <tr>
    <td>Collects optional settings and passes them to <code>CreateEventActivity</code> for event creation.</td>
    <td></td>
  </tr>
</table>

<h3>Facility</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Stores attributes of a facility, including name, description, and image URI.</td>
    <td>FacilityController</td>
  </tr>
  <tr>
    <td>Provides methods for accessing and modifying facility information.</td>
    <td></td>
  </tr>
</table>

<h3>FacilityAdapter</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays facilities in a RecyclerView.</td>
    <td>Facility</td>
  </tr>
  <tr>
    <td>Binds facility data to views and handles view recycling for performance optimization.</td>
    <td></td>
  </tr>
</table>

<h3>FacilityCreateEditActivity</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Provides a user interface for creating or editing facility details.</td>
    <td>FacilityController, Facility</td>
  </tr>
  <tr>
    <td>Validates inputs and sends data to <code>FacilityController</code> to save or update facility data.</td>
    <td></td>
  </tr>
</table>

<h3>FacilityLandingPageActivity</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays facility details such as name, description, and image.</td>
    <td>Facility, FacilityController</td>
  </tr>
  <tr>
    <td>Manages user interactions and offers options to edit or delete the facility.</td>
    <td></td>
  </tr>
</table>

<h3>FacilityListActivity</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays a list of facilities, allowing users to browse through available options.</td>
    <td>FacilityController, Facility, FacilityAdapter</td>
  </tr>
  <tr>
    <td>Provides options to create a new facility and refreshes the list when facilities are added or updated.</td>
    <td></td>
  </tr>
</table>

<h3>FacilityController</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Manages facility-related operations such as creation, fetching, and storage in Firebase Firestore.</td>
    <td>FacilityDB, FacilityListActivity</td>
  </tr>
  <tr>
    <td>Provides methods for backend operations and callbacks to update the UI with facility data.</td>
    <td></td>
  </tr>
</table>

<h3>Notification</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Represents a notification with attributes like recipient, content, time sent, and role flags (e.g., admin or organizer).</td>
    <td></td>
  </tr>
  <tr>
    <td>Provides methods for accessing notification details and checking recipient roles.</td>
    <td></td>
  </tr>
</table>

<h3>NotificationActivity</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays notifications in a RecyclerView by loading them from Firebase Firestore for a specific user.</td>
    <td>NotificationService, NotificationAdapter</td>
  </tr>
  <tr>
    <td>Filters notifications based on user roles and organizes them in a structured view.</td>
    <td></td>
  </tr>
</table>

<h3>NotificationAdapter</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Binds notification data to views in a RecyclerView.</td>
    <td>Notification</td>
  </tr>
  <tr>
    <td>Manages view recycling and updates for efficient display of notifications.</td>
    <td></td>
  </tr>
</table>

<h3>NotificationService</h3>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Sends and stores notifications in Firebase Firestore, categorizing them by role (admin or organizer).</td>
    <td>Notification, Firebase Firestore</td>
  </tr>
  <tr>
    <td>Manages adding notifications to the appropriate collections in Firestore.</td>
    <td></td>
  </tr>
</table>




