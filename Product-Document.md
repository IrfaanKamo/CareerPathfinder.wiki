# Overview

A paper-based career test was transformed into a web application with a richer user interface and ease of access. The website contains the same functionality and output as the paper-based system, however, in a digital form. Students can access the test via the website through their own unique account and view feedback from career counsellors.

# Website Design and Experience

## Colour Scheme
The website colour scheme comprises of the following colours:
* Green
* Light Grey
* White

The colours were chosen based on the psychological reactions to the various colours. Green is very refreshing and relaxing, leaving users with feeling balanced and inspired. It represents balance and harmony in a design. Green in general is associated with optimism and hope. This fits in perfectly with the target market of the website, being them as students their main need is optimism and hope that they can choose the right career and have a successful future.

## Font
The standard font chosen for the website is “Ubuntu”. This font has light playfulness and at the same time a professional look. This font is highly attractive to the teenage to young-adult range as it has a sense of both cool and professional.

## Images
Images were chosen based on the target population of the website. The target population being high-school students meant that images such as those depicting creative and educational aspects should be shown. The homepage includes images of an empty swing, depicting a student’s transition from playfulness to maturity. The second image follows up showing school stationery. These images all link up to a student’s current state of mind as they decide on their future career. 
All images used on the website are licensed as free for commercial use.

## Logo and Favicon
The logo has been designed using the primary colour of the website in conjunction with a graphic of a tree which represents a form of life-force signifying a healthy future. This links up with the purpose of the website i.e. to aid students find their future (career).
The favicon is a simplistic image using the main letters of the product, CareerPathfinder.

## The Freemium Model
Freemium is a pricing strategy by which a product or service (typically a digital offering or application such as software, media, games or web services) is provided free of charge, but money (premium) is charged for proprietary features, functionality, or virtual goods.
This model has been implemented to allow users to get a taste of the experience before purchasing the product. This increases consumer confidence in the product such that they may understand what they will be paying for, thus driving sales and eliminating misconceptions.

## Error Handling
Massive attention and attempt has been given to handling an array of errors that may occur due to incorrect user behaviour. The login and signup screens ensure that the correct data has been entered by the user before allowing them access to the site. This comes in an array of pattern verifications and incorrect format detection. The Test system also ensures that the users are completing each step of the test correctly before allowing them to advance. 
Useful error messages, such as those mentioned above, are displayed to the user such that they may easily understand what went wrong and how to resolve the error correctly.
### Logging
The system employs a server-side logging mechanism which logs an array of events that occur on the website in order to ensure the website is constantly running smoothly by giving system administrators an understanding of what is currently going on.
### Error Pages
Error Pages live in the background of the system and will be displayed to the user in the event something goes wrong or a specific page does not exist.

## Loading Screen
The web server is programmed to constantly recycle and clean resources that are employed to run the website. This recycling may temporarily pause the website (only during inactivity of the website), when this does happen, a user-friendly loading screen will been shown if a user navigates to the website at that time.

## Student Dashboard
Each student is provided with their own dashboard once logged into the website. This dashboard acts as the home for a logged in student. It allows students to access a new test, view their result status, view the submitted results, view their payment invoice and update or delete their account.

## Invoice
The invoice screen is a separate tabbed screen that presents a printable invoice to the student. This invoice is presented as a simple invoice with the required fields neatly displayed including the company logo, product items and pricing.

