Table of Content
1. [Introduction](#Introduction)

1.  [Actors/Roles ](#Actors )

1. [Functional Requirements](#Functional-Requirements)

1. [Quality Attributes](#Quality-Attributes)

1. [Constraints](#Constraints)

1. [Assumptions](#Assumptions)
Context Diagram
1. [Context Diagram](#Context-Diagram)

1. [Context Diagram](#Context-Diagram)

1. [Use case](#Use-case)

1. [Use case description](#Use-case-description)

# Introduction  
## What is the online Tutoring platform? 
At our online tutoring platform, we believe that education should be accessible to everyone, regardless of location, age,  or schedule constraints. That's why we have created an online learning environment that brings quality tutoring right to your fingertips. Our platform offers flexibility and convenience, allowing students to schedule tutoring sessions at times that work best for them. Whether you prefer early morning sessions before school or late-night study sessions, we've got you covered. We, as students,  understand that every student has unique learning preferences, which is why we prioritize personalized instruction. With advanced technology and interactive tools at your disposal, learning on our platform is engaging and effective. From online whiteboards to real-time chat features, we provide all the resources you need to enhance your learning experience.
Welcome to our online tutoring platform. Whether you're striving for better grades, pursuing your passion for learning, or preparing for future success, we are here to help you reach your goals. Unlock your full potential with our online tutoring platform today, tomorrow, and forever!
# Actors
1. Student: The primary user of the platform who seeks tutoring services to improve their learning outcomes. 
1. Tutor: The individuals responsible for providing tutoring services on the platform.
1. Payment Gateway: If your platform involves financial transactions for tutoring services, the payment gateway actor represents the external service responsible for processing payments securely.
# Functional Requirements 
1. The user shall be able to have authenticating account.
1. The user shall be able to schedule tutoring sessions at times that work best for them.
1. The user shall be able to prioritize personalized instruction.
1. The user shall be able to enhance his or her learning experience.
1. The user shall be able to give feedback to the System.
1. The user shall be able to choose his or her favorite tutor. 
# Quality Attributes
1.  Usability: This quality describes how simple and intuitive it is for administrators, instructors, and students to utilize the platform. A highly useable platform will make it easy for users to complete their jobs with its simple navigation, easy-to-use interfaces, and low cognitive load.
1. Reliability: Reliability makes ensuring that there is no unforeseen downtime or faults and that the platform functions consistently and predictably. It involves elements like data integrity, fault tolerance, and system availability. Users get confidence from a dependable platform that guarantees continuous access to educational materials and support services.
1. Performance: Performance is the measure of the platform's ability to manage workload demands and react to user interactions with efficiency. It includes things like throughput, scalability, response time, and resource usage. A high-performance platform can handle an increasing number of users without sacrificing service quality, respond quickly, and facilitate seamless user interaction.
1. Security: Considering the delicate nature of educational data and the possible hazards of unauthorized access or data breaches, security is crucial for any online tutoring platform. This characteristic encompasses actions like data encryption, access control, user authentication, and adherence to privacy laws. A secure platform guarantees data availability, confidentiality, and integrity while protecting user information.
1. Scalability: The capacity of a platform to handle growing user demand and workload without compromising dependability or performance is known as scalability. It encompasses both horizontal scalability (dividing up the workload among several systems) and vertical scalability (expanding resources within a single system). A scalable platform can handle expansion and adjust to shifting usage trends without impairing the educational process.
# Constraints
1. Limited Access: Some students may lack reliable internet or devices that support the platform's software, restricting its reach, especially in places with minimal infrastructure or resources.
1. Time Zone Logistics: Flexibility enables scheduling across time zones, yet coordinating tutoring between distant regions requires planning to accommodate everyone.
1. Inconsistent Quality: Guaranteeing effective instruction across subjects challenges recruiting and training qualified tutors to engage students individually.
1. Affordability Barriers: Though intended for all, costs may exclude some students unless flexible pricing or financial assistance improve accessibility.
# Assumptions
1. Internet Access - Users of the platform are assumed to have reliable internet access since the platform operates fully online.  
1. Device Compatibility - Users are expected to access the platform through standard devices like computers, laptops, tablets or smartphones that can run the required software.
1. Basic Computer Skills - Users need fundamental computer skills like signing up, scheduling and using communication tools to navigate the platform.
1. Privacy and Security Awareness - Users understand the need to protect login credentials and personal data when using the online platform.
1. Payment Capability - Users opting for paid services can pay through the available methods. 
1. Effective Communication - Users can communicate well with tutors and admins via messaging and video.
1. Scalability - The platform can scale up in users and usage without performance loss.
1. Feedback and Improvement - Users will provide feedback to iteratively improve their platform experience.
# Context Diagram
<img width="629" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/3b0b5ee6-ad8c-405d-825d-76fdfd23b0c1">

# Use case

<img width="759" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/26866a01-ee87-4144-8b36-d0ec484f1dd1">

# Use case description
| Use case name | Online tutor platform |
---|---
|Primary Actors| Student|
|Secondary Actors| Tutor, payment Gateway|
|Precondition| Student must be registered and logged into the online tutoring platform.
|            |Tutor availability must be known.|
|Postcondition| Tutoring session is scheduled and confirmed.|
|             | Payment for the session is processed successfully|
|Normal Flow  | Student logs into the online tutoring platform.|
|              | Student navigates to the scheduling interface.|
|              | Student selects desired date and time for the tutoring session.|
|              | Student chooses preferred tutor|
|              | Platform checks tutor availability for the selected date and time.|
|              | If tutor is available, session is reserved and confirmed.|
|              | Student proceeds to payment step.|
|              | Student provides payment details.|
|              | Payment Gateway processes the payment transaction.|
|              | Payment confirmation is received|
|              | Student receives confirmation of scheduled tutoring session.|

