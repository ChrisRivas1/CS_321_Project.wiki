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

**Design diagrams:** [Add links to four implemented design diagrams and their teammate approvals.]

### Other Team Members

[Each member should document their implemented features, design decisions, source files, diagrams, and contributions. Specify percentages where multiple members contributed to the same component.]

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

[Insert three screenshots of completed product interfaces. For each, identify a specific refinement, explain why it improves usability, and connect it to a UX principle.]

### Software Design

[Document two problems identified during the design phase, how the team addressed them before implementation, and screenshots of the corresponding design documents.]

### Implementation

The final sprint reinforced the importance of separating frontend presentation, backend business logic, and external service integration. The PatriotAI implementation also demonstrated why API documentation and testing are essential when incorporating third-party services.

## 7. What's Next for the Product?

Potential future improvements include expanding profile recommendations, refining user matching based on shared interests and availability, and strengthening account access controls.

The AI assistant could also be expanded beyond its current three predefined questions to provide more flexible profile assistance, subject to future requirements and privacy considerations.