
<h1>User</h1>
<h2>Entrant Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Join the waiting list for an event.</td>
      <td>Event class, NotificationService</td>
    </tr>
    <tr>
      <td>Leave the waiting list for an event</td>
      <td>Event class</td>
    </tr>
    <tr>
      <td>Provide personal information (name, email, phone)</td>
      <td>User class, Database class</td>
    </tr>
    <tr>
      <td>Update profile information</td>
      <td>User class, Database class</td>
    </tr>
    <tr>
      <td>Upload a profile picture</td>
      <td>ImageUploader class</td>
    </tr>
    <tr>
      <td>Remove a profile picture</td>
      <td>ImageUploader class</td>
    </tr>
    <tr>
      <td>Receive notification for lottery result (win/lose)</td>
      <td>NotificationService, Event class</td>
    </tr>
    <tr>
      <td>Accept/decline invitation to sign up</td>
      <td>Event class, NotificationService</td>
    </tr>
    <tr>
      <td>View event details by scanning QR code</td>
      <td>QRCodeScanner class, Event class</td>
    </tr>
    <tr>
      <td>Register for an event via QR code</td>
      <td>QRCodeScanner class, Event class</td>
    </tr>
    <tr>
      <td>Be identified by device</td>
      <td>Device class</td>
    </tr>
    <tr>
      <td>View warning before joining a geolocation-based event</td>
      <td>GeolocationVerifier class, Event class</td>
    </tr>
  </tbody>
</table>

<h2>User Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Manage general user information (name, email, roles)</td>
      <td>Authentication class</td>
    </tr>
    <tr>
      <td>Handle user profiles, authentication, and role management</td>
      <td>Authentication class, Admin class</td>
    </tr>
    <tr>
      <td>Assign user roles (admin or regular user)</td>
      <td>Admin class</td>
    </tr>
  </tbody>
</table>

<h2>Authentication Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Handle user login and session management</td>
      <td>User class, Device class</td>
    </tr>
    <tr>
      <td>Authenticate devices</td>
      <td>Device class, Entrant class</td>
    </tr>
  </tbody>
</table>

<h2>Device Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Identify users by device</td>
      <td>Entrant class, GeolocationVerifier class</td>
    </tr>
    <tr>
      <td>Provide geolocation services when required</td>
      <td>Entrant class, Authentication class</td>
    </tr>
  </tbody>
</table>



<h1>Organizer</h1>
<h2>Organizer Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Create and manage event</td>
      <td>Event class, QRCodeGenerator</td>
    </tr>
    <tr>
      <td>Generate unique promotional QR codes for events</td>
      <td>QRCodeGenerator, Event class</td>
    </tr>
    <tr>
      <td>View list of entrants on the waiting list</td>
      <td>Entrant class, GeolocationVerifier class</td>
    </tr>
    <tr>
      <td>Enable/disable geolocation requirement for events</td>
      <td>GeolocationVerifier class, Event class</td>
    </tr>
    <tr>
      <td>Upload and update event poster</td>
      <td>ImageUploader class, Event class</td>
    </tr>
    <tr>
      <td>Send notifications to chosen entrants</td>
      <td>NotificationService, Entrant class</td>
    </tr>
    <tr>
      <td>Set system to sample attendees from waiting list</td>
      <td>Event class, LotteryManager</td>
    </tr>
    <tr>
      <td>Draw replacement applicants when cancellations occur</td>
      <td>LotteryManager, Event class</td>
    </tr>
    <tr>
      <td>View final list of selected participants</td>
      <td>Event class</td>
    </tr>
    <tr>
      <td>View cancelled participants</td>
      <td>Event class</td>
    </tr>
  </tbody>
</table>

<h2>LotteryManager Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Handle lottery selection for events</td>
      <td>Event class, Entrant class</td>
    </tr>
    <tr>
      <td>Manage invitation statuses (accept/decline)</td>
      <td>Event class, NotificationService</td>
    </tr>
  </tbody>
</table>

<h2>QRCodeScanner Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Scan QR codes to show event details</td>
      <td>Event class</td>
    </tr>
    <tr>
      <td>Register entrants for an event using QR codes</td>
      <td>Event class, Entrant class</td>
    </tr>
    </tr>
  </tbody>
</table>

<h2>GeolocationVerifier Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Verify the location of users for joining events</td>
      <td>Entrant class, Device class</td>
    </tr>
    <tr>
      <td>Provide options for enabling/disabling geolocation</td>
      <td>Organizer class, Event class</td>
    </tr>
  </tbody>
</table>

<h1>Admin</h1>
<h2>Admin Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Remove events</td>
      <td>Event class</td>
    </tr>
    <tr>
      <td>Remove user profiles</td>
      <td>User class</td>
    </tr>
    <tr>
      <td>Remove images</td>
      <td>Image class</td>
    </tr>
    <tr>
      <td>Remove hashed QR code data</td>
      <td>QRCodeStorage</td>
    </tr>
    <tr>
      <td>Browse events</td>
      <td>Event class</td>
    </tr>
    <tr>
      <td>Browse user profiles</td>
      <td>User class</td>
    </tr>
    <tr>
      <td>Browse images</td>
      <td>Image class</td>
    </tr>
    <tr>
      <td>Remove facilities violating app policy</td>
      <td>Facility class</td>
    </tr>
    <tr>
      <td>Manage default admin (initial setup)</td>
      <td>User class</td>
    </tr>
    <tr>
      <td>Assign or revoke admin privileges to/from a user</td>
      <td>User class</td>
    </tr>
  </tbody>
</table>

<h2>NotificationService Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Send notifications to entrants (win/lose, event changes)</td>
      <td>Entrant class, Organizer class</td>
    </tr>
    <tr>
      <td>Send notifications to admins about event status</td>
      <td>Admin class, Event class</td>
    </tr>
  </tbody>
</table>

<h2>FirebaseManager Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Store event details and waiting list in Firebase</td>
      <td>Event class, Entrant class</td>
    </tr>
    <tr>
      <td>Manage real-time updates for event status and attendance</td>
      <td>Event class</td>
    </tr>
  </tbody>
</table>

<h2>SettingsManager Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Adjust app settings (notifications, privacy, geolocation)</td>
      <td>User class, NotificationService</td>
    </tr>
    </tr>
  </tbody>
</table>

<h2>ImageUploader Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Allow event organizers to upload event posters</td>
      <td>Organizer class, Event class</td>
    </tr>
    <tr>
      <td>Manage image storage and retrieval</td>
      <td>FirebaseManager</td>
    </tr>
  </tbody>
</table>

<h1>Supporting Classes</h1>
<h2>ErrorHandler Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Handle app errors and maintain smooth functionality</td>
      <td>Event class, User class, FirebaseManager</td>
    </tr>
  </tbody>
</table>

<h2>FeedbackManager Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Handle user feedback (bugs, support queries)</td>
      <td>User class, NotificationService</td>
    </tr>
  </tbody>
</table>

<h2>ShareManager Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Allow users to share event details and QR codes</td>
      <td>Event class, QRCodeScanner, User class</td>
    </tr>
  </tbody>
</table>