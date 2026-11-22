# TechTrack — Android Application Project Outline

## 1. Introduction
TechTrack is a proposed Android application that will help individuals and small businesses organize information about their IT equipment. The application will focus on making device information easy to record, find, and update.

## 2. Business Problem
As networks grow, keeping track of computers, routers, switches, servers, and other devices becomes more difficult. Important information may be scattered across spreadsheets, notes, or different management interfaces.

The goal of TechTrack is to provide one convenient place to maintain an equipment inventory.

## 3. Target Users
The application is intended for:
- Home network enthusiasts
- Small business owners
- IT students
- Individuals managing multiple technology devices

## 4. Planned Application Features
The initial version will focus on basic inventory management.

Users should be able to:
- Add a device to their inventory
- Record the device name, type, manufacturer, model, and IP address
- Record the device's location and status
- View saved devices
- Edit or delete equipment records

## 5. Development Approach
The application will be developed for Android using the tools introduced in the course.

MIT App Inventor will be used for introductory development exercises. Android development tools and the Android SDK will be explored for building and testing the application.

GitHub will be used to manage project files and document development progress.

## 6. Local Storage and Cloud Technology
The first version of TechTrack is planned to store inventory information locally.

A future version may use Firebase or another cloud service to synchronize information between devices. Cloud storage could improve accessibility, but it would also introduce additional security and connectivity considerations.

## 7. Application Design
The proposed application will include:
- A home screen displaying saved equipment
- A form for adding new devices
- A device details screen
- Options to edit and remove records

The interface will prioritize simplicity and ease of use.

## 8. Testing
The application will be tested using an Android emulator or compatible Android device.

Testing will focus on entering information, saving records, displaying saved equipment, and handling invalid or missing inputs.

## 9. Development Timeline
- **Weeks 1–2:** Research, project planning, GitHub setup, and documentation
- **Week 3:** Development preparation, introductory Android exercises, and review of application requirements.
- **Weeks 4–5:** Develop inventory management features
- **Weeks 6–7:** Test, troubleshoot, and improve the application
- **Week 8:** Finalize and submit the project

## 10. Expected Outcome
The expected result is a working Android application that demonstrates basic inventory management while addressing a practical technology-related problem.

The project will also provide experience with Android development, version control, application testing, and technical documentation.

## 11. Project Progress Update — Activity Submission 3

The TechTrack project is continuing to move from the initial planning stage toward application development. The main goal remains to create an Android application that can help users organize and manage information about their technology equipment.

During the earlier stages of the project, I established the purpose of the application, identified the intended users, and outlined the features needed for basic inventory management. I also created the GitHub repository and Wiki pages to organize the project documentation.

I have completed introductory Android development activities through the course's learning environment and installed Android Studio on my Mac to prepare for further development.

Since the initial documentation update, I have also made progress on the application itself. I created the TechTrack Android project and developed the first working version of the home screen and equipment inventory. Users can now enter device information through a form, save it temporarily, and view their devices within the application. I tested these features using the Android emulator and pushed the source code to GitHub.

One challenge has been moving from the planning and introductory exercises to developing an actual application. To keep the project manageable, I plan to focus on the essential inventory functions before considering more advanced features such as cloud synchronization.

## 12. Version Changelog

The following changelog tracks the project's previous progress, current updates, and planned development.

### Version 0.1 — Initial Planning (Previous)

- Established the TechTrack application concept.
- Identified the business problem and target users.
- Outlined the primary application features.
- Created the GitHub repository.
- Developed the initial project outline and documentation.

### Version 0.2 — Development Preparation (Previous)

- Continued researching Android application development.
- Completed introductory Android activities in the course learning environment.
- Installed Android Studio for future development.
- Reviewed the application's design and storage requirements.

### Version 0.3 — Project Documentation Update (Current)

- Reviewed the original application outline.
- Updated the documentation to reflect current progress.
- Added a version changelog to track project development.
- Identified the remaining tasks required for application development.
- Prepared the project for continued development and GitHub updates.

### ### Version 0.4 — Initial Application Development (Completed)

During this stage, TechTrack moved from project planning into actual Android application development. I created the application using Kotlin and Jetpack Compose and successfully tested it using the Android emulator.

**Completed Updates:**

- Created the TechTrack project in Android Studio.
- Developed the initial home screen and inventory layout.
- Implemented an interactive Add Device button.
- Added fields for device name, type, manufacturer, model, and IP address.
- Implemented the Save Device function with basic device-name validation.
- Created a temporary in-memory inventory list.
- Added functionality to display multiple devices on the home screen.
- Successfully tested the application using Android Emulator API 37.
- Committed and pushed the source code to the GitHub repository.

**Current Limitations:**

Device records are stored temporarily in application memory. Persistent local storage, editing, deleting, and additional input validation are planned for future development.

### Version 0.5 — Inventory Features and Testing (Planned)

- Implement local storage for equipment information.
- Add functionality for editing and deleting device records.
- Test the application using an Android emulator or compatible device.
- Identify and correct errors.
- Update the GitHub repository and README documentation.

### Version 1.0 — Final Project (Planned)

- Complete the core inventory management features.
- Perform final application testing.
- Review the interface for usability and consistency.
- Finalize the README and project documentation.
- Submit the completed application in Module 8.

## 13. Next Steps

The next phase of TechTrack will focus on building a working version of the application rather than adding unnecessary features.

My immediate goal is to create a basic interface that allows users to enter information about their devices and view that information within the application. Once those functions are working, I can begin adding local storage and the ability to update or remove existing records.

I will also continue using GitHub to track changes and maintain documentation throughout development. Keeping the project organized will make it easier to identify progress, troubleshoot problems, and prepare the final submission.

By the end of week 7, my goal is to have the application code and updated README published to GitHub so the final week can focus on testing, corrections, and submission.