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

**This is a good resource for setting your application up on IIS:**
**[https://docs.microsoft.com/en-us/aspnet/core/publishing/iis](https://docs.microsoft.com/en-us/aspnet/core/publishing/iis)**

### Using https / SSL

Since people will login with a password it is important that your installation is protected with a secure connection. The use of a Server Certificate and https is highly recommended. Talk to your web site administrator about this or consult with the help or FAQ from your hosting provider.

### Setting up Sendgrid for email

Notes 2017 sends an email to a user when they register. They must click on the link in that email before they will be permitted to login. This is done so that people do not use phoney email addresses. The email address must be confirmed so that the user can use the link for forgotten passwords to reset their password if it is forgotten. Notes 2017 uses Sendgrid to send emails. You will need to get a free or paid for Sendgrid account. See here for information. Look at the bottom of the page for the FREE PLAN. Or choose another plan if you like. From your Sendgrid DASHBAORD select SETTINGS -> Whitelabels -> Domains. Add a domain for your Web and configure your domain on your hosting provider. Wait until well after (a few hours) your configuration validates before you attempt to send email (login)

### Setting Twilio for two factor authentication (optional)

If you would like to use two factor authentication sign-up for a Twilio account..

In your appsetting.json file(s), in the DefautAdmin section set the various values as in the example below for sendgrid and twilio:

###              "DefaultAdmin": {
###                 "Email": "sinder@illinois.edu",
###                 "SendGridEmail": "sinder@illinois.edu",
###                 "SendGridEmailName": "Dale Sinder on behalf of Notes 2017",
###                 "SendGridApiKey": "from sendgrid",
###                 "TwilioName": "from twilio",
###                 "TwilioPassword": "from twilio",
###                 "TwilioNumber": "# from twilio"
###              },

The first entry, Email, should be your email address or whatever email address you intend to log in with the first time. This email address will be made the default Admin!

### Setting up the database

Notes 2017 uses two databases. Starter databases have been provided in the DBs2.zip file. Copy these four files into your SQL servers Data folder then attach the two databases.

Open the appsetting.json file. One line change the "DefaultConnection" and the "SQLFileConnection" connection strings as appropriate for the server you are using. Save the file.

The Identity running the App pool for your web site must have read and write access to the databases.  Use SQL Server Management Studio to set this up.

### Create a login for yourself that will be the Admin

If you have done every thing correctly so far you are ready to start the application and create the first login/account. This should be the email use set above as the "DefaultAdmin:Email". Click the Register link and enter the information requested. After you have registered you should receive an email with a link to click to confirm your email address. Click it and then login. Pour youself a cold one!

### Creating NoteFiles

**Note:  The provided starter databases contain these notesfile already.**

You are almost there. The first order of business is to create some NoteFiles. Click on "NoteFile Manager" under the "Admin Options". There are traditionally three starting NoteFiles on every Notes 2017 installation.

*     announce - "Notes Announcements" - the Admin make public announcements here
*     pbnotes - "Public Notes" - Open discussion for all
*     noteshelp - "Help for Notes Users" - Users go here to ask for help from the Admin or other users

Create those three files with those titles now. Then create a file for your personal use. Call it and title it whatever you like. You can create other NoteFiles for other purposes as you like.

By default Admins have full access to NoteFiles they create. And everyone else "Other" has no access. You will want to leave your personal file that way. The next task is to set appropraite access for the other three files. To set the access View the file. In the upper right click on the "Access Controls" link. For announce set "Other" to just "Read". For the other two set access to "Read", "Write", and "Respond". That's it. Announce, pbnotes, and noteshelp will have direct links on the Home Page under "Important Files". The complete list of files can be seen by using the first link "NoteFile list" under "NoteFile Functions".

### Exploring

Now you have the work done and you can start to explore. You could register as another user with a different email address (if you have moer than one) and that can be a non-Admin user. After other users join they can each be given customized access to each NoteFile if appropriate.

NoteFiles are organized in threads or in traditional Notes lingo Note Strings. The index listing of the file has Base Notes which may have zero to many responses. You first select a Base Note and then you can navigate down through the responses. The ENTER key goes to the next response (if any) and if there is no response the next Base Note. SHIFT-ENTER skips any Responses and goes to the next Base Note. E to edit a note. D to Delete a Note.

Experiment with writing and reading notes and responses. In most important pages you can press F1 for keyboard short-cuts to perform actions. I metioned some of those in the previous paragraph. Or just click on the links.

You and other users can Export an entire NoteFile as Html (with or without collapsing response panels), or as plain text. As an Admin you can Import the plain text files to another NoteFile even from another installation. Place the .txt file with the name of the notefile to be imported into into the "ImportFile" folder. Then use the Import link on the list of NoteFiles under "NoteFile Manager". It may take awhile; just be patient. I provided a file as an example for experiment: "recipes.txt" Just create NoteFile "recipes" and use Import.

### Telling people about your installation

When you are comfortable that things are working ok and you are familar with Notes 2017 you can tell others about your installtion and invite them to join.

Please drop me an email and let me know you have an installation up or for questions.

### Dale Sinder  sinder@illinois.edu

