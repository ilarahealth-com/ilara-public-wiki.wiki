# Overview

The app is a four module Patient Management platform Progressive Web App (PWA) that allows clinics to increase patient retention and engagement. The four modules are as follows:
1. The Patient Module allows clinics to add, edit, archive and search for patients
1. The Lab Module allows the clinic to add, edit, archive and search for lab tests and results
1. The Messaging Module allows clinics to communicate through 1-way SMS with their patients. Supports creating, scheduling, editing, archiving and searching messages
1. The Loyalty Module which supports adding and redeeming loyalty points through recording purchases. **The Loyalty module is not part of the MVP, and is not included in this project. We'll come back to you in mid March or early April to complete the Loyalty Program design**

# Deliverables
* All screens as outlined below, along with responsive versions for mobile and tablet
* All necessary icon assets in SVG
* All necessary image assets, in png, if applicable
* Full colour pallet and design guidelines
* Margins and sizes of design elements

# Modules

## Patient

### Patients - Home
[[images/Patients - Full Screen.png]]

### Patients - New patient
[[images/Patients - Add Patient.png]]

#### Views/Actions

1. View all patients. When the user navigates to the patients screen, they should see a list of patients, ordered by date-last visited
1. Search patients. The patient list should be searchable by name, id, NHIF Capitation number, and/or location
1. Create new patient. Users should be able to create a new patient. This corresponds to the create new patient screen above
1. Edit patient. Users should be able to edit an existing patient. This screen should look the same as the create new patient screen, except it should not have the OTP password section
1. Archive patient. Users should be able to archive a patient. This action should be buried at the bottom of the create patient screen.

## Labs

### Labs Home
[[images/Labs.png]]

### Labs Add New Test From List
[[images/Labs-1.png]]

### Labs Add New Test Dialog
[[images/Labs - new lab test.png]]

#### Views/Actions:
1. View all completed lab tests. When the user first navigates to the labs module, they should see a searchable list of all completed lab tests. Important fields to display in the list are the name of the test, top-line result (positive/negative, or the most important reading), the patient name, the lab tech that did the test, and the date the test was taken
1. Search completed lab tests. When the user navigates to the labs module, they should see a list of completed lab tests. 
1. Create new lab test. Creating a new lab test should open a list view similar to the one above that displays a searchable list of all available lab tests, or a list of commonly used lab tests. When the user taps on the test they want to create, a new window with the required fields for the test should open. I've provided a sample for what that might look like, however the number of fields, type of data entry, and will vary per test and device. I've tried to include a representative list of fields.
1. Edit lab test. We expect this to be rarely used, so it can be buried. The action should open the same window as creating a new lab tests
1. Archive lab test. We want to intentionally burry this. We don't expect it to be used

## Messaging

### Messaging Home
[[images/Messaging -.png]]

### Messaging - Reoccurrence
[[images/Messaging - Repeat.png]]

### Messaging - Custom Reoccurrence 
[[images/Messaging - Schedule.png]]

### Messaging - New/Edit Template

**Screen to be designed by Wahab**

#### Views/Actions

1. View history of sent SMSs. The user should see a list of all sent SMSs when they navigate to the page. The list should be ordered by date sent, descending
1. Create SMS. Users should be able to create and send an SMS immediately. This corresponds to the "send" button in the design
1. Create Scheduled SMS. Users should be able to schedule an SMS to send at a specified time in the future. There should be a set of default options (1 day, 3 days, 7 days, etc) as well as a "custom" option that allows the user to send at a specified time. This option corresponds to the "schedule send" button in the designs
1. Create Reoccurring SMS. Users should be able to schedule an SMS to repeat at scheduled intervals. This should work similarly to Google Calendar's repeated events feature. This option also corresponds to schedule SMSs
1. Create Template. I haven't included a screen for this yet, but users should be able to create template SMSs that can be re-used. Template SMSs have a default schedule (time to send, and repeated occurrence), and can have placeholder values (such as patient name or appointment time).
1. Create SMS from template. When a user wants to use a template, they should be able to click on the template and have it populate the message, schedule and reoccurrence fields 
1. Edit template. Each template should be editable, which should open a window similar to the create template window
1. Delete template. Each template should be deletable. You can burry this button in the edit template section 
1. Search Sent SMSs. The left columns should show a list of all sent SMSs, sorted by most recently sent. They should be searchable by patient name, template name, and message text
1. View sent SMS. I don't have a screen for this, but users should be able to see an overview of each message that has already been sent. The overview should show when the message was sent, who it was sent to, who sent it, and when it was sent. It should also show details about scheduling and reoccurrence. 
1. Archive Sent SMS. Users should be able to archive sent SMS. You can burry this option in the "View Sent SMS" window

## Dashboard 

#### Description

The dashboard should give the clinic an overview of every module they have installed on the system. My vision for the dashboard was a series of material-design-style cards that would show summary information (number of patients seen in the last month, number of lab tests administered, number of messages sent out in the last week, etc.), as well as views of the most recent actions for each module (a short list of recently viewed patients, recently viewed lab tests, recently sent messages, etc) but I'll leave it up to you to come up with a creative way of displaying this information.

#### Views/Actions

1. View recent actions for each module
1. View important summary information for each module
1. Button or other mechanism to jump from the dashboard to each module

## Loyalty

**I've included this here for completeness, but loyalty is not part of the MVP, so we'll do the designs for it later - most likely in April**

#### Description
The loyalty program allows clinics to manage a points-based loyalty system for patients. Patients get loyalty points with every purchase, and with every lab test. The receptionist or billing department enters a record of each purchase into the system, and the patient is awarded loyalty point based on the amount of the purchase. Purchase information includes the amount and what service(s) or product(s) were purchased. 

The patient can also redeem loyalty points. At the time of purchase they can redeem their points for a discount on the purchase. In order to redeem points, the user should enter the amount of the purchase, and then select an option to redeem points. They should then be shown the total amount of the purchase after the discount is applied.

The patient receives an SMS with the number of loyalty points they were awarded/redeemed, and their total balance after they are awarded or redeem points 

#### Views/Actions

1. View list of purchases, ordered by most recent, desc
1. Record purchase. The user should have the ability to record a purchase. Purchase information is how much was spent, and on which services. Services are selected from a list of available services
1. Award loyalty points. As part of the purchase flow, the user should automatically be awarded loyalty points. The number of loyalty points should be displayed clearly and updated as the amount the user has spent is updated. For the purposes of the design, the number of loyalty points awarded = 0.1 * total purchase amount
2. Redeem loyalty points. As part of the purchase flow, the user should be allowed to redeem loyalty points. They must redeem all of their loyalty points at once. If they redeem loyalty points the screen should clearly show how many they redeemed, what the total discount they received is, and what the new purchase total is. Users can be awarded loyalty points and redeem existing loyalty points on the same purchase, however, loyalty points are not redeemable on the same purchase as they were awarded, so any points redeemed must be from previous purchases

## Colours

Ilara Dark Blue: #1F62BD

Ilara Light Blue: #24B7FF