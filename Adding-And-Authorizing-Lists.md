## Adding a list

Adding a list is fairly straightforward. From the Module home page, type a name. The handle will auto populate from the name, though you can change it if you wish. Right now the handle doesn't really do anything, but it may in the future so I was trying to future-proof it.

Also type the list email address. This will be used to set the list reply-to header.

## Authorizing with Google

The list needs to be authorized with a Gmail account (presumably with the same email address you gave it above) which it will check for mail when the Cron is run and send any mail in the inbox.

1. Click "Authorize"
2. Log in with the email address and password for the account you will be using for the list
3. If you see the EE login screen again **be sure to login and that you are returned to the Courier page** otherwise the list will not be authorized
4. If you are taken straight back to the Courier module page, you're all set.