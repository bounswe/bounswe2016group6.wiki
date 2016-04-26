# Test Cases #
These are the test cases corresponding to the use cases in the Use Cases page. Each test case number shows the use case number it belongs to.

---


### Test Case 1###

**Title:** Search a Topic

**Related Requirement(s):** Guest or registered user attempts to search for a case.

**Precondition(s):**
  * User is viewing the page and able to see the search bar.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | Search for the topic “Declining lufer population”  | Search="Declining lufer population" | System gives most related topics (or users) as a list.(Most related topic at the top) | N/A | N/A | N/A |
| 2 | User clicks the top topic |  | System should directs user to a graph page which contains a graph with clicked topic at the centre. | N/A | N/A | N/A |
| 3 | User clicks the centre node which is searched topic. |  | Posts in this topic is displayed. Posts are listed in descending order by their ratings. | N/A | N/A | N/A |

**Postconditions:**
  * User sees a contribution that matches the given searching query.

---

### Test Case 2###

**Title:** Getting Recommendations

**Related Requirement(s):** User gets recommendation from the system in order to find his preferred topics more easily.

**Precondition(s):**
  * User should have set topic preferences or should have viewed at least 5 different topics.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User goes to main page. | URL | Main page is shown & Right side of page shows the recommendations about the user's search history and cases which was visited by him/her. | N/A | N/A | N/A |

**Postconditions:**
  * Topics from recommendation part which the user is interested in will affect later reccomendations.

---

### Test Case 3###

**Title:** Topic Creation

**Related Requirement(s):** Create a topic to share information and create awareness about the created topic.

**Precondition(s):**
  * User must be logged in to the system.
  * User must have teacher privilege.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | Registered user (teacher) goes to “topic creation page”.  | URL | The page of the event shows up. | The event page is showed | N/A | N/A |
| 2 | Creates topic | "header = ‘Declining lufer population' description = 'Why is the lufer population declining in our area and what are the consequences for us' tag=’lufer' content=’ Increased human demand for fish and subsidies for fishing fleets have resulted in too many boats chasing too few fish. Two-thirds of the world's fish stocks are either fished at their limit or over fished. Balıkesir Water Production Header Işık estimated that 70 percent of the lufer population is fully used, overused or in crisis.’" | Registered user (teacher) prepares his/her topic. | Filled form is displayed | N/A | N/A |
| 3 | Registered user (teacher)clicks the “create topic” button. | Submit button | The topic is published. | Topic is added and showed under of the event. | N/A | N/A |

**Postconditions:**
  * The topic will be visible by everyone using the system.
  * The system will relate similar topics to this topic by according to semantic tagging algorithm.

---

### Test Case 4###

**Title:** Edit own post

**Related Requirement(s):** To improve the content of a topic/comment

**Precondition(s):**
  * User must be logged in.
  * User should be in the page where he/she created the topic/comment.
  * Created post must belong to the user.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User clicks the edit post button at the bottom of his/her post.  | URL | The system goes to the page where user can edit his/her post. | N/A | N/A | N/A |
| 2 | User edits/deletes the content he/she shared including all written information and media content. | "header = ‘Declining lufer population' description = 'Why is the lufer population declining in our area?’ tag=’lufer' content=’ Increased human demand for fish and subsidies for fishing fleets have resulted in too many boats chasing too few fish. Two-thirds of the world's fish stocks are either fished at their limit or over fished. Balıkesir Water Production Header Işık estimated that 70 percent of the lufer population is fully used, overused or in crisis.’" | Registered user (teacher) edits his/her topic. | N/A | N/A | N/A |
| 3 | Clicks Save button. | Save button | Saves the changes and edited topic is published. | N/A | N/A | N/A |

**Postconditions:**
  * The content in the previous topic/comment will be replaced by the new content.

---

### Test Case 5###

**Title:** Delete own post

**Related Requirement(s):** To delete a post the user doesn’t want to showcase anymore.

**Precondition(s):**
  * User must be logged in.
  * User should be in the page where he/she created the topic/comment.
  * Created post must belong to the user.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | Registered User (teacher) clicks the delete button at the bottom of his/her post.  | URL | The system opens a mesage box which asks the user if he/she really wants to delete for confirmation. | N/A | N/A | N/A |
| 2 | “Yes” button is clicked | Yes button | In case of Yes, the system deletes the post. | N/A | N/A | N/A |

**Postconditions:**
  * The post will be deleted forever and no user will have access to it.
  * The post will be removed from the posts lists of the user who created it.

---

### Test Case 6###

**Title:** Sign up  
**Related Requirement(s):** User wants to sign up to website

**Precondition(s):**
  * Non registered user must be on sign up page.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | Enter full name  | Mark Davis | full name is entered | N/A | N/A | N/A |
| 2 | Enter your email | mark@creately.com | email is entered | N/A | N/A | N/A |
| 3 | Check email | mark@creately.com | System check the email whether valid or not | N/A | N/A | N/A |
| 4 | Enter your Password | 123456 | Password is entered | N/A | N/A | N/A |
| 5 | Enter password again for validation | 123456 | Password is entered again | N/A | N/A | N/A |
| 6 | Check passwords|  | System checks password | N/A | N/A | N/A |
| 7 | Agree Terms and Conditions| Checkbox for validation | Non-registered user clicks that | N/A | N/A | N/A |
| 8 | Press sign up button | Sign up button | Non-registered user clicks that | N/A | N/A | N/A |

**Postconditions:**
  * User will registered the system. 
  * User should verify his email.

--- 

### Test Case 7###

**Title:** Login 

**Precondition(s):**
  * User must be registered to system
  * User must be on the login page

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | Enter your email | mark@creately.com | email is entered | N/A | N/A | N/A |
| 2 | Enter your Password | 123456 | Password is entered | N/A | N/A | N/A |
| 3 | Press sign in button | Sign in button |User clicks that | N/A | N/A | N/A |

**Postconditions:**
  * User will login the system. 
  
--- 

### Test Case 8###

**Title:** Rate a post 

**Precondition(s):**
  * User must be loged in the system
  * User must be on the relevant part 

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User clicks the up arrow or down arrow buttons to upvote or downvote the post. | up and down buttons | Rating of the contribution is incremented by 1 or decremented by 1 | N/A | N/A | N/A |

**Postconditions:**
  * Rated post's new rating will be calculated based on the new upvote/downvote.

---  

### Test Case 9###

**Title:** Change Language 

**Precondition(s):**
  
**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User choose one of the flag top right corner of the any page | Flag Buttons | The website language changes into chosen  | N/A | N/A | N/A |

**Postconditions:**
  * Website's language changes

---  

### Test Case 11 ###

**Test Title:** Rating a user

**Description:** Rating another user

**Precondition(s):**
  * User has logged in to his account.
  * User is on the page of the user who he/she is going to rate.
  * User has an average user rating of 3.

**Steps**

| **Step** | **Test Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status (Pass/Fail)** | **Notes** |
|:---------|:---------------|:--------------|:--------------------|:------------------|:-----------------------|:----------|
| 1 | User rates other user by selecting from 1 to 5 and writing the reason behin his/hers rating.  |  | Rated user's new rating is updated based on the entered rating by the
rater user. |  |  |   |


**Postconditions:**
  * Rated user's new rating will be calculated based on the entered rating by the
rater user.

### Test Case 12 ###

---  

**Title:** Rating a post

**Description:** Rating other users posts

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



  