# Design Document

**Start Date:** 11/11/2024  
**End Date:** 27/11/2024  
**Sprint #**: 0  
**Group:** Group 11  
**Student Names:** John, Ifechukwu, Joeri, Zuzanna, Patricio Raftery  
**Topic:**  
- General: CO₂ footprint reduction among young adults  
- Specific: Encourage responsible use of household appliances  
**Document Version:** 1  

---

## System Problem Domain & Context

This document provides an overview of the **Green Shift** application—a system designed to reduce CO₂ emissions through gamification, targeting young adults (18-30). The application encourages sustainable living by helping users track their energy consumption and reduce their environmental impact in a fun, engaging way.

**Context and Challenges:**  
- Raising awareness of energy usage  
- Overcoming skepticism around sustainability claims  
- Providing easy, engaging tools for tracking and reducing carbon footprints

**Key Features:**  
- **Appliance Tracking:** Log daily appliance use  
- **Progress Tracking:** View CO₂ footprint changes over time  
- **Interactive Garden:** Visual representation of the user’s eco-impact  
- **Daily Challenges:** Complete tasks to reduce footprint and earn rewards  
- **In-Game Currency:** Use rewards to upgrade the virtual garden  
- **Personalized Articles:** Curated content on sustainability tips

---

## Target Audience & Persona

**Target Audience:**  
Young adults (18-30) living independently, primarily those managing their own energy bills and appliances.

**Persona Example:**  
**Ryan Jackman**, a 21-year-old business student, embodies the target audience. He is motivated by sustainability, seeks practical eco-friendly solutions, and struggles with time and budget constraints.

---

## System Requirements

The system is defined through functional and non-functional requirements, focusing on:
- **Functional:** User login, daily tasks, garden feature  
- **Non-Functional:** Accessibility, data protection, performance  
The **UVErequirements.xlsx** document provides a detailed breakdown of these needs.

---

## High Fidelity Prototype

