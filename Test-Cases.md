# Test Cases #
These are the test cases corresponding to the use cases in the Use Cases page. Each test case number shows the use case number it belongs to.

---


### Test Case 1###

**Title:** Search a Topic

**Description:** Guest or registered user attempts to search for a case.

**Related Requirement:** Requirement 1.1.6.1.1

**Precondition(s):**
  * User is viewing the page and able to see the search bar.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | Find search bar in application home page. |  |  |  |  |  |
| 2 | Type keyword | keyword="lufer" | Autocomplete offers "Declining Lufer Population" and "A Seasonal Cook in Turkey: Bluefish/Lufer" |  |  |  |
| 3 | Choose "Declining lufer population from autocomplete and search for it |  | Loads search results screen |  |  |  |
| 4 | View search results |  | Search results are displayed |  |  |  |

**Postconditions:**
  * User sees a contribution that matches the given searching query.

---

### Test Case 2###

**Title:** Getting Recommendations

**Description:** User gets recommendation from the system in order to find his preferred topics more easily.

**Related Requirement:** Requirement 1.1.7.3.1

**Precondition(s):**
  * User should have set topic preferences or should have viewed at least 5 different topics.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User goes to main page. | URL | Main page is shown & Right side of page shows the recommendations about the user's search history and cases which was visited by him/her. |  |  |  |

**Postconditions:**
  * Topics from recommendation part which the user is interested in will affect later reccomendations.

---

### Test Case 3###

**Title:** Topic Creation

**Description:** Create a topic to share information and create awareness about the created topic.

**Requirement:** Requirement 1.1.1.1

**Precondition(s):**
  * User must be logged in to the system.
  * User must have teacher privilege.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | Registered user (teacher) finds “topic creation page” in the application home screen.  | URL | The page of the event shows up. |  |  |  |
| 2 | Creates topic | "header = ‘Declining lufer population' description = 'Why is the lufer population declining in our area and what are the consequences for us' tag=’lufer' content=’ Increased human demand for fish and subsidies for fishing fleets have resulted in too many boats chasing too few fish. Two-thirds of the world's fish stocks are either fished at their limit or over fished. Balıkesir Water Production Header Işık estimated that 70 percent of the lufer population is fully used, overused or in crisis.’" | Registered user (teacher) prepares his/her topic and filled form is displayed |  |  |  |
| 3 | Registered user (teacher) clicks the “create topic” button. | Submit button | The topic is published. |  |  |  |

**Postconditions:**
  * The topic will be visible by everyone using the system.
  * The system will relate similar topics to this topic by according to semantic tagging algorithm.

---

### Test Case 4###

**Title:** Edit own post

**Description:** To improve the content of a topic/comment

**Related Requirement:** Requirement 1.1.1.10

**Precondition(s):**
  * User must be logged in.
  * User should be in the page where he/she created the topic/comment.
  * Created post must belong to the user.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User clicks the edit post button at the bottom of his/her post.  | URL | The system goes to the page where user can edit his/her post. |  |  |  |
| 2 | User edits/deletes the content he/she shared including all written information and media content. | "header = ‘Declining lufer population' description = 'Why is the lufer population declining in our area?’ tag=’lufer' content=’ Increased human demand for fish and subsidies for fishing fleets have resulted in too many boats chasing too few fish. Two-thirds of the world's fish stocks are either fished at their limit or over fished. Balıkesir Water Production Header Işık estimated that 70 percent of the lufer population is fully used, overused or in crisis.’" | Registered user (teacher) edits his/her topic. |  |  |  |
| 3 | Clicks Save button. | Save button | Saves the changes and edited topic is published. |  |  |  |

**Postconditions:**
  * The content in the previous topic/comment will be replaced by the new content.

---

### Test Case 5###

**Title:** Delete own post

**Description:** To delete a post the user doesn’t want to showcase anymore.

**Related Requirement:** Requirement 1.1.1.11

