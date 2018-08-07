# Installation Guide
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