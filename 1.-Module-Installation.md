## ExpressionEngine Installation

Installation is just like any other ExpressionEngine add-on. Put the courier directory in your ExpressionEngine `third_party` directory and install the module from the ExpressionEngine control panel.

## Set Up Google Authentication

This add-on requires the Gmail API to be activated with your Google Developer account and you’ll have to create a project in the Google Developers Console.

1. Go to the Google Developers Console and log in with the developer account you would like to use for the API access.
2. Create a new project.
3. Go into your projects settings and click on APIs in the sidebar.
4. Click on the Gmail API and enable it.
5. Next click on credentials.
6. Click on "Create new Client ID"
7. Leave the type set as "Web application"
8. In the "Authorized JavaScript origins" area, enter the full domain name.
9. For the "Authorized redirect URL" you need to enter a very specific URL, customizing only the domain and path to/name of your admin.php file.
    https://mydomain.com/admin.php?/cp/addons_modules/show_module_cp&module=courier&method=authorize_list&auth_success=true
10. Now you will need to download the JSON.
11. Rename the resulting downloaded JSON file to `client_secret.json` and put it in the directory `courier/lib/auth_config`

## Config File and Mandrill

The sending of the emails is done using the Mandrill API and you will need to have a Mandrill account and an API key set up. The API key must be set in your config file.

```
$config['courier_mandrill_key'] = 'your_api_key';
```

If you are using Mandrill already with ExpressionEngine and have the Mandrill API Key set up with EE config as smtp_password (which I recommend), then you could do something like this so you can still have the Mandrill API key in one place:

```
$config['courier_mandrill_key'] = $config['smtp_password'];
```

## Cron

The list works off a server Cron calling a PHP method as you might expect so you’ll have to set up a Cron to call the endpoint. The endpoint is an EE ACT url so it will be different for every installation. The endpoint is provided on Courier's settings page.

I recommend running the Cron every 1 minute. It’s light-weight particularly if there's no mail so there should not be a problem.