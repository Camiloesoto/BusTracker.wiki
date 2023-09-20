# 1. Introduction
**"Welcome to BusTracker" – your ultimate solution for hassle-free public transportation. Our innovative web application revolutionizes your daily commute by providing real-time tracking of buses in your city. With BusTracker, you can bid farewell to uncertainty, as accurate arrival times and live bus locations empower you to plan your journeys with confidence.**

## 1.1. Purpose
**The purpose of BusTracker is to enhance the public transportation experience by offering a reliable, real-time bus tracking solution. This software is being developed to address the common challenges faced by commuters, such as uncertainty about bus arrival times and inefficient planning. BusTracker aims to provide accurate and up-to-date information on bus locations and arrival times, enabling users to make informed decisions about their journeys. The software's primary goal is to improve the overall convenience, efficiency, and user satisfaction of using public transportation, ultimately making daily commutes smoother and more predictable.**

## 1.2. Scope
**a) The software product to be produced is the "BusTracker" web application.**

**b) The BusTracker application will provide users with real-time tracking of buses within the city. It will display live bus locations on an interactive 
map and provide accurate estimates of bus arrival times at specific stops. Users will be able to set up notifications for delays and changes in routes. 
The application will offer a user-friendly interface for a seamless experience.**

**c) The application's primary application is to enhance the efficiency and convenience of public transportation for users. It aims to provide accurate 
information that enables users to plan their journeys effectively, reduce waiting times, and improve overall punctuality. By offering real-time tracking 
and accurate arrival time estimates, BusTracker will contribute to a more predictable and user-centric public transportation experience.** 

**d) The BusTracker software aligns with the higher-level goal of improving urban mobility and the usability of public transportation systems. It 
complements any existing transportation infrastructure and offers a technology-driven solution to the ongoing challenge of making bus travel more 
convenient and reliable for the public.**

## 1.3. Product overview
**Software System Context: The BusTracker software system operates within the context of the city's public transportation network. It interfaces with GPS data from buses to provide real-time tracking information. Users access the application through web browsers on various devices, enabling them to interact with the live tracking map and receive accurate bus arrival time estimates. The software enhances the user's experience by addressing the common challenges of uncertainty and inefficient planning associated with public transportation.**

**Design Approach: BusTracker is designed to be intuitive and user-friendly. The interface prominently displays a map with real-time bus locations, allowing users to easily identify their positions and those of nearby buses. The application's backend processes continuously update the map and calculate estimated arrival times using historical data and real-time traffic conditions. The software's design focuses on delivering accurate and timely information in a visually appealing and comprehensible manner.**

**Project Background: The motivation behind BusTracker stems from the need to modernize and improve the public transportation experience. Existing static schedules and limited real-time information often result in frustrated commuters and inefficiencies. By harnessing GPS technology, BusTracker seeks to bridge this gap and provide users with accurate, accessible, and actionable information. The project aligns with the broader goal of enhancing urban mobility and making public transportation a more attractive option for daily commuting.**

### 1.3.1. Product perspective
**a) System Interfaces: BusTracker interacts with the GPS data from buses and may also connect with public transportation APIs to gather additional information.**

**b) User Interfaces: The user interface includes an interactive map, search functionality, and settings for notifications.**

**c) Hardware Interfaces: The application relies on GPS data from buses, requiring compatibility with the GPS systems installed on them.**

**d) Software Interfaces: BusTracker may interface with external transportation databases or APIs to retrieve schedule and route data.**

**e) Communications Interfaces: The application requires internet connectivity for real-time data updates and user interaction.**

**f) Memory: The software should be optimized for efficient memory usage to ensure smooth performance on various devices.**

**g) Operations: BusTracker operates by collecting and processing real-time GPS data to generate accurate bus locations and arrival times.**

**h) Site Adaptation Requirements: The application should be adaptable to different cities' transportation systems and may require customization for local routes and stops.**


