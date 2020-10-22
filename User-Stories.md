## Login
As a user of potatomail, I want to be able to input my username and password to access my emails. 

**Priority:** High

**Risk:** High

**Core Feature** 

**Story Points:** 5

### Task Breakdown:
* Create a database to take user information
* Create form to register, that includes text boxes for username, password, name.
* The username cannot be the same as another username
* Password must be at least 8 characters long with a special character
* Create a submit button that when clicked will check if all the information is correct for registration
* If Information is correct, bring user to the homepage, if not then bring them back to the registration for correction.
* Add user info to database. 

### Acceptance Criteria 
* A user who has entered their correct username and password combination will have the Homepage load. 
* A user who has entered the incorrect username and password combination will have the error message: "Incorrect Username and Password Combination"

## Access Emails
As a user of potatomail, I want to be able to view emails I have sent and emails I have received.

**Priority:** High

**Risk:** High

**Core Feature** 

**Story Points:** 5

### Task Breakdown:
* Create form to registers a users outside email to the client, needs the email provider, and password.
* The connected email must be verified with the provider. 
* The emails will be received with IMAP
* Create a python function to parse the received data from IMAP
* Create a HTML Template to display the received emails

### Acceptance Criteria
* A user who has successfully logged in will be able to view received emails in an organized table. 
* A user who has successfully logged in will be able to view sent emails in an organized table.

## Compose, Edit and Send Emails
As a user of potatomail, I want to be able to compose new emails, edit the content of the email, and send the email when I am finished.

**Priority:** High

**Risk:** Medium

**Core Feature** 

**Story Points:** 5

### Task Breakdown:
* Create form for user to write and compose email.
* Allow user to edit the text they write in the form.
* If the form is filled out, it can be sent.
* The emails will be sent with SMTP.

### Acceptance Criteria
* A user who has successfully logged in will be able to compose new emails.
* A user composing an email will be able to edit the text.
* A user composing an email will be able to send the email that was composed.

## Sort Emails
* As a user of potatomail, I need to be able to sort emails by search terms or flagged emails.

**Priority:** Medium

**Risk:** Medium


**Story Points:** 3

### Task Breakdown:
* User fills a form or presses a button to search by text or sort by flag.
* HTML template will only display emails fitting the criteria.
* Ending the sort will display the usual HTML template for received emails. 

### Acceptance Criteria
* A user who has successfully logged in will be able to sort emails by a search term.
* A user who has successfully logged in will be able to sort emails by which ones are flagged.

## Forward Emails to Others
* As a user of potatomail, I want to be able to forward my emails to others.

**Priority:** Medium 

**Risk:** High

**Story Points:** 3

### Task Breakdown:
* Edit SMTP file to allow the user to forward emails, which are basically a shortened send email command.
* Add this into the view email box due to the button that allows us to forward emails will be inside viewing mail.

### Acceptance Criteria
* A user who has successfully logged in will have the ability to select an email to forward.
* A user forwarding an email will be able to enter an email address to forward the email to.

## Send Attachments
As a user of potatomail, I want to be able to send attachments as part of emails I send.

**Priority:** Medium

**Risk:** High

**Story Points:** 2

### Task Breakdown: 
* Create a function in the python file that allows the user to attach attachments to their emails
* Sends the connected attachment with the email

### Acceptance Criteria
* A user who has successfully logged in will be able to add attachments to an email when composing it. Attachments are sent with the email.

## Save Draft
* As a user of potatomail, I want to be able to save emails being composed as a draft to edit or send later.

**Priority:** Low

**Risk:** Low


**Story Points:** 2

### Task Breakdown:
* Create a python coded framework/file (.py) that contains a function to help send emails.
* If the user exits the email and doesn't send it, then IMAP protocol will be used to store the email until it is needed to be used and retrieved. 

### Acceptance Criteria
* A user composing an email will be able to save the current email as a draft instead of sending it.

## Edit Draft
* As a user of potatomail, I want to be able to edit my saved drafts.

**Priority:** Low

**Risk:** Low

**Story Points:** 2

### Task Breakdown:
* IMAP protocol will be used to collect the selected emails.
* Make a python function to parse through the data collected.
* Create a HTML template to display the data.
* Collect new email message data from user through an email editing form containing the previous draft data.

### Acceptance Criteria
* A user who has successfully logged in will be able to edit saved drafts, editing a saved draft will start composing an email already containing the data of the draft. 