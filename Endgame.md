# Endgame — CS 321 Project

## 1. Change Log

During the semester, our application evolved from an initial profile-management prototype into a more functional social matching platform.

**Profile Management:** Our initial implementation focused on a React-based interface for creating and displaying profiles. As development progressed, we integrated a FastAPI backend and SQLite database to support persistent user information, including profile details and matching preferences.

**Authentication:** During implementation and testing, we identified that the original sign-in process did not sufficiently verify user credentials. We updated account creation and sign-in functionality to use salted password hashing and password verification.

**AI Integration:** In the final sprint, we added an AI-assisted profile feature using GMU's PatriotAI service. The implementation initially required clarification of the university's API configuration. After receiving vendor documentation, we updated the backend to use the Responses API and integrated the service with the profile interface.

## 2. Technology Used

Our implementation uses the following technologies and development tools:

- **JavaScript and React:** Frontend components and interactive user interfaces.
- **Vite:** Frontend development and build tooling.
- **Python and FastAPI:** Backend API endpoints and business logic.
- **SQLite:** Persistent storage of application data.
- **HTTP/JSON:** Communication between the frontend, backend, and AI service.
- **PatriotAI Responses API:** Context-aware AI assistance using user profile information.
- **Git and GitHub:** Version control, feature branches, pull requests, and collaborative development.

## 3. Contributions and Design Decisions

### Profile Management and PatriotAI — Saina

Implemented and improved profile-management functionality, including frontend components and backend integration.

Developed the PatriotAI profile assistant, which:

- Provides three predefined questions related to profile improvement, suggested activities, and connection preferences.
- Retrieves relevant profile information from the application database.
- Sends the selected question and profile context to PatriotAI.
- Displays the generated answer in a frontend overlay.
- Handles unavailable service responses and API errors.

Also implemented password hashing and password verification improvements for account creation and sign-in.

**Relevant source files:**

- `backend/ai_assistant.py`
- `frontend/src/components/ProfileAssistant.jsx`
- `frontend/src/components/ProfileAssistant.css`
- `backend/users.py`
- `frontend/src/components/SignIn.jsx`
- `frontend/src/components/CreateProfile.jsx`

**Relevant pull requests:**

