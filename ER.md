# ER: Requirements Specification Component

>The "UP Connect" seeks to establish an integrated academic community within the University of Porto, encouraging an environment where students can easily share knowledge through our platform.

## A1: UP Connect

The *UP Connect* web application is being developed by a small team of Computer Engineering students as a product targeted at fellow university students that want a way to learn and share knowledge related to their academic lifestyle in University of Porto.

The main goal of the project is the development of a web-based application that focuses on giving the students from University of Porto a way to share questions, knowledge and resources in an efficient and organized manner.
The application allows users to authenticate and gain certain privileges in the site. A team of administrators is defined, which will be responsible for managing the system and users, ensuring it runs smoothly.

All users will be able to see and browse through questions and answers regarding a variety of topics. Authenticated users will also be capable of submitting questions and answers, as well as upvote or downvote submissions of other users.
To facilitate browsing, the platform will include advanced search features with filters for specific topics, date, popularity, etc.

Users can register a new account, or login into an existing one using their email and password or an account of an external platform through OAuth.

Users are separated into groups with different permissions.
Visitors are non-authenticated users, who can see questions and answers, but are not able to interact with the platform with their own questions, answers, or votes. They can choose to access those features by logging in or signing up.
Authenticated users are users with registered accounts. Like Visitors, they can navigate the platform, but they are also able to submit questions, answers, and comments, they can vote, follow questions and tags, and they can manage their account and profile. They will have an associated score based on the votes of their questions and answers.
Moderators are authenticated users, assigned to this role by Administrators. They will have the ability to moderate content and edit question tags.
Administrators will have control over the whole platform. They will be able to manage its users, whose accounts they can search, view, edit, create, block/unblock and delete. They will also be able to delete or create new tags for the questions.

Through this design, we ensure that *UP Connect* will offer a responsive and pleasant user experience, throughout a variety of devices.


---


## A2: Actors and User stories

The goal of this artifact is the specification of actors and their user stories, as well as the presentation of business rules and technical requirements.
These will be used as agile documentation of the project requirements during its development.

### 1. Actors

This artefact contains the actors and their user stories of this system, with the purpose of showing the functionalities that our application will have.


