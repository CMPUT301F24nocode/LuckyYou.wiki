<!DOCTYPE html>
<h2>Event CRC Cards</h2>

<h3>Event</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Manage event details:
            <ul>
                <li><code>setEventID(eventID)</code> - Set the unique identifier for the event.</li>
                <li><code>setOwner(owner)</code> - Set the event organizer's identifier.</li>
                <li><code>getName()</code> - Retrieve the event name.</li>
                <li><code>getDetail()</code> - Retrieve the event description.</li>
                <li><code>getRules()</code> - Retrieve the rules for the event.</li>
                <li><code>getDeadline()</code> - Retrieve the event deadline.</li>
                <li><code>getStartDate()</code> - Retrieve the event start date.</li>
                <li><code>getTicketPrice()</code> - Retrieve the event's ticket price.</li>
                <li><code>getImageUri()</code> - Retrieve the URI for the event image.</li>
            </ul>
        </td>
        <td>None</td>
    </tr>
</table>

<h3>EventController</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Interact with Firestore for event management:
            <ul>
                <li><code>createEvent(eventData, callback)</code> - Add a new event to Firestore with specified details.</li>
                <li><code>updateEventImage(eventID, newImageUri, callback)</code> - Update the image associated with an event.</li>
                <li><code>fetchEvents(callback)</code> - Retrieve a list of events from Firestore.</li>
                <li><code>checkAndAddEntrant(eventId, entrantData, callback)</code> - Check entrant limits and add new entrants to an event.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>FirebaseFirestore</li>
                <li>Event</li>
            </ul>
        </td>
    </tr>
</table>

<h3>EventsPagerAdapter</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Manage fragment pages:
            <ul>
                <li><code>createFragment(position)</code> - Create and return a fragment for the specified page.</li>
                <li><code>getItemCount()</code> - Return the total number of pages in the adapter.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>AvailableEventsFragment</li>
                <li>EventStatusFragment</li>
                <li>YourEventsFragment</li>
            </ul>
        </td>
    </tr>
</table>

<h3>EventStatusAdapter</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Bind event status data to the RecyclerView:
            <ul>
                <li><code>onCreateViewHolder(parent, viewType)</code> - Inflate the view for each item in the RecyclerView.</li>
                <li><code>onBindViewHolder(holder, position)</code> - Bind event data to each item in the RecyclerView.</li>
                <li><code>getItemCount()</code> - Return the total count of events in the list.</li>
            </ul>
        </td>
        <td>RecyclerView</td>
    </tr>
</table>

<h3>CreateEventActivity</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Collect event details from user input:
            <ul>
                <li><code>onCreate()</code> - Initialize the view and capture input fields for event creation.</li>
                <li><code>loadFacilities()</code> - Retrieve and populate facilities list from Firestore.</li>
            </ul>
            Navigate to next steps in event creation:
            <ul>
                <li><code>selectImage()</code> - Open gallery to select an image for the event.</li>
                <li><code>proceedToEventOptions()</code> - Pass event data to the next activity for more options.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>FirebaseFirestore</li>
                <li>MainActivity</li>
                <li>CreateEventOptionsActivity</li>
            </ul>
        </td>
    </tr>
</table>

<h3>CreateEventOptionsActivity</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Capture additional event options:
            <ul>
                <li><code>onCreate()</code> - Initialize input fields for setting options like deadline, attendees, and notifications.</li>
                <li><code>isValidDate(date)</code> - Validate that date input matches the required format.</li>
            </ul>
        </td>
        <td>CreateEventActivity</td>
    </tr>
</table>

<h3>EventLandingPageOrganizerActivity</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Display organizer-specific event details:
            <ul>
                <li><code>displayEventDetails()</code> - Show event name, details, rules, deadline, and price.</li>
            </ul>
            Enable event management for organizers:
            <ul>
                <li><code>generateQrCode()</code> - Navigate to QR code generation page with event details.</li>
                <li><code>viewEntrantList()</code> - Open entrant list for the event.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>QrOrganiserActivity</li>
                <li>EntrantListActivity</li>
            </ul>
        </td>
    </tr>
</table>

<h3>EventLandingPageUserActivity</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Display user-specific event details:
            <ul>
                <li><code>displayEventDetails()</code> - Show event name, description, rules, deadline, and price.</li>
            </ul>
            Enable user to join or leave event:
            <ul>
                <li><code>joinEvent(userID)</code> - Add the user to the event's entrant list.</li>
                <li><code>leaveEvent(userID)</code> - Remove the user from the event's entrant list after confirmation.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>FirebaseFirestore</li>
                <li>Event</li>
            </ul>
        </td>
    </tr>
</table>

<h3>EventListAdapter</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Bind and display a list of events in a RecyclerView:
            <ul>
                <li><code>onCreateViewHolder(parent, viewType)</code> - Inflate event list item view.</li>
                <li><code>onBindViewHolder(holder, position)</code> - Bind event data to each list item.</li>
                <li><code>getItemCount()</code> - Return the count of events in the list.</li>
            </ul>
            Handle event item click:
            <ul>
                <li><code>openEventDetails(event)</code> - Open the appropriate event landing page based on event ownership.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>EventLandingPageOrganizerActivity</li>
                <li>EventLandingPageUserActivity</li>
            </ul>
        </td>
    </tr>
</table>

<h3>EventStatusFragment</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Display event statuses in a fragment:
            <ul>
                <li><code>getEventStatusList()</code> - Retrieve and populate a list of event statuses for display.</li>
            </ul>
        </td>
        <td>EventStatusAdapter</td>
    </tr>
