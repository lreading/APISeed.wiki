Some items must be configured for this project to work.

#Web.Config
 - DefaultConnection - the connection string used for all DAL methods 
 - AppSettings / Application Name - The application's name (will be shown in email subjects)
 - AppSettings / SmtpHost - The email provider's host name
 - AppSettings / SmtpPort - The port to send emails via (typically 25)
 - AppSettings / SmtpUserName - The email account's username.  Typically the sender's email address.  If the username is not the email address, some refactoring may be necessary.
 - AppSettings / SmtpPassword - The password for the email user.