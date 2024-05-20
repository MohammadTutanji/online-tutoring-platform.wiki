# Table of Content
1. [Introduction](#Introduction)

1.  [System Architecture ](#System-Architecture )

1. [Design patterns and Principles](#Design-patterns-and-Principles)

1. [Data Design](#Data-Design)

1. [User Interface Design](#User-Interface-Design)

1. [Dependencies](#Dependencies)
# Introduction

## Purpose
 Our purpose of the design underlies into multiple occasions:
1. Accessibility: Your platform aims to make education accessible to everyone, regardless of their location, age, or schedule constraints. This indicates a commitment to inclusivity and reaching learners who may otherwise face barriers to traditional education.
1. Flexibility and Convenience: By offering flexible scheduling options, such as early morning or late-night sessions, your platform caters to the diverse schedules and preferences of students. This flexibility is essential for accommodating busy lifestyles and maximizing learning opportunities.
1. Personalized Instruction: Prioritizing personalized instruction reflects an understanding that each student has unique learning preferences and needs. By tailoring tutoring sessions to individual students, your platform aims to optimize learning outcomes and support student success.
1. Goal Orientation: By emphasizing the goal of helping students reach their academic goals, pursue their passions, and prepare for future success, your platform motivates learners and underscores the importance of education as a tool for personal growth and achievement.

## Scope
 The scope of our design underlies into multiple considerations:
1. Platform Functionality: The design scope includes developing the technical infrastructure and functionality required for the online tutoring platform to operate smoothly. This encompasses features such as user registration, session scheduling, real-time communication tools (e.g., chat, video conferencing), content sharing capabilities, and secure payment processing.
1. User Experience (UX) Design: UX design is crucial for ensuring that the platform is intuitive, easy to navigate, and visually appealing for users. The scope involves creating user-friendly interfaces for students, tutors, and administrators, as well as optimizing the platform for various devices (e.g., desktops, tablets, smartphones) to accommodate different learning environments and preferences.
1. Quality Assurance and Support: Ensuring the quality of tutoring services and providing ongoing support to users are essential components of the design scope. This includes implementing mechanisms for tutor vetting and training, monitoring session quality, collecting user feedback, and offering technical assistance to resolve issues promptly.
1. Scalability and Sustainability: As the platform aims to serve a broad and diverse user base, the design scope should consider scalability to accommodate growing demand and future expansion. Additionally, sustainability factors such as cost-effectiveness, energy efficiency, and environmental impact may be incorporated into the design considerations.

# System Architecture 
## Overview 
The platform is designed to support multiple clients and various services necessary for a comprehensive online tutoring experience. Let's break down each component:
1. Clients: The clients represent different users interacting with the platform. These clients could be using a web browsers, mobile applications, or other ways that users use to access the tutoring platform.
1. Internet: The Internet represents the network over which all communication between clients and services occurs. It is crucial for connecting users with the backend services hosted on remote servers.
1. Backend Services: The Backend Services is divided into multiple components:-

1.1. User Service
   1. 1. 1. Components:
     *  Dashboard: Provides a personalized interface for users, showing their schedules, notifications, and other relevant information.
   1. 1. 1. Functions:
     *  Manages user profiles and their interactions with the platform.
     *  Stores and retrieves user-specific data such as profiles, learning progress, and session history.
1. 1.  Authentication Service
   1. 1. 1. Components:
     * Authentication: Handles user login, registration, and session management.
   1. 1. 1. Functions:
     * Provides secure access control mechanisms.
     * Verifies user credentials and issues authentication tokens for secure communication.
1. 1. Session Service
   1. 1. 1. Components:
     * Booking Manages the scheduling and booking of tutoring sessions.
   1. 1. 1. Functions:
     *  Allows users to book, modify, and cancel tutoring sessions.
     *  Manages the calendar and availability of tutors.
1. 1.  WebSocket Service
   1. 1. 1. Components:
     * Real-time Communication: Supports live video, audio, and chat functionalities.
   1. 1. 1. Functions:
     *  Facilitates real-time interaction between tutors and students.
      * Ensures low-latency communication for an effective tutoring experience.
1. 1. Payment Service
   1. 1. 1. Components:
     * Payments: Handles all financial transactions on the platform.
   1. 1. 1. Functions:
     * Manages payment processing for session bookings and subscriptions.
     *  Integrates with external payment gateways like Stripe or PayPal for secure transactions.
![image](https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130846/90befb5f-5cc1-43fd-9a8c-f63e04794875)
## Components (Class Diagram)

<img width="799" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/1a395bdc-bdbc-44c6-b057-01d7856bbc7f">

## Interactions (sequence Diagram)

1. System Initiates: The process begins with the system sending a scheduleSession() message to the student, likely to initiate the scheduling of a session.
1. Student Checks Availability: The student then sends a checkAvailability() message to the tutor, inquiring about their availability for the session.
1. Tutor Responds: The tutor responds with an availabilityStatus() message, indicating whether they are available for the requested session.
1. Session Creation: Upon receiving the tutor’s availability status, the system proceeds with createSession() and confirmSession() messages, which likely involve setting up the actual session details and confirming them with both the student and the tutor.
1. Payment Process: The student is then prompted by the system to makePayment(), followed by an updatePaymentStatus() message, which suggests that the payment for the session is being processed and its status updated accordingly.

<img width="609" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/12c8ea73-c56f-4e80-8def-aad04844f758">

# Design patterns and Principles
## Design Patterns
1. Observer Pattern:
The observer pattern could be applied to notify students and tutors about changes in session status. For example, when a session is booked, canceled, or rescheduled, registered students and tutors could be notified automatically.

## Principles
1. Single Responsibility Principle (SRP):
Each class or module within the system should have only one responsibility. For example, the Session class should be responsible for managing session details such as date, time, and duration, while the Payment class should handle payment-related functionalities without being responsible for session management.
1. Open/Closed Principle (OCP):
Software entities (classes, modules, functions) should be open for extension but closed for modification. For instance, the platform's session booking system should be designed in a way that allows for the addition of new session types or features (such as one-on-one tutoring, group sessions) without modifying existing code.
1. Liskov Substitution Principle (LSP):
Subtypes should be substitutable for their base types without altering the correctness of the program. In the context of the online tutoring platform, different types of sessions (e.g., individual sessions, group sessions) should be interchangeable without affecting the overall behavior expected by students or tutors.
1. Dependency Inversion Principle (DIP):
High-level modules should not depend on low-level modules; both should depend on abstractions. In the online tutoring platform, the payment system should rely on abstractions such as interfaces or abstract classes, allowing different payment gateways to be plugged into the system without requiring changes to the core payment logic.
# Data Design 

## Entity Relationship Diagram (ERD) 
![image](https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130846/a54b4e5d-629a-4b29-bf04-d4c59ad12604)

## Database Schema
![image](https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130846/58204b7e-4278-49a5-83a0-2dbd150c6947)


# User Interface Design
## Wireframes
<img width="332" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/1053c762-bde3-460c-80eb-96653b885b63">

<img width="361" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/d69fd0b8-d966-46a4-acb1-1f74688c560c">

<img width="341" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/0a0d43b2-e27c-49b3-92b7-450b8cf4b1cf">

<img width="349" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/6a02570d-dd2e-4c07-80b9-e94cf911d736">

<img width="328" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/c8c0af37-fcf8-476a-b44a-eeea75a837bc">

<img width="317" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/be491749-80b3-40ee-8829-01fcd2378cfc">

<img width="293" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/fdfec9b1-5407-4817-aed3-27ad63d10965">

<img width="352" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/33cabe99-51ac-4376-927b-c01387c85d2f">

<img width="325" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/24d85586-4c18-4987-890a-ec8638e31487">

<img width="338" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/952bff6e-7aad-4187-980c-9381245fc1dc">

<img width="403" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/10ee295c-71f0-46db-93bc-9a7127cb4a05">

<img width="314" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/74e0194e-6f19-44fd-a243-eabb3d769aa7">

https://www.figma.com/design/OPaG6amii503e8GYoIjEyX/Untitled?node-id=0-1&t=vXIdEXfdvhZHYQzK-0
## Navigation
1. Dashboard
* Upon logging in, users are directed to their dashboard, which serves as a centralized hub for accessing key features and information.
* The dashboard typically includes options to view upcoming sessions, access learning materials, manage account settings, and more.
2. Session Booking
* Users can navigate to the session booking section to search for tutors, view tutor profiles, and schedule tutoring sessions.
* Filters may be provided to refine search results based on subject, availability, price, and other criteria.
3. Session Management
* Once sessions are booked, users can manage their scheduled sessions through a dedicated section.
* This section allows users to view session details, reschedule sessions if necessary, and access session history.
4. Account Settings
* Users can access their account settings to manage profile information, update contact details, and adjust notification preferences.
* This section may also include options to change passwords, update payment information, and review session history.
5. Logout
* At any time, users can log out of their accounts by selecting the logout option, typically located in the user profile menu or navigation bar.

## UI Components 
1. Navigation Bar
* The navigation bar typically appears at the top of the interface and contains links to different sections of the platform, such as dashboard, session booking, tutor profiles, learning resources, account settings, and help/support.
2. Dashboard
* The dashboard serves as the central hub where users can access an overview of their account activity, including upcoming sessions, recent notifications, and quick links to essential features.
3. Search Bar
* The search bar allows users to search for tutors, subjects, or learning resources by entering keywords or using filters to refine search results.
4. Session Booking Form
* The session booking form enables users to schedule tutoring sessions by selecting dates, times, subjects, and tutors. It may also include options for specifying session duration, adding notes, or selecting payment methods.
5. Session Management
* The session management section allows users to view and manage their scheduled tutoring sessions, including session details, dates, times, tutor information, and options for rescheduling or canceling sessions.
6. Feedback and Ratings
* Users can provide feedback and ratings for tutors based on their tutoring experiences, helping to maintain quality and accountability within the platform.


# Dependencies

## Services
1. User Service: This service is the front-facing part of the application that interacts with the user. It’s responsible for presenting the ‘Dashboard’, which is the main interface where users can view and manage their personal information, settings, and interact with various features of the application. It’s likely to handle requests related to account creation, profile updates, and data retrieval.
1. Authentication Service: This service is crucial for security. It verifies the identity of users by checking credentials like usernames and passwords against a database. Once a user is authenticated, they are granted access to the application. This service may also handle password resets, two-factor authentication, and maintain security logs.
1. Session Service: After authentication, this service maintains a session for the user. It tracks the user’s interactions with the application during their visit. The ‘Booking’ function suggests it could be specifically managing reservations or appointments. It ensures that the user doesn’t have to re-authenticate every time they make a new request within the application.
1. WebSocket Service: This service enables real-time communication (‘Real-time Communication’) across the web. It’s used in scenarios where information needs to be pushed to clients instantly, such as chat applications, live notifications, or real-time data feeds. Unlike traditional HTTP requests, WebSockets allow for a two-way interactive communication session between the user’s browser and the server.
1. Payment Service: This service handles all aspects of payments within the application. It processes transactions, manages payment methods, and secures sensitive financial data. The service might also be integrated with external payment gateways and ensure compliance with financial regulations. It’s a critical component for e-commerce platforms, subscription services, and any other application that involves monetary transactions.
