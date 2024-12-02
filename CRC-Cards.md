# CRC Documentation

## Controller Package

### AdminEventsAdapter
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays a list of admin events in a RecyclerView. | Event |
| Binds event data to views and handles navigation to `AdminEventOverlayActivity` on click. | AdminEventOverlayActivity |
| Supports updating the event list dynamically. | |

### AvailableEventsAdapter
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays a list of available events in a RecyclerView. | Event |
| Binds event data and handles user interaction, navigating based on role (organizer or user). | EventLandingPageOrganizerActivity, EventLandingPageUserActivity |
| Updates the list of available events dynamically. | ImageController |

### DBUtils
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Manages interactions with Firebase Firestore for user and event data operations. | FirebaseFirestore |
| Supports removing users from event entrant lists and updating their status. | |
| Fetches and updates user and event details. | User |

### DeadlineWorker
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Automates the management of entrant statuses when event deadlines pass. | FirebaseFirestore |
| Moves users from "Selected" to "Cancelled" if the event deadline has passed. | |

### EntrantListAdapter
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays a list of entrants in a RecyclerView. | |
| Handles actions for sending notifications and canceling entrants. | DBUtils |

### EventController
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Manages event operations in Firestore, including creation, updating, and fetching. | FirebaseFirestore |
| Handles entrant list management and event image uploads. | FirebaseStorage |
| Supports retrieving events related to the current user. | Event |

### EventImageAdapter
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays a list of event images in a RecyclerView. | |
| Handles image deletion from storage and updates the UI dynamically. | ImageController |

