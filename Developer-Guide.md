# Deployment details
***

### Authenticator configuration step by step
***

 **WSO2 Identity Server 5.4**

* Download and install Identity and Access Management server 5.4.1 Refer below link for further information.

Link : [https://wso2.com/identity-and-access-management/previous-releases](https://wso2.com/identity-and-access-management/previous-releases)
(Select version 5.4.1)

**Inbound Authenticator :**

Playground client app

* The playground app is used to test the working flow of the demo. To initiate client request and response to the end user.

* Follow this link to configure playground application with your existing operating system and deploy in tomcat server.

Link : [https://docs.wso2.com/display/IS540/Try+Implicit+Grant ](https://docs.wso2.com/display/IS540/Try+Implicit+Grant )

**Custom federated authenticator :**

* Download from the below link.
 Link : [https://github.com/eellak/gsoc2018-wso2/tree/master/components/org.wso2.carbon.identity.sample.custom.authenticator ](https://github.com/eellak/gsoc2018-wso2/tree/master/components/org.wso2.carbon.identity.sample.custom.authenticator )
* Build it using “mvn clean install” .
* Copy .jar file  and paste it  to repository/components/dropins in WSO2 Identity server and deploy it.
* Restart the server.

**Sample web application :**

* Download from the below link.
Link:[https://github.com/eellak/gsoc2018-wso2/tree/master/components/sample_web_application](https://github.com/eellak/gsoc2018-wso2/tree/master/components/sample_web_application) 
* Build it using “mvn clean install”.
* Copy the .war file and deploy it on tomcat server.

## Configuring WSO2 Identity server.

**1. Adding user and user profile**

* Refer below link to add user to Identity server.
Link : [https://docs.wso2.com/display/IS540/Configuring+Users](https://docs.wso2.com/display/IS540/Configuring+Users)
* After configuring user in identity server. Go to user profile and fill the relevant user information.

**2. Adding Special claim attribute to user profile.**

* In WSO2 management console go to claims and select list.
* Then select  “http://wso2.org/claims” and go to External User ID row and click edit option. (This can be any attributed but it should be configured in the custom authenticator.)
* Edit the that field as given below in image.

![image](https://user-images.githubusercontent.com/27561022/43774103-a7cef50e-9a65-11e8-9067-58157243cae8.png)

* This will field will add to our user profile after configuration is done.
* Complete the user profile and add save the user details.

**3. Configuring Identity provider**

* For configuring identity provider in identity server refer below link.
Link :[https://docs.wso2.com/display/IS540/Adding+and+Configuring+an+Identity+Provider](https://docs.wso2.com/display/IS540/Adding+and+Configuring+an+Identity+Provider) 

**Federated authentication.**
* Under federated authentication configure our sample authenticator as shown in the figure.

![image](https://user-images.githubusercontent.com/27561022/43774299-4374b2b4-9a66-11e8-8e4d-ed4f31bb9ac5.png)

**Claim configuration.**
* Under Basic claim configuration Define Custom Claim Dialect and in there add claim mappings and user ID claim uri as given in the figure. (This can be any  claim attribute

![image](https://user-images.githubusercontent.com/27561022/43774200-fe2f3698-9a65-11e8-99a1-734f6b0a285f.png)

* Finally save the Identity Provider.

**4. Configuring service provider.**
* For the configuring service provider in WSO2 identity server follow the below link.
	Link : [https://docs.wso2.com/display/IS540/Adding+and+Configuring+a+Service+Provider](https://docs.wso2.com/display/IS540/Adding+and+Configuring+a+Service+Provider) 

**Local and Outbound Authentication step configuration**
* In here select the Advanced configuration and authentication steps given below.
* Add first step as basic authenticator and second step  as the federated authenticator.
				
![image](https://user-images.githubusercontent.com/27561022/43774244-1ff1eda2-9a66-11e8-8858-90a137b77276.png)

		
(In the figure TEST means the IDP created in above step)
**Claim configuration**
* Configure the claims under local claim and add required claims and subject claim uri to the service provider as given below in figure.

![image](https://user-images.githubusercontent.com/27561022/43774137-c77dba0c-9a65-11e8-9227-dc7953611cf2.png)

**Inbound Authentication configuration**
* Configure Inbound Authentication under OAuth/OpenId connect configuration and obtain client ID as given in the figure.

![image](https://user-images.githubusercontent.com/27561022/43774354-6aec375e-9a66-11e8-9359-6da626e3396b.png)

![image](https://user-images.githubusercontent.com/27561022/43774369-75429c98-9a66-11e8-9761-0081866d4b7c.png)

* Finally save the service provider.

**Use [https://jwt.io/](https://jwt.io/) for token decoding and read embedded values in id token.**

***

### Web service configuration
***


* Web service configurations are done in Identity Provider which is created on WSO2 Management console. We can configure token endpoint, UserInfo endpoint, Username and password used to secure the web app. 
## 
![image](https://user-images.githubusercontent.com/27561022/43774299-4374b2b4-9a66-11e8-8e4d-ed4f31bb9ac5.png)