</table>




<h2>Facility CRC Cards</h2>

<h3>Facility</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Manage facility details:
            <ul>
                <li><code>getName()</code> - Retrieve the facility name.</li>
                <li><code>getDescription()</code> - Retrieve the facility description.</li>
                <li><code>getImageUri()</code> - Retrieve the URI for the facility image.</li>
            </ul>
        </td>
        <td>None</td>
    </tr>
</table>

<h3>FacilityAdapter</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Bind facility data to RecyclerView and handle item clicks:
            <ul>
                <li><code>onCreateViewHolder(parent, viewType)</code> - Inflate the view for each facility item in the RecyclerView.</li>
                <li><code>onBindViewHolder(holder, position)</code> - Bind facility data to each item in the RecyclerView.</li>
                <li><code>getItemCount()</code> - Return the total count of facilities in the list.</li>
                <li><code>setOnClickListener()</code> - Handle click events to navigate to <code>FacilityLandingPageActivity</code>.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>Facility</li>
                <li>FacilityLandingPageActivity</li>
            </ul>
        </td>
    </tr>
</table>

<h3>FacilityCreateEditActivity</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Provide UI for creating or editing a facility:
            <ul>
                <li><code>onCreate()</code> - Initialize input fields for facility name, description, and image selection.</li>
                <li><code>onActivityResult(requestCode, resultCode, data)</code> - Handle image selection from gallery.</li>
                <li><code>saveFacility()</code> - Validate and save facility details, returning to <code>FacilityListActivity</code> upon success.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>FacilityListActivity</li>
            </ul>
        </td>
    </tr>
</table>

<h3>FacilityLandingPageActivity</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Display facility details and related events:
            <ul>
                <li><code>onCreate()</code> - Set up facility details such as name, description, and image.</li>
                <li><code>loadEventsForFacility(facilityName)</code> - Fetch and display events related to the facility.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>FirebaseFirestore</li>
                <li>Event</li>
            </ul>
        </td>
    </tr>
</table>

<h3>FacilityListActivity</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Manage the list of facilities and provide navigation:
            <ul>
                <li><code>onCreate()</code> - Set up RecyclerView with facility list and adapter.</li>
                <li><code>fetchFacilities()</code> - Fetch facilities from Firebase using <code>FacilityController</code>.</li>
                <li><code>onActivityResult(requestCode, resultCode, data)</code> - Handle facility creation result and update the list.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>Facility</li>
                <li>FacilityAdapter</li>
                <li>FacilityController</li>
                <li>FacilityCreateEditActivity</li>
                <li>MainActivity</li>
            </ul>
        </td>
    </tr>
</table>

<h3>FacilityController</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Manage facilities in Firestore:
            <ul>
                <li><code>createFacility(name, description, imageUri, callback)</code> - Create a new facility and store it in Firestore.</li>
                <li><code>addFacilityToFirestore(facility, callback)</code> - Add facility to Firestore and update the local list.</li>
                <li><code>fetchFacilities(callback)</code> - Fetch facility data from Firestore and update the local list.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>FirebaseFirestore</li>
                <li>Facility</li>
                <li>FacilityCallback</li>
            </ul>
        </td>
    </tr>
</table>


<!DOCTYPE html>

<h2>Notification CRC Cards</h2>

<h3>Notification</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Manage notification details:
            <ul>
                <li><code>getSendTo()</code> - Retrieve the recipient of the notification.</li>
                <li><code>getContent()</code> - Retrieve the content of the notification.</li>
                <li><code>getTimeSent()</code> - Retrieve the time the notification was sent.</li>
                <li><code>isOrganiser()</code> - Check if the notification is for organisers.</li>
                <li><code>isAdmin()</code> - Check if the notification is for admins.</li>
            </ul>
        </td>
        <td>None</td>
    </tr>
</table>

<h3>NotificationActivity</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Display notifications in a RecyclerView:
            <ul>
                <li><code>onCreate()</code> - Initialize the activity, set up RecyclerView, and load notifications.</li>
                <li><code>loadNotifications(userId)</code> - Retrieve notifications for the specified user from Firestore and update the RecyclerView.</li>
                <li><code>mapToNotification(notifData, isAdmin, isOrganiser)</code> - Convert Firestore data to <code>Notification</code> objects.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>FirebaseFirestore</li>
                <li>Notification</li>
                <li>NotificationAdapter</li>
                <li>topBarUtils</li>
            </ul>
        </td>
    </tr>
</table>

<h3>NotificationAdapter</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Bind notification data to RecyclerView:
            <ul>
                <li><code>onCreateViewHolder(parent, viewType)</code> - Inflate the layout for each notification item.</li>
                <li><code>onBindViewHolder(holder, position)</code> - Bind notification data to the views in each item.</li>
                <li><code>getItemCount()</code> - Return the total count of notifications.</li>
            </ul>
        </td>
        <td>RecyclerView</td>
    </tr>
</table>

<h3>NotificationService</h3>
<table>
    <tr>
        <th>Responsibility</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            Send notifications and update Firestore:
            <ul>
                <li><code>sendNotification(notification)</code> - Send a notification by storing it in Firestore, adding it to the organiser or admin notification array based on flags.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>FirebaseFirestore</li>
                <li>Notification</li>
            </ul>
        </td>
    </tr>
</table>

</body>
</html>