## The Test
This is considered to be the primary function and the meat of the website and therefore maximum amount of time has been spent to design and layout the entire test process. The test has been, in most parts, designed to look very similar to the paper-based test to the extent that web styling permitted. 
### The Introduction Page
The introduction is styled in a very easy-to-understand manner explaining the process to the student as well as providing them with a tabular content of the various sections. The tabular content allows the student to understand beforehand what he would expect from the test and the number of steps that are required. This creates the constant sense of being in control and keeps the student engaged.
### Gamification
Gamification techniques have been applied to entice the student to complete the test. The use of a progress bar constantly updates the student as he moves along each step, constantly informing him that he is getting closer to the successful completion of the test. The four major sections of the test have been animated above the progress bar and light up when the student is currently on the respective section. This reminds the student of which section he is on and what information he would be queried on, placing him in the right frame of mind.
### Steps of the Test
Each step has employed a set of form controls that match closest to those similarly used in the paper-based test. The student is provided with binary options for yes and no questions. Scaled responses for scaling questions allow the student to select from an array of options and ensures that only one option is selected by deselecting an option if a new option gets selected. Multi-choice selections have also been provided that allow the student to select more than one option and will be indicated by a check next to the option. Open ended questions provide a text box to the student to input a text response. Controls that only require numeric responses, disables the alphabetic controls on the keyboard to allow for digit-only responses.
The test has to be taken in the order of the steps that are available. The student will not be able to access a step that follows without completing the current step. Previous steps, however, will be available for access and the student can update fields and save the changes.
### Auto-Populate and Detection
Auto-populate and detection have also been included. Students can type out a list of their school subjects and this will be auto populated into fields that follow in order to prevent incorrect duplication. Selective drop-down menus have been programmed and designed to remove items from the list if the student has already selected them, this applies to sections where the student is not allowed to choose the same option twice.
### Bullseye Posters and Appendices
The bullseye posters and appendices have been strategically placed to allow the student to access them directly when it is needed rather than having to navigate to the resources section manually. This improves the overall user experience of the test and facilitates ease of use.
### Dynamic Explanations and Synonyms
Given that the test makes use of words which may not be understood by certain students, a tooltip displaying synonyms for difficult to understand words have been added and will be displayed upon hovering over the word.
### Save and Continue Later
An auto-save and ‘save and continue later’ feature has been designed to allow the student to save progress and resume at a later stage. This facilitates ease of use and allows the student peace of mind that they are not obligated to start and complete the test in one sitting. When a student saves a test and thereafter attempts to resume, he will be instantly returned to where he left of and may continue as if though he did not leave.

## Result Status
Once a test has been submitted for reviewing, it is typical of a user to want to be updated as to what the progress is regarding the feedback. This creates the sense of progression that there is work being done in the background in order for the feedback to be submitted. The student therefore feels confident in the system and is constantly aware of the feedback status.
### Coloured Signs
A gentle approach has been taken to keep students updated of the feedback progress by the use of a discernable coloured sign. This sign states the status of the feedback and displays the text together with an associated colour e.g. Green for available. Colours are naturally associated with good and bad and as such the colours of green and orange has been used so that students are quickly aware of the status.
### The Chronological Table of Events
A simple table appears below the feedback status to state the various events that have occurred, such as submission and feedback receival date. Chronological data is always important to a user and the system so that they are aware of what events occurred at which times.

## Results Feedback
The purpose of the website is understood as providing students with a clear path to their future careers. This purpose has to therefore be portrayed in the results feedback section of the website.
### The Main Careers
As part of the user experience, the student will want to know, at initial load of the results feedback, what their future careers should be. As such, this experience has been used to design the layout of the feedback page. The two careers are listed boldly at the top of the page with an animated percentage showing the student which careers best suits them. This is also emphasized by the use of green and orange colours which signify a good and bad career choice respectively.
### Describing the Student
The middle section of the feedback highlights the student’s skills, abilities and interests that were used to determine the final results. The feedback section becomes too information-filled if all of this information is presented directly to the student. This information is therefore displayed in collapsable containers that the student may selectively choose to view, thus reducing the information-overload aspect.
### The Counsellor’s Comment Section
The feedback section has to maintain a sense of personalisation, showing that their test has been thoroughly analysed by a qualified professional. As such, a unique comment section has been designed to fulfil this need, while displaying the text in a neat comment box with an image of the career counsellor next to it, to add to the personal aspect.

