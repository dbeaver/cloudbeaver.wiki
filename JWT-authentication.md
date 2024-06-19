<!-- META products: [EE, AWS, TE] -->
**Note**: This feature is available in [Enterprise](CloudBeaver-EE-Overview), [AWS](AWS-Overview), [Team](Getting-started-with-Team-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [JWT Token configuration](#jwt-token-configuration)
    - [Enabling JWT Token authentication](#enabling-jwt-token-authentication)
    - [Configuring identity provider](#configuring-identity-provider)
    - [Testing JWTToken authentication](#testing-jwttoken-authentication)
    - [instruction on what parameters to record in fields in case of encoded token](#instruction-on-what-parameters-to-record-in-fields-in-case-of-encoded-token)
<!-- END doctoc -->

# JWT Token configuration
### Enabling JWT Token authentication

Go to the Administration menu and enable **JWT Token** in the Server configuration tab.
![image](https://github.com/dbeaver/cloudbeaver/assets/142215442/2b5118a2-bff9-4389-adb6-a3eadc8d6a71)

### Configuring identity provider

1. Create your jwt token necessarily with a valid and secure secret (big enough)

You can use our template for the payload:
`{"email": "example@emal.com", "firstName": "Test", "lastName": "User"}`

In this template you can change/add the attributes as you want, but you will need to set them in point 2

2. Go to the Identity Providers tab and create a new configuration using the JWT Token details.

<img width="981" alt="Screenshot 2024-02-20 at 12 53 10 PM" src="https://github.com/dbeaver/cloudbeaver/assets/142215442/f3f88de5-4ac1-40e7-8b83-ffc85e8bfc63">

* **Cookie name** - is the name of the cookie that you will pass to your browser
* **Email attribute** - is the name of the email attribute in your jwtToken, 'email' by default
* **Team attribute** - is the name of the team attribute in your jwtToken, 'team' by default
* **First name attribute** - is the name of the first name attribute in your jwtToken, 'firstName' by default
* **Last name attribute** - is the name of the last name attribute in your jwtToken, 'lastName' by default
* **Public key** - must be specified if you have encrypted your jwt token (carefully it is not a Secret key).
* **Secret key** - parameter, specified when creating a jwt token, must be large enough and secure, otherwise it will be considered invalid (256 bit), e.g. on jwt.io:

![image](https://github.com/dbeaver/cloudbeaver/assets/142215442/35ee540d-f8f7-4c8e-ba01-8baddde883a1)

### Testing JWTToken authentication

In order to test your authentication, you'll need to:
1. Create a jwt token on jwt.io or any other method
> Encrypt it if you need to do so
### instruction on what parameters to record in fields in case of encoded token
* 1.1. Private Key - in the case of encryption we write in the Secret key
  The private key must 

  begin with -----BEGIN PRIVATE KEY-----

  end -----END PRIVATE KEY-----

  you can insert the key with or without these captions.

* 1.2. Public Key - in the case of coding, we write in the Public key

  The public key must 

  begin with -----BEGIN PUBLIC KEY-----

  end -----END PUBLIC KEY-----

  you can insert the key with or without these captions.

> You only need to specify the keys when encrypting 


2. Insert your jwtToken into your browser cookie, for example for google chrome:

2.1. Press F12 on Windows or CTRL + SHIFT + C on Linux, also you can right click on the page and click inspect
2.2. Choose **Application** -> **Cookies** on your website

![Untitled](https://github.com/dbeaver/cloudbeaver/assets/142215442/a8a325de-cf4b-4d44-a98f-9164b70049ad)
2.3. Add your cookie with your cookie name 

![image](https://github.com/dbeaver/cloudbeaver/assets/142215442/d3d30409-6677-4803-ad78-eef8d5d72b47)

2.4. Insert your cookie name as name, and your jwt token as value, example:

![image](https://github.com/dbeaver/cloudbeaver/assets/142215442/6bd3b912-56b7-44b2-a70b-ba5449ee7172)

3. Refresh your page

![image](https://github.com/dbeaver/cloudbeaver/assets/142215442/82ecc621-18b4-498d-9b18-e342ff678084)


***
If you initially go in with a customized JWT and passed the jwt Token via cookie, you don't need to refresh the page, it will already use it, in my example setting up a manual jwt Token substitution