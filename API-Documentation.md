# Guides
## Creating a new user
Creating a new user account is similar to creating any other resource (a POST request to the relevant URL) with one exception. You must also provide a valid reCAPTCHA response token, this stops people from being able to create spam accounts. This is done in the following way:

### Step 1 - Get the reCAPTCHA Site Key
The reCAPTCHA site key can be retrieved by sending a GET request to the /captcha-challenge endpoint.

**Example**
```
Request:
GET /captcha-challenge

Response:
"xxx-xxx-xxx-xxx"
```

### Step 2 - Get a reCAPTCHA response token
Using one of the methods documented here: https://developers.google.com/recaptcha/intro - use the site key to get a valid reCAPTCHA response token.

*Note: The site key used in development is a special testing key that will accept any response token*

### Step 3 - Create the user account
The final step is to send a POST request to the /users/ endpoint with a JSON body describing the desired user details.

**Example**
```
Request:
POST /users/
{
  "captcha_token": "XXX", // The reCAPTCHA response
  "username": "myuser",
  "display_name": "Mr. User", // Optional
  "password": "mypassword"
}

Response:
{
 "_link": "http://example.com/users/myuser/",
  "username": "myuser",
  "display_name": "Mr. User"
}
```