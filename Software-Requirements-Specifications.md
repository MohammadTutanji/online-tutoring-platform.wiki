# Table of Content
1. [Introduction](#Introduction)

1.  [Actors/Roles ](#Actors )

1. [Context Diagram](#Context-Diagram)

1. [Use case](#Use-case)

1. [Use case description](#Use-case-description)

1. [Functional Requirements](#Functional-Requirements)

1. [Quality Attributes](#Quality-Attributes)

1. [Constraints](#Constraints)

1. [Assumptions](#Assumptions)




# Introduction  
## What is the online Tutoring platform? 
At our online tutoring platform, we believe that education should be accessible to everyone, regardless of location, age,  or schedule constraints. That's why we have created an online learning environment that brings quality tutoring right to your fingertips. Our platform offers flexibility and convenience, allowing students to schedule tutoring sessions at times that work best for them. Whether you prefer early morning sessions before school or late-night study sessions, we've got you covered. We, as students,  understand that every student has unique learning preferences, which is why we prioritize personalized instruction. With advanced technology and interactive tools at your disposal, learning on our platform is engaging and effective. From online whiteboards to real-time chat features, we provide all the resources you need to enhance your learning experience.
Welcome to our online tutoring platform. Whether you're striving for better grades, pursuing your passion for learning, or preparing for future success, we are here to help you reach your goals. Unlock your full potential with our online tutoring platform today, tomorrow, and forever!
# Actors
1. Student: The primary user of the platform who seeks tutoring services to improve their learning outcomes. 
1. Tutor: The individuals responsible for providing tutoring services on the platform.
1. Payment Gateway: If your platform involves financial transactions for tutoring services, the payment gateway actor represents the external service responsible for processing payments securely.

# Context Diagram
<img width="629" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/3b0b5ee6-ad8c-405d-825d-76fdfd23b0c1">
# Use case

<img width="759" alt="image" src="https://github.com/MohammadTutanji/online-tutoring-platform/assets/163130753/26866a01-ee87-4144-8b36-d0ec484f1dd1">

# Use case description
| Use case name | Online tutor platform |
---|---
|Primary Actors| Student|
|use case name | Study course|
|Precondition| 1. The student has access to the internet and a device capable of accessing the study course platform.|
|            | 2. The student is not yet enrolled in the desired study course.|
|            | 3. The study course platform is operational and accessible.|
|Postcondition|1. The student is successfully enrolled in the chosen study course and gains access to course materials, resources, and learning modules.
|             |2. The student can begin studying and participating in the course according to the schedule and guidelines provided by the platform and instructor. |
|Normal Flow  | 1.The student navigates to the study course platform's website or application.
|              |2. The platform prompts the student to log in or create an account if they are not already logged in.|
|               |3. The student enters their login credentials (username/email and password) and clicks the "Login" button.|
|               |4. The platform verifies the student's credentials and grants access to their account.|
|               |5. Once logged in, the platform presents the student with options to explore available study courses.|
|                |6. The student browses through the list of study courses or uses search filters to find a specific course.|
|                 |7. The platform displays detailed information about each course, including the course title, description, instructor, duration, syllabus, and enrollment options.|
|                  |8. The student selects the desired study course by clicking on its title or "Enroll" button.|
|                  |9. The platform prompts the student to confirm their enrollment in the selected course.|
|                   |10. The student confirms their enrollment by clicking on the "Enroll" or "Confirm" button.|
|                  |11. The platform processes the enrollment request and updates the student's account to reflect their enrollment in the chosen course.|
|                  |12. The student receives a confirmation message or email containing details about the enrolled course, such as the start date, duration, and any additional instructions.|


| Use case name | Online tutor platform |
---|---
|Primary Actors| Student|
|use case name | Schedule course|
|Precondition| 1. The student has successfully logged into their account on the study course platform..|
|            | 2.The student has selected a course they wish to enroll in..|
|Postcondition|1. The student is successfully scheduled for the chosen course with the selected time slot.|
|             |2. The student can access course materials, resources, and participate in the course according to the scheduled time and guidelines provided by the platform and instructor.|
|Normal Flow  | 1.The student navigates to the course details page of the desired course.|
|              |2. The platform displays information about the course, including the course title, description, instructor, duration, schedule, and available time slots.|
|               |3. The student reviews the course details and available time slots to find a suitable schedule.|
|               |4. The platform presents the student with options to view available time slots for the course.|
|               |5. The student selects a specific time slot from the available options by clicking on it.|
|                |6. The platform prompts the student to confirm their selection.|
|                 |7. The student confirms their chosen time slot by clicking on the "Confirm" or "Schedule" button.|
|                  |8. The platform processes the scheduling request and updates the student's account to reflect their enrollment in the chosen course with the selected schedule.|
|                  |9. The student receives a confirmation message or email containing details about the scheduled course, including the start date, time, duration, and any additional instructions.|



| Use case name | Online tutor platform |
---|---
|Primary Actors| Student|
|use case name | give feedback|
|Precondition| 1. The student has successfully completed a course on the platform.|
|            | 2.The student is logged into their account on the study course platform..|
|Postcondition|1. The student's feedback is successfully submitted and recorded in the platform's database.|
|             |2. The platform may use the feedback to improve the course content, instructor performance, and overall student experience for future iterations of the course.|
|Normal Flow  | 1.The student navigates to the completed course within their account dashboard or course history.|
|              |2.The platform displays options for providing feedback on the course.|
|               |3. The student selects the option to provide feedback, typically labeled as "Give Feedback" or "Rate Course".|
|               |4.The platform presents the student with a feedback form or survey, including fields for rating different aspects of the course and providing comments.|
|               |5. The student fills out the feedback form by rating various aspects of the course, such as content quality, instructor effectiveness, course materials, and overall satisfaction.|
|                |6.The student provides additional comments or suggestions in the designated text field, expressing their thoughts and opinions on the course.|
|                 |7. After completing the feedback form, the student submits their feedback by clicking on the "Submit" or "Send" button.|
|                  |8. The platform acknowledges the submission of feedback and records it in the system.|



| Use case name | Online tutor platform |
---|---
|Primary Actors| Student|
|use case name | Enhance Learning experience|
|Precondition| 1. The student is logged into their account on the study course platform.|
|            | 2. The student has access to the course(s) they are enrolled in.|
|Postcondition|1. The student's learning experience is enriched through active engagement with platform features and resources.|
|             |2. The student gains a deeper understanding of course materials and concepts, develops critical thinking and problem-solving skills, and achieves their learning objectives.|
|Normal Flow  | 1. The student navigates to the course dashboard or homepage of the platform.|
|              |2. The platform presents the student with various features and resources to enhance their learning experience.|
|               |3. The student explores the available features and resources, selecting those that align with their learning goals and preferences.|
|               |4.The student engages with the selected features and resources to deepen their understanding of course materials and concepts.|
|               |5. Throughout their learning journey, the student actively engages with course materials, interacts with peers and instructors, and seeks assistance or clarification as needed.|
|                |6.The student takes advantage of additional support services offered by the platform, such as tutoring sessions, study groups, or academic advising, to further enhance their learning experience.|
|                 |7. As the student progresses through the course, they reflect on their learning experience, adapt their study strategies as necessary, and continue to utilize platform features and resources effectively.|



| Use case name | Online tutor platform |
---|---
|Primary Actors| Student|
|use case name | prioritize personalized Instructions |
|Precondition| 1. The student is logged into their account on the study course platform.|
|            | 2. The student has access to courses and learning materials on the platform.|
|Postcondition|1. The student's learning experience is enhanced through personalized instruction tailored to their individual needs, preferences, and goals.|
|             |2. The student achieves their learning objectives, gains valuable knowledge and skills, and experiences academic success and personal growth.|
|Normal Flow  | 1. The student navigates to their account dashboard or course homepage on the platform.|
|              |2. The platform presents the student with options to personalize their learning experience|
|               |3. The student reviews and adjusts their profile settings and learning preferences to reflect their unique learning style, preferences, and objectives.|
|               |4. Based on their preferences and goals, the student selects courses and learning materials that align with their interests and desired outcomes.|
|               |5. The platform utilizes the student's profile and preferences to deliver personalized instruction and recommendations.|
|                |6.The student engages with personalized instruction and resources provided by the platform, actively participating in course activities, seeking assistance when needed, and monitoring their progress.|
|                 |7. Throughout their learning journey, the student reflects on their experiences, adjusts their learning strategies as necessary, and communicates feedback to instructors and platform administrators to further optimize personalized instruction.|



| Use case name | Online tutor platform |
---|---
|Primary Actors| Student|
|use case name | pay course |
|Secondary Actors| payment gateway|
|use case name | confirm payment |
|Precondition| 1. The student is logged into their account on the study course platform.|
|            | 2. The student has selected a course they wish to enroll in.|
|            | 3. The student has selected the payment option for the chosen course.|
|Postcondition|1. The student's payment for the course is successfully processed and authorized.|
|             |2. The student is enrolled in the course, gaining access to course materials, resources, and learning modules according to the platform's policies.|
|Normal Flow  | 1. The student initiates the payment process by selecting the payment option for the chosen course.|
|              |2. The platform presents the student with payment options, such as credit/debit card, PayPal, or other available payment methods.|
|               |3. The student selects their preferred payment method from the available options.|
|               |4. The platform securely transmits the payment transaction request to the payment gateway, including the payment details provided by the student.|
|               |5. The payment gateway receives the payment transaction request from the platform.|
|                |6.The payment gateway verifies the authenticity and security of the payment transaction request.|
|                 |7. The payment gateway validates the payment details provided by the student, such as card information or PayPal account details.|
|                 | 8. The payment gateway communicates with the financial institution associated with the student's selected payment method to authorize the transaction.|
|                |9. The financial institution verifies the payment details, checks for available funds, and processes the payment authorization request.|
|               | 10. Upon successful authorization, the financial institution sends a confirmation response to the payment gateway.|
|                |11. The payment gateway receives the confirmation response from the financial institution and updates the status of the payment transaction as "authorized."|
|          | 12. The payment gateway sends a confirmation message or response to the study course platform indicating that the payment transaction has been successfully authorized.|
|           | 13. The platform confirms the payment and updates the student's account to reflect their enrollment in the course.|
|            | 14. The student receives a confirmation message or email containing details about the enrolled course, such as the start date, duration, and any additional instructions.|




| Use case name | Online tutor platform |
---|---
|Primary Actors| Student|
|use case name | choose tutor |
|Secondary Actors| tutor|
|use case name | teach course |
|Precondition| 1. The student is logged into their account on the study course platform.|
|            | 2. The student has initiated the process of teaching a course on the platform.|
|            | 3. The tutor is logged into their account on the study course platform.|
|            | 4. The tutor has expertise in the subject area of the course they are teaching.|
|Postcondition|1.The student successfully selects a tutor to teach the course, and the platform notifies the tutor about the student's choice.|
|             |2. The tutor confirms their availability and acceptance of the teaching request, and the course is scheduled for teaching. The platform notifies the student about the tutor's acceptance.|
|Normal Flow  | 1. The student navigates to the "Teach Course" section of the platform.|
|              |2. The platform presents the student with options to select a tutor for teaching the course.|
|               |3. The student browses through the list of available tutors who specialize in the subject area of the course|
|               |4. The student reviews the profiles and qualifications of the available tutors, including their experience, expertise, teaching style, and availability.|
|               |5. Based on their preferences and requirements, the student selects a tutor from the list.|
|                |6.The platform notifies the selected tutor about the student's choice and requests their confirmation to teach the course.|
|                 |7. The tutor receives a notification from the platform regarding a student's request to teach a course.|
|                 | 8. The tutor reviews the course details, including the subject area, course objectives, and student's selection.|
|                | 9. If the tutor agrees to teach the course, they confirm their availability and acceptance of the teaching request.|
|                | 10. The platform updates the course details to reflect the tutor's acceptance, and the course is scheduled for teaching.|
|                | 11. The platform notifies the student that their chosen tutor has accepted the teaching request.|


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



