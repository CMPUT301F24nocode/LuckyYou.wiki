<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Event CRC Cards</title>
    <style>
        table {
            width: 100%;
            border-collapse: collapse;
        }
        th, td {
            border: 1px solid #000;
            padding: 8px;
            text-align: left;
        }
        th {
            background-color: #f2f2f2;
        }
    </style>
</head>
<body>

<h2>Event</h2>
<table>
    <tr>
        <th>Class</th>
        <th>Responsibility</th>
        <th>Collaborator</th>
    </tr>
    <tr>
        <td>Event</td>
        <td>
            <ul>
                <li>Store and manage event details like <code>eventID</code>, <code>owner</code>, <code>name</code>, <code>detail</code>, <code>rules</code>, <code>deadline</code>, <code>startDate</code>, <code>ticketPrice</code>, <code>imageUri</code>, and <code>facility</code>.</li>
                <li>Provide getter and setter methods for accessing and updating event properties.</li>
            </ul>
        </td>
        <td>None</td>
    </tr>
    <tr>
        <td>EventController</td>
        <td>
            <ul>
                <li>Interact with Firebase Firestore to create, update, and fetch event data.</li>
                <li>Manage event image updates.</li>
                <li>Handle entrant addition and limit check.</li>
                <li>Store and update QR hash data for events.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>FirebaseFirestore</li>
                <li>Event</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>EventsPagerAdapter</td>
        <td>
            <ul>
                <li>Manage fragments for different event pages: Available Events, Event Status, and Your Events.</li>
                <li>Create and return fragments based on the position in the adapter.</li>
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
    <tr>
        <td>EventStatusAdapter</td>
        <td>
            <ul>
                <li>Bind event status data to a RecyclerView for display in the UI.</li>
                <li>Manage a list of event statuses and display them.</li>
            </ul>
        </td>
        <td>RecyclerView</td>
    </tr>
    <tr>
        <td>CreateEventActivity</td>
        <td>
            <ul>
                <li>Collect event details from the user.</li>
                <li>Provide UI for event creation, including setting event name, details, rules, and facility selection.</li>
                <li>Handle image selection for the event.</li>
                <li>Pass collected data to the next activity for additional options.</li>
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
    <tr>
        <td>CreateEventOptionsActivity</td>
        <td>
            <ul>
                <li>Capture additional event options like deadline, attendee limit, entrant limit, start date, ticket price, geolocation, and notifications.</li>
                <li>Validate date inputs and pass collected data back to <code>CreateEventActivity</code>.</li>
            </ul>
        </td>
        <td>CreateEventActivity</td>
    </tr>
    <!-- New CRC Cards -->
    <tr>
        <td>EventLandingPageOrganizerActivity</td>
        <td>
            <ul>
                <li>Display event details for the organizer, including name, details, rules, deadline, and price.</li>
                <li>Allow organizer to navigate to QR code generation page and view entrant list.</li>
                <li>Load event image and handle back navigation.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>QrOrganiserActivity</li>
                <li>EntrantListActivity</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>EventLandingPageUserActivity</td>
        <td>
            <ul>
                <li>Display event details for the user, including name, description, rules, deadline, and price.</li>
                <li>Enable user to join or leave the event.</li>
                <li>Load event image and handle back navigation.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>FirebaseFirestore</li>
                <li>Event</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>EventListAdapter</td>
        <td>
            <ul>
                <li>Bind and display a list of events in the RecyclerView.</li>
                <li>Open appropriate landing page (organizer or user) based on event owner.</li>
                <li>Load event image and handle click events.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>EventLandingPageOrganizerActivity</li>
                <li>EventLandingPageUserActivity</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>EventStatusFragment</td>
        <td>
            <ul>
                <li>Display a list of events and their statuses within a fragment using a RecyclerView.</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>EventStatusAdapter</li>
            </ul>
        </td>
    </tr>
</table>

</body>
</html>