**Precondition(s):**
  * User must be logged in.
  * User should be in the page where he/she created the topic/comment.
  * Created post must belong to the user.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | Registered User (teacher) finds the delete button at the bottom of his/her post.  | URL | The system opens a mesage box which asks the user if he/she really wants to delete for confirmation. |  |  |  |
| 2 | “Yes” button is clicked | Yes button | In case of Yes, the system deletes the post. |  |  |  |

**Postconditions:**
  * The post will be deleted forever and no user will have access to it.
  * The post will be removed from the posts lists of the user who created it.

---

### Test Case 6###

**Title:** Post Removal  
**Description:** Removing a post from the system if it has non-related, malicious or bad content.  
**Related requirement:**  
**Precondition(s):**  
  * The post must be reported by at least one user.
  * Moderator should check the post and only if he/she finds it inappropriate, then the post may be deleted.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | Moderator clicks the delete button at the bottom of the post.| Delete Button | A confirmation box appears. | N/A | N/A | N/A |
| 2 | The system asks if he/she really wants to delete for confirmation. | Confirmation Button | Post is deleted. | N/A | N/A | N/A |

**Postconditions:**
 * The post will be deleted forever and no user will have access to it.
 * The post will be removed from the posts lists of the user who created it.

---


### Test Case 7###

**Title:** Teaching  Collaboration  
**Description:** Multiple teachers can collaborate on the same topic.  
**Related requirement:**  1.1.1.2   
**Precondition(s):** 
  * User must be a teacher.  
  * Inviting teacher should be following the invited teacher.


**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | Upon topic creation, hosting teacher must press invite collaborators button.	| invite collaborators button | Button is pressed  and new page opens.| N/A | N/A | N/A |
| 2 | Hosting teacher choose collaborators and press the send button.|Send Button | Button is pressed  and request is sended to collaborators.| N/A | N/A | N/A |
 

**Postconditions:**
 * Collaborators will get message about request

---


### Test Case 8###

**Title:** View a post  
**Description:** Viewing a post  
**Related requirement:** 1.1.1.9   
**Precondition(s):** 
  * None

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User will search for a topic according to Search use case.	|  | User will view  all the content of the topic | N/A | N/A | N/A |


**Postconditions:**
 * none

---


### Test Case 9###

**Title:** Tagging  
**Description:** Adding or removing tags from a topic.  
**Related requirement:**  1.1.1.1   
**Precondition(s):** 
  * User must be logged in
  * User must have edit access on the related topic
  * User must be on the edit page of the topic 


**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User will click edit tags button in the Edit page.|Edit Tag button  | User goes to edit tags section.| N/A | N/A | N/A |
| 2 | User clicks new tag and adds a tag or clicks remove tag and removes a selected tag.	|New Tag and remove Tag button  | User goes to related page.| N/A | N/A | N/A |
| 3 |Adding or removing a tag and press conclude button.	|Conclude Button |If a tag is added ,the system will try to match the given tags with the tags in the database. If some tags differ, the system will create new tags.| N/A | N/A | N/A |



**Postconditions:**
 * The tag will be added to the post or remove from the post.

---

### Test Case 10###

**Title:** Report Post  
**Description:** Reporting posts that contain bad content.  
**Related requirement:**   
**Precondition(s):** 
  * User must be logged in

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User clicks the report button at the bottom of the post he/she wants to report.	|Report Button| A new report box appears.| N/A | N/A | N/A |
| 2 | Users selects the report reason from the dropdown list and User clicks report button on the report box.	|Dropdown list ,report button  | Report is filed and sent for moderators to view.| N/A | N/A | N/A |

**Postconditions:**
 * Reported user will not get notified about the report unless moderator finds the post inappropriate and contacts with the user directly.

---


### Test Case 11 ###

**Test Title:** Rating a user

**Description:** Rating another user

**Related Requirement:** Requirement 1.1.7.1

**Precondition(s):**
  * User has logged in to his account.
  * User is on the page of the user who he/she is going to rate.
  * User has an average user rating of 3.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User rates other user by selecting from 1 to 5 and writing the reason behin his/hers rating.  |  | Rated user's new rating is updated based on the entered rating by the rater user. |  |  |   |


