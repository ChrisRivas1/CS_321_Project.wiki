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



