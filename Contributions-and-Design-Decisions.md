## Deliverable 4
### Contributions
For this sprint, we focused on implementing the Profile Management System. The work was distributed among the team based on the assigned user stories. Each member was responsible for implementing their user story and implementing it into the app.

|User Story/Task| Assignee| Status |
|-- | -- | --
|Create Profile with Interests| Chris, Azlan| Completed |
|Set Social and Matching Preferences | Chris| Completed|
|Preview and Edit Public Profile| Siya| In-progress|
|Set Weekly Availability| Saina | In-progress|
|Setup Database| Max | Completed|
|Backend API Scaffolding| Chris, Azlan| Completed|
|Messaging Frontend| Azlan, Siya| Completed|
|Messaging Backend| Azlan| Completed|
|Matching/Swiping Functionality| Azlan| Completed|
|Events Page| Maximo| Completed|
|AI Profile Assistant| Saina| Completed|

### Design Decisions
1. **Components in Frontend**

We used React components to separate different tasks to make code easier to maintain and update. This also helped to allow members to work on tasks independently. 

2. **API Backend**

We used FastAPI to handle request between the frontend and the database. This allowed data to be saved and retrieved through API endpoints.

3. **Database Structure**

We use SQLite to store user information, interests, and preferences. We have separate tables and junction tables to allow users to have multiple interests and preferences

4. **Messaging Functionality**

We store Messages as strings in our SQLite Database and enter/retrieve them using the SQLite queries in python.

### Design Diagrams

# Relational Schema (Matching App)

Logical schema mapped from the EER model. Primary keys are **bold**, foreign keys are marked `(FK)`.

## Entities

### users
- **Primary Key:** userid

| userid | username | email | name | age | bio | password_hash |
|---|---|---|---|---|---|---|
| Integer | String (UNIQUE) | String (UNIQUE) | String | Integer (>= 18) | String | String |

### interests
- **Primary Key:** interestid

| interestid | interestname |
|---|---|
| Integer | String (UNIQUE) |

### relationships
- **Primary Key:** goalid

| goalid | goalname |
|---|---|
| Integer | String (UNIQUE) |

### languages
- **Primary Key:** languageid

| languageid | languagename |
|---|---|
| Integer | String (UNIQUE) |

### time_slots
- **Primary Key:** slotid

| slotid | day | period |
|---|---|---|
| Integer | String | String |

*UNIQUE (day, period)*

### events
- **Primary Key:** eventid
- **Foreign Key(s):** organizer (references users)

| eventid | organizer | name | description | location | date | time |
|---|---|---|---|---|---|---|
| Integer | Integer (FK) | String | String | String | String (date) | String (time) |

## Binary M:N Relationships

### user_interests
- **Primary Key:** userid, interestid
- **Foreign Key(s):** userid (references users), interestid (references interests)

| userid | interestid |
|---|---|
| Integer (FK) | Integer (FK) |

### user_relationships
- **Primary Key:** userid, goalid
- **Foreign Key(s):** userid (references users), goalid (references relationships)

| userid | goalid |
|---|---|
| Integer (FK) | Integer (FK) |

### user_languages
- **Primary Key:** userid, languageid
- **Foreign Key(s):** userid (references users), languageid (references languages)

| userid | languageid |
|---|---|
| Integer (FK) | Integer (FK) |

### user_availability
- **Primary Key:** userid, slotid
- **Foreign Key(s):** userid (references users), slotid (references time_slots)

| userid | slotid |
|---|---|
| Integer (FK) | Integer (FK) |

### attendees
- **Primary Key:** eventid, userid
- **Foreign Key(s):** eventid (references events), userid (references users)

| eventid | userid |
|---|---|
| Integer (FK) | Integer (FK) |

### matches
- **Primary Key:** matchid
- **Foreign Key(s):** user1id (references users), user2id (references users)

| matchid | user1id | user2id |
|---|---|---|
| Integer | Integer (FK) | Integer (FK) |

### swipes
- **Primary Key:** swipeid
- **Foreign Key(s):** swiperid (references users), swipeeid (references users)

| swipeid | swiperid | swipeeid | liked |
|---|---|---|---|
| Integer | Integer (FK) | Integer (FK) | Integer (0/1) |

*UNIQUE (swiperid, swipeeid)*

### messages
- **Primary Key:** messageid
- **Foreign Key(s):** senderid (references users), recipientid (references users)

| messageid | senderid | recipientid | body | senttime |
|---|---|---|---|---|
| Integer | Integer (FK) | Integer (FK) | String | String (datetime, default now) |

## Multivalued Attributes

None. Interests, languages, relationship goals, and availability are modeled as separate lookup entities joined through M:N relations rather than as multivalued attributes.

## Assumptions

- Passwords are stored as a hash (`password_hash`), never in plaintext.
- `age` is constrained to be >= 18; `username` and `email` are unique.
- Availability uses a fixed set of (day, period) slots seeded in `time_slots`; `user_availability` links a user to the slots they chose.
- `interests`, `relationships` (goals), `languages`, and `time_slots` are seeded lookup entities, not user-created.
- `matches` represents a mutual match as an unordered pair of users (stored with the smaller userid first); `matchid` is a surrogate key.
- `swipes` records a like or pass (`liked` = 1/0); the UNIQUE (swiperid, swipeeid) constraint prevents duplicate swipes; `swipeid` is a surrogate key.
- `messages` are directional (senderid → recipientid); `senttime` defaults to the current UTC time. A conversation is all messages between two users in either direction. Messaging is limited to matched users (enforced in application logic).
- The legacy `availability` table present in the schema is unused and is excluded from this model.
- Derived attributes are not included in the schema.


