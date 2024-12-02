# **CRC Documentation**

---

## **Controller Package**

### **AdminEventsAdapter**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Displays a list of admin events in a RecyclerView.    | `Event`                                     |
| Binds event data to views and handles navigation to `AdminEventOverlayActivity`. | `AdminEventOverlayActivity`                |
| Dynamically updates the event list.                  |                                             |

---

### **AvailableEventsAdapter**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Displays available events in a RecyclerView.          | `Event`                                     |
| Handles user interaction and role-based navigation.   | `EventLandingPageOrganizerActivity`, `EventLandingPageUserActivity` |
| Dynamically updates the list of available events.     | `ImageController`                           |

---

### **DBUtils**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Manages Firebase Firestore operations for user and event data. | `FirebaseFirestore`                        |
| Removes users from event entrant lists and updates status. |                                             |
| Fetches and updates user and event details.          | `User`                                      |

---

### **DeadlineWorker**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Automates entrant status updates post-deadline.      | `FirebaseFirestore`                         |
| Transfers users from "Selected" to "Cancelled" after deadlines. |                                             |

---

### **EntrantListAdapter**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Displays a list of entrants in a RecyclerView.        |                                             |
| Handles actions for sending notifications and canceling entrants. | `DBUtils`                                 |

---

### **EventController**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Manages event operations in Firestore.               | `FirebaseFirestore`                         |
| Handles entrant list management and image uploads.   | `FirebaseStorage`                           |
| Fetches events related to the current user.          | `Event`                                     |

---

### **EventImageAdapter**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Displays a list of event images in a RecyclerView.    |                                             |
| Deletes images from storage and dynamically updates the UI. | `ImageController`                         |

---

### **EventsPagerAdapter**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Provides fragments for event views: available, status, and user-created events. | `AvailableEventsFragment`, `EventStatusFragment`, `YourEventsFragment` |

---

### **EventStatusAdapter**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Displays event statuses in a RecyclerView.           | `Event`                                     |
| Shows the current status of events for the user.      | `ImageController`, `FirebaseFirestore`      |

---

### **FacilityAdapter**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Displays a list of facilities in a RecyclerView.      | `Facility`                                  |
| Handles navigation to detailed facility views.        | `FacilityLandingPageActivity`              |

---

### **FacilityController**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Manages facilities creation and retrieval in Firestore. | `FirebaseFirestore`                       |
| Fetches user-specific and global facility data.       | `Facility`                                  |

---

### **ImageController**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Manages image uploads, retrievals, and deletions.     | `FirebaseStorage`                           |
| Provides download URLs and placeholders for images.   |                                             |

---

### **MyFirebaseMessagingService**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Handles Firebase push notifications.                 | `EventLandingPageUserActivity`              |
| Displays notifications with event-related details.   | `NotificationManager`                       |

---

### **NotificationAdapter**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Displays a list of notifications in a RecyclerView.   | `Notification`                              |
| Binds notification data to UI components.            |                                             |

---

### **NotificationService**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Sends and stores notifications in Firestore.         | `FirebaseFirestore`                         |
| Supports push notifications via FCM.                 | `PushNotificationService`                   |

---

### **ProfileImageController**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Manages user profile image uploads and deletions.     | `FirebaseStorage`                           |
| Loads profile pictures using `Glide`.                | `Glide`, `DBUtils`                          |

---

### **qrUtils**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Converts a Bitmap to a SHA-256 hash encoded in Base64.|                                             |

---

### **SwipeRefreshHelper**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Simplifies `SwipeRefreshLayout` refresh actions.     | `SwipeRefreshLayout`                        |

---

### **topBarUtils**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Configures the top bar with text, back button, and visibility options. | `AppCompatActivity`                         |

---

### **YourEventsAdapter**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Displays user-created events in a RecyclerView.       | `Event`                                     |
| Handles navigation to event details and list updates. | `ImageController`, `EventLandingPageOrganizerActivity` |

---

## **Model Package**

### **Event**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Represents an event with attributes like ID, owner, name, and deadlines. |                                             |
| Implements `Serializable` for easy object transfer.  |                                             |

---

### **Facility**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Represents a facility with attributes like name, owner, and ID. |                                             |

---

### **Notification**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Represents a notification with recipient, content, and timestamps. |                                             |

---

### **User**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Represents a user with attributes like name, email, role, and preferences. |                                             |

---

## **Utils Package**

### **ProfilePictureGenerator**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Generates profile pictures with initials and styling. | `ProfileImageController`                   |

---

### **UserUtils**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Provides utility methods for user-specific operations. | `Settings`                                 |

---

## **View Package**

### **AdminEventListActivity**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Displays a list of events for admin users.           | `AdminEventsAdapter`                       |

---

### **AvailableEventsFragment**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Displays a list of available events for users.       | `AvailableEventsAdapter`                   |

---

### **CreateEventActivity**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Provides a form to create new events.                | `EventController`, `ImageController`       |

---

### **EventLandingPageUserActivity**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Displays event details for users.                    | `Event`, `DBUtils`                         |

---

### **NotificationActivity**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Displays notifications for users.                    | `NotificationAdapter`                      |

---

### **ProfileActivity**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Displays user profile information.                   | `ProfileImageController`, `DBUtils`        |

---

### **SignUpActivity**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Allows users to sign up for accounts.                | `DBUtils`                                  |

---

### **YourEventsFragment**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| Displays events created by the user.                 | `YourEventsAdapter`                        |

---

### **MainActivity**
| **Responsibilities**                                  | **Collaborators**                           |
|-------------------------------------------------------|---------------------------------------------|
| The main entry point for the application.            |                                             |

---












