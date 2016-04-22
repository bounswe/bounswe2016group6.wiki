###Use Case 1
## Searching
**Actor(s)**: Guest or Registered User.

**Goal**: Searching a topic in the system.

**Preconditions**:  
* None

**Steps**:  
* User selects either of basic or advanced search options.  
* If user selects **basic search**, he/she enters what he/she wants to search for and clicks **search** button.
* If user selects **advanced search**, he/she enters what he/she wants to search for and also selects any of the options below  
  * User may select where to search for (users, topics, comments).  
  * User may select which one of video, image, document to be included in the returned topics.  
  * User may select min and max ratings to search for topics.  
  * User may check the logical expression checkbox in order to use **AND**, **OR**, **NOT** logical operators.
  * User may select an interval in which to search for topics.  
* User clicks the **search** button.

**Postconditions**:  
* System returns topics that are related to the searched text according to title, tags and content.  
* System also returns the topics which are semantically related to the searched text.  
* If there is no topic that are related to this title, system returns an empty page which contains **not found any result** message.  

![under construction](http://static1.squarespace.com/static/5403b8bae4b0903f2ff82cae/t/56de7015b09f95100c0c9580/1457418264905/)

### Use Case 9  
## Tagging  
**Actor(s)**: Registered user, moderator

**Goal**: To add related tags to a topic so that it can be found by other users searching for similar topics

**Preconditions**:  
* User must be logged in  
* Only users that have edit access to a post can add/remove tags

**Steps**:  
* User will go to the Edit page of a post  
* User will click **edit tags** button in the Edit page  
* User clicks **new tag** and adds a tag or clicks **remove tag** and removes a selected tag  
* The system will try to match the given tags with the tags in the database. If some tags differ, the system will create new tags.

**Postconditions**:  
* The tag will be added to the post.  

![add_remove_tag](http://imgur.com/KxMXrcL.png)

### Use Case 13
## Media Content Sharing
**Actor(s)**: Student or teacher

**Goal**: Share images, videos and other media content to enrich the informativeness of a post

**Preconditions**:  
* User must be logged in  
* The post must belong to the user

**Steps**:  
* Users goes to page where his/her topic/comment is.  
* User clicks **edit** button at the end of the topic/comment.  
* In the edit page, user clicks one of **add image**, **add video**, **add document** buttons to share the media.  
* After the changes are done, the user clicks **save** button to save the changes made.

**Postconditions**:  
* Media is added to the post and can be seen by everyone using the system.

**Constraints**:  
* Video file size < 1 Gigabytes; format = .mpeg, .mp4, .avi  
* Image format = .jpeg, .bmp, .png, .gif  
* Document format = .pdf, .doc, .docx, .txt  
  
![add_new_content](http://i.imgur.com/Rmdjq3a.png?1)
