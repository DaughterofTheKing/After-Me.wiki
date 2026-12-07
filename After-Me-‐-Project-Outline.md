# After Me: Android Application Project Outline

**Developer:** Houda Bazzi  
**Course:** COM437 Mobile Application Development  
**Platform:** Android  
**Development Environment:** Android Studio (Java and XML)

## Final Project Update | Version 1.1

After Me 1.1 is the final COM437 Android prototype. The dashboard opens three working screens:

- **My Information** saves a note about essential details or where to find important records.
- **Trusted Contacts** saves names, relationships, and phone numbers in a local Room database. The form rejects missing fields and repeated submissions of the same contact.
- **Emergency Instructions** saves what to do first, who to contact, and where to go. Users can mark a meeting point on the Canvas sketch, optionally capture coordinates, and enable a confirmation chime.

On the Android emulator, the three emergency fields, coordinates, sketch marker, and sound setting were still present after reopening the screen. The chime played after saving when enabled. Users can enter a meeting place manually if location is unavailable.

[Download the Android APK or source ZIP](https://github.com/DaughterofTheKing/After-Me/releases/tag/v1.1)

The numbered sections below document the original project plan and development milestones.

## 1. Project Purpose

After Me is a task-centered digital legacy and emergency guidance application. Its purpose is to help individuals organize essential information and provide clear instructions to trusted people when assistance is needed.

Rather than simply storing documents, the application is designed to help users understand what needs to be done, where to find relevant information, and which steps to take next.

## 2. Business Problem

During emergencies, serious illness, or other unexpected circumstances, families and trusted individuals may struggle to locate important information and understand their responsibilities. Details may be scattered across different accounts, documents, and devices.

After Me aims to reduce confusion by bringing essential guidance together in one organized application.

## 3. Target Users

- Individuals who want to prepare instructions for emergencies or unexpected circumstances.
- Family members and trusted contacts who may need guidance.
- People responsible for helping manage another person's essential affairs.

## 4. Planned Application Features

### My Information
A section for organizing important personal details and references to essential records.

### Trusted Contacts
A section for identifying people who may need to be contacted or authorized to assist.

### Emergency Instructions
A section for organizing practical, task-based guidance so trusted individuals can understand what actions to take.

### Security and Access
Future development will explore appropriate authentication, secure data storage, and controlled access to sensitive information.

## 5. Application Structure

The current prototype includes:

1. **Welcome Screen:** Introduces the application and provides a Get Started button.
2. **Dashboard:** Displays My Information, Trusted Contacts, and Emergency Instructions.
3. **Future Screens:** Will support navigation, information entry, and task-based guidance.

The dashboard was initially developed with placeholder sections. The Trusted Contacts section now includes initial functionality supported by a Room database for local storage. My Information and Emergency Instructions remain under development.

## 6. Development Tools

- Android Studio for application development.
- Java for application logic.
- XML for screen layouts.
- Android Emulator for testing.
- GitHub for version control and project documentation.
- Room database for local data storage and management of trusted contacts.

## 7. Development Plan

**Weeks 1–2:** Define the business problem, outline the application, create the Android project, and build the initial interface.

**Weeks 3–4:** Develop navigation and begin implementing the application's main sections.

**Weeks 5–6:** Expand functionality, evaluate secure storage options, and test application behavior.

**Weeks 7–8:** Refine the interface, address identified issues, complete testing, and prepare the final project submission.

This schedule is a proposed development plan and may change as the project progresses.

## 8. Current Progress

The Android Studio project has been created and successfully tested in an emulator. The welcome screen, Get Started navigation, and dashboard are functioning.

As of Week 5, development has expanded to include initial Trusted Contacts functionality and Room database integration for local data storage. The Android project has also been committed and pushed to GitHub.

My Information and Emergency Instructions remain under development. Additional testing, interface improvements, and security considerations are planned.

## 9. Expected Outcome

The intended outcome is an Android application that offers organized, understandable guidance for trusted individuals during difficult or unexpected situations. The final project will demonstrate the functionality completed during the COM437 course.

**Current status:** Early-stage educational prototype. Not intended for storing real sensitive information at this stage.

## 10. Development Changelog

### Previous Development (Weeks 1–2)
- Defined the business problem, project purpose, and target users.
- Created the Android Studio project using Java and XML.
- Developed the welcome screen, dashboard, and initial navigation.
- Established the GitHub repository, README, and project Wiki.

### Current Development (Weeks 3–5)
- Expanded the application beyond its initial interface.
- Added initial Trusted Contacts functionality.
- Integrated Room for local database storage.
- Committed and pushed the Android project to GitHub.
- Updated project documentation to reflect development progress.

### Future Development (Weeks 6–8)
- Continue developing My Information and Emergency Instructions.
- Refine navigation, forms, and user experience.
- Test database operations and application functionality.
- Evaluate security and access controls for sensitive information.
- Address identified issues and prepare the final project submission.