### 1.3.2. Product functions
**Major System Capabilities: BusTracker offers real-time bus tracking, providing users with live bus locations displayed on an interactive map. The system calculates accurate estimated arrival times at specific stops using live GPS data and historical performance metrics. Users can set up personalized notifications for delays and route changes, enhancing their ability to plan their journeys effectively. The application's user-friendly interface allows for route searches, favorite route and stop management, and accessing additional bus information.**

**Conditions: The system's accuracy is contingent on the quality and reliability of the incoming GPS data from the buses. Accurate real-time traffic data is essential for precise arrival time estimates. The availability and stability of internet connectivity are crucial for delivering real-time updates and enabling user interactions. Furthermore, the system's performance is influenced by the compatibility of the application with various devices and browsers.**

**Constraints: The accuracy of arrival time estimates is subject to potential disruptions caused by unexpected events, traffic incidents, or road closures. The system's capabilities are reliant on seamless communication with the GPS units installed on buses, and any technical issues with these units could affect data accuracy. Additionally, user experience may be impacted if the system's load exceeds its capacity during peak usage times. Data security and privacy constraints are paramount, ensuring that user information remains confidential and protected against potential breaches.**

### 1.3.3. User characteristics
**The users of BusTracker include daily commuters, students, tourists, elderly/disabled individuals, and those with varying technical expertise. The system should be accessible and user-friendly for all, accommodating different levels of familiarity with technology and addressing potential disabilities. It should also consider users with varying language preferences, device types, and frequency of usage.**
### 1.3.4. Limitations 
**a) Regulatory Policies: The system must adhere to local transportation regulations and data privacy laws, potentially affecting the data collected and displayed.**

**b) Hardware Limitations: The accuracy of real-time tracking depends on the GPS quality and connectivity, potentially leading to discrepancies in estimated arrival times.**

**c) Interfaces to Other Applications: The system's integration with transportation databases or APIs might be subject to compatibility issues and data availability constraints.**

**d) Parallel Operation: Concurrent usage during peak times may impact server load and slow down response times for users.**

**e) Audit Functions: The system should log user interactions and data updates for auditing and troubleshooting purposes.**

**f) Control Functions: Implementing control functions such as user authentication and data encryption is essential for maintaining data security and user privacy.**

**g) Signal Handshake Protocols: If the system interfaces with external devices or APIs, signal handshake protocols need to be implemented to ensure accurate data exchange.**

**h) Quality Requirements: The system must maintain reliability in providing accurate data, as inaccurate information could lead to missed connections and unreliable travel planning.**

**i) Criticality of the Application: The accuracy of real-time data is critical for user satisfaction; any inaccuracies could lead to user frustration and decreased reliability.**

**j) Safety and Security Considerations: Ensuring the security of user data and preventing unauthorized access are paramount to maintaining user trust.**

**k) Physical/Mental Considerations: The interface should be designed to accommodate users with varying physical abilities and cognitive levels, adhering to accessibility guidelines.**

## 1.4. Definitions
**Acronyms and Abbreviations:**

* **API: Application Programming Interface**
* **GPS: Global Positioning System**
* **MVP: Minimum Viable Product**
* **SRS: Software Requirements Specification**
* **N/A: Not Applicable**

**Definitions of Technical Concepts:**

* **Authentication: Verification of user identity to access the system.**
* **Geolocation: Precise determination of geographic location using GPS or other methods.**
* **Public Transportation API: Tool for applications to interact with transportation data and services.**
* **Push Notification: Instant message to inform users about updates.**
* **User Interface (UI): Visual part of the application for user interaction.**
* **GCP API: Google Cloud Platform API, for cloud resources.**
* **Authentication Token: Code to verify identity and ensure secure access.**
* **Latitude and Longitude Coordinates: Numeric geographic position.**
* **Real-Time Response: Instantly updated information.**
* **Relational Database: System to store and query data.**
* **Bus Route: Path of stops a bus follows.**
* **Data Encryption: Coding for security and confidentiality.**
* **Data Security: Measures to protect user information.**
* **Delay Notification: Alert about transportation delay.**
* **Real-Time Information: Instantly updated data.**
* **Database: Organized information storage.**
* **GPT Chat API: Interaction with GPT language model.**
* **Map Interface: Visual representation of locations.**
* **Natural Language Message: Text as if spoken by a person.**

