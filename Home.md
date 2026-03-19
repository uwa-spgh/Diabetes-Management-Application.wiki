# mHealth Diabetes Management Application Wiki

## Installation Guide

1. Navigate to the website: https://diabetes-management-application-coral.vercel.app/
2. Click the bottom middle icon, “Share”
3. Click the “Add to Home Screen” button
4. Once you finished last step you will see the application on your phone home screen

## User Guide

### Introduction

The aim of this project is to design and prototype a mobile health (mHealth) application to
support individuals with type 2 diabetes, particularly in low- and middle-income countries
(LMICs). The app is focused on improving blood sugar control, medication adherence, and
digital literacy, especially for middle-aged users with limited experience using mobile
technology. The system is multilingual, lightweight, and capable of functioning offline. Users
can register as patients, doctors, or family members.
The patient's functions include recording their own data, setting reminders, and checking
which doctors and family members are paying attention to their condition.
The doctors and family members can select a link to the patient's page and view the patient's
recorded data.
If a user exits and closes the app, they will have to log in again.
Users can view/add/edit their glucose, insulin, and general logs as well as add new reminders
when they are offline.

### Function Demonstration

The application supports two languages, which are English and Nepali. Users can switch
languages to the upper left corner.
The logo button at the upper middle navigates the user to their homepage when clicked on.
The back button appears in the bottom left corner redirects the user to the previous page
they were on, and only appears if there is a valid route e.g. moving from ‘Welcome’ page to
‘Login’ page, the back button will appear so the user can move back to the ‘Welcome’ page
The setting button is at the upper right corner, and redirects the user to the setting page
when clicked on. The setting page is similar to the onboarding page; users can edit their
profile on this page. There will be two more buttons on this page. One is for users to save
their settings; another one is used for logging out.
After successfully creating an account, the user will be at their homepage (no need to log in).
However, after that, if they close the app and reopen it, they will have to log in (with phone
number and password). After that login, the user will be persistently logged in to the app (if
they close the app, delete history, and reopen it, it will still show their homepage)


### Welcome Page

In the welcome page users can register account.
After you register, users can log in to the application.
Login Page:
- Phone Number (acts as username)
- Password
- Show/Hide password feature

### Registration Screen

4 fields required:
- Phone number
- Password:
o 8 digit minimum
o 256 digit maximum
o 1 minimum uppercase letter
o 1 minimum lowercase letter
o At least 1 non-alphabetical digit
- Confirm password:
o Has to be the same as the Password
- Drop down view roles:
o Patient
o Doctor
o Family
Clicking “Register” Goes to Onboarding View

### Onboarding Profiles

Patient Onboarding/Profile
Patient Profile Fields needed:
- Patient ID (cannot be changed, unique)
- Phone Number (cannot be changed, unique)
- Full Name* (required)
- Date of Birth* (required)
- Sex* (required)
o Male
o Female
o Intersex
o Prefer not to say
- Full Address* (required)
- Year of Diagnosis
- Type of Diagnosis
o Type 1
o Type 2
o Gestational

### Doctor Onboarding/Profile

Doctor Profile Fields needed:
- Doctor ID (cannot be changed, unique)*
- Full Name*
- Date of Birth*
- Phone Number*
- Clinic Full Street Address*
- Clinic Name*
Family Member Onboarding/Profile
Family Member Profile Fields needed:
- Family Member ID (cannot be changed, unique)*
- Full Name*
- Date of Birth*
- Address*

### Home Page

Patient Home Page
- Text field for username (Patient name)
- Log Data
Clicking the “Log Data” button will redirect users to a
page where they can log their daily glucose levels,
insulin intake and comments.
- Set Reminders
Clicking the “Set Reminders” button will redirects users
to a page where they can set their own reminders for
events such as logging their data or general health.
- View Connections
Clicking the “View Connections” button will redirect
users to a page where they can see the doctors and
family members they have connected to, and any
incoming requests for connections.

### Doctor Home Page

- Text field for (Doctor name)
- View Patients
Clicking “View Patients” button will redirect users to
page where they can view connections to patients,
outgoing requests to patients and a search bar to look
for patients to send requests to.
Family Member Home Page
- Text field for (Family Member name)
- View Patients
Clicking “View Patients” button will redirect users to
page where they can view connections to patients,
outgoing requests to patients and a search bar to
look for patients to send requests to.

### Setting Page

Similar to the onboarding page, users can edit and
save their profile on this page. Users also can log
out of their accounts on this page.

### Logging Data

Logging Glucose
- Calendar text
o Click to change date, to view previous
entries
- Entries (1 decimal point, mg/dL)
o Before breakfast
o After breakfast
o Before lunch
o After lunch
o Before dinner
o After dinner
- Save button
o Users should save data after logging and
not move to other tabs, or else they will
lose their data

### Logging Insulin

- Calendar text
o Click to change date, to view previous
entries
- Entries (1 decimal point, unit)
o Breakfast
o Lunch
o Dinner
- Save button
o Users should save data after logging and
not move to other tabs, or else they will
lose their data
Logging Comment
- Calendar text
o Click to change date, to view previous
entries
- Text field for general comments
- Save button
o Users should save data after logging and
not move to other tabs, or else they will
lose their data

### Set Reminder

Users need to click the “Enable” button to received
notifications on their phone
Add Reminder button (details below)
See current reminders
- Name of reminder
- Next time it will be triggered
Edit button (patient can edit the reminder, same
values as adding a new reminder)
There are three default reminders:
- Check your sugar and log, at two different
times
-
- Take care of your food, eyes and teeth
Button to add new/edit reminders
- Name
- Date/Days: Select date/day on the calendar
- Time: Opens a scrollable pop-up to select
time, needs to be saved
- Interval: Select between daily, weekly or
monthly
- Cancel
- Save

### Patient Connections

Patient Connections Page
Current Connections of any doctor or family
member
- Remove button (delete connection)
Connection requests from any doctor or family
member
- Accept button (accept connection)
- Decline button (decline connection)
Doctor Connections:
Doctors can add patient connection by searching
for the patient's ID. Once you search for the ID, it
will have a pop-up for the patient information, and
you can send the request to the patient.
Current Connections of any patient
- View button: Click “View” button you can
view the patient’s log data but not edit data
- Remove button: (deletes connection)
Outgoing requests are requests that have not been
accepted or declined by a patient
- Cancel button: cancels request

### FamilyMember Connections

Family members can add patient connection by
searching for the patient's ID. Once you search for
the ID, it will have a pop-up for the patient
information, and you can send the request to the
patient.
Current Connections of any patient
- View button: Click “View” button you can
view the patient’s log data but not edit data
- Remove button (deletes connection)
Outgoing requests are requests that have not been
accepted or declined by a patient
- Cancel button: cancels request

### Doctor View

When the doctor clicks the “View” button of a
patient in the connection page, it will go to the
doctor view page. Then the doctor can look at the
patient’s log data but cannot change anything (Read
Only).
Doctors can exit the view page by clicking the “Exit
patient page” button at the bottom right corner at
any page.
Family Member View:
When the family member clicks “View” button of a
patient in the connection page, it will go to the
doctor view page. Then the family member can look
at the patient’s log data but cannot change anything
(Read Only).
Family members can exit the view page by clicking
the “Exit patient page” button at the bottom right
corner at any page.