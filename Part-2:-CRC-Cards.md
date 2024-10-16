# Profile Classes
### _MyProfileActivity_
| Responsibilities | Collaborators |
| --- | --- |
| - Display the users current profile information, and profile picture <br> - Provide option to edit or delete profile <br> Send updated information to ProfileController | - CreateProfileFragment <br> - EditProfileFragment <br> - UserProfile <br> - ProfileController |

### UserProfile
| Responsibilities | Collaborators |
| --- | --- |
| - Keep the users profile information, such as name, email, phone number and address <br> - Keep what app permissions the user has <br> |  | 

### CreateProfileFragment
| Responsibilities | Collaborators |
| --- | --- |
|- Constructs and displays the dialog that prompts user to fill out profile info on first use <br> - Recieves input for creating profile <br> - Validates inputs for creating profile <br> Sends updated profile information to ProfileController | - UserProfile <br> - ProfileDB <br> - ProfileController|

### EditProfileFragment
| Responsibilities | Collaborators |
| --- | --- |
| - Constructs and displays the dialog that appears when the user wants to edit their profile information <br> - Recieves input for editing profile <br> - Validates inputs for editing profile <br> - Displays option for a user to delete their profile <br> Sends new profile information to ProfileController | - UserProfile <br> - ProfileDB <br> - ProfileController |

### ProfileController
| Responsibilities | Collaborators |
| --- | --- |
| - updates ProfileDB to reflect changes every time user updates their profile information| - ProfileDB <br> UserProfile <br> - EditProfileFragment <br> CreateProfileFragment <br> - MyProfileActivity |

## Profile Database
### ProfileDB
| Responsibilities | Collaborators |
| --- | --- |
| - Adds an a profile to Firebase Firestore database <br> - Edit/Delete the profile in Firebase Firestore database <br> - Get profile data from Firebase Firestore database <br> | - ProfileDBConnector <br> - User Profile <br> - ProfileController |

### ProfileDBConnector
| Responsibilities | Collaborators |
| --- | --- |
| - Connects to the Firebase Firestone Database | - ProfileDB |





# Organizer Classes
### MyOrganizedEventsActivity
| Responsibilities | Collaborators |
| --- | --- |
| - Display list of all events the current user has organized <br> - All events are selectable so the organzier can view the waiting list or attendee list - Allow the organizer to create a new Event, or edit an Event <br> - Send updated information to EventOrgController | - AttendeeListArrayAdapter <br> - WaitingListArrayAdapter <br> - MyOrganizedEventsListArrayAdapter <br> Event <br> - EditEventFragment <br> - CreateEventFragment <br> - EventOrgController |

## Organized Events Database
### EventOrgDB
| Responsibilities | Collaborators |
| --- | --- |
| - Adds an Event to Firebase Firestore database <br> - Edit/Delete the Event in Firebase Firestore database <br> - adds/removes an entrant to the list of entrants of the Event in database <br> - Get Event data from Firebase Firestore database <br> | - EventOrgDBConnector <br> - Event <br> - User Profile <br> - EventOrgController |

### EventOrgDBConnector
| Responsibilities | Collaborators |
| --- | --- |
| - Connects to the Firebase Firestone Database | - EventOrgDB |

## Organized Event Array Adapters
### MyOrganizedEventsListArrayAdapter
| Responsibilities | Collaborators |
| --- | --- |
| - Adapter for the list of all events the current user has organized <br> | - MyOrganizedEventsActivity|

### WaitingListArrayAdapter
| Responsibilities | Collaborators |
| --- | --- |
| - Adapter for the list of all entrants for a single Event <br> | - MyOrganizedEventsActivity <br> |

### AttendeeListArrayAdapter
| Responsibilities | Collaborators |
| --- | --- |
| - Adapter for the list of chosen entrants for a single Event <br> - Display whether the attendee has accepted their invitation or not | - MyOrganizedEventsActivity <br> |

## Facilities
### Facility
| Responsibilities | Collaborators |
| --- | --- |
| - Keeps the user that is the owner of the Facility <br> - Keeps the name and address of the facility <br> - Keeps a list of Events hosted at that facility | - UserProfile <br> - Event|

### CreateFacilityFragment
| Responsibilities | Collaborators |
| --- | --- |
| - Constructs and displays the dialog for a user to create a Facility <br> - Validates that new facility is a unique Facility <br> - Grants the user organizer privileges once they create a facility <br> Sends new facility information to EventOrgController | - Facility <br> - EventOrgDB <br> -EventOrgController |

## Event Creation and Edit
### CreateEventFragment
| Responsibilities | Collaborators |
| --- | --- |
| - Constructs and displays the dialog to enter Event information <br> - Validate user input (including facility and user permissions) and create a new instance of the Event class <br> - Sends new event information to EventOrgController <br> - Creates a QR code for the event | - Event <br> - UserProfile <br> - Facility <br> - EventOrgDB <br> -EventOrgController |