# 2. References
**a)**
* **Input format: Current time and user location.**
* **Output format: Estimated time of arrival of public transport at the stop.**
* **Description of cost analysis study: Evaluation of operating expenses and maintenance of the system.**
* **User survey results: User opinions about the usefulness and effectiveness of the system in improving their experience with public transport.**

**b)**
* **It is stated that 7 out of 10 car drivers would start using public transport if times are improved or delays are estimated according to Organización de Consumidores y Usuarios (OCU). (2018, 6 de noviembre). OCU denuncia retrasos y aglomeraciones en el transporte público de la mayoría de las ciudades. OCU. https://www.ocu.org/organizacion/prensa/notas-de-prensa/2018/transportes061118**
* **The 91.2% of the people surveyed have been affected by bus delays.**
![MicrosoftTeams-image (6)](https://github.com/Camiloesoto/busTracker/assets/100038164/c295ebea-8a92-429b-a45e-53a351972dce)

**c)**
* **The software seeks to solve the lack of information in real time about the arrival time of public transport at the stops.**
* **Provide users with an accurate estimate of when the next transport will arrive so that they can plan their trips more efficiently.**

**d)**
* **The code should be packaged with detailed documentation on how it works and how time-of-arrival estimates are calculated.**
* **Security measures must be implemented to protect location data and user details.**
* **The system must be able to export usage reports and statistics in a secure manner.**
* **The initial loading instructions must ensure that the software works reliably from the first use.**

# 3. Specific requirements
## 3.1. External interfaces

### 3.1.1. 
**a) Item: User Registration**

**b) Purpose: Allow new users to create accounts and become registered users of the system.**

**c) Source/Destination: User via the web interface.**

**d) Valid Range: Valid user information and unique username.**  

**e) Units of Measure: N/A**  

**f) Timing: On user request.**  

**g) Relationships: Connected to user profiles and personalized features.**  

**h) Screen Formats: Registration form with fields (name, email, password, etc.).**  

**i) Window Formats: Dedicated registration page.**  

**j) Data Formats: Text (name, email, password, etc.).**  

**k) Command Formats: User fills in registration form and submits.**  

**l) End Messages: Confirmation of successful registration.**  

### 3.1.2.
**a) Item: User Sign-In**  

**b) Purpose: Allow registered users to log into the system with their credentials.**  

**c) Source/Destination: User via the web interface.**  

**d) Valid Range: Valid user credentials.**  

**e) Units of Measure: N/A**  

**f) Timing: On user request.**  

**g) Relationships: Connected to user profiles and personalized features.**  

**h) Screen Formats: Username and password fields.**  

**i) Window Formats: Dedicated sign in.**  

**j) Data Formats: Text (username, password).**  

**k) Command Formats: User enters username and password.**  

**l) End Messages: Confirmation of successful sign-in.** 

### 3.1.3. 

**a) Item: Forgot password**  

**b) Purpose: Allow users to reset their password if they have forgotten it.**  

**c) Source/Destination: User via the web interface.**  

**d) Valid Range: Registered user with a valid email address.**  

**e) Units of Measure: N/A**  

**f) Timing: On user request.**  

**g) Relationships: Linked to user authentication and account management.**  

**h) Screen Formats: "Forgot Password" link/button on the login screen.**  

**i) Window Formats: Login screen with password reset option pop up.**  

**j) Data Formats: Text (user's email address or username).**  

**k) Command Formats: User clicks "Forgot Password" and enters email/username. l) End Messages: Confirmation of password reset email sent.** 

### 3.1.4 
**a) Item: Password Reset Page** 

**b) Purpose: Allow users to enter a new password and confirm it.**  

**c) Source/Destination: User via the web interface.**  

**d) Valid Range: Valid password reset token, new password that meets security requirements.**  

**e) Units of Measure: N/A**  

