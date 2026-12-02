[text](url)# Profile Management - Sprint Wiki Draft

> **Draft pending team review.** This Wiki content documents proposed behavior, not completed software.

## System overview
Our proposed app helps users find friendship, dating connections, and people to join activities by comparing interests, shared availability, and selected matching preferences. Profiles are the basis for personalized suggestions. Matching, messaging, and notifications are future or separate features.

## Feature list
- Profile Management (current storyboard sprint): creation, interests, availability, preferences, profile preview and editing.
- User Matching System: generate relevant connections using compatible user information.
- Messaging System: allow matched users to communicate.
- Notification System: notify users about important events.

## Conceptual architecture (proposed, not implemented)
1. User interface: profile forms, weekly availability selector, preference selector, public-profile preview.
2. Application/API layer: validate submitted data, save and retrieve profiles, provide matching information.
3. Database: store profile details, interests, availability and preferences with appropriate access controls.
4. Matching component (future): use opt-in preferences, shared interests and overlapping availability to rank compatible profiles.
## Challenges Encountered During Sprint 1
One of the main challenges our team faced was deciding which programming language and framework would be the best fit for our application. We wanted to choose something that would allow us to build an interactive interface while also being practical for future development. We ultimately decided to use JavaScript with React and Vite. Another challenge was figuring out how to turn our storyboards into an actual working interface. We also needed to determine which functionality was necessary for our first MVP and which features could be developed in later sprints. Overall, this sprint helped us better understand the development process and the importance of making practical design decisions before implementing additional functionality.

## Data flow: User submits profile -> UI validates and sends profile update -> application saves to database -> user sees confirmation and updated profile summary. Public preview only shows permitted fields.
<img width="1571" height="1448" alt="CS321_Profile_Architecture_Diagram" src="https://github.com/user-attachments/assets/0922ba19-4a79-460e-8c17-c68bf56c07e9" />



## Use Case Diagram
<img width="1748" height="1236" alt="CS321_Profile_Use_Case_Diagram" src="https://github.com/user-attachments/assets/97a5e5ac-25ae-4cd5-93b8-bc945dca00e9" />

**Actor:** Registered user.
- Create profile
- Select interests
- Set weekly availability
- Set social and matching preferences
- Preview public profile
- Edit public profile and visibility settings
- Save changes and see confirmation

## Revised Use Case Diagram Sprint 1
<img width="1536" height="1024" alt="Profile Management System Use Case Diagram (1)" src="https://github.com/user-attachments/assets/ad43b969-0c9d-4cf6-ac41-273f5f160598" />


**Secondary actor:** Matching service (reads permitted profile and preference information to propose connections).

## Consolidated storyboard
The storyboard progresses from the problem of finding compatible people to profile creation, schedule entry, preference selection and public preview. See individual sub-issue storyboards for click-by-click input and feedback.
[CS321_Final_Consolidated_Profile_Management.pdf](https://github.com/user-attachments/files/34440066/CS321_Final_Consolidated_Profile_Management.pdf)
<img width="1684" height="1190" alt="CS321_Consolidated_Storyboard_Page_1" src="https://github.com/user-attachments/assets/331a21de-4570-48cf-8e68-336b0c5f09da" />

<img width="1684" height="1190" alt="CS321_Consolidated_Storyboard_Page_2" src="https://github.com/user-attachments/assets/6b4e6144-4f12-40af-8cc7-bc4e040e166b" />



## Notes / decisions for the team

- Agree on which fields are required vs optional.
- A user's nationality/language preference should be optional; do not expose private matching criteria automatically.
- Show only broad availability on a public preview unless a user explicitly opts in.
- Keep existing `User Story: Create profile with interests #2` and its original storyboard unchanged unless the team chooses to refine it.
- This content is a proposed refinement and should be aligned with any earlier architecture/use-case documentation.


## Implementation Summary

We are developing our MVP using JS with React and Vite, you can find the source code over in frontend/src, it is responsible for the visual ui implementation and profile management. For our first sprint, we developed the frontend of our Profile Management System using JavaScript, React, and Vite. Our main focus was creating a working graphical interface based on our storyboards, allowing users to enter their information, select interests, and view their profiles.

The main source files are located in the `frontend/src` directory:

- **`main.jsx`** — Initializes the React application and renders the main App component.
- **`App.jsx`** — Manages the application's overall structure, navigation between screens, and profile information using React state.
- **`components/CreateProfile.jsx`** — Handles profile creation, including entering personal information, selecting interests, and saving the profile to the application's state.
- **`components/Profile.jsx`** — Displays the user's profile information, including their name, age, selected interests, and a sample availability section.
- **`components/Explore.jsx`** — Contains a placeholder for the future user exploration feature.
- **`components/Messages.jsx`** — Contains a placeholder for the future messaging feature.
- **`App.css` and `index.css`** — Define the application's styling, layout, and overall visual appearance.

At this stage, profile information is managed within the React application rather than stored permanently in a database. Additional functionality, including editable availability, matching preferences, and profile editing, remains part of the planned development work for future sprints.