**Postconditions:**
  * Rated user's new rating will be calculated based on the entered rating by the
rater user.

### Test Case 12 ###

---  

**Title:** Rating a post

**Description:** Rating other users posts

**Related Requirement:** Requirement 1.1.7.2

**Precondition(s):**
  * User must be logged in.
  * User must be on the page that related what he or she wants rate.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User votes the post  | Up arrow button or down arrow button  | Rating of the contribution is incremented or decremented by 1 |  |  |   |


**Postconditions:**
  * Rated post's new rating will be calculated based on the new up vote/down vote.

---  

### Test Case 13 ###

**Title:** Sharing media contents

**Description:** Share images, videos and other media content to enrich the informativeness of a post

**Related Requirement:** Requirement 1.1.1.7

**Precondition(s):**
  * User must be logged in
  * The post must belong to the user

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User goes to the page where his/her topic/comment is  | URL  |Page of the users topic/comment |  |  |   |
| 2 | User goes to the edit page of his/hers topic/comment  | Edit button  | Edit page is open |  |  |   |
| 3 | User adds the media he/she wants | Add button  | Media content is added to edit page |  |  |   |
| 4 | User saves the changes he/she made. | Save button  |Edit page replaces original page |  |  |   |


**Postconditions:**
  * Media is added to the post and can be seen by everyone using the system.

---  

### Test Case 14 ###

**Title:** Adding a comment

**Description:** Adding a comment to a topic or comment

**Related Requirement:** Requirement 1.1.8

**Precondition(s):**
  * User must be logged in

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User goes to the page where the topic/comment he/she wants to comment on | URL  | Page of the topic/comment |  |  |   |
| 2 | User clicks the reply button.  | Reply button  | A text box appears |  |  |   |
| 3 | User writes the comment | Some text  |  |  |  |   |
| 4 | User saves the comment he/she made. | Save button  | Comment is saved |  |  |   |


**Postconditions:**
  * The comment will be visible by everyone using the system.
  * The comment will be saved to contributions page of the commenting user.

---  

### Test Case 15 ###

**Title:** Messaging

**Description:** Making communication between the users of the system easier

**Related Requirement:** Requirement 1.1.3.3

**Precondition(s):**
  * User must be logged in
  * Users should be following each other in order to message

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User goes to the messaging tab of the website. | Message button  |  |  |  |   |
| 2 | The user selects who he/she wants to message with.  |   | Message recipient selected and a new text box appears |  |  |   |
| 3 | User writes his message and sends it. | Some text and Send Button  | Message is sent |  |  |   |
One of the users clicks to the messaging tab of the website.


**Postconditions:**
  * None

---  

### Test Case 16###

**Title:** Test Preparation

**Description:**  Preparing of a test which will be solved by the students to test their knowledge in the topic

**Related Requirement:** 1.1.2.3

**Precondition(s):**

  * User must be logged in
  * User must have at least one topic which he/she can prepare a test for.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User clicks prepare a test button in his/her topic’s page. | 'Prepare a test' button  | A new test preparation page comes. | N/A | N/A | N/A |
| 2 | User can click add question to add new questions. | 'Add questions' button | 5 options appear for each question and 2 of them are expected to be specified by the user | N/A | N/A | Unspecified options will not be shown to the student. |
| 3 | User can add media content to his questions. | 'Add file' button | N/A | N/A | N/A | N/A |
| 4 | User can remove question. | 'Remove question' button | N/A | N/A | N/A | N/A |
| 5 | User creates test. | 'Create test' button | N/A | N/A | N/A | N/A |



**Postconditions:**

* Created tests will be visible to everybody.
* Created tests will be shown under tests tab of the topic.

---  

### Test Case 17###

**Title:** Solving a Test

**Description:** Solving a test in order to assess the knowledge in the topic.

**Related Requirement:** 1.1.2.3