**f) Timing: On user request (clicking the link in the password reset email).** 

**g) Relationships: Linked to password reset token validation and password update. h) Screen Formats: Password reset form.**  

**i) Window Formats: Dedicated password reset page.**  

**j) Data Formats: Text (new password and confirmation).**  

**k) Command Formats: User enters new password and clicks "Reset."**  

**l) End Messages: Confirmation of successful password reset.** 

### 3.1.5 
**a) Item: Main page and Destination Selection** 

**b) Purpose: Allow users to tell the system their desired bus route destination.**  

**c) Source/Destination: User through the chat interface.**  

**d) Valid Range: Any valid destination served by the bus system.**  

**e) Units of Measure: N/A**  

**f) Timing: When the user provides the destination input.** 

**g) Relationships: Connected to route selection and map display.**  

**h) Screen Formats: Chat conversation in the interface.**  

**i) Window Formats: Integrated chat window.**  

**j) Data Formats: Natural language text (e.g., "I want to go to [destination].").**  

**k) Command Formats: User types or speaks the destination.**  

**l) End Messages: Confirmation of recognized destination.** 

3.1.6 
**a) Item: Bus Route Information and Map Display**  

**b) Purpose: Provide users with comprehensive information about available bus routes, real-time bus locations, trip details, and map display.** 

**c) Source/Destination: System database for bus route information and trip data, GPS data from buses for real-time location, map data provider for map display.**  

**d) Valid Range: Available bus routes, stops, schedules, and geographic area covered by the service.**  

**e) Units of Measure: Latitude and Longitude, Time.**  

**f) Timing: On user interaction or request.**  

**g) Relationships: Linked to user navigation, route selection, and map display.**  

**h) Screen Formats: Sections for route and stop information, real-time bus location on the map, and trip details.**  

**i) Window Formats: Single interface window divided into sections.**  

**j) Data Formats: Textual information (route names, stop names), map display (Highlighted path and bus location).**  

**k) Command Formats: N/A** 

**l) End Messages: N/A.** 
## 3.2. Functions
* **BT-FR01 If the user is not registered, the authentication system shall provide the user with the ability to sign up for a new profile on the platform, successfully saving the information to the database.**

* **BT-FR02 If the user is registered, then the authentication system shall provide the user with the ability to sign in to the platform if and only if the credentials are valid, generating an authentication token and displaying the main page.**

* **BT-FR03 If the user is registered and has forgotten the password, the authentication system shall provide the user with the ability to reset the password. An email will be sent to the user containing a link to the password reset screen. Additionally, a validation message shall be displayed once the password has been successfully reset.**

* **BT-FR04 The integrated chat model system and interface shall provide the user with the ability to send a message in the chat interface, choosing the destination if and only if the place is supported by the app. Upon selecting the supported destination, the system shall initiate the trip, activate geolocation, and initialize the maps system.**

* **BT-FR05 After the chat is initialized, the integrated chat model system and interface should have the capability to establish a connection with the Chat GPT API. This involves making both POST and GET requests to obtain parameterized responses. The system is expected to provide responses within a maximum duration of 2 seconds.**

* **BT-FR06 If a trip is in progress, the integrated chat model system and interface should provide the user with the ability to cancel the trip by sending a cancel message in natural language. This action will halt the ongoing process and stop the trip information.**

* **BT-FR07 If there is more than one route, then the system should be able to automatically choose the route with the minimum time to the destination from the available options, without requiring any user action. This will initiate the trip and display the relevant information.**

* **BT-FR08 As soon as the trip is initiated, the geolocation and maps system shall be able to retrieve the user's location from the mobile device's GPS, accurately indicating the user's position on the map interface. This functionality should be enabled if and only if the app has been granted access to the device's GPS, and the provided longitude and latitude coordinates are valid. The system shall display a blue dot on the map to represent the user's location, updating the position every 30 seconds.**

* **BT-FR09 As soon as the trip is initiated, the geolocation and maps system shall be able to retrieve the bus location from the bus integrated GPS, accurately indicating the bus position on the map interface. The system displays a bus icon on the map to represent the bus location, updating the position every 30 seconds.**

