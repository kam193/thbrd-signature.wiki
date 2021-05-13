# Registering own OAuth app in Google
For use in _Signature sync for Gmail_ extension for Thunderbird

## When I need this?

Starting version 2, the extension from the Thunderbird Add-on portal **works without this**. 

You need your OAuth app just when:

* you're using the old add-on version (older than 2.0.0),
* you're using the add-on downloaded from Github / created from source,
* you want to have full control and not using default OAuth app,
* you have issues with Google Advanced Protection (the one known solution is to have an app registered inside your G Suite).

Registering OAuth app in Google is needed to be able to authorize user and call Gmail API. The process is easy when you make it just for your own or limited number of users, but much complicated for a publicly available application for everyone.

In addition, using your OAuth client ID you have the full control. The extension is not storing or using it outside your computer.

## How to register OAuth app

Goal: You need to get a Client ID for OAuth 2.0 web application with access to Gmail API. At the day of creating this article, this is free of any costs.

Registering an app is detailed described in the [official Google documentation](https://support.google.com/cloud/answer/6158849?hl=en#zippy=). In any doubts, refer to the official documentation. This is just an additional, not authorized help. I give no warranty it's true or up to date.

Common steps list:
1. In [Google Cloud Platform Console](https://console.cloud.google.com/) create an account and a new project and open it.
2. Now you need to enable Gmail API. From left menu, open _API & services_, then the _Library_ and search for `Gmail API`. Enable it.
2. The next step is creating credentials. **It differs for add-on version 1.x and 2.x+**.
   
   For 1.0.x (**old version**):
   1. In _API & services_ open _Credentials_. Create a new one for _OAuth client ID_ of type _web application_. 
   2. In _Authorized redirect URI_ add `https://d0f4b3164fda6c2e2fb4efacfe37c2f1da48e8f1.extensions.allizom.org/` This is a unique address generated especially for the extension. If you want more explanation, see [Mozilla doc](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/identity#getting_the_redirect_url). Note: The `/` at the end is required.
   
   For 2.x or upper:
   1. In _API & services_ open _Credentials_. Create a new one for _OAuth client ID_ of type _Desktop app_.

4. Create it and save Client ID and secret you get - this is what you need to put in the extension configuration.
   * For 1.0.x: you don't need the secret.
6. Last thing is to configure _Consent Screen_ with scopes. Create it, on first page fill required fields with what you want.
7. On the second step, click `Add or delete scope`, then fill `https://www.googleapis.com/auth/gmail.settings.basic` in the text area. This scope is required to access your signature in Gmail.
8. The app is just for you, so you don't need a verification or filling not required fields. If you are asked about the test users list, you can put all emails you will use in the extension, or enable it for everyone (with applicable restrictions for a test app).