![](https://i.imgur.com/xc1RC83.png)

<figcaption align= "center">Figure 1: Actors</figcaption></p>



|Identifier | Description |
|-----------|-------------|
| User | Generic user who has access to public information, can see questions, answers and navigate through the platform |
| Visitor | Unauthenticated user that can register itself (sign-up) or sign-in in to the system |
| Authenticated User | User that created an account and can browse, post questions and answers, upvote/downvote questions, comment, manage their account, log out |
| Author | Authenticated user that is the author of a posting (question, answer or comment), and can edit and delete that posting, edit question tags and mark answers to their questions as correct |
| Moderator | Authenticated user that has capability to manage content on the platform review reported posts |
|Administrator | Authenticated user that is responsible for platform management, user account administration |
| OAuth API | External OAuth API that can be used to register or authenticate into the system |

<figcaption align= "center">Table 1: Actor's description</figcaption>

### 2. User Stories

#### 2.1. User
| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US01 | Main Page | high | As a User, I want to access the website's main page, so that I can see a feed of potentially interesting questions |
| US02 | View Top Questions | high | As a User, I want to be able to see a feed of top questions, so that I can keep up with the trendiest topics of the platform |
| US03 | Browse Questions | high | As a User, I want to be able to browse through questions presented on my feed, so that I can see potentially interesting questions |
| US04 | Exact Match Search | high | As a User, I want to be able to do exact match search, so that I can get accurate results to match my search exactly |
| US05 | Full-Text Search | high | As a User, I want to be able to do full-text search, so that I can get results matching the question title, description and even answers |
| US06 | Main Features | medium | As a User, I want to access a page with the main features of the platform, so that I can learn more about the technical components of the platform |
| US07 | About Page | medium | As a User, I want to access the about page, so that I can learn more about the platform |
| US08 | Contacts Page | medium | As a User, I want to access the Contacts Page, so that I am able to connect with the platform creators |
| US03 | Contextual Error Messages | medium | As a User, I want to receive error messages contextual to the error taking place, so that I can best know what error is happening |
| US010 | Contextual Help | medium | As a User, I want there to be a 'Help' option in many of the site's functionalities, so that I know what to do in a new situation |
| US011 | Placeholds in Forms | medium | As a User, I want there to be placeholder information in input spaces, so that I best know how to fill the form in |
| US012 | Browse Questions by Tag | medium | As a User, I want to be able to browse through questions of a specific tag, so that I can see potentially interesting questions related to the tag topic |
| US013 | View Question Details | medium | As a User, I want to be able to see question details, so that I can get a better insight and context to the question in place |
| US014 | View User Profiles | medium | As a User, I want to be able to see other users' profiles, so that I can know the people that are contributing to the platform |
| US015 | View Recent Questions | medium | As a User, I want to be able to see a feed of recent questions, so that I can keep up with the most recent topics of the platform |
| US016 |  Search over Multiple Attributes | medium | As a User, I want to be able to search over multiple attributes, so that I can get results based on the questions, tags and authors |
| US017 | Search Filters | medium | As a User, I want to be able to filter the results of my search, so that I can narrow down the results according to specific criteria |
| US018 | Feedback Submission | low | As a User, I want to be able to submit feedback about the platform so that I can communicate any issues or suggestions |
| US019 | Ordering of Results | low | As a User, I want to be able to order my search results, so that I can see them in a order that better fits what I am looking for |

<figcaption align= "center">Table 2: User's user stories </figcaption>

#### 2.2. Visitor
| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US11 | Sign-up | high | As a Visitor, I want to be able to create an account so that I become part of the system and further be able to Sign-in using my credentials |
| US12 | Sign-in | high | As a Visitor, I want to login into the system using my accont credentials, so that I can access privileged information |
| US13 | Recover Password | medium | As a Visitor (that already has an account), I want to have a way to recover my password |
| US14 | External API Sign-up | low | As a Visitor,  I want to register a new account linked to my Google or UP account, so that I can avoid redundancy in creating an account to use the platform |
| US15 | External API Sign-in | low | As a Visitor, I want to login into the system through my Google or UP account, so that I can access privileged information |

<figcaption align= "center">Table 3: Visitor's user stories</figcaption>

#### 2.3. Authenticated User
| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US21 | Logout | high | As an Authenticated User, I want to be able to logout from the System, so that I can end my session |
| US22 | View Profile | high | As an Authenticated User, I want to to be able to access my profile so that I can view my personal information |
| US23 | Edit Profile | high | As an Authenticated User, I want to be able to manage my profile so that I can edit my personal information |
| US24 | View Personal Feed | high | As an Authenticated User, I want to have a page where I can keep track of all the content that I have been part of or am following |
| US25 | Post Question | high | As an Authenticated User, I want to be able to post Questions, so that I can interact with other users and learn in the UP context |
| US26 | Post Answer | high | As an Authenticated User, I want to be able to answer other users' questions |
| US27 | View My Questions | high | As an Authenticated user, I want to have access to page where I can see all the questions I had posted |
| US28 | View My Answers | high | As an Authenticated user, I want to have access to a page where I can see all the answers I had posted |
| US29 | Comment On Question | medium | As an Authenticated User, I want to be able to comment on questions, so that I can participate in discussion |
| US210 | Comment on Answer | medium | As an Authenticated User, I want to be able to comment on answers, so that I can participate in discussion |
| US211 | Vote on Questions | medium | As an Authenticated User, I want to be able to vote (upvote/downvote) in other users' questions, so that I can affect the question's visibility |
| US212 | Follow Question | medium | As an Authenticated User, I want to be able to follow a question, so that I can be notified whenever there is a new answer to that same question |
| US213 | Follow Tags | medium | As an Authenticted User, I want to be able to follow a tag, so that whenever a new question is posted under that same tag it goes to my personal feed |
| US214 | Unfollow Question | medium | As an Authenticated User, I want to be able to unfollow any question that I had followed |
| US215 | Unfollow Tags | medium | As an Authenticated User, I want to be able to unfollow any tag that I had followed
| US216 | View Personal Notifications | medium | As an Authenticated User, I want to have access to my notifications |
| US217 | Delete Account | medium | As an Authenticated User, I want to be able to delete my account |
| US218 | Support Profile Picture | medium | As an Authenticated User, I want to be able to select my profile picture and change it whenever needed |
| US219 | Appeal for Unblock | low | As an Authenticated User, I want to have a way to contact the management team in the case my account has been blocked |
| US220 | Follow Account | low | As an Authenticated User, I want to be able to follow an account so that I can see his content in my personal feed.|
| US221 | Unfollow Account | low | As an Authenticated User, I want to be able to unfollow an account so that I can stop seeing his content.|
| US222 | Toggle Notifications | low | As an Authenticated User, I want to be able to toggle all notifications.|
| US223 | Report Content | low | As an Authenticated User, I want to be able to report any content I find inapropriate in any way |
| US224 | Support User Badges | low | As an Authenticated User, I want to be rewarded with User Badges due to my contribution to the site |
| US225 | Toggle Question Notifications | low | As an Authenticated User, I want to be able to enable or disable a specific question notifications |
| US226 | Toggle Tag Notifications | low | As an Authenticated User, I want to be able to enable or disable the notifications for a specific tag |
| US227 | Toggle User Notifications | low | As an Authenticated User, I want to be able to enable or disable the notifications for the actions of a specific user |
| US228 | Badge Award notification | low | As an Authenticated User, I want to be notified whenever I am awarded a badge, so that I am kept engaged with the platform |

<figcaption align= "center">Table 4: Authenticated User's user stories</figcaption>


#### 2.4 Author
| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US31 | Edit Question | high | As an Author, I want to be able to edit my questions, so that I can make necessary updates, corrections and clarifications to the question |
| US32 | Delete Question | high | As an Author, I want to be able to delete my questions, so that they will no longer be displayed in the platform if I do not wish so|
| US33 | Edit Answer | high | As an Author, I want to be able to edit my answers, so that I can make necessary updates, corrections and clarifications to the answer |
| US34 | Delete Answer | high | As an Author, I want to be able to delete my answers, so that they will no longer be displayed in the platform if I do not wish so|
| US35 | Edit Comment | medium | As an Author, I want to be able to edit my comments, so that I can make necessary updates, corrections and clarifications to the comment |
| US36 | Delete Comment | medium | As an Author, I want to be able to delete my comments, so that they will no longer be displayed in the platform if I do not wish so|
| US37 | Edit Question Tags | medium | As an Author, I want to be able to edit the tags from my questions, so that I can properly categorize my questions by subject |
| US38 | Mark Answer as Correct | medium | As an Author, I want to be able to mark an answer to my questions as correct, so that the correct or most appropriate answer is highlighted to myself and other interested users |
| US39 | Answer to question notification | medium | As an Author, I want to be notified when I get an answer to my question, so that I can stay up-to-date with the answers in my post |
| US310 | Vote on content notification | medium | As an Author, I want to be notified when I get a vote on my content, so that I can stay up-to-date with the interactions on my posts |

<figcaption align= "center">Table 5: Author's user stories</figcaption>

#### 2.5 Moderator
| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US41 | Delete Questions | medium | As a Moderator, I want to be able to delete questions, so that there will be no misleading or inappropriate questions in the platform |
| US42 | Delete Answers | medium | As a Moderator, I want to be able to delete answers, so that there will be no misleading or inappropriate answers in the platform |
| US43 | Delete Comments | medium | As a Moderator, I want to be able to delete comments, so that there will be no misleading or inappropriate comments in the platform |
| US44 | Edit Question Tags | medium | As a Moderator, I want to be able to edit the tags from questions, so that I can properly categorize questions by subject |
| US45 | Manage Content Reports | low | As a Moderator, I want to be able to manage content reports, so that I can be aware of possible misleading, fake or inappropriate content in the platform |
| US46 | View User Activity Logs | low |As a Moderator, I want to be able to see user activity logs so that I can better understand the user behavior and his actions taken on the platform.|

<figcaption align= "center">Table 6: Moderator's user stories</figcaption>

#### 2.6 Administrator

| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US51 | Search user accounts | high | As an Administrator, I want to be able to search for user accounts, so that I can better manage the users on the platform |
| US52 | View user accounts | high | As an Administrator, I want to be able to view user accounts, so that I can better manage the users on the platform |
| US53 | Edit user accounts | high | As an Administrator, I want to be able to edit the details from user accounts, so that I can better manage the users on the platform |
| US54 | Create user accounts | high | As an Administrator, I want to be able to create user accounts, so that I can better manage the users on the platform |
| US55 | Block User Accounts | medium | As an Administrator, I want to be able to block user accounts, so that I can keep users that have repeatedly infringed proper use guidelines from the platform |
| US56 | Unblock User Accounts | medium | As an Administrator, I want to be able to unblock user accounts, so that I can allow previously blocked users back to the platform |
| US57 | Delete User Account | medium | As an Administrator, I want to be able to delete user accounts, so that I can permanently keep users that have repeatedly infringed proper use guidelines from the platform |
| US58 | Manage Tags | medium | As an Administrator, I want to be able to manage tags, so that I can better categorize the content on the platform |
| US59 | View System Analytics|low|As an Administrator, I want to see overall system analytics (like number of active users, posts per day) to understand the health and activity of the platform.|

<figcaption align= "center">Table 7: Administrator's user stories</figcaption>

### 3. Supplementary Requirements
#### 3.1. Business rules

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
|BR01|Admin Participation|Administrators are participating members of the community. They can post or vote on questions or answers|
|BR02|Edit Indication|Questions and answers edited after being posted should have a clear indication of the editions|
|BR03|User Badge Criteria|User badges are dependent on the likes and dislikes received on their questions and answers, and also on actions made by the user (first question, first answer, etc)|
| BR04 | Deleted Item History | The history of a question, user profile, or answer must be maintained but is made anonymous|
| BR05 | Comment Own Posting | Users are able to comment on their own postings |
| BR06 | Vote Own Posting | On answers and questions posted by the user will be upvoted by default. That upvote cannot be removed |
| BR07 | Answer Date | The date of an Answer to a Question must always be after its Question's date |
| BR08 | Comment Date | The date of a comment to a Question or Answer must always be after the date of its Question or Answer |

<figcaption align= "center">Table 8: UPConnect's business rules</figcaption>

#### 3.2. Technical requirements

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
|**TR01** |**Availability**|**The system must be available 99 percent of the time in each 24-hour period**|
|**TR02** |**Accessibility**|**The system must ensure that everyone can access the pages, regardless of whether they have any handicap or not, or the web browser they use**|
|**TR03** |**Usability**|**The system should be simple and easy to use. The platform is meant for users of all ages and levels of technical knowledge, so ease of use is very important**|
|TR04 |Performance|The platform should load within 3 seconds on a standard broadband connection|
|TR05|Web application|The system should be implemented as a web application with dynamic pages (HTML5, JavaScript, CSS3 and PHP). The system should be platform independent to allow for a wider user base|
|TR06|Portability|The server-side system should work across multiple platforms (Linux, Mac OS, etc)|

<figcaption align= "center">Table 8: UPConnect's technical requirements</figcaption>

#### 3.3. Restrictions

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| C01 | Deadline | The system should be ready to be used at the end of the semester |

<figcaption align= "center">Table 9: UPConnect's restrictions</figcaption>


## A3: Information Architecture

This artefact presents an overview of the information architecture of the platform.
It aims to help identify and describe the user requirements, and raise new ones; clarify the information hierarchy, and show an early simulation of some of the main User Interfaces.
For this end, the artefact includes a sitemap and two wireframes.


### 1. Sitemap

The UP Connect system has 6 main areas of information: for authentication, to allow logins and signups (Authentication Pages); pages that provide information about the platform itself (Static Pages); pages for exploring and accessing questions and answers (Question Pages); pages of the individual users' profiles (User Pages); pages for moderation of the platform (Moderator Pages); and pages for the administration of the platform (Administrator Pages).

![](https://i.imgur.com/j8i00Lz.png)

<figcaption align= "center">Figure 2: Sitemap</figcaption>

### 2. Wireframes




#### UI01: Home Page

![](https://i.imgur.com/lBX4UqE.png)

<figcaption align= "center">Figure 3: Home Page wireframe</figcaption>

#### UI02: Question Page

![](https://i.imgur.com/HzolOs1.png)


<figcaption align= "center">Figure 4: Question Page wireframe</figcaption>

---


## Revision history



***
GROUP2381, 03/10/2023

* Nuno Penafort, up202008405
* Bernardo Campos, up202006056
* José Silva , up201906576
* Mª Leonor Beirão, up201806798