- [[Profile improvements and authentication — PR #14](https://github.com/ChrisRivas1/CS_321_Project/pull/14)](https://github.com/ChrisRivas1/CS_321_Project/pull/14)
- [[Final PatriotAI API integration — PR #15](https://github.com/ChrisRivas1/CS_321_Project/pull/15)](https://github.com/ChrisRivas1/CS_321_Project/pull/15)

**Design diagrams:** 
<img width="1649" height="430" alt="01_AI_Assistant_Use_Case" src="https://github.com/user-attachments/assets/380d9218-8b36-4131-929a-80a1365c0038" />
<img width="2246" height="1500" alt="02_AI_Assistant_Sequence" src="https://github.com/user-attachments/assets/50d24f00-eceb-4760-b955-a372bb9d2728" />
<img width="893" height="1117" alt="03_AI_Assistant_Activity" src="https://github.com/user-attachments/assets/fae930b6-e94d-4372-bedf-de7beb868099" />
<img width="2246" height="1881" alt="04_Authentication_Sequence" src="https://github.com/user-attachments/assets/4ee1a6dd-31e7-4c4e-8244-b5c93f95dc7e" />
1. AI Assistant Use Case Diagram: Illustrates how users interact with the three predefined AI assistance questions.

2. AI Assistant Sequence Diagram: Describes the flow of profile information between the frontend, backend, database, and PatriotAI service.

3. AI Assistant Activity Diagram: Documents question validation, retrieval of profile context, API requests, and error handling.

4. Authentication Sequence Diagram: Illustrates account registration, password hashing, and password verification during sign-in.

These diagrams correspond to the implemented functionality in backend/ai_assistant.py, backend/users.py, backend/db.py, and the relevant React components.

Peer review: Pending verification and approval by another team member.

### Database Implementation and Events with Integrated Search Bar – Maximo Welsh

I focused on the initial database structure of the database using SQLite3, which was then expanded upon by all team members and still serves as the base of the database today. As well as the entire backend and frontend of the Events section of the program aside from the visual aspect.

As for the Database:

- The database uses primary and foreign key relationships, allowing new tables and functionality to be easily integrated as the project expands.
- It was initially created to support basic user profiles, interests, and availability, with all team members building upon this foundation to support additional features.

When considering the events section of the application, including an integrated search bar and event attendance functionality:

- Implemented two database tables for the events section: one storing the event organizer, name, location, date, time, and description, while the other keeps track of event attendees.
- Developed an integrated search bar that uses the SQL `LIKE` operator alongside Python to retrieve events based on user input.
- Implemented backend functionality using Python and FastAPI to allow users to create, search for, join, and leave events.
- Integrated a single button into the UI that serves as both the Join Event and Leave Event button, dynamically switching depending on the user's attendance status, providing a more intuitive and interactive user experience.

**Relevant Pull Requests:**
[Implement SQLite database schema #13](https://github.com/ChrisRivas1/CS_321_Project/pull/13)

**Relevant Source Files:**
- `backend/db.py` – Initial database implementation and event-related tables.
- `backend/main.py` – FastAPI endpoints for creating, searching, joining, and leaving events.
- `frontend/src/components/Events.jsx` – Events interface, integrated search bar, event creation form, and dynamic Join/Leave button.

**Technology Used:**
- **JavaScript:** Handles event interactions, search functionality, and event creation.
- **React:** Manages component state, event listings, search input, and dynamic Join/Leave buttons.
- **Vite:** Provides the frontend development and testing environment.
- **Python:** Implements backend logic and database interactions.
- **FastAPI:** Provides API endpoints for creating, searching, joining, and leaving events.
- **SQLite3:** Provides the database infrastructure for storing user information, events, and event attendees.
- **SQL:** Manages database tables, primary and foreign key relationships, and event searches through the `LIKE` operator.

### Matching Functionality, Explore Page, and Messaging Backend — Azlan Choudhry

Implemented the core matching experience and the messaging system, spanning the Explore page, the swipe-based matching backend, the Matches view, and the full message persistence layer.

Developed the **Explore page and matching functionality**, which:

- Loads a deck of candidate profiles from the backend, one at a time, excluding the current user and anyone already swiped on.
- Lets the user Pass or Like each candidate, recording every swipe in the database.
- Detects a mutual like on the backend and creates a match automatically.
- Displays an animated "It's a match!" popup, with a "Send a Message" action that opens a conversation with the new match.
- Handles the empty state ("No more users") and a loading state so the deck never gets stuck.

Developed the **Matches page**, which:

- Retrieves the current user's matches from the backend and lists each matched user with their interests.
- Provides a Message button on each match that opens a conversation directly.

Developed the **Messaging system (backend + frontend)**, which:

- Adds a `messages` table and a dedicated backend module for sending messages, loading a conversation between two users, and listing a user's message contacts.
- Persists every message in the database (sender, recipient, body, timestamp) so conversations survive refreshes and are shared between both users.
- Restricts messaging to matched users only — the contact list is derived from the matches table.
- Provides a two-pane Messages UI with a searchable contact list, a conversation view, and a composer.
- Polls the active conversation every few seconds so new messages from the other user appear automatically.

Also contributed the **database schema** for these features (`swipes`, `matches`, and `messages` tables) and the backend routing that connects the frontend to the matching and messaging logic.

**Relevant source files:**

- `frontend/src/components/Explore.jsx`
- `frontend/src/components/Match.jsx`
- `frontend/src/components/Messages.jsx`
- `frontend/src/components/Messages.css`
- `backend/messages.py`
- `backend/users.py` (matching methods: candidates, swipes, matches)
- `backend/db.py` (`swipes`, `matches`, `messages` tables)
- `backend/main.py` (matching and messaging routes)
- `frontend/src/App.jsx` (tab navigation and Explore → Messaging hand-off)

**Design diagrams:**


<img width="1194" height="921" alt="activity_flows_Explore_Messaging" src="https://github.com/user-attachments/assets/60281d69-35d9-417f-a8c7-1bb325865081" />
<img width="918" height="552" alt="mermaid-diagram (5)" src="https://github.com/user-attachments/assets/82d3a8f3-2738-4e69-81ea-82f26126c6c9" />
<img width="788" height="754" alt="mermaid-diagram (6)" src="https://github.com/user-attachments/assets/c1308f5f-a703-4aef-81ee-787aec1b49ab" />
<img width="1712" height="726" alt="mermaid-diagram (7)" src="https://github.com/user-attachments/assets/259ffc08-d979-4c26-bdb2-36f5f673b0be" />
Diagram 1: Use Case Diagram
The use case diagram illustrates how registered users interact with the messaging system. Users can search for profiles, select a recipient, compose messages, and view their conversation history. This diagram establishes the main functional requirements of the messaging component.
Diagram 2: Component Diagram
The component diagram illustrates the architecture of the messaging system and how different components work together. It demonstrates how React components, FastAPI, SQLite, and LocalStorage support the messaging interface. Reusing existing components and the user discovery API reduces code duplication and improves maintainability.
Diagram 3: Sequence Diagram
The sequence diagram illustrates how users initiate a conversation directly from the Explore page. When a user selects the Message button, the selected recipient is passed through the App component to the Messages component. This design improves the user experience by reducing unnecessary navigation and eliminating the need to search for the same profile again.
Diagram 4: Activity Diagram
The activity diagram illustrates the workflow of the messaging system, beginning with searching for a profile and ending with saving a message locally. The design uses progressive disclosure by displaying conversation details only after a recipient is selected. This reduces visual clutter and creates a more organized user experience.

Implementation note: These diagrams represent the current messaging design, which uses LocalStorage for conversation history rather than database-backed, real-time message delivery.
1. Explore / Matching Activity Diagram: Documents loading the candidate deck, the Pass/Like decision, swipe recording, mutual-like detection, and match creation.

2. Messaging Activity Diagram: Documents opening a conversation, loading and displaying messages, sending a message (validation → store → refresh), and the polling loop for new messages.

3. Relationship between the two flows: a mutual match in Explore (or the Message button on the Matches list) opens a conversation in Messaging, and Messaging contacts are limited to matched users.

These diagrams correspond to the implemented functionality in `backend/users.py`, `backend/messages.py`, `backend/db.py`, `backend/main.py`, and the relevant React components.

### Messages Frontend — Siya


### Change Log

During the initial sprint, the messaging component was a placeholder. In the final sprint, the messaging interface was redesigned to allow users to search for profiles and initiate individual conversations.

The default sample conversations were removed, and the messaging component was connected to the Explore page, reducing the number of steps required to initiate a conversation.

### Technology Used

- **JavaScript:** Handles messaging interactions and user search.
- **React:** Manages component state, selected recipients, and conversations.
- **Vite:** Provides the frontend development environment.
- **CSS:** Creates a consistent and responsive messaging interface.
- **FastAPI and SQLite:** Provide the project's backend and database infrastructure.

### Contributions and Design Decisions

**Developer: Qudsiya Yousaf**

My contribution focused on developing and improving the messaging component. I worked on removing default conversations, implementing user search, designing the conversation interface, and integrating messaging with the Explore page.

The following source files were involved:

- `Messages.jsx` — Messaging interface and conversation management.
- `Messages.css` — Messaging layout, colors, and responsive design.
- `Explore.jsx` — Allows users to initiate conversations from discovered profiles.
- `App.jsx` — Connects the Explore and Messages components through application navigation.

### UX Categories

**Search:** Users can search for profiles rather than manually navigating through available users.

**Progressive Disclosure:** The messaging interface displays conversation details after the user selects a recipient, reducing unnecessary information and visual clutter.

### Software Reuse

The messaging component reuses the existing React navigation structure, profile information, and application styling conventions. Reusing these elements reduced code duplication and maintained consistency across the application.

### UX Design Takeaways

Three important design improvements were introduced:

1. **User search:** Makes finding specific individuals easier.
2. **Organized conversation layout:** Separates the user list, conversation history, and message input to improve usability.

### Software Design Takeaways

Two design considerations influenced the messaging component:

1. Hardcoded conversations did not represent actual user interactions. The interface was redesigned around registered user profiles.
2. Requiring users to manually search for someone after discovering their profile created unnecessary steps. The Explore and Messages components were connected to simplify this process.

### Future Development

Future improvements to the messaging system include:

- Unread message notifications.
- Message read receipts.
- Additional search filters.
- Improved messaging privacy and security.
## 4. Software Reuse

Our team used established frameworks and libraries, including React, FastAPI, and Vite, rather than implementing their underlying functionality from scratch.

Our application also reused internal components and existing profile-retrieval functions when integrating AI assistance. This reduced duplication and helped keep the profile data consistent between the application and the AI service.

[Add any externally reused code, tutorials, or examples and their specific attributions.]

## 5. Agreement Minutes with the GTA

**Scheduled meeting:** November 20, 2026  
**GTA:** Md Mahmudul Hasan Pious  
**Status:** Missed; makeup meeting declined.

Our team missed the November 20 Endgame Sprint meeting. After consulting with the professor, our GTA confirmed that a makeup meeting would not be possible and that a 15-point deduction would apply. However, we remained eligible for the remaining project points.

### Alternative Requirements

The GTA instructed us to implement an additional feature that either meaningfully integrates AI or corresponds to a secondary feature from our original GitHub issues. The feature could not be limited to basic CRUD operations. We were also asked to submit our chosen feature details by Monday at noon.

### Implementation

We implemented a **PatriotAI-powered profile assistant** that provides personalized responses to three predefined questions about profile improvement, activity recommendations, and connection preferences.

The assistant uses stored profile information as context and displays AI-generated responses through a popup in the application's interface.

**Implementation files:**
- `backend/ai_assistant.py`
- `frontend/src/components/ProfileAssistant.jsx`
- `frontend/src/components/ProfileAssistant.css`

**Pull requests:** [[PR #14](https://github.com/ChrisRivas1/CS_321_Project/pull/14)](https://github.com/ChrisRivas1/CS_321_Project/pull/14) | [[PR #15](https://github.com/ChrisRivas1/CS_321_Project/pull/15)](https://github.com/ChrisRivas1/CS_321_Project/pull/15)

No formal agreement minutes were recorded because the meeting did not take place. This section documents the GTA's written instructions and our subsequent implementation. The 15-point deduction remains applicable.

## 6. Takeaways from UX Design, Software Design, and Implementation

### UX Design
Our team incorporated several UX principles to make profile management and AI assistance easier to use.

1. Direct Manipulation — Profile Availability

The Edit Profile interface allows users to select their weekly availability through interactive buttons organized by day and time period. Selected options are visually highlighted, providing immediate feedback and making schedule management more intuitive than manually entering availability.
<img width="1792" height="975" alt="Screenshot 2026-12-02 at 11 22 10 PM" src="https://github.com/user-attachments/assets/d1f4dbd8-b88c-4d51-8a75-10baa54d2e2b" />

2. Progressive Disclosure — AI Assistant

The AI Profile Assistant appears as a popup accessible directly from the user's profile. It presents three predefined questions, allowing users to request assistance without navigating away from their profile or composing a prompt themselves. This keeps the main profile interface uncluttered while making additional functionality accessible when needed.
<img width="1792" height="975" alt="Screenshot 2026-12-02 at 11 22 17 PM" src="https://github.com/user-attachments/assets/fe413413-2b87-4e89-99b3-078a6c48830f" />

3. Contextual Assistance — AI-Generated Suggestions

When a user selects a question, the assistant retrieves relevant profile information and generates personalized suggestions using PatriotAI. The response appears within the same popup, preserving the user's context and reducing unnecessary navigation.
<img width="2048" height="1114" alt="ChatGPT Image Dec 2, 2026, 11_27_17 PM" src="https://github.com/user-attachments/assets/31d6af9f-20c2-4387-a469-957d832918dc" />

### Software Design

[Document two problems identified during the design phase, how the team addressed them before implementation, and screenshots of the corresponding design documents.]

### Implementation

The final sprint reinforced the importance of separating frontend presentation, backend business logic, and external service integration. The PatriotAI implementation also demonstrated why API documentation and testing are essential when incorporating third-party services.

## 7. What's Next for the Product?

Potential future improvements include expanding profile recommendations, refining user matching based on shared interests and availability, and strengthening account access controls.

The AI assistant could also be expanded beyond its current three predefined questions to provide more flexible profile assistance, subject to future requirements and privacy considerations.