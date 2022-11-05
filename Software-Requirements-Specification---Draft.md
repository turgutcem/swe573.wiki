# 1- Requirement Elicitation Questions

**Q0-** _A brief description of the project - what should the expected end product do?_  
 
The end product should satisfy 3 main goals :  
> 1. It should function as a **social media web site** where users can view and share **contents**, **interact** with other users through these contents , and **manage the interaction** by allowing/not allowing other users to reach their content . 
> 2. The **content** mentioned above is a form of information gathered from other social media sources in the form of URL , but exposed as our product's own format .  
> 3. The **content**s collected from other sources should be **grouped** in a meaningful,structured way, in order to help those who **search** for a particular **content**, or **recommend contents** for those who are **browsing**.

Briefly , our product is a social media website where users bring information , turn them into a content , tag them so they can be found ,share them and interact with other users within the scope of the contents.  

**Q1-** _What is the main goal you want to achieve with this product? Which problem(s) does this product will solve?_  

1. There is no platform where users can gather information from other resources , then group and share them . 
2. The information in social media has no steady-state; it flows and it can be difficult to find them . The product also serves as a database for them .  
3. The user assigned labels/tags/hashtags are all around the social media ; yet there isn't any composite platform where you can find them all together . Our product will help to solve this issue . 

**Q2-** _Who exactly will be the users of the product?_

College professors and graduate students are the priority , so our system will be designed according to their needs, but it is expected to have a certain flexibility to adapt new type of incoming users.  

**Q3-** _Do contents have topic constraints?_  

No, topics mentioned above are determined by users who label/tag them , so it can be anything , but for the sake of simplicity , our minimum viable product should contain at least 10 topics and each topic should contain 20-30 posts/contents related to them .  

**Q4-** _How users share their content in our platform?_  

They copy the URL and share it , but the content exposed in the platform is not a URL! Our platform should structure the information embedded in the URL and show it in our unique way.  

**Q5-** _How does posts/contents look like, how are they structured?_  

It contains the media , text , link embedded in the URL . Users can add their own comment and link it to this post . Users can tag/label them , and might also use whatever labeled to them in their own platform . These 3 are the main components of a post . Other users also can comment under the post , which is another component .  

**Q6-** _How should other users reach the content? Is every content reachable for all users?_  

No, not every content is reachable for users other than the publisher. Users who publish the content can manage the privacy settings of the content as follows : 

1. Do not show the content to anyone . (private)
2. Show only to the users I am related . (default)
3. Show everyone . (public) 

      
**Q7-** _What does related mean?_ 

It means that a user let other user to follow herself/himself. This action lets the follower to see and do comments on what was published. 

**Q8-** _So a user can either collect private content for themselves, or share them with their followers. What about search functionality? Does it bring the posts/labels/comments from the one's that we follow?_

Search functionality , as stated in the question , can be used to search anything in the website . The result set of search can contain:  

1. Posts/comments/labels that are published by the users that we follow and configured as default(described above).
2. Posts/comments/labels that are published by the users that we do not follow and configured as public(described above). 

Further functionality can be added later , such as , bring me the posts related to this from facebook , but this is not included in our minimum viable product .  

**Q9-** _How does search functionality work? What are the expected results from searching anything?_

You search a word , it brings the comments , labels and posts including this word . Labels, in this case, will serve as a semantical relation between what is searched and the content .    
 
**Q10-** _What about browse functionality?_ 

Users should be able to browse topics, in our case , labels , so she/he can dive into one and see what other users published , according to the rule of reachability described above . Our product should recommend topics and users according to the user's interest.   

**Q11-** _Will users be able to follow topics/labels/tags?_ 

Yes, they should be able to follow tags/topics so they can be informed and notified . 

**Q12-** _How will a user register to the system?_  

With an email and a password , and that's all . Whenever she/he needs , she/he should be able to reset password .  

**Q13-** _Will users be notified after interactions, such as follow and comments?_ 

Yes , they should be notified within the website and also an email must be sent to them .  

**Q14-** _Will there be any other kind of interactions between users?_ 

They should be able to give an upvote or a downvote to a post .  

# 2- Software Use Case Scenarios

## **Scenario 1:**  

Our user , a graduate student in software engineering department named Turgut , signs up and logs in to our website . He encounters with topics and users that he might want to follow . He follows the topic #MachineLearning. He sees many posts and discussions under these posts, and engage with these discussions by commenting to them . He finds out related Reddit posts . 

## **Scenario 2:**  

Turgut , again , was browsing in Reddit and find a useful post related to Deep Learning. He wants to share and discuss this with other users . He goes to our website , give the url , expose the related content , and put his own thoughts on top of the post . He labels the post with #MachineLearning and makes its accessibility as public so anyone who wants to discuss can join. 

## **Scenario 3:**  

Turgut , again and again, searched for NLP in the search bar so he can find out where other users used this word and/or is there such a topic/tag/label that he can find useful contents related to it.  

 
## **Scenario 4:**  

Turgut , unfortunately again , was bored and he was browsing through topic to topic which he found on his home page. The topics that are followed by his friends and users that follow the same topic with him are suggested to him too ; so he sends some follow requests to people and follow some topics that he finds interesting.   

# 3- Mockups 
### Signup Page
![image](https://user-images.githubusercontent.com/65088256/197796357-b92590b5-789c-4f9a-91bb-497c63e39920.png)

### Login Page
![image](https://user-images.githubusercontent.com/65088256/197798886-9b170f13-8264-4571-96df-ee3f872aa7ca.png)

### Timeline
![image](https://user-images.githubusercontent.com/65088256/198833126-707b3d70-d0b1-4660-86ac-ac0142a5d89c.png) 

### Esports is written to searchbar and searched-posts under esports topic and comments include esports with different topic are both shown.

![image](https://user-images.githubusercontent.com/65088256/198869470-e4e721c4-e96f-4580-9159-245541e18fe8.png)

### Notification is clicked on timeline.

![image](https://user-images.githubusercontent.com/65088256/198844356-2e0bd38e-4d68-4391-a9b5-6bcd7fb6f532.png)

### Topics page

![image](https://user-images.githubusercontent.com/65088256/198850760-98c28baa-e0e6-4b82-be0c-925b770c0938.png)

### Profile Page

![image](https://user-images.githubusercontent.com/65088256/198867008-1c0e7cf2-8292-47cd-b477-b66617c79dd0.png)

### Profile Page - Adding a post 

![image](https://user-images.githubusercontent.com/65088256/198867456-76dc3e01-4d23-4ab2-b65d-a26e20625e5d.png)






 









