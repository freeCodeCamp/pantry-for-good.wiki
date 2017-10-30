Overview
--------

Pantry for Good has been designed as a comprehensive solution for the data management needs of food banks. It features:

* Donor, client, and volunteer accounts.
* Detailed inventory management.
* Automatic generation of donor tax receipts.
* Editable intake questionnaires.

For food banks which deliver directly to their clients, it also features:

* Automatic packing list and schedule generation.
* Google Maps integration for driver route assignment.

Installation
---------------

Have someone familiar with setting up Node.js applications follow the steps in the developer guide to install the application on a server or hosting service.  

Initial steps
---------------

This application has not been tested on mobile devices so it is recommended to use a modern browser on a Windows or Mac computer. Get the URL the application was installed with and go to it with your browser.  Sing In with username `admin@example.com` and password `password`. The first thing you will want to do is to change the admin password to something more secure. In the upper right hand corner, click on "admin user" and choose "Change Password" from the dropdown menu. Enter a new password of at least seven characters in length. To change other details of the default admin user, select "Edit Profile" from the same dropdown menu.

Next, click on "Settings" on the menu in the column on the left side of the page to open links to 4 settings pages to customize your application.

1. **General**

If you plan to have any of your clients, volunteers, and donors register with the app, click on the "Questionnaire Editor" tab and examine the default questionnaires. (get Marco to write about this?)

Clients
-------

When your clients navigate to your website, they have the opportunity to create a client account and submit an intake form. As an admin, you will receive an email notification when they do so. By navigating to "Client Database", you can see a list of registered clients.

Initially a client's status is set to "Pending". By clicking on the "View" button you can see the client's information, including his answers to the intake questionnaire. Below the client's information, there are buttons to change his status. By clicking on "Accept" or "Reject", the client's status will change to "Accepted" or "Rejected", and he will receive an acceptance or rejection letter by email.

Donors
------

To add a donor to the system, logout from your admin account and create an account for the donor. To add a donation from that donor, log back in to your admin account and navigate to "Donor Database and Tax Receipts". Click on "View" under actions and select "Add Donation" in the upper right hand corner. To send a tax receipt to the donor, click on the "View" action for a donation and select "Send Email".

##Simple Questionnaire Editor
The questionnaire editor allows for flexibility in capturing information on food bank clients, donors and volunteers. For each questionnaire, an unlimited number of sections can be created. For each section, an unlimited number of fields can be created. Some fields are required by the logic of the application and thus are restricted; their assignment to a section and position in the section as well as their label can be changed, but the field name and type is fixed and they cannot be deleted.

Questionnaires use a four column layout. Fields can be positioned by entering _Row_ and _Column_ information. They span one column by default, but this behaviour can be changed by entering a _Span_ value. Validation is limited at this point; it is possible to enter confusing values such as a _Column_ of 3 and a _Span_ of 4.

###Field types
_Text_, _Textarea_ and _Date_ are standard HTML fields.

_Radio Buttons_ and _Checkboxes_ are standard HTML fields that get their options from _Choices_ in the field definition.

_Table Fields_ are defined by entering a table description in the Label. The parser expects the following format: 
      `ROWS: [ list of row labels separated by semicolons ] COLUMNS: [list of column labels separated by semicolons, first label will be used as table title ]`

Column labels for table fields cannot contain whitespace or punctuation, since they are used as object keys. Rows and columns can be changed even after a table has been used for a questionnaire. New rows and columns are added and initialised to zero, and deleted rows and columns are removed. Corresponding data is deleted when a questionnaire containing data for removed rows or columns is updated.