**Precondition(s):**

  * User must be logged in.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User either solves a test prepared by a teacher about a specific topic or asks the system for a test according to 'Getting Automatic Test' use case | N/A | N/A | N/A | N/A | N/A |
| 2 | User chooses the options by clicking on checkboxes. | Option checkboxes | N/A | N/A | N/A | N/A |
| 3 | After test is completed, user submits the test. | 'Submit' button | number of correct and wrong answers, each question with its correct answer and student's answer | N/A | N/A | N/A |

**Postcondition:**

* Student's performance statistics will be updated with the results taken from the test.

---  

### Test Case 18###

**Title:** Getting Automatic Test from System

**Description:** Getting automatic test for self-assessment.

**Related Requirement:** 1.1.2.3

**Precondition(s):**

  * User must be logged in.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User takes self test in his/her profile page. | 'Self test' button | A pop-up screen appears asking for topics. | N/A | N/A | N/A |
| 2 | User chooses the options by clicking on checkboxes. | Option checkboxes | N/A | N/A | N/A | If user does not select any topic, the system generates a test according to user's past activity. |
| 3 | After user clicks generate test in this pop-up screen, he/she is directed a test page. | 'Generate test' button | N/A | N/A | N/A | The rest is as 'Solving a Test' use case. |

**Postcondition:**

* After completion, according to the correct answer percentages with respect to topics, the system will use the algorithms for generating automatic tests.

---  

### Test Case 19###

**Title:** Following

**Description:** Following topics and users to get notifications about them and see what is going on.

**Related Requirements:** 1.1.3.1, 1.1.3.2

**Precondition(s):**

  * User must be logged in.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User goes to a topic’s page or user’s page. | N/A | N/A | N/A | N/A | N/A |
| 2 | User follows a topic or a user | 'Follow' button | N/A | N/A | N/A | N/A |

**Postconditions:**

*  Followed users will be added to the following list of the following user.
*  Followed users will get notifications according to his/her notification preferences.

---  

### Test Case 20###

**Title:** Registration

**Description:** Signing up to the system.

**Related Requirements:** 1.1.5.3, 1.1.5.4

**Precondition(s):**

  * User must give an e-mail address and password.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User wants to sign up. | 'Sign up' button | User will be directed to sign up page. | N/A | N/A | N/A |
| 2 | User will enter his/her e-mail address, password, desired username. | N/A | N/A | N/A | N/A | Given e-mail must not be in the account database. Given password must be at least 5 characters, at most 20 characters. |
| 3 | If the user wants to immediately become a teacher, he/she will have the option to choose so. | N/A | N/A | N/A | N/A | If the user chooses to become a teacher, he/she will have a 5 post trial time. If his/her posts are received with downvotes, teacher privilege will be taken away from the user. |
| 4 | User signs up. | 'Sign up' button | An activation e-mail will be sent to the given e-mail address. | N/A | N/A | N/A |
| 5 | User activates the account. | Activation link | N/A | N/A | N/A | N/A |


**Postconditions:**

* An account will be created for the user with the information provided by the user.

---  

  
### Test Case 26###

**Title:** View Contribution History

**Description:** Registered user(Student, teacher) views his/her previous contributions in order to find them easily.

**Related Requirement(s):** 1.1.1.6, 1.1.4.1 and 1.1.6.2.1

**Preconditions:**

* User must be logged in 

**Steps:**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User enters to profile page| N/A | Previous 5 contribution are listed in profile page | N/A | PASS | N/A |
| 2 | User clicks view all button | N/A | All the contributions he/she made are shown | N/A | PASS | N/A |

**Postconditions:**

* User sees a contribution that matches the given searching query.

---

### Test Case 27###

**Title:** Getting Notification

**Description:** Registered user is notified about followed topics, users, replies, etc.

**Related Requirements:** 1.1.1.8, 1.1.4.5.1, 1.1.4.6 and 2.1.2

**Preconditions:**

* Notifications are on for the user.
* User follows teacher @joshiGuy who adds a new topic 

