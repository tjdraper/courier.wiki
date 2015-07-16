## Why?

Courier is an ExpressionEngine add-on for creating simple but reliable email communication lists. It checks a Gmail inbox for mail and sends any mail in the inbox to the members using of the list using the Gmail api and sending via Mandrill.

I wrote it because my local church makes great use of a members mailing list where we keep each other informed about what's going on in our lives, let people know about prayer requests, have fun, send info, involve each other in the day to day of community life, and more.

The problem we ran into is that every service and software out there is terrible in various ways. I wrote this add-on to meet our specific needs. If it meets yours as well, I would be thrilled for you to use it as well.

## Support?

I'm making this available without any official support. You are welcome to open an issue if you find any bugs or problems. And you are more than welcome to make a pull request if you know how to fix whatever issue you run into.

This add-on is working great for us at our church, the only real annoyance that I have right now is that the Google authentication (client_secret.json) has to be in the file system in the add-on directory, which makes any updates to the add-on a little bit harder because you have to remember to put that back. The Google API expects it to be a JSON file but if there is a way to put it in the data-base that would be better. But since it's only a one time issue I am unlikely to be motivated to fix it. I will accept any pull request that fixes this issue in a reasonable manner.