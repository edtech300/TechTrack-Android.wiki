# Android Development and Business Innovation

## Introduction

When I started looking into Android development, I realized there is more involved than just creating an application that works. There is also the question of whether the app solves a problem and how the technology behind it should be organized. For this course, I decided to develop TechTrack, an Android application that will help users manage information about their IT equipment.

The idea came partly from my experience working with computers and networking equipment. Keeping track of device information can become frustrating when there are several devices involved, especially when information is stored in different places. I wanted to explore whether a relatively simple Android app could make that process easier.

## Business Innovation and TechTrack

Innovation does not always mean inventing something completely new. Sometimes it involves finding a different way to solve an existing problem.

Hyman (2015) describes innovation through substitution, alternative, replacement, and extension. I think TechTrack fits best within the alternative category because equipment management applications already exist. My goal is not to replace large business inventory systems. Instead, I want to develop something more manageable for individuals and smaller organizations that may not need all those features.

For example, a small office might have several computers, a router, network switches, and printers. Having the model numbers, locations, and IP addresses recorded in one application could save time when troubleshooting or replacing equipment.

## Android Development Environment

For this course, I have been working with two different development environments. Android Studio is installed locally on my Intel-based MacBook Pro, while the introductory Hello World exercise was completed through the uCertify lab environment.

The uCertify lab allowed me to work through the introductory exercise using the development environment provided by the course. Having Android Studio installed on my Mac also gives me the option to develop and test my own Android applications outside the online lab.

### Setting Up Android Studio and the Android SDK on macOS

The following steps describe how another student can set up a local Android development environment.

1. Visit the official Android Studio website at https://developer.android.com/studio.
2. Download the macOS version appropriate for the computer's processor.
3. Open the downloaded installation file and move Android Studio into the Applications folder.
4. Launch Android Studio and follow the initial setup wizard.
5. Allow Android Studio to download the recommended SDK components.
6. From the Welcome screen, open **More Actions → SDK Manager**.
7. Under **SDK Platforms**, verify that an Android SDK platform is installed.
8. Under **SDK Tools**, check for Android SDK Build-Tools, Platform-Tools, and Android Emulator.
9. Apply any required installations and allow them to finish.

Since Android Studio was already installed on my Mac, I verified the SDK components rather than repeating the installation.

### Running the First Android Application

I completed the Hello World exercise inside the uCertify lab environment, following the instructions provided in the course.

For students using Android Studio locally, the general process is:

1. Open Android Studio and select **New Project**.
2. Choose a basic phone application template.
3. Enter a project name and select the appropriate development settings.
4. Allow Android Studio to create the project and complete the initial Gradle synchronization.
5. Open **Device Manager** and create an Android Virtual Device if one is not already available.
6. Select a compatible Android system image and finish configuring the virtual device.
7. Start the emulator, select it as the deployment target, and click **Run**.
8. Verify that the application launches successfully.

These are general local-development instructions. My completed Hello World exercise was performed in uCertify rather than through a local Android Studio emulator.


## Development Process

A basic Android development process begins by creating a project, selecting the appropriate development settings, and building the application's interface.

After adding the application's functionality, the project needs to be built and tested. If errors appear, they have to be corrected before the application can be considered ready.

For TechTrack, I plan to begin with a basic interface that allows users to enter equipment information. Once that works, I can add the ability to display, update, and remove saved records.

I am also using GitHub to organize the project. The repository contains the README file, while the Wiki provides a place to document the project outline and development activities.

## Local Storage Versus Cloud Technology

One decision I have been considering is whether TechTrack should store information locally or use a cloud service.

Local storage seems like a reasonable starting point because users could access their equipment records without an internet connection. It also keeps the first version of the project more manageable.

Cloud services could become useful later. For example, Firebase offers tools that could support data synchronization across devices (Google, n.d.). That would be convenient if someone wanted to access their equipment inventory from both a phone and another device.

There are trade-offs, though. Storing data online introduces additional concerns involving authentication, privacy, network connectivity, and security. For now, I would rather focus on getting the local features working before adding cloud functionality.

## DevOps and Continuous Improvement

The course material on DevOps and continuous integration and continuous delivery (CI/CD) also made me think about how software is maintained after its initial release.

An application may work correctly during development but still have problems once people start using it. Updates, testing, and version control help developers make changes without losing track of previous work.

GitHub will allow me to document changes to TechTrack as the project progresses. I am not planning to implement a complete automated CI/CD pipeline immediately, but understanding the concept should help as the application becomes more complex.

## Expected Outcome

By the end of the course, I hope to have a functional Android application that can save and display IT equipment information.

I also want to become more comfortable working with Android development tools, GitHub, and the overall process of building an application from an initial idea.

TechTrack may start as a relatively small project, but it addresses a problem I have encountered myself. That makes it a useful way to apply the development concepts covered in this course.

## References

Android Developers. (n.d.). *Android Studio*. https://developer.android.com/studio

Google. (n.d.). *Firebase documentation*. https://firebase.google.com/docs

Hyman, H. (2015). Exploring innovation in technology from the perspective of entrepreneurship and invention. *Science and Technology, 5*(2), 21–25. https://doi.org/10.5923/j.scit.20150502.01

MIT App Inventor. (n.d.). *MIT App Inventor*. https://appinventor.mit.edu/