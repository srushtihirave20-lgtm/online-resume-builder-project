assigment 2:User Stories and Accptance Criteria 
User Stories and Accptance Criteria for online resume builder mangement system

#1. US-1: User Registration

- Given the user is on the registration page
- When valid personal details and password are entered
- Then the system should create a new user account

#2. US-2: User Login

- Given the user has a registered account
- When correct login credentials are entered
- Then the user should be logged in and redirected to the dashboard

 #3. US-3: Select Resume Template
 
- Given the user is logged into the dashboard
- When the user selects a preferred template from the template gallery
- Then the resume editor should open with the selected template

#4. US-4: Add and Edit Resume Details

- Given the resume editor is open
- When the user enters valid details in the respective sections and clicks save
- Then the entered information should be saved and updated in the resume

#5. US-5: Live Preview of Resume

- Given the user has filled in the resume details
- When  the user clicks on the preview button

Then a complete formatted preview of the resume should be displayed

#6. US-6: Download Resume as PDF

- Given the user is viewing the finalized resume
- When the user clicks the download PDF button
- Then the system should generate and download the resume as a PDF file

#7. US-7: Manage Templates (Admin)
    
As an admin, I want to add or update resume templates so that users have modern design options.
-Given the admin is logged into the admin panel
-When a new template design is uploaded and published
-Then the new template should become visible to all users
