Below are user stories grouped in accordance with themes
* [Course Management](#course-management)
* [Learning](#learning)
* [User Interaction](#user-interaction)
* [Recommendation](#recommendation)
* [Account](#account)
* [Login & Registration](#login--registration)
* [Search](#search)
* [Rating](#rating)
* [Notification](#notification)
* [Comment](#comment)
* [Availability](#availability)

# Course Management

1. As a teacher, I want to be able to create new courses so that I can share the course materials, announcements and all other necessary information with my students.
  - name of the course must be given
  - keywords and tags must be given
  - course description must be given
  - year of the course must be given
  - teacher of the course must be specified
  - related topics and courses must be shown by the system
  - old courses must be archived
* As a teacher, I want to be able to cooperate with other teachers and open courses together so that both of us can share his/her information on the topics and the students can be exposed to more than one way of thinking about the topics.
* As a teacher, I want to be able to create course materials including documents as well as media such as images, videos, etc. so that I can share information with my audience.
  - images can only be in .jpeg, .png, .bmp, .gif format.
  - videos can only be in .mp4, .avi, .mpeg,  format 
  - Max video size should be less than 1 GB
  - Documents must be in the .pdf, .doc, .docx, .txt format.
* As a teacher, I want to be able to create assignments on the website and want an easy way of collecting them through the system so that assignment management can be done easily.
* As a teacher, I want to be able to create small tests and share it with the students taking my course so that I can track their progress.
* As a teacher, I want to be able to see the results of a test I gave to a class both in individual level and also in general level specified with means, standard deviations and graphs so that I can quickly have a general idea of how my class is doing and also see the result of each individual when needed.
* As a teacher, I want to be able to see the number of correct and incorrect answers to a question in a test so that I can pinpoint the topics that my students didn’t understand well and can concentrate on them.
* As a teacher, I want to be able to create a glossary about my course in which students can find related terms they will need in order to understand the material so that we minimize any difficulties in understanding course specific terminology.
* As a student, I want to be able to quickly search through a glossary by keyword searching, cross references and table of contents.
* As a teacher, I want to be able to specify information about the content of my courses I give, through short descriptions and keyword tagging so that people interested in the related areas can find my course easily.
  - Tags must be compliant with the standards specified at https://www.w3.org/TR/annotation-model/
* As a teacher, I want to see detailed statistics about the numbers of visitors, evaluations, comments and their change over time so that I can compare courses with each other and see the changes in a course through years.
  - Statistics must be visualized.
  - Visualizations must be downloadable as .jpeg or .png image files.
  - Comparisons with different courses must be provided.
* As a student, I want to be able to share content(articles; photographs, videos and similar media) about a topic in a course discussion.
* As a teacher, I want to be able to prepare a course evaluation document and share it with my students so that I can get feedback from them about my course and make it better the next time I give it.
  - Course evaluation document must include a survey.
  - Incoming data from participants must be anonymous.
  - Feedback results should be able to be visualized via histograms or pie charts


# Learning

1. As a student, I want to specify my course preferences (science, software engineering...) so that I will be seeing courses according to my preferences on the main page unless I search for some other types of courses.
* As a student, I want to be presented with a test about topics I choose (if I don’t choose any topic, the system will present a test based on my past activity) by the system so that I can check my understanding of the material by myself.
* As a student, I want to see my own learning statistics such as activity reports, test results, graphs showing my performance overall as well as my performance in each course I have taken/am taking.
* As a user, I want to get verified certificates for my completed courses (given or taken) so that I can add it to my CV.
  - Certificates must include digital signatures.
  - Certificate for a given course must specify course name, course year, instructor name, student name, grade
* As a teacher, I want to see detailed graphics about exam grades so that I can prepare better exam questions. 

# User Interaction 

1. As a user, I want to follow other users who have the same courses as mine so that I can see the courses other people preferring. 
* As a student, I want to be able to follow courses, teachers and other students so that in case of new activity such as new course material, new discussion, new courses I can get notified.

# Account

1. As a user, I want a simply-designed 'deactivate your account' page so that I can have my account deleted when I no longer wanted to be a part of the system.
* As a user, I want the system to list the courses I give or take so that people can have a better general idea about me and my interests.
* As a user, I want a simply-designed and easily-accessed profile settings page so that I can edit my account and preferences with ease.

# Login & Registration

1. As a teacher, I want to login with my username as well as with my e-mail address so that login is flexible.
* As a student, I want to log into the system so that I can share my comments about lectures.
* As a user, I want a “forgot your password” page so that I can get a new password and I may be able to login again if I can't remember my password.
* As a provider, I want to have a two-step sign-up for teachers in which the user has to provide the e-mail address first, then an e-mail should be sent to that address by the system and then user has to write the one-time-pass in the e-mail for the login page so that s/he can complete her/his registration. This will probably save me from dealing with fake accounts.

# Search 

1. As a user, I want to be able to search any topic I have in my mind and see related courses, discussions and materials about it in an easily searchable page.
  - search term must contain more than 2, less than 100 characters.
  - single search item may contain spaces
  - boolean operators AND, OR, NOT must be supported.
  - single search item cannot contain a “boolean operator”
  - separate search items must be “boolean operator” separated
* As a teacher, I want to be able to quickly scan all the courses that I contribute to by means of listing and/or searching so that I can get to the page of a course I have in mind.
* As a student, I want to see my search history so that I can see my previously searched course list.
* As a student, I want to see the courses that I search most frequently at the top while I do my search so that the system will be easier to use.
* As a user, I want to do browsing, searching so that I can easily find courses I want.

# Rating

1. As a teacher, I want to be rated by students (given some points from students to the teachers) so that I can get feedbacks about my courses.
  - Rating system should be scaled as 1 to 5; 1 is insufficient, 5 is very good.
  - Ratings must include also summary and description.
  - Only registered students can rate.
  - Only students with a rating higher than a specified threshold can rate.
* As a student, I also want to be rated by other students so that I can see whether I’m being helpful to discussions.
* As a teacher, I want my courses that are highly rated by students to be displayed on my main page so that the visitors of my page can easily see which of my courses are more popular.
* As a student, I want to get recommendations about courses and high rating users related to my learning activity  so that I can learn new topics related to my interests in a better way.

# Notification

1. As a teacher, I want to be notified in my account when someone rates me so that I am encouraged. 
  - This setting should be able to customized.
  - Only registered students can rate. *already specified in rating theme*
* As a teacher, I want to be notified about the progress of my students so that I can keep track of them.
* As a student, I want the system to send notifications about my works to my teacher so that I get feedbacks from her/him.
* As a user, I want to receive notifications on my phone when some chosen teachers put up a new content so that I can keep track of them.
* As a student, I want to be informed about coming due dates of homeworks and exam dates so that I can plan accordingly.

# Comment

1. As a teacher, I want to get rid of the comments that contain foul language in order to maintain a peaceful environment.
  - Teacher can only delete comments belonging to his/her course
* As a teacher, I want that students should not be able to delete or hide other students’ comments whereas only I am authorized to delete them so that I can prevent confusion about comments.
* As a student, I want to put comments and questions on any material so that I enhance my learning.
* As a student, I want to be able to save comments to my page so that I can quickly find an informative comment I have in mind without having to search for it.

# Availability

1. As a user, I want to visit the website from my phone via a mobile application in order to be able to reach the contents anywhere, anytime.
  - Content must be responsive to properly fit in different devices.
  - Android version 4.1 (or higher) should be supported. 
* As a student, I want to reach my content even if I am offline so that I will be able to continue when I don’t have any wireless connection.
  - Turkish and English must be supported.
  - This change must be done anywhere in the app