## Administrator Panel
The administrator panel is designed to be only visible to registered administrators/career counsellors. Once logged in, the website interface automatically changes to show administrator options.
### The Dashboard
The administrator is displayed with a dashboard from where he may view currently active students and all of their details in a tabular format. As part of the user experience for the admin, quick access buttons have been allocated next to each student, allowing the admin to quickly view submitted tests and upload results. 
### The Pending Results
Students who have their results still pending are highlighted in red, in the list of users, to attract the administrator's attention of pending results of submitted tests. The administrator panel also has a quick access to view all students and the number of students whose results are still pending. This decreases time spent looking for which students are still awaiting feedback and increases productivity for the administrator.
### Viewing the Completed Test
The administrator can view the test submitted by students in a completed format and to facilitate ease of use, administrators can jump to specific sections of the test to conveniently find sections that they are looking for. The test is displayed in the same layout as it was available to the student but all fields have been disabled such that the administrator cannot modify the test answers.
### Uploading Results
Uploading of results have been simplified for the administrator and can be accessed directly from the test-viewing screen or from the user list. The results feedback screen sports a simple layout with fields marked boldly to obtain the correct data.

# Features and Functionality

## E-mail
The website is capable of sending and receiving email services. The about page receives an email from the user to the system to accept queries and general questions. The system sends out emails to the student upon test submission and results notifications.

## Forgot Password
This simple yet intricate system ensures the student is never locked out of their account. Utmost care has been taken to ensure that only the student himself can request a password reset and no-one else. The student inputs his email address and a password reset link is generated, encrypted for maximum security and then sent to the student’s email address. This link is only valid for a limited period of time. Once the student navigates to the link, it is then decrypted by the server to check if the link is valid. Once this step is successful, the student is allowed to create a new password and then will be able to log in.

## User Account
The website is capable of handling user account creation, update and deletion which relies heavily on its uniquely developed database. 
* The sign-up system collects all required information from the user and stores it in the database for later access. A logged-in user will not be able to sign-up, and no option will be available to them to sign-up once logged in.
* The login system queries the database to ensure the user is part of the system (authentication) by asking the user to provide their email address and their secure password. An access to an unauthorized page will redirect the user to login, thus these pages will only be available to a user with the correctly authorised role.
* The invoice system generates a unique invoice for each user upon the payment of a CareerPathfinder test. The invoice details are captured into the database once the PayFast system returns a valid payment flag.
* User details can be updated or deleted by the discretion of the student and respective database operations will take place to maintain system stability.

## The Test
Each registered user is assigned one and only one test since they may not partake in multiple tests. Once a user registers, a test is associated to that user and they may begin taking the test through their account.
### The Freemium Model
The freemium model ensures that user can only view a maximum of four (4) steps before he will have to purchase the entire test. In the event he has not purchased the test, he will be directed to the payment choice screen, once paid, the user will be able to continue with the test while also maintaining his previous progress prior to purchase.
### The ‘Save and Continue Later’ Feature
A key feature of the test is the ‘save and continue’ feature that makes extensive use of database capabilities and serialisation. The test can be saved after successful completion of each step and it will be automatically saved upon completion of the test or before purchasing the test. The storage functionality makes use of intricate version-controlled serialisation upon saving the test. This method proves vital in the event the test undergoes changes, meaning that users who have submitted an older version of the test will still be able to access their test, without having a version conflict. The serialisation technique was particularly chosen for the type of data that is being stored, it was compared against various serialisation techniques taking into consideration performance and time of deserialisation for the specific type of data. Thus the test undergoes a process of saving the test, serialisation, storage into database, querying the test from the database, deserialisation and then finally being displayed back to the user in the exact format they saved the test.

## Results Feedback
Each registered user is given one and only one result feedback that is directly linked to their test. This feedback is shared between administrator and user through the database.
The administrator has the ability to modify the feedback once submitted in the event of any errors that may have occurred. This feedback will then be resent to the student and they will be notified of it.