A high-fidelity prototype was developed using Figma, showcasing the app's interface and user experience, including the garden, tracking features, and personalized content.  
[View Prototype on Figma](https://www.figma.com/design/3CbiCdC4PzvgCy2d4H6IeG/GreenShift-prototype?node-id=0-1&node-type=canvas&t=WT2avhNcek1mRtTc-0).

---

## Use Case Diagram

### Actors:  
- **User**: Interacts with the app  
- **System**: Background processes  

### Key Use Cases:  
- **Set Up User Profile**  
- **Complete Daily Tasks**  
- **Earn & Use In-Game Currency**  
- **Track CO₂ Footprint**

---

## Entity Relationship Diagram (ERD)

The ERD outlines key entities like **User**, **Quest**, **Appliance**, and their relationships. The database tracks user activity, appliance data, rewards, and more to power the app's functionality.

---

## Architectural Component Diagram

The system architecture connects the user interface, daily challenges, and the garden feature, enabling real-time progress tracking and CO₂ reduction.

---

## Sprint 1 Report

**Start Date:** 18/11/2024  
**End Date:** 03/12/2024  
**Sprint #**: 1  
**Group:** 11  
**Students:** Patricio, Ifechukwu, Joeri, John, Zuzanna  
**Topic:** Encourage responsible use of household appliances amongst young adults

### Related System Requirements (Sprint Backlog):
- The system shall login and register the user  
- The system shall have a questionnaire module  
- The system shall have a shop feature  
- The system shall have a virtual garden feature  
- The system shall have tasks and challenges  
- The system shall have a preferences module

### Tasks & Progress:
| Task                                      | Assignee    | Estimated Hours | Spent Hours  | Progress     |
|-------------------------------------------|-------------|-----------------|--------------|--------------|
| 1: Fix the prototype                      | Suzie       | 3 hours         | 1 day        | Completed    |
| 2: Fix UCD                                | Joeri       | 30 min          | 1 hour       | Completed    |
| 3: Fix Requirements to right format       | Ife         | 5 hours         | 4 hours      | Completed    |
| 4: Complete the question module          | John        | 30 minutes      | 5 hours      | Completed    |
| 5: Fix the component diagram             | Ife, Patricio | 1 hour 50 min   | Not recorded | Completed    |
| 6: Fix the ERD                            | Patricio    | 5 hours         |              | Completed    |
| 7: Make the profile layout               | Ife         | 1 day           | 10 hours     | In-progress  |
| 8: Implement the shop feature             | Patricio    | 1 day           | ...          | In-progress  |
| 9: Implement the article feature          | Ife         | 1 day           | 6 hours      | In-progress  |
| 10: Come up with questions for the question module | Ife  | 3 hours         | 30 minutes   | Completed    |
| 11: Create a pipeline                    | John, Joeri | 2 hours         | 3 hours      | Completed    |
| 12: Fix the landing page look            | John        | 10 minutes      | 23 minutes   | Completed    |
| 13: Implement CO2 page                   | Suzie       | 1 day           | ...          | In-progress  |
| 14: Implement new ERD feedback           | Patricio    | 1 day           | ...          | In-progress  |
| 15: Implement app design changes in Figma| Suzie       | 1 day           | ...          | In-progress  |
| 16: Implement unit tests                 | Suzie       | 4 hours         | ...          | In-progress  |
| 17: Create a git branching model         | Joeri       | 1 hour          | ...          | In-progress  |
| 18: Add page transition                  | John        | 2 hours         | ...          | To be started|
| 19: Add special animations in pages      | John, Joeri, Suzie | 5 hours    | ...          | To be started|
| 20: Start implementing the garden feature| ALL         | 1 week          | ...          | To be started|

### Retrospective Summary:
- **Start:**  
  Communicating better, planning properly, doing tasks on time, showing up, saying what bothers you, 15-minute stand-ups.
- **Stop:**  
  Neglecting group members' important messages.
- **Keep:**  
  Producing quality work, performing our tasks, coding, updating the backlog and documentation.

---

## Test Summary

**Start:**  
- Providing progress insights: Show more visual indicators of progress in reducing the carbon footprint, such as weekly or monthly summaries.  
- Offering daily task reminders: Add push notifications to remind users to complete daily eco-friendly tasks.  
- Enabling collaborative features: Allow users to connect with friends or family for group challenges and shared garden progress.  
- Including a tutorial: Add an onboarding walkthrough to help new users understand the system and features more quickly.

**Stop:**  
- Requiring too many inputs: Simplify data entry for appliances or allow pre-filled templates to save user effort.  
- Displaying unrelated articles: Ensure all recommended articles are highly relevant to sustainability or the user’s preferences.  
- Lagging garden updates: Improve the real-time responsiveness of garden state updates after task completion.  
- Over-complicating currency management: Make spending and saving in-game currency clearer with better explanations or tooltips.

**Keep:**  
- Keep the gamified approach: Users love the interactive garden and rewards for completing tasks—it keeps them engaged.  
- Keep the CO₂ footprint calculator: The personalized tracking is valuable and informative for users wanting to monitor their environmental impact.  
- Keep the streak feature: Maintaining streaks is motivating and encourages consistent eco-friendly behavior.  
- Keep the sleek UI: The clean and visually appealing interface is easy to navigate and enjoyable to use.

---

## Demo Summary

**Start:**  
- Adding more interactive animations: Introduce engaging elements like animated garden features (e.g., moving cows) to make the app playful and visually appealing.  
- Implementing a progress tracker: Display a progress bar and historical data, such as weekly or monthly CO₂ reductions, to keep users motivated.  
- Integrating personal user goals: Let users set specific CO₂ reduction goals during onboarding to personalize the experience.

**Stop:**  
- Overloading users with dense information: Simplify CO₂ tracking content, splitting it into tabs or sub-sections for easier navigation.  
- Hiding key features: Move essential features, like the settings menu, to more accessible locations such as the footer.  
- Relying solely on textual data: Incorporate more visuals, such as charts or animations, to convey progress and CO₂ impact.

**Keep:**  
- Keep the gamified approach: Features like streaks and rewarding actions with ECOins effectively engage users and encourage consistency.  
- Keep a minimalist design: Users appreciate the clean, intuitive interface; it aligns well with the app’s sustainability theme.  
- Keep prioritizing actionable goals: Features like daily tasks and progress bars create clear paths for users to reduce their carbon footprints.

---

## Design Documentation

### Use Case Specification

**Use Case Name:** Complete daily tasks  
**Actor(s):** User and system  
**Summary Description:** As a user, I want to be able to complete my daily tasks while using the application in order to maintain my streaks, earn in-game currency to spend in the shop, and maintain my garden.  
**Priority:** Extremely Important (5)  
**Status:** To be started  
**Pre-condition:**  
- The user must be logged into their account.  
- The system has daily tasks available for the user.  
**Post-condition:**  
- The task is marked as completed in the system.  
- The user's streak has increased.  
- The user has earned in-game currency.

**Basic Path:**  
1. User opens the app.  
2. User logs into their account.  
3. User arrives at the home page.  
4. User views their daily tasks.  
5. User selects a task.  
6. User completes the task.  
7. User marks the task as completed.  
8. System updates progress and rewards.  
9. User performs additional tasks or explores other features.  
10. User logs off.

**Alternative Paths:**  
- User skips a task: The system leaves the task unchecked and displays a reminder for pending tasks.  
- No tasks available: The system displays a message: "You have completed all tasks for today. Check back tomorrow!"  

**Business Rules:**  
- A task can only be marked as completed if the user has performed the required action.  
- The task list resets every 24 hours.  
- Users earn in-game currency only after completing a task.  
- Streak bonuses are applied if tasks are completed on consecutive days.  

**Non-Functional Requirements:**  
- The system should load all tasks within 1 second of entering the main page.  
- The system must support up to 50 concurrent users.  
- The system must protect user information.  
- The site must perform seamlessly across different device types and screen sizes.  
- The system must comply with accessibility standards.

---

### Activity Diagram

[View Activity Diagram](https://lucid.app/lucidchart/9e833ff9-2892-43c1-9847-ed4ae0135d15/edit?beaconFlowId=177AC43B81C8F95E&invitationId=inv_91e119a1-6a4a-4d87-a77a-1dafb343f75b&page=0_0#)

---

### Dataflow Diagram

[View Data Flow Diagram](https://lucid.app/lucidchart/17ccd41e-52c9-43c1-bf18-d23166775d07/edit?beaconFlowId=EA68E7C44F2CEE99&page=0_0&invitationId=inv_ceea52c2-dff2-40e3-b08d-79455dbe289a#)

---

### API Specification and Messages

At the moment there is no use for an API yet, so it is yet to be implemented.

---

### Release

Our project release can be viewed at:  
* [GreenShift Release 1](https://stunning-concha-0525ab.netlify.app/)
* [GreenShift Release 2](https://greeneryshift.netlify.app/)
* [GreenShift Release 3](https://greenshift.netlify.app/)

## Release Documentation

### Overview

Our app is a gamified platform designed to empower users to reduce their environmental impact by tracking and managing their CO2 footprint. The app combines data-driven insights, engaging tasks, and interactive features to motivate sustainable habits. With tools for tracking appliance usage, viewing CO2 data, and customizing a virtual garden that reflects environmental progress, the app provides a fun and actionable approach to sustainability.

**Feature 1: Sign Up**
* Users must be able to create an account to access the app.

**Feature 2: Log In**
* Users must be able to securely log in to their accounts.

**Feature 3: Questionnaire**
* Users are prompted with a questionnaire after creating an account to gather data or preferences.

**Feature 4: Questionnaire Validation**
* Users can skip questions or revise their answers and must select an answer to proceed.

**Feature 5: Welcome Screen**
* Users see a welcome screen after completing the questionnaire to transition to the main interface.

**Feature 6: Navigation**
* Users can freely navigate throughout the app, with clear indicators of their location.

**Feature 7: Article Features**
* Users can view articles in a gallery.
* Read articles are marked and sorted separately.
* Users can favorite articles and revisit them.

**Feature 8: Daily Quote**
* Users are prompted with daily quotes and images to inspire and engage them.

**Feature 9: Shop Features**
* Users can see animals and plants available for purchase.
* Users can click items to view details, and point balances adjust after purchases.
* The shop includes fun facts about items.

**Feature 10: Calendar Integration**
* Users see daily task completion, historical tasks, and goal progress in the calendar.

**Feature 11: CO2 Tracking**
* A graph compares the user’s CO2 footprint to the country average.
* Historical CO2 footprint data is available by week, month, or year.
* Users see total CO2 footprint and detailed breakdowns per appliance.
* Feature 12: Appliance Management
* Users can add, modify, and delete appliances from the CO2 page.

**Feature 13: Task Management**
* Users can start tasks from the home screen.
* Tasks reward points and include clear descriptions and rewards.

**Feature 14: Garden Features**
* Users can customize their garden based on their CO2 footprint.
* The garden dynamically updates based on user activity.

**Feature 15: Personalization**
* Users can change notification sounds, toggle preferences, and set content preferences.

**Feature 16: Settings Enhancements**
* Users can manage personal information, reset passwords, and log out.
* The settings page includes navigation aids and links to Terms of Ser