**Steps:**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 |@joshiGuy adds a new topic|topic_title="Drastic change in Lufer Population in Bosphorus."||||
| 2 | Test notification is sent to the user |message="A new topic has been added by @joshiguy. Check it out!"|| PASS ||

**Postconditions:**

* None

---
### Test Case 28###

**Title:** Change Language

**Description:** The user changes the language of the system in order to understand what is going on.

**Related Requirement: 1.2.1.1

**Preconditions:**

**Steps:**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 |In any page of the system, the user selects one of the language flags | Turkish is selected | The page is shown in Turkish | | PASS | language Preference is stored |
	
**Postconditions:**
* The language of the website will be changed.

**Constraints:**
* Only English and Turkish languages will be supported.

Comments:
* The system should remember the language preference registered user. (Store only the ones that change the default language)

---

### Test Case 29 ###

**Title:** Save Content to Mobile App

**Description:** Saving documents and media content to mobile app for offline
usage.

**Related requirement:** Requirement 2.1.3

**Precondition(s):**
  * User must be logged in
  * User must be in the mobile platform.

**Steps**

| **Step**   | **Test Steps**                                                 | **Test Data**                                        | **Expected Result**                                                                                                         | **Actual Result**   | **Status (Pass/Fail)**   | **Notes**                                                             |
| :--------- | :---------------                                               | :--------------                                      | :--------------------                                                                                                       | :------------------ | :----------------------- | :----------                                                           |
| 1          | User goes to the page of the topic he/she wants to download.   | URL of a topic page with documents and media content | Topic page with all relevant information, documents, media contents                                                         |                     |                          |                                                                       |
| 2          | User clicks the **make available offline** button.             | **make available offline** button                    | All the data consisting the topic page (html files, documents, media contents, etc.) must be saved to the user's mobile app |                     |                          | All the stored data must be encrypted by AES-256 encryption algorithm |
| 3          | User goes offline.                                             | None                                                 | All the saved data should persist on user's mobile app                                                                      |                     |                          |                                                                       |
| 4          | User views the page of the topic he/she previously downloaded. | URL of the same page used in this test case          | User should be able to access all the data consisting the topic page                                                        |                     |                          |                                                                       |


**Postconditions:**
  * The topic and all its media must be stored in user's mobile device.

---

### Test Case 30 ###

**Title:** Setting Topic Preferences

**Description:** Choosing topics that the user is more interested in to get more related recommendations.

**Related requirement:** Requirement 1.1.2.1

**Precondition(s):**
  * User must be logged in

**Steps**

| **Step**   | **Test Steps**                                                                                        | **Test Data**                                                   | **Expected Result**                                                                                                                                  | **Actual Result**   | **Status (Pass/Fail)**   | **Notes**   |
| :--------- | :---------------                                                                                      | :--------------                                                 | :--------------------                                                                                                                                | :------------------ | :----------------------- | :---------- |
| 1          | User goes to **edit profile** page and clicks **set topic preferences**.                              | **set topic preferences** button                                | User must see topic preferences edit page                                                                                                            |                     |                          |             |
| 2          | User searches for the topics he/she wants to add to his/her preferences and clicks **add** button.    | **add** button, "pyhsics", "python", "bosphorus"                | "pyhsics", "python", "bosphorus" topics must be added to user's topic preferences temporarily.                                                       |                     |                          |             |
| 3          | User removes the topics he/she wants to remove from his/her preferences and clicks **remove** button. | **remove** button, "weather", "chemistry", "photography"        | "weather", "chemistry", "photography" topics must be removed from user's topic Preferences temporarily.                                              |                     |                          |             |
| 4          | User clicks **save changes** button.                                                                  | **save changes** button                                         | All the temporary topic preference changes must be saved.                                                                                            |                     |                          |             |
| 5          | User goes to his/her profile page.                                                                    | Profile page of the user showing the current topic preferences. | "pyhsics", "python", "bosphorus" topics must be in topic preferences. "weather", "chemistry", "photography" topics must not be in topic preferences. |                     |                          |             |


**Postconditions:**
  * User's topic preferences must be updated according to the given input.

---


  