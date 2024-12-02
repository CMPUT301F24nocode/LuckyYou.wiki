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












