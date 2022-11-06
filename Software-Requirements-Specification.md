# 1-Introduction

## 1.1-Purpose 

The purpose of this document is to present a detailed description of the Information-Gatherer social media web application , as part of SWE573 coursework . It will describe the purpose and characteristics of the system, what it does, the limitations under which it must function, and how the system will respond to outside stimuli.  

## 1.2-Scope of the Project 

This software is a social media website for university professors and graduate students in which they can collect,share and search for the information. More specifically , this software should satisfy 3 main goals : 
> 1. It should function as a **social media web site** where users can view and share **contents**, **interact** with other users through these contents , and **manage the interaction** by allowing/not allowing other users to reach their content . 
> 2. The **content** mentioned above is a form of information gathered from other social media sources in the form of URL , but exposed as our product's own format .  
> 3. The **content**s collected from other sources should be **grouped** in a meaningful,structured way, in order to help those who **search** for a particular **content**, or **recommend contents** for those who are **browsing**. 


Briefly , our product is a social media website where users bring information , turn them into a content , tag them so they can be found ,share them and interact with other users within the scope of the contents. 

Our stakeholders want this software to solve the problems ordered below: 
> 1. There is no platform where users can gather information from other resources , then group and share them .
> 2. The information in social media has no steady-state; it flows and it can be difficult to find them . The product also serves as a database for them .
> 3. The user assigned labels/tags/hashtags are all around the social media ; yet there isn't any composite platform where you can find them all together . Our product will help to solve this issue .   

## 1.3-Glossary  

The terms that has meaning related to this product's context are ordered below with definitions:

| **Term** | **Definition** |
| ------------- | ------------- | 
| User| Those who registers to and uses our social media application. | 
| GİBİ| The content shared by users called gibi , an acronym for "**g**ood **i**dea **b**ad **i**dea" or "**g**athered **i**nformation **b**y **i**nformant"  . Choice of explanation for acronmy's meaning is a matter of taste, which we leave to our stakeholder.|
| Topic| Each GİBİ is labeled with a topic related to it's content. | 
|Timeline|It is the home page where information flows.|
| Notification| Important messages that are delivered to user by our software. |  


# 2- Software Requirements

## 2.1- Functional Requirements 

### 2.1.1- Registration and Login
* The system shall allow newcomer to register with email and password.
* The system shall send a verification email to newcoming user.
* The system shall allow user to login with email and password.
* The system shall send an email whenever user forgets his/her password, so user can renew his/her password.

### 2.1.2- User and Profile Functionality
* The system shall allow each user to have it's own profile page.
* The system shall allow users to modify their own credentials.
* The system shall allow users to send a follow request to other users in order to interact.
* The system shall allow users to respond a follow request with 2 options:
 > 1. Accept and follow back
 > 2. Decline
* The system shall allow users to share content - which we call **GİBİ** and describe it's nature in the next part.
* The system shall **notify** users with **notifications** when one of the following happened:
 > 1.Another user send a follow request 
 > 2.Another user comments on his/her **GİBİ**

### 2.1.3- Content Functionality : **GİBİ**
* **GİBİ** is the tweet of twitter , post of facebook etc. It is what is shared . 
* The system shall allow users to share **GİBİ**. Each **GİBİ** constitues of 5 parts : 
> 1. **URL** part is where the resource of information is shown.
> 2. **Comment** part is where user shares his/her own views about the information.
> 3. **Visibility Configuration** part is where user configures who can view his/her posts.Three options are available:
>> 3.1. **Public** means GİBİs can be seen by anyone.  
>> 3.2. **Default** means GİBİs can be seen only by followers.  
>> 3.3. **Private** means GİBİs can not be seen other than user him/herself.
> 4. **Preview** part is the exposed information once it is shared by user.
> 5. **Topic** part what this **GİBİ** is about and where it will be grouped under. 
* **GİBİ**s will be shown both on timeline , on profile page and on topic pages based on user defined visibility configuration.
* The system shall allow related users(those who) to comment on **GİBİ**s.
* The system shall group **GİBİ**s with the same topics under topic pages.
* The system shall let related users upvote or downvote a **GİBİ**.

### 2.1.4- Search Functionality
* The system shall allow users to search for other users , topics and posts that are visible to them.
* The system shall allow users to specify what exactly they search with user search , topic search and **GİBİ** search options.
* The system shall allow users to do generic search without specifying the type(user,topic etc) they are searching.
* The system shall allow users to specify date interval if they are searching for **GİBİ**s. 

### 2.1.5- Recommendation and Browse Functionality
* The system shall suggest users to follow.
* The system shall suggest topics to follow.
* The recommendations mentioned above should be shown on timeline.
* Users shall be able to browse topic to topic , user to user that are shown on timeline. 

### 2.1.6- Admin Functionality
* The system shall allow admin to add and delete users.
* The system shall allow admin to view all **GİBİ**s.
* The system shall allow admin to relate one topic to another in order to improve search and browsing experience.

## 2.2- Non-functional Requirements 
### 2.2.1- System Requirements
* The system shall be a web application.
* The system shall use PostgreSQL as database.
* The system shall be developped with Java 8 and Spring Framework.
* The system shall be deployed on AWS.
### 2.2.2- Performance
* The system shall support upto 500 users per hour and must provide 6 second or less response time.
### 2.2.3- Security
* The system shall be secured from malicious attacks such as CSRF,CORS.
* The system shall encrypt passwords in database.








  






