<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Event CRC Cards</title>
    <style>
        h2 {
            color: #333;
            font-size: 24px;
        }
        h3 {
            color: #555;
            font-size: 20px;
        }
        ul {
            list-style-type: none;
            padding: 0;
        }
        ul li {
            margin: 5px 0;
        }
        .collaborators {
            font-weight: bold;
            color: #333;
        }
    </style>
</head>
<body>

<h2>Event CRC Cards</h2>

<h3>Event</h3>
<p><strong>Responsibilities:</strong></p>
<ul>
    <li>Manage event details:</li>
    <ul>
        <li><code>setEventID(eventID):</code> Set the unique identifier for the event.</li>
        <li><code>setOwner(owner):</code> Set the event organizer's identifier.</li>
        <li><code>getName():</code> Retrieve the event name.</li>
        <li><code>getDetail():</code> Retrieve the event description.</li>
        <li><code>getRules():</code> Retrieve the rules for the event.</li>
        <li><code>getDeadline():</code> Retrieve the event deadline.</li>
        <li><code>getStartDate():</code> Retrieve the event start date.</li>
        <li><code>getTicketPrice():</code> Retrieve the event's ticket price.</li>
        <li><code>getImageUri():</code> Retrieve the URI for the event image.</li>
    </ul>
</ul>
<p class="collaborators">Collaborators:</p>
<p>None</p>

<h3>EventController</h3>
<p><strong>Responsibilities:</strong></p>
<ul>
    <li>Interact with Firestore for event management:</li>
    <ul>
        <li><code>createEvent(eventData, callback):</code> Add a new event to Firestore with specified details.</li>
        <li><code>updateEventImage(eventID, newImageUri, callback):</code> Update the image associated with an event.</li>
        <li><code>fetchEvents(callback):</code> Retrieve a list of events from Firestore.</li>
        <li><code>checkAndAddEntrant(eventId, entrantData, callback):</code> Check entrant limits and add new entrants to an event.</li>
    </ul>
</ul>
<p class="collaborators">Collaborators:</p>
<p>FirebaseFirestore, Event</p>

<h3>EventsPagerAdapter</h3>
<p><strong>Responsibilities:</strong></p>
<ul>
    <li>Manage fragment pages:</li>
    <ul>
        <li><code>createFragment(position):</code> Create and return a fragment for the specified page.</li>
        <li><code>getItemCount():</code> Return the total number of pages in the adapter.</li>
    </ul>
</ul>
<p class="collaborators">Collaborators:</p>
<p>AvailableEventsFragment, EventStatusFragment, YourEventsFragment</p>

<h3>EventStatusAdapter</h3>
<p><strong>Responsibilities:</strong></p>
<ul>
    <li>Bind event status data to the RecyclerView:</li>
    <ul>
        <li><code>onCreateViewHolder(parent, viewType):</code> Inflate the view for each item in the RecyclerView.</li>
        <li><code>onBindViewHolder(holder, position):</code> Bind event data to each item in the RecyclerView.</li>
        <li><code>getItemCount():</code> Return the total count of events in the list.</li>
    </ul>
</ul>
<p class="collaborators">Collaborators:</p>
<p>RecyclerView</p>

<h3>CreateEventActivity</h3>
<p><strong>Responsibilities:</strong></p>
<ul>
    <li>Collect event details from user input:</li>
    <ul>
        <li><code>onCreate():</code> Initialize the view and capture input fields for event creation.</li>
        <li><code>loadFacilities():</code> Retrieve and populate facilities list from Firestore.</li>
    </ul>
    <li>Navigate to next steps in event creation:</li>
    <ul>
        <li><code>selectImage():</code> Open gallery to select an image for the event.</li>
        <li><code>proceedToEventOptions():</code> Pass event data to the next activity for more options.</li>
    </ul>
</ul>
<p class="collaborators">Collaborators:</p>
<p>FirebaseFirestore, MainActivity, CreateEventOptionsActivity</p>

<h3>CreateEventOptionsActivity</h3>
<p><strong>Responsibilities:</strong></p>
<ul>
    <li>Capture additional event options:</li>
    <ul>
        <li><code>onCreate():</code> Initialize input fields for setting options like deadline, attendees, and notifications.</li>
        <li><code>isValidDate(date):</code> Validate that date input matches the required format.</li>
    </ul>
</ul>
<p class="collaborators">Collaborators:</p>
<p>CreateEventActivity</p>

<h3>EventLandingPageOrganizerActivity</h3>
<p><strong>Responsibilities:</strong></p>
<ul>
    <li>Display organizer-specific event details:</li>
    <ul>
        <li><code>displayEventDetails():</code> Show event name, details, rules, deadline, and price.</li>
    </ul>
    <li>Enable event management for organizers:</li>
    <ul>
        <li><code>generateQrCode():</code> Navigate to QR code generation page with event details.</li>
        <li><code>viewEntrantList():</code> Open entrant list for the event.</li>
    </ul>
</ul>
<p class="collaborators">Collaborators:</p>
<p>QrOrganiserActivity, EntrantListActivity</p>

<h3>EventLandingPageUserActivity</h3>
<p><strong>Responsibilities:</strong></p>
<ul>
    <li>Display user-specific event details:</li>
    <ul>
        <li><code>displayEventDetails():</code> Show event name, description, rules, deadline, and price.</li>
    </ul>
    <li>Enable user to join or leave event:</li>
    <ul>
        <li><code>joinEvent(userID):</code> Add the user to the event's entrant list.</li>
        <li><code>leaveEvent(userID):</code> Remove the user from the event's entrant list after confirmation.</li>
    </ul>
</ul>
<p class="collaborators">Collaborators:</p>
<p>FirebaseFirestore, Event</p>

<h3>EventListAdapter</h3>
<p><strong>Responsibilities:</strong></p>
<ul>
    <li>Bind and display a list of events in a RecyclerView:</li>
    <ul>
        <li><code>onCreateViewHolder(parent, viewType):</code> Inflate event list item view.</li>
        <li><code>onBindViewHolder(holder, position):</code> Bind event data to each list item.</li>
        <li><code>getItemCount():</code> Return the count of events in the list.</li>
    </ul>
    <li>Handle event item click:</li>
    <ul>
        <li><code>openEventDetails(event):</code> Open the appropriate event landing page based on event ownership.</li>
    </ul>
</ul>
<p class="collaborators">Collaborators:</p>
<p>EventLandingPageOrganizerActivity, EventLandingPageUserActivity</p>

<h3>EventStatusFragment</h3>
<p><strong>Responsibilities:</strong></p>
<ul>
    <li>Display event statuses in a fragment:</li>
    <ul>
        <li><code>getEventStatusList():</code> Retrieve and populate a list of event statuses for display.</li>
    </ul>
</ul>
<p class="collaborators">Collaborators:</p>
<p>EventStatusAdapter</p>

</body>
</html>
