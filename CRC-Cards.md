# Event
### Responsibilities:
- Store event info (name, description, schedule, capacity, price, registration window, poster, organizer)
- Provide event details
- Manage state: registration open, closed, lottery drawn, final list confirmed
- Generate unique identifier for QR code linking
- Track geolocation requirement setting
### Collaborators: 
Organizer, WaitingList, EventRepository, QRCodeGenerator, NotificationService

# WaitingList
### Responsibilities:
- Store list of entrants interested in an event
- Track entrant status (waiting, selected, accepted, declined, cancelled)
- Support joins, leaves, and capacity limits
- Provide data for lottery selection
- Store entrant geolocation data when captured
### Collaborators:
Event, EntrantProfile, LotterySystem, EventRepository, GeolocationService

# LotterySystem
### Responsibilities:
- Randomly select specified number of entrants from waiting list
- Handle replacement draws if entrants decline or are cancelled
- Track lottery results
### Collaborators: 
WaitingList, NotificationService, EventRepository

# EntrantProfile
### Responsibilities:
- Store entrant’s personal data (name, email, optional phone number)
- Maintain device-based identity (no username/password)
- Track event history (joined, selected, not selected, accepted, declined)
- Allow profile updates and deletion
- Manage notification preferences (opt-in/out)
- Filter available events by interests and availability
### Collaborators: 
WaitingList, Event, NotificationService, EventRepository, DeviceIdentifier

# Organizer
### Responsibilities:
- Create and configure events (details, capacity, registration period, price)
- Set geolocation requirements (on/off)
- Upload and update event posters
- View waiting list with entrant counts
- View entrant locations on map (when geolocation enabled)
- Trigger lottery draws for specified number of entrants
- View lists: invited entrants, accepted entrants, declined entrants, cancelled entrants
- Cancel entrants who fail to register
- Send notifications
- Export final list of entrants (CSV)
### Collaborators: 
Event, WaitingList, LotterySystem, NotificationService, EventRepository, QRCodeGenerator, GeolocationService

# Administrator
### Responsibilities:
- Browse all events, profiles, and images in system
- Remove events, entrants, organizers, or images violating policy
- Access logs of organizer notifications
### Collaborators: 
EventRepository, Organizer, EntrantProfile, Event, NotificationService

# NotificationService
### Responsibilities:
- Send notifications to entrants via app (lottery win, lottery loss, invitation reminders)
- Send notifications from organizers to groups (waiting list, selected, cancelled)
- Respect entrant notification preferences
- Log notifications sent
### Collaborators: 
Organizer, EntrantProfile, Administrator, EventRepository

# QRCodeGenerator
### Responsibilities:
- Generate unique QR code for each event
- Encode event identifier in scannable format
- Decode scanned QR codes to retrieve event identifier
### Collaborators: 
Event, EventRepository

# EventRepository (FirebaseAdapter)
### Responsibilities:
- Store and retrieve retrieve events, waiting lists, entrant profiles
- Provide real-time sync with Firebase
- Store images and notification logs
- Support queries (browse events, filter events, lookup by ID)
### Collaborators: 
Event, Organizer, EntrantProfile, NotificationService, Administrator, WaitingList

# GeolocationService
### Responsibilities:
- Capture device location when entrant joins waiting list
- Store location data associated with entrant and event
- Provide location data for map visualization
- Verify location is available when geolocation required
### Collaborators: 
WaitingList, Organizer, EventRepository, EntrantProfile

# DeviceIdentifier
### Responsibilities:
- Generate unique device identifier for authentication
- Store and retrieve device ID
- Associate device ID with entrant profile
### Collaborators: 
EntrantProfile, EventRepository

# CSVExporter
### Responsibilities:
- Format final attendee list data as CSV
- Generate downloadable CSV file
### Collaborators: 
Organizer, EventRepository, WaitingList