## Payment Gateway
PayFast has been chosen as the default payment gateway for the CareerPathfinder website.
The Payment Gateway system’s primary function is the successful and secure transfer of funds from the user to the website. As such security and various fail-safe measures have been applied to ensure this function is completed successfully.
User data is queried from the website’s database and is wrapped to meet PayFast data standards, this data is then transferred over to PayFast together with a security key to ensure the data does not get tampered with. The website system pings PayFast to ensure the PayFast system is alive, until which the data can be sent over. Once PayFast verifies the data, the user is now able to make a payment on PayFast’s system.
Once the payment is completed, the student is transferred back to the CareerPathfinder website with data to tell the website about the payment process. This data is then decrypted by the system and thereafter invoicing is generated and the system unlocks the various paid-features to the student.

## Discounting
A discounting feature has been added in to facilitate a quick and easy way to apply promotional prices without having to bring the website offline to alter the code base. This promotion can be applied dynamically and changes will take effect immediately.

## Security
Security is an important feature to any website and ensures the relationship between the website and it’s users are not compromised due to online threats.
### The Web Server
The first line of security that has been implemented is on the web server. A firewall has been put in place to prevent unwanted access from unauthorised individuals and bots. Further measures include prevention of brute-force attacks via the administrator account of the server.
### Cross-Site Request Forgery (CSRF)
CSRF is an attack that tricks the victim into submitting a malicious request. It inherits the identity and privileges of the victim to perform an undesired function on the victim's behalf.
The website employs the use of an anti-forgery token which is encrypted and sent to the authenticated user once he logs in. This token is then matched against the server each time to ensure that the user is who he says he is. If the token verification fails, the user is notified and no further action can be done on the site to compromise his account.
### Password Protection
The process of password hashing has been employed using a one-way encryption technique. This means that the password cannot be decrypted in anyway and the only way to obtain the correct password would be to provide the correct password, thereafter encrypt it and then match it against the stored encrypted password. This makes it difficult for any hacker to break through the password protection or use data directly from the database.
The system has also included a set of password protection rules that must be met before a password can be accepted as strong enough. A scoring system is used to check that a password contains alphanumeric text with special characters and a certain length. This increases the strength of the password and makes it stronger against a potential brute-force attack.
### SQL Injections
A SQL injection attack consists of insertion or "injection" of a SQL query via the input data from the client to the application. A successful SQL injection exploit can read sensitive data from the database, modify database data, execute administration operations on the database and in some cases issue commands to the operating system.
The website employs the use of a non-SQL driven approach such that the code is programmed to query and update the database with SQL commands being done in the background. This prevents the SQL injection attack as no SQL command can be run from the input fields.

## Administrator Panel
The administrator panel’s user-list queries the database for all users currently registered on the website. It queries all details and the statuses of their submitted test as well as their result feedback.
The results upload screen has been designed to be automatically filled based off responses by the student. The test is queried by the system to obtain all required data and thereafter the feedback page is automatically populated with the feedback .This massively saves time for administrator and all that is left is to enter the human-calculated percentages of each of the two careers. 

# Content Development

All pages of the website include content that gives the page meaning. Certain pages such as the homepage and the about us page include vital information that attract users to buy into the product. As such, content has been strategically placed and written to provide users with the most information in the shortest amount of text.
The homepage displays a three step process of how the CareerPathfinder Test works and a call-to-action button expands each process, explaining it in further detail, if required. 
The About Us page is responsible for putting a face to the doctor who created the test together with his background and the purpose of the test. This introduces confidence in the user that the product has been expertly designed by a known figure and dismisses any suspicion of bogus online tools.
The FAQ section takes into consideration the various questions that form part of understanding the product and the website as a whole and as such, questions and answers have been made available to the user. This allows for quicker understanding and also decreases the amount of simple and/or duplicate queries that the administrator will have to deal with.
Privacy Statements and Terms and Condition pages are also available.

# Search Engine Optimisation (SEO)

SEO is a marketing discipline focused on growing visibility in organic (non-paid) search engine results. SEO encompasses both the technical and creative elements required to improve rankings, drive traffic, and increase awareness in search engines.
The majority of web traffic is driven by the major commercial search engines, and as such, attempts have been made to improve the visibility of the website on the internet. SEO practices have been put into practice that determine the summary of the website, listing of site pages and keywords that help search engines better understand and rank the website.
