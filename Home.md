# Welcome to the Notes2017 wiki!
## Overview of set up:
 
1. Using https / SSL
1. Setting up Sendgrid for email
1. Setting Twilio for two factor authentication (optional)
1. Setting up the database
1. Other Configuration
1. Simple code changes in Startup.cs
1. Create a login for yourself that will be the Admin
1. Creating NoteFiles
1. Exploring
1. Telling people about your installation

### Using https / SSL

Since people will login with a password it is important that your installation is protected with a secure connection. The use of a Server Certificate and https is highly recommended. Talk to your web site administrator about this or consult with the help or FAQ from your hosting provider.

### Setting up Sendgrid for email

Notes 2017 sends an email to a user when they register. They must click on the link in that email before they will be permitted to login. This is done so that people do not use phoney email addresses. The email address must be confirmed so that the user can use the link for forgotten passwords to reset their password if it is forgotten. Notes 2017 uses Sendgrid to send emails. You will need to get a free or paid for Sendgrid account. See here for information. Look at the bottom of the page for the FREE PLAN. Or choose another plan if you like. From your Sendgrid DASHBAORD select SETTINGS -> Whitelabels -> Domains. Add a domain for your Web and configure your domain on your hosting provider. Wait until well after (a few hours) your configuration validates before you attempt to send email (login)

### Setting Twilio for two factor authentication (optional)

If you would like to use two factor authentication sign-up for a Twilio account..

In your appsetting.json file(s), in the DefautAdmin section set the various values as in the example below for sendgrid and twilio:

`     "DefaultAdmin": {`
                    `"Email": "sinder@illinois.edu",`
                    `"SendGridEmail": "sinder@illinois.edu",`
                    `"SendGridEmailName": "Dale Sinder on behalf of Notes 2017",`
                    `"SendGridApiKey": "from sendgrid",`
                    `"TwilioName": "from twilio",`
                    `"TwilioPassword": "from twilio",`
                    `"TwilioNumber": "# from twilio"`
                   `},`