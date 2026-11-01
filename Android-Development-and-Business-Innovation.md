# Android Development and Business Innovation

## Introduction

When I started looking into Android development, I realized there is more involved than just creating an application that works. There is also the question of whether the app solves a problem and how the technology behind it should be organized. For this course, I decided to develop TechTrack, an Android application that will help users manage information about their IT equipment.

The idea came partly from my experience working with computers and networking equipment. Keeping track of device information can become frustrating when there are several devices involved, especially when information is stored in different places. I wanted to explore whether a relatively simple Android app could make that process easier.

## Business Innovation and TechTrack

Innovation does not always mean inventing something completely new. Sometimes it involves finding a different way to solve an existing problem.

Hyman (2015) describes innovation through substitution, alternative, replacement, and extension. I think TechTrack fits best within the alternative category because equipment management applications already exist. My goal is not to replace large business inventory systems. Instead, I want to develop something more manageable for individuals and smaller organizations that may not need all those features.

For example, a small office might have several computers, a router, network switches, and printers. Having the model numbers, locations, and IP addresses recorded in one application could save time when troubleshooting or replacing equipment.

## Android Development Environment

Android Studio is the development environment I am using on my MacBook Pro. It provides tools for creating Android projects, writing code, managing the Android SDK, and testing applications.

The Android SDK includes tools and libraries needed to build Android applications. An Android Virtual Device can also be used to test an application without requiring a separate physical Android phone.

I already had Android Studio installed before working through these course activities. I verified the SDK configuration and completed the introductory Hello World exercise using the course development environment.

I also completed the introductory MIT App Inventor activities. App Inventor takes a different approach by using a visual interface and blocks to represent application behavior. This made it useful for understanding how interface components and programming logic work together.

**[Insert your own screenshot of Android Studio or the completed Hello World exercise here.]**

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