* **BT-FR10 As soon as the trip starts, the geolocation and maps system should be capable of highlighting the bus path by obtaining information from the routes database. This involves drawing the selected route on the map interface between the bus icon and the destination stop. The highlighted path should be updated every 30 seconds to reflect the bus movement.**

* **BT-FR11 After the trip starts, the system could have the capability to send notifications when the bus is 5 and 1 minute away, based on information obtained from the geolocation and maps system. These notifications should be delivered through the device's operating system, provided that the app has access to the device's GPS and valid longitude and latitude coordinates. It is essential that the notifications are displayed correctly.**

* **BT-FR12 If the user is logged in, the integrated chat model system and interface could offer the user the capability to save favorite destinations. This can be done by sending a message that includes the location to be saved. Subsequently, the interface will display the saved favorite locations.**

* **BT-FR13 As soon as the trip starts, the Geolocation and maps system should be able to obtain the bus's estimated time to the next stop and the destination stop from the GCP API. This information should be presented on the interface and updated every 30 seconds.**

## 3.3. Usability requirements
* **BT-UR01 After a user action is completed, the system should be able to provide visual feedback to the user, conveying descriptive information about the system's activity, all within 1 second.**

* **BT-UR02 After a user sends a message, the integrated chat model system and interface should be able to generate a response to the user, showing messages in short answers, within 2 seconds.**

* **BT-UR03 The system should be able to be responsive, adjusting the interface to fit any screen size, while ensuring that the functionality remains operational.**

* **BT-UR04 The system should provide the user with the ability to have a streamlined registration process, simplifying the creation of an account and verifying entered data.**

* **BT-UR05 The system should provide the user with the ability to see cohesive visual consistency, including color schemes, typography, and layout.**

## 3.4. Performance requirements
* **BG-PR01. Static Numerical Requirement - Concurrent Users: The bus tracker system should support a minimum of 10 users for the MVP concurrent users accessing real-time bus tracking and information services.**

* **BG-PR02. Static Numerical Requirement - Stop Information: The system should be able to handle and display information for at least 50 bus stops on the map interface simultaneously.**

* **BG-PR03. Static Numerical Requirement - Bus Routes: The system should accommodate a minimum of 3 distinct bus routes with associated schedules and stops.**

* **BG-PR04. Dynamic Numerical Requirement - Real-time Bus Updates: The system should update and display real-time bus location information on the map interface within a maximum delay of 30 seconds.**

* **BG-PR05. Dynamic Numerical Requirement - User Notifications: The system should be capable of sending push notifications to users' devices for route changes, delays, or other relevant updates, with a delivery time of under 5 seconds.**

## 3.5. Logical database requirements
* **BT-LDBR01 The system shall enforce referential integrity by establishing appropriate foreign key relationships between related tables in the database.**

* **BT-LDBR02 The application shall maintain a log of database modifications, recording details such as timestamp, user, and the nature of the change.**

* **BT-LDBR03 The system shall support indexing of frequently queried fields to optimize data retrieval performance.**

* **BT-LDBR04 The application shall implement data validation rules to ensure that only accurate and consistent data is entered into the database.**

* **BT-LDBR05 The system shall implement data encryption mechanisms to ensure the security and confidentiality of sensitive information stored within the database.**

## 3.6. Design constraints
**Design constraints include the need for integration with bus GPS hardware, compliance with data privacy regulations, creating an accessible interface, working with limited real-time data availability, adhering to project timelines, and utilizing available technological resources. These limitations will impact how we design and develop the solution.**

# 4. Video
**https://youtu.be/QbWLjdwKS4k**

# 5. Project management
**https://eafit.sharepoint.com/:x:/s/Section_ST0251_7116_2366-Equipo3/EbaZDetCeKtCvxwPDUeWyOgBWApExKMP33CH2sVpBOVFCA?e=J1Sf4e**

# 6. Weekly
**https://github.com/Camiloesoto/busTracker/wiki/Weekly**