### EventsPagerAdapter
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Provides fragments for different event views (available, status, and user's events). | AvailableEventsFragment, EventStatusFragment, YourEventsFragment |

### EventStatusAdapter
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays a list of event statuses in a RecyclerView. | Event |
| Determines and displays the current status of events for the user. | ImageController, FirebaseFirestore |

### FacilityAdapter
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays a list of facilities in a RecyclerView. | Facility |
| Handles navigation to detailed views of facilities. | FacilityLandingPageActivity |

### FacilityController
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Manages creation, addition, and retrieval of facilities in Firestore. | FirebaseFirestore |
| Fetches user-specific and all facilities from Firestore. | Facility |

### ImageController
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Uploads, retrieves, and deletes images in Firebase Storage. | FirebaseStorage |
| Provides download URLs for event images and placeholders. | |

### MyFirebaseMessagingService
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Handles Firebase push notifications. | EventLandingPageUserActivity |
| Displays notifications with event-related details. | NotificationManager |

### NotificationAdapter
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays a list of notifications in a RecyclerView. | Notification |
| Binds notification data to UI components. | |

### NotificationService
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Sends and stores notifications in Firestore. | FirebaseFirestore |
| Supports sending push notifications via FCM. | PushNotificationService |

### ProfileImageController
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Manages user profile image operations including upload, retrieval, and deletion. | FirebaseStorage |
| Loads user profile pictures using Glide. | Glide, DBUtils |

### qrUtils
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Hashes a Bitmap image to a SHA-256 hash and encodes it in Base64. | |

### SwipeRefreshHelper
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Provides utility for managing SwipeRefreshLayout refresh actions. | SwipeRefreshLayout |

### topBarUtils
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Configures the top bar with banner text, back button functionality, and visibility settings. | AppCompatActivity |

### YourEventsAdapter
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays a list of events created by the user in a RecyclerView. | Event |
| Handles navigation to event details and updates event lists dynamically. | ImageController, EventLandingPageOrganizerActivity |

---

## Model Package

### Event
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Represents an event with details such as ID, owner, name, description, rules, deadlines, ticket price, image URI, and facility. | |
| Implements Serializable for ease of object passing between activities. | |

### Facility
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Represents a facility with attributes such as owner, name, description, and unique ID. | |

### Notification
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Represents a notification with recipient, content, time sent, and flags for organizer or admin roles. | |
| Automatically generates the current timestamp if not provided. | |

### User
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Represents a user with attributes such as name, email, phone number, role (admin or organizer), notification preferences, and device ID. | |
| Stores notification lists for admins and organizers. | |

---

## Utils Package

### ProfilePictureGenerator
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Generates profile pictures with initials and random background colors. | ProfileImageController |
| Creates a bitmap image with user initials and custom styling. | |

### UserUtils
| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Provides utility methods for user-specific operations, such as retrieving the device ID. | Settings |

---

## View Package

/**
 * AdminEventListActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Displays a list of events for admin users.                | AdminEventsAdapter      |
| Allows admin users to view and manage events.             |                          |

/**
 * AdminEventOverlayActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Provides a detailed view of an event for admin users.      | Event                   |
| Allows admin users to edit event details and manage entrants. | DBUtils |

/**
 * AdminPageListActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Displays a list of pages or sections for admin users.     |                          |
| Allows admin users to navigate to different admin functionalities. | |

/**
 * AdminProfileListActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Displays a list of profiles for admin users.             | AdminProfileOverlayDialog |
| Allows admin users to view and manage user profiles.      |                          |

/**
 * AdminProfileOverlayDialog
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Provides a detailed view of a user profile for admin users.| User                     |
| Allows admin users to edit user details and manage notifications. | DBUtils |

/**
 * AvailableEventsFragment
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Displays a list of available events for users.            | AvailableEventsAdapter  |
| Allows users to view and join events.                     |                          |

/**
 * ChooseAttendeeActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Allows organizers to choose attendees for their events.    | EntrantListAdapter      |
| Manages the selection and notification of attendees.       | DBUtils                 |

/**
 * CreateEventActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Provides a form for users to create new events.           | EventController         |
| Allows users to input event details and upload images.    | ImageController         |

/**
 * CreateEventOptionsActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Provides options for creating a new event.                | CreateEventActivity     |
| Allows users to choose the type of event to create.        |                          |

/**
 * EntrantListActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Displays a list of entrants for an event.                | EntrantListAdapter      |
| Allows organizers to manage and notify entrants.          | DBUtils                 |

/**
 * EventEditActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Provides a form for users to edit event details.          | EventController         |
| Allows users to update event information and images.      | ImageController         |

/**
 * EventLandingPageOrganizerActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Displays the landing page for an event for organizers.    | Event                   |
| Allows organizers to view event details and manage entrants. | DBUtils |

/**
 * EventLandingPageUserActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Displays the landing page for an event for users.         | Event                   |
| Allows users to view event details and join events.        | DBUtils                 |

/**
 * EventStatusFragment
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Displays the status of events for users.                  | EventStatusAdapter      |
| Allows users to view the status of events they have joined. | |

/**
 * FacilityCreateActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Provides a form for users to create new facilities.        | FacilityController      |
| Allows users to input facility details.                   |                          |

/**
 * FacilityEditActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Provides a form for users to edit facility details.       | FacilityController      |
| Allows users to update facility information.              |                          |

/**
 * FacilityLandingPageActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Displays the landing page for a facility.                 | Facility                |
| Allows users to view facility details.                    |                          |

/**
 * FacilityListActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Displays a list of facilities.                            | FacilityAdapter         |
| Allows users to view and manage facilities.               |                          |

/**
 * LocationActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Manages location-related functionalities.                  |                          |
| Allows users to select or input location details.         |                          |

/**
 * LoginActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Provides a form for users to log in.                      | DBUtils                 |
| Allows users to authenticate and access the application.   |                          |

/**
 * NotificationActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Displays a list of notifications for users.               | NotificationAdapter     |
| Allows users to view and manage notifications.            |                          |

/**
 * ProfileActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Displays the user's profile information.                   | ProfileImageController  |
| Allows users to view and edit their profile details.      | DBUtils                 |

/**
 * ProfileOverlayActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Provides a detailed view of a user's profile.              | User                    |
| Allows users to view and edit their profile information.   | DBUtils                 |

/**
 * QROrganiserActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Manages QR code functionalities for organizers.            | qrUtils                 |
| Allows organizers to generate and scan QR codes.          |                          |

/**
 * QRUserActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Manages QR code functionalities for users.                 | qrUtils                 |
| Allows users to scan QR codes.                            |                          |

/**
 * SendNotificationOverlay
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Provides a form for sending notifications.                 | NotificationService     |
| Allows users to input notification details and send notifications. | |

/**
 * SignUpActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Provides a form for users to sign up.                     | DBUtils                 |
| Allows users to create a new account.                     |                          |

/**
 * SplashScreenActivity
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Displays a splash screen when the application starts.     |                          |
| Provides a loading screen while the application initializes. | |

/**
 * YourEventsFragment
 */
| **Responsibilities**                                      | **Collaborators**       |
|------------------------------------------------------------|--------------------------|
| Displays a list of events created by the user.            | YourEventsAdapter       |
| Allows users to view and manage their events.             |                          |













