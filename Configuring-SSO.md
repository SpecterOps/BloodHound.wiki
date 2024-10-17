# SAML in BloodHound

BloodHound supports SAML 2.0 for Single Sign On to authenticate users to your local tenant environment. This walkthrough will be using [authentik](https://goauthentik.io/) as the chosen identity provider, as it is included in our `docker-compose.dev.yml` file to facilitate various authentication flows.

1. First, run `just bh-sso` in the terminal in order to spin up the authentik docker services

   ```
   just bh-sso
   ```
2. Go to `http://authentik.localhost/if/flow/initial-setup/` to register an admin email and password for your authentik server. If you're already registered, sign in as usual instead:

   <img src="https://github.com/user-attachments/assets/f641c3dc-b2b4-48c3-88cf-92ecaee140eb" width="700"/>
3. Afterwards, click "Admin interface" on the top right:

   <img src="https://github.com/user-attachments/assets/27c625d8-5a86-456a-8c72-7dfbb3d9a744" width="1200"/>

4. Then navigate to the left side bar menu under "Applications" and click "Providers". You will first create a provider object by clicking on either of the blue "Create" buttons:

   <img src="https://github.com/user-attachments/assets/9b00cc5f-44e2-4f95-b708-2294c52a7b66" width="1200"/>

5. Choose the "SAML Provider" option and click "Next". You should see these options below:

   <img src="https://github.com/user-attachments/assets/028bb335-d7b1-4f2f-b784-eef4fe8585ff" width="800"/>

6. Make sure to fill out/choose these parameters below (the rest can be left alone), and click "Finish":
   ```
   Name: authentik
   Authentication flow: default-authentication-flow (Welcome to authentik!)
   Authorization flow: default-provider-authorization-explicit-consent (Authorize Application)
   ACS URL: http://bloodhound.localhost/api/v2/login/saml/authentik/acs 
   Issuer: authentik
   Service Provider Binding: Post 
   Signing Certificate: authentik Self-signed Certificate
   ```

   <img src="https://github.com/user-attachments/assets/46ca81b5-42b4-4f1f-9ce4-c859451a0b5e" width="800"/>
   <img src="https://github.com/user-attachments/assets/28c3d3b4-7042-4442-b12e-405de0dc6108" width="800"/>
   <img src="https://github.com/user-attachments/assets/a9879f6c-e63e-42ac-8910-78f2c185d978" width="1200"/>

7. Next, you will proceed to create an Application. Navigate to the left side bar menu under "Applications" and click "Applications". Click on either of the blue "Create" buttons to get started. You should see these options below:

   <img src="https://github.com/user-attachments/assets/aab81cdb-bc6b-431c-a78c-7c00e0a95100" width="800"/>

8. Make sure to fill out/choose these parameters below (the rest can be left alone), and click "Create":
   ```
   Name: bhce
   Slug: bhce
   Provider: authentik 
   Launch URL: http://bloodhound.localhost/ui/login
   Check mark toggle to: Open in new tab
   ```

   <img src="https://github.com/user-attachments/assets/c1787186-07f0-46b3-ac94-f6ef03b8934b" width="800"/>

9. Now that both the Provider and Application are created, you'll need to download the "Metadata" and "signing certificate" in the "Related objects" section of the page below:

   <img src="https://github.com/user-attachments/assets/4e486ae2-f0ce-4576-bf32-84fa1981dc3c" width="1200"/>

10. Copy and paste the contents (WITHOUT the `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----`) from your "signing certificate" into the `"sp_cert"` field of your `build.config.json` file like below:

    Note: This command will strip the new lines and throw the contents of the file into your clipboard (it makes it a lot easier to paste everything all on one line)
    ```
    tr -d '\n' < /path/to/your/signing-certificate-pem-file | pbcopy
    ```

    <img src="https://github.com/user-attachments/assets/1f410ff2-0038-4bd4-8ed1-0e05dad24e64" width="800"/>

11. The contents of the `"sp_key"` field come from creating your own private key in the terminal. Use the command below to create it. Once finished, copy and paste like the above (WITH `-----BEGIN PRIVATE KEY-----` and `-----END PRIVATE KEY-----`)

    ```
    openssl genpkey -out private_key.pem -algorithm RSA -pkeyopt rsa_keygen_bits:2048
    ```

12. The last thing you need to do in authentik is create a new user (the one that will be logging into bhce via saml). Navigate to the left side bar menu under "Directory" and click "Users". Click on the blue "Create" button to get started. You should see these options below:

    <img src="https://github.com/user-attachments/assets/68446219-03cb-4091-ae0d-0c268a111f24" width="800"/>

13. Make sure to fill out/choose these parameters below (the rest can be left alone), and click "Create":

    ```
    Username: SomeUserName
    User type: Internal
    email: spam@example1.com
    ```
    <img src="https://github.com/user-attachments/assets/2b5c9f54-5153-4ff7-a26c-361d7216aa7b" width="800"/>

14. Afterwards, click on your newly created user and set the password:

    <img src="https://github.com/user-attachments/assets/d69a497d-8de1-44af-8708-5bf746cec0e5" width="800"/>

15. Now it's time to set up the SAML configuration on bhce. Click the gear icon on the top right of the page, and click "Administration". Then navigate to the left side menu under "Authentication" and click "SAML Configuration". Fill in the "SAML Provider Name" with "authentik" and choose the "Metadata" file you downloaded from authentik earlier and click "Submit":

    <img src="https://github.com/user-attachments/assets/5a895c5a-108f-4835-8c9d-81ac3f3531a7" width="1000"/>

    Notice that the ACS URL is the same as the ACS URL on authentik below:

    <img src="https://github.com/user-attachments/assets/dbc18d20-45f9-4f63-b244-5fd28aea9950" width="1000"/>
    <img src="https://github.com/user-attachments/assets/862aa9fd-dff5-45ce-83db-8d9af58c3ecb" width="1000"/>

16. Just as you created a new user within the authentik side, you must do the same on the bhce side. Navigate to the left side menu under "Users" and click "Manage Users". Make sure that the "Email Address" and "Principal Name" are the exact same ones you have in authentik. Then click "Save":

    Note: Make sure the admin and new user don't have the same email address
    <img src="https://github.com/user-attachments/assets/cb2f7c1b-5cc7-45cf-b820-c9aa52c3f2e6" width="1000"/>

17. Great! Now that everything is set on both ends, log out of bhce and try to login via sso. There should be a new button for it like below:

    <img src="https://github.com/user-attachments/assets/dcc223a7-d561-4974-b1c5-18dec1485496" width="850"/>

18. Then choose the newly created "authentik" SSO Provider and click "Continue":

    <img src="https://github.com/user-attachments/assets/cf90f02e-2f2c-4f86-b43c-927035fffb6d" width="850"/>

19. You should now be redirected to authentik, which will then ask for your consent on signing into bhce.

    <img src="https://github.com/user-attachments/assets/4697cef5-7df8-4ab9-b096-60f5680ff217" width="850"/>

20. And once you click "Continue", you will have successfully logged into bhce via SAML SSO!

# OIDC in Bloodhound
Coming soon!