## Introduction
***
WSO2 Identity and Access Management Server is open source popular identity and access management server throughout the world, plus WSO2 Identity Server efficiently undertakes the complex task of identity management across enterprise applications, services, and APIs.

The project WSO2 Identity Server User store using Web Services to get claims was added to [Google Summer of Code 2018](https://summerofcode.withgoogle.com/) by the by [GFOSS - Open Technologies Alliance](https://gfoss.eu/home-posts/) in the context of.

In WSO2 Identity server, it will support to LDAP, AD and JDBC based user stores. And also it said that for WSO2 IS has the capability to plug custom user stores too. So you may all interest to know what is this  custom user store? So this custom user store the answer for your question. Simply It can be anything such as JDBC, NoSQL(Cassandra) or Legacy user store with different schema. If  you are willing to plug the custom user store to WSO2 IS the best way to implement the abstract method with is given by in AbstractUserStoreManager class. In most cases, Identity server provides LDAP based user stores with different schema. In some cases, your enterprise need a new user store then we can go with the default schema which is LDAP based user user store on the WSO2 Identity server. If your expecting to plug the user store with WSO2 IS you can try with SSO, XACML or using API’s. And also in most cases enterprise didn’t want to their user store for WSO2 Identity Server because they are already existing and homegrown system to manage user store. So mostly they are plugged in Identity server as read user store.

### What is about this project
***
**Problem Domain** :  [WSO2 Identity Server Userstore using Web Services to get claims](https://ellak.gr/wiki/index.php?title=Google_Summer_of_Code_2018_Accepted_projects#WSO2_Identity_Server_Userstore_using_Web_Services_to_get_claims)

**Proposed solution** : 
As the main idea  of this project. There are attributes in my primary userstore where they are unique keys on secondary userstore too. Then  you can obtained those unique  attributes from primary user store  and build  claims mapping on Identity server. After you authenticate from the primary userstore take the value of the claim matched for shared  attribute  and called to secondary user store using web service  and obtain relevant information.

**Rich picture to the problem** : 
![gsoc_rich_picture 2](https://user-images.githubusercontent.com/27561022/40477741-d1352bb6-5f64-11e8-8092-811cbd17a021.png)

### **Implementations**
***
* Implementation of custom user store
* Implementation of Web Service
* Implementation of claims and Test cases

### Timeline
***
* **March 27, 2018 - April 22, 2018**	
  - Proposal Reviewing Period
* **April 23, 2018**	
  - Student Projects Announced
* **April 23, 2018 - May 14, 2018**
  - Community Bonding Process
* **June 11 - 15, 2018**	
  - First Evaluations
* **July 9 - 13, 2018**	
  - Second Evaluations
* **August 6 - 14, 2018**	
  - Students Submit Code and Evaluations
* **August 22, 2018**	
  - Results Announced



