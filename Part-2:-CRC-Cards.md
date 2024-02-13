# DatabaseService
Responsibilities | Collaborators
-- | --
Maintain/Store data for users |
Track creation of Users in database | User, MainActivity
Track creation of Events in database | Event, EventCreationPage
Delete Users from Database | Administrator
Delete Events from Database | Administrator
Provide a list of events and users when requested |
Provide a list of images (posters or profile pictures) when requested | Administrator

# MainActivity
Responsibilities | Collaborators
-- | --
Initializing app and creating Event and User classes when app starts | DatabaseService, Event, User
Display QR Code Scanner | QRCodeScanner
Show Nav Bar |
Create new UUID for User when app is started without one | DatabaseService, User

# QRCodeScanner
Responsibilities | Collaborators
-- | --
Letting Attendees check in by scanning QR code | Attendee, QRCode
Telling Events about new checkins | Event, Attendee
Let attendees scan QR code to go to event details without checkin | Event, EventDetailsPage
Update Attendees Checked In Event | Attendee, Event
Be used when creating event to reuse existing QR code and associate it with a new event | EventCreationPage, QRCode

# User
Responsibilities | Collaborators
-- | --
Contain information about a specific user instance | DatabaseService
Update User information | DatabaseService
Update User profile picture | DatabaseService
Delete User | DatabaseService

# Organizer
Responsibilities | Collaborators
-- | --
Create Events | DatabaseService
Send notifications to Event Attendees | NotificationService, Event
Share QR Codes | QRCode, EventDetailsPage
Recieve notification when crossing checkin milestone for an event | NotificationService

# Attendee
Responsibilities | Collaborators
-- | --
Check in to event by scanning QR code | MainActivity, QRCodeScanner
Receive Notifications about event | NotificationService
Holds checked in event | Event

# Event
Responsibilities | Collaborators
-- | --
Store information/details about a specific event instance | DatabaseService
Hold list of previous Announcements | DatabaseService
Update list of previous announcements when receiving notification | DatabaseService, NotificationService
Generate QR Code for new event (promotion QR code and checkin QR code) | QRCode
Delete itself | DatabaseService
Send notification alert when crossing major milestones | NotificationService, QRCodeScanner
Increment number of attendees for specific event when someone checks in | DatabaseService, QRCodeScanner
Update poster image | DatabaseService
Store location of event, update event in database | DatabaseService

# QRCode
Responsibilities | Collaborators
-- | --
Provide Image of QRCode |
Hold URL associated with QR Code |
Used by attendees to check in when scanned | QRCodeScanner, Attendee
Wants to be shared by organizers | EventDetailsPage, Organizer

# Administrator
Responsibilities | Collaborators
-- | --
Remove Events | Event
Delete Users | User
Delete user profile pictures and event posters | User, Event
Browse all events | DatabaseService, EventDashboard
Browse User profiles | DatabaseService
Browse User Profile pictures and event posters | DatabaseService

# EventDetailsPage
Responsibilities | Collaborators
-- | --
Show details about event | Event
Show event poster | Event
Show Past notifications / announcements | NotificationService, Event, DatabaseService
Show organizer the promo and checkin QR codes for an event | Organizer, Event, QRCode
Show organizer list of checked in attendees and total number of checked in attendees | DatabaseService
Show button that allows admins to delete event | Administrator, Event
Show button to upload poster image to event | Event
Show button to enable/disable geolocation for verification for this event (choose event location) | GeolocationService, Event

# EventCreationPage
Responsibilities | Collaborators
-- | --
Allow organizers to create events with event details | DatabaseService, Event
Optionally select and upload a poster image when creating event | DatabaseService, Event
Optionally reuse an existing QRCode and associate it with the new event for either the promotional code or the checkin code | QRCodeScanner, QRCode, Event, DatabaseService
Optionally set a location for the new event | GeolocationService, DatabaseService, Event
Store the user that created the event as an organizer | Organizer, Event, User, DatabaseService

# EventCreationPage
Responsibilities | Collaborators
-- | --