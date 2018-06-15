## Developers guide for custom Authenticator
***

This page will highlight the steps to configure Identity server and other manual operations that should configure during the project implementation.

This document provides developer information on how to test out the custom authenticator.

Before you begin, download and run the [WSO2 Identity Server](https://wso2.com/identity-and-access-management). For more details on running the Identity Server, see [Running the product](https://docs.wso2.com/display/IS530/Running+the+Product).
 
1. As the initial step creates maven build project and write custom authenticator. 

2. For that, we have to register the component as an OSGi bundle. Please refer to pom.xml ().

3. And then after implementing the custom authenticator as a federated authenticator.

4. Build the project using maven (Click here to see the project).

5. Then copy the jar.file <jarname> inside <IS_HOME>/repository/components/dropins folder.

6. Restart the Identity Server.

**Configurations on WSO2 Identity Server.**
***

1. Login to the admin console.

2. Create a new Identity and service provider.

3. Under the federated authenticator select the file you added and configure as given in the figure.

![q1](https://user-images.githubusercontent.com/27561022/41450595-6eb6b6d4-7086-11e8-991a-77c9a7b906b0.png)

4.  Add click update and proceed to the next step.

5. Create a new service provider for the application.

6. In the service provider configuration under Inbound authentication configuration 

     *  Select OAuth /OpenId configuration and click there to configure Provide the callback URL and register it as an Oauth2 client app (Currently, I am using the WSO2 playground sample for testing purpose )

7. Under the local and outbound authentication configuration. Select Advance configuration radio button.

8. Under that add Authentication step configuration 

      * Add step 01 for the Local authenticator as totp. (Given in the figure) and add the authenticator.
      * Add step 02 for the federated authenticator as testIDP (Idp we created in the previous step).

![q2](https://user-images.githubusercontent.com/27561022/41450755-326f35a6-7087-11e8-8604-059da3c3d39c.png)

8. Click update. And create the service provider.
9. Then test the flow in debug mode.