### EditEventFragment
| Responsibilities | Collaborators |
| --- | --- |
| - Constructs and displays the dialog to edit event information <br> - Validate user input and update the Event object <br> - Provides option for user to delete their event, and can carry out that deletion <br> - Sends updated event information to EventOrgController| - Event <br> - MyEventListArrayAdapter <br> - EventListArrayAdapter <br> - EventOrgDB <br> -EventOrgController|

### EventOrgController
| Responsibilities | Collaborators |
| --- | --- |
| - Adds/Deletes Event from the creator's EventList when they create or delete an Event <br> - Ends the lottery after set date, selects winners, notifies winners, notifies losers <br> - Picks a new winner if a user declines invitation <br> - updates EventOrgDB and MyOrganizedEventsActivity to reflect changes everytime a change is made | - Event <br> - EventOrgDB <br> - UserProfile <br> - MyOrganizedEventsActivity <br> - EditEventFragment <br> - CreateEventFragment <br> - CreateFacilityFragment|

### Event
| Responsibilities | Collaborators |
| --- | --- |
| - Keeps all Event information, including poster, Facility, Organizer, list of Entrants, lottery start and end dates, geolocation preference, and more <br> | -  UserProfile Organizer <br> - UserProfile Entrants <br> - Facility <br> |



# Entrant Classes
### MyEnteredEventsActivity
| Responsibilities | Collaborators |
| --- | --- |
| - Display the list of all events the current user has entered a lottery for <br> - Display entry/invite status for each event <br> - Allow user to unjoin an event if they want <br> - provide button for user to scan a QR code | - MyEnteredEventsListArrayAdapter |

### EventEnteredController
| Responsibilities | Collaborators |
| --- | --- |
| - Adds/Deletes Event from the entrants EventList when they join or unjoin an event's lottery <br> - updates EventOrgDB and MyEnteredEventsActivity to reflect changes every time a change is made | - Event <br> - EventOrgDB <br> - UserProfile <br> - MyOrganizedEventsActivity |

### EntrantScannedEventFragment
| Responsibilities | Collaborators |
| --- | --- |
| - Displays the event information and poster when a user scans an event QR code <br> - Gives entrant the option to enter the lottery for the event | - Event <br> - MyEnteredEventsActivity <br> - EventOrgDB|

### MyEnteredEventsListArrayAdapter
| Responsibilities | Collaborators |
| --- | --- |
| - Adapter for the list of all events current user has entered the lottery for <br>  | - Event <br> - MyEnteredEventsFragment |


# Notification Classes
### Notification
| Responsibilities | Collaborators |
| --- | --- |
| - Knows content of message, its recipient and sender | - SendNotificationFragment <br> - UserProfile <br> - Firebase Firestore Database |


### MyNotificationsActivity
| Responsibilities | Collaborators |
| --- | --- |
| - Display the current users list of notifications | - MyNotificationsArrayAdapter <br> - Notification|

### SendNotificationFragment
| Responsibilities | Collaborators |
| --- | --- |
| - Constructs the dialog that appears when an organizer wants to send to entrant(s) <br> - Take in the users input of a string message, and entrant(s) they select <br> - Creates Notification object <br> - sends new notification information to MyNotificationsController |- UserProfile <br> - Notification <br> |

### MyNotificationsArrayAdapter
| Responsibilities | Collaborators |
| --- | --- |
| - Adapter for the list of notifications a user has received | - Notification|

### MyNotificationsController
| Responsibilities | Collaborators |
| --- | --- |
| - Adds notification to the recipient's list of notifications, and updates NotifDB and MyNotificationsActivity to reflect changes | - UserProfile <br> - Notification <br> - NotifDB |


# Admin Privilege Classes
### AdminActivity
| Responsibilities | Collaborators |
| --- | --- |
| - Page for admins to access all their admin-only lists and access to the objects of those lists delete, such as poster images, facilities, events or other users <br> Send updated facilites or events to EventOrgController <br> - Send updated profiles to ProfileController| - AllUsersArrayAdapter <br> - AllImagesArrayAdapter <br> - FacilitiesArrayAdapter <br> - AllEventListArrayAdapter <br> - EventOrgDB <br> - EventOrgController <br> - ProfileController |

### AllUsersArrayAdapter
| Responsibilities | Collaborators |
| --- | --- |
| - Adapter for the list of all app users <br> | - UserProfile <br> - AdminFragment|

### AllImagesArrayAdapter
| Responsibilities | Collaborators |
| --- | --- |
| - Adapter for the list of all Event poster images <br> | - Event <br> - AdminFragment|

### FacilitiesArrayAdapter
| Responsibilities | Collaborators |
| --- | --- |
| - Adapter for the list of all Facilities <br> | - Facility <br> - AdminFragment |

### AllEventListArrayAdapter
| Responsibilities | Collaborators |
| --- | --- |
| - Adapter for the list of all Events <br> |- Event <br> - AdminFragment |

