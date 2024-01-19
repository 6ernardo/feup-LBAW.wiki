# PA: Product and Presentation

## A9: Product

This artifact is the final implementation of the product initially idealized, through A1 to A8. 

The main goal of the project is the development of a web-based application that focuses on giving the students from University of Porto a way to share questions, knowledge and resources in an efficient and organized manner. The application allows users to authenticate and gain certain privileges in the site. A team of administrators is defined, which will be responsible for managing the system and users, ensuring it runs smoothly.


### 1. Installation

The release with the final version of the source code is [here.](https://github.com/6ernardo/feup-LBAW/releases/tag/v1.0)

The Docker command to test the image of the project is the following:

```
docker run -it -p 8000:80 --name=lbaw2381 -e DB_DATABASE="lbaw2381" -e DB_SCHEMA="lbaw2381" -e DB_USERNAME="lbaw2381" -e DB_PASSWORD="SmQVIFBY" git.fe.up.pt:5050/lbaw/lbaw2324/lbaw2381
```

### 2. Usage

The application is available at https://lbaw2381.lbaw.fe.up.pt.


#### 2.1. Administration Credentials

| Username | Email |Password |
| -------- |-------- |-------- |
| admin    | admin@admin.com|1234567890 |

#### 2.2. User Credentials

| Type          | Username  | Email | Password |
| ------------- | --------- | -------- | -------- |
| Moderator | mod    | mod@mod.com |qwertyuiop |
| User   | client    | client@client.com |12345yuiop |

### 3. Application Help

Features related to help were implemented in the Feed, and in the Question page, as small Question Mark icons.
Hovering over them will show small popups with contextual instructions.

![contextualhelp](https://hackmd.io/_uploads/S1O6n0-va.png)


Static Pages were also implemented, to help give guidance about the purpose and features of the platform. They can be accessed through links in the footer.

![help_footer](https://hackmd.io/_uploads/BkOR30-wp.png)

### 4. Input Validation

In order to validate input on the backend, the `validate` function from the `Illuminate\Http\Request` class was used. This was the method used in most functions that handled user input.

![inputvalidation](https://hackmd.io/_uploads/S1DI2R-P6.png)


### 5. Check Accessibility and Usability

[Accessiblity Checklist:](https://github.com/6ernardo/feup-LBAW/blob/main/docs/Accessibility%20Checklist.pdf) 12/18
[Usability Checklist:](https://github.com/6ernardo/feup-LBAW/blob/main/docs/Usability%20Checkilist.pdf) 20/28

### 6. HTML & CSS Validation

[HTML Validation.](https://github.com/6ernardo/feup-LBAW/blob/main/docs/HTMLValidation.pdf) Shows validation for the Feed, the Admin Dashboard and the User Profile respectively. All minor warnings and one error related to the use of the @csrf tag.

[CSS Validation.](https://github.com/6ernardo/feup-LBAW/blob/main/docs/CSSValidation.pdf)

### 7. Revisions to the Project

#### Database Revisions
* 'blocked' attribute added to users table
* admin table now only references users table
* added 'correct_answer_id' field to questions table
* removed tables and triggers for comment votes
* changes in triggers regarding votes

### Routes

* Added multiple routes to support new features

### User Stories

* Added story for Vote on Answers


### 8. Implementation Details

#### 8.1. Libraries Used

[Laravel](https://laravel.com/), the default LBAW framework.
[Mailtrap](https://mailtrap.io/), used to send test emails.

#### 8.2 User Stories

User stories, by order of implementation:

| US Identifier | Name    | Module | Priority                       | Team Members               | State  |
| ------------- | ------- | ------ | ------------------------------ | -------------------------- | ------ |
| US11 | Sign-up | M01 | High | **Bernardo Campos** | 100% |
| US12 | Sign-in | M01 | High | **Bernardo Campos** | 100% |
| US21 | Logout | M01 | High | **Bernardo Campos** | 100% |
| US01 | Main Page | M01 | High | **Bernardo Campos** | 100% |
| US22 | View Profile| M02 | High | **Bernardo Campos** | 100% |
| US014 | View User Profiles| M02 | Medium | **Bernardo Campos** | 100% |
| US23 | Edit Profile | M02 | High | **Bernardo Campos** | 100% |
| US25 | Post Question | M03 | High | **José Silva** | 100% |
| US52 | View user accounts | M06 | High | **Bernardo Campos** | 100% |
| US53 | Edit user accounts | M06 | High | **Bernardo Campos** | 100% |
| US54 | Create user accounts | M06 | High | **Bernardo Campos** | 100% |
| US013 | View question details | M03 | Medium | **José Silva** | 100% |
| US31 | Edit Question | M03 | High | **Bernardo Campos** | 100% |
| US32 | Delete Question | M03 | High | **Bernardo Campos** | 100% |
| US26 | Post Answer | M03 | High | **Bernardo Campos** | 100% |
| US33 | Edit Answer | M03 | High | **Bernardo Campos** | 100% |
| US34 | Delete Answer | M03 | High | **Bernardo Campos** | 100% |
| US27 | View My Questions | M02 | High | **Nuno Penafort** | 100% |
| US02 | View Top Questions | M05 | High | **José Silva** | 100% |
| US015 | View Recent Questions | M05 | Medium | **José Silva** | 100% |
| US28 | View My Answers | M02 | High | **Nuno Penafort** | 100% |
| US04 | Exact Match Search | M05 | High | **Mª Leonor Beirão**, Nuno Penafort, Bernardo Campos | 100% |
| US05 | Full-Text Search | M05 | High | **Mª Leonor Beirão**, Nuno Penafort, Bernardo Campos | 100% |
| US016 | Search Over Multiple Attributes | M05 | Medium | **Mª Leonor Beirão**, Nuno Penafort, Bernardo Campos | 100% |
| US51 | Search user accounts | M06 | High | **Bernardo Campos** | 100% |
| US58 | Manage Tags | M04 | Medium | **Nuno Penafort** | 100% |
| US37 | Edit Question Tags | M04 | Medium | **Nuno Penafort** | 100% |
| US29 | Comment On Question | M03 | Medium | **Bernardo Campos** | 100% |
| US210 | Comment On Answer | M03 | Medium | **Bernardo Campos** | 100% |
| US35 | Edit Comment | M03 | Medium | **Bernardo Campos** | 100% |
| US36 | Delete Comment | M03 | Medium | **Bernardo Campos** | 100% |
| US218 | Support Profile Picture | M02 | Medium | **Bernardo Campos** | 50% |
| US55| Block User Accounts | M06 | Medium | **Bernardo Campos** | 50% |
| US56| Unblock User Accounts | M06 | Medium | **Bernardo Campos** | 50% |
| US57| Delete User Accounts | M06 | Medium | **Bernardo Campos** | 100% |
| US217| Delete Account | M02 | Medium | **Bernardo Campos** | 100% |
| US012| Browse Questions by Tag | M05 | Medium | **Bernardo Campos** | 100% |
| US41 | Delete Questions | M07 | Medium | **Bernardo Campos** | 100% |
| US42 | Delete Answers | M07 | Medium | **Bernardo Campos** | 100% |
| US43 | Delete Comments | M07 | Medium | **Bernardo Campos** | 100% |
| US44 | Edit Question Tags (Moderator) | M04 | Medium | **Nuno Penafort**, Bernardo Campos | 100% |
| US212 | Follow Questions | M03 | Medium | **Bernardo Campos** | 100% |
| US214 | Unfollow Questions | M03 | Medium | **Bernardo Campos** | 100% |
| US213 | Follow Tags | M04 | Medium | **Bernardo Campos** | 100% |
| US215 | Unfollow Tags | M04 | Medium | **Bernardo Campos** | 100% |
| US13| Recover Password | M06 | Medium | **Bernardo Campos** | 100% |
| US38| Mark Answer as Correct | M03 | Medium | **Nuno Penafort** | 100% |
| US06| Main Features | M06 | Medium | **Bernardo Campos** | 100% |
| US07| About Page | M06 | Medium | **Bernardo Campos** | 100% |
| US08| Contacts Page | M06 | Medium | **José Silva** | 100% |
| US19| Ordering of Results | M05 | Low | **Bernardo Campos** | 100% |
| US211| Vote on Questions | M03 | Medium | **José Silva** | 90% |
| US229| Vote on Answers | M03 | Low | **José Silva** | 90% |
| US24 | View Personal Feed | M05 | High | **Nuno Penafort**, José Silva, Bernardo Campos | 100% |
| US03 | Browse Questions | M05 | High | **Nuno Penafort**, José Silva, Bernardo Campos | 100% |
| US09 | Contextual Error Messages | M02 | Medium | **Mª Leonor Beirão** | 80% |
| US010 | Contextual Help | M02 | Medium | **Mª Leonor Beirão** | 50% |
| US011 | Placeholds in Forms | M02 | Medium | **Mª Leonor Beirão**, Bernardo Campos, José Silva, Nuno Penafort | 100% |
| US017 | Search Filters | M05 | Medium | None | 0% |
| US018 | Feedback Submission | M02 | Low | None | 0% |
| US14 | External API Sign-up | M01 | Low | None | 0% |
| US15 | External API Sign-in | M01 | Low | None | 0% |
| US216 | View Personal Notification | M02 | Medium | None | 0% |
| US219 | Appeal for Unblock | M02 | Low | None | 0% |
| US220 | Follow Account | M02 | Low | None | 0% |
| US221 | Unfollow Account | M02 | Low | None | 0% |
| US222 | Toggle Notifications | M02 | Low | None | 0% |
| US223 | Report Content | M03 | Low | None | 0% |
| US224 | Support User Badges | M02 | Low | None | 0% |
| US225 | Toggle Question Notifications | M02 | Low | None | 0% |
| US226 | Toggle Tag Notifications | M02 | Low | None | 0% |
| US227 | Toggle User Notifications | M02 | Low | None | 0% |
| US228 | Badge Award Notification | M02 | Low | None | 0% |
| US39 | Answer to Question Notification | M02 | Medium | None | 0%|
| US310 | Vote on content Notification | M02 | Medium | None | 0% |
| US45 | Manage Content Reports | M03 | Low | None | 0% |
| US46 | View User Activity Logs | M02 | Low | None | 0% |
| US59 | View System Analytics | M06 | Low | None | 0% |


---


## A10: Presentation
 

### 1. Product presentation

   **UPConnect** is a Q&A platform tailored for the University of Porto community , facilitating academic discussions and sharing knowledge. It offers a space for students to post questions , provide answers and engage in conversations across various topics. 
   
Key features include browsing, viewing, posting and voting on Questions and answers. Users can also edit and delete the content they author, alongside their own profiles.
They can also follow questions and tags they wish to watch more closely.
Search for questions was implemented, to allow the user to quickly cut through the platform and find the content they look for easily.

Special roles have been implemented, as moderators and administrators. These special users have means to manage the content and users on the platform, keeping it a respectful and constructive environment. This includes deleting content, managing tags, blocking and deleting user accounts.
   
   
  URL to the product: http://lbaw2381.lbaw.fe.up.pt



### 2. Video presentation

Link to the video: https://github.com/6ernardo/feup-LBAW/blob/main/docs/lbaw2381.mp4

![image](https://hackmd.io/_uploads/HytelfzD6.png)



---


## Revision history

Changes made to the first submission:
1. EBD Component: Database Specification
2. EAP Component: Architecture Specification and Prototype

***
GROUP2381, 21/12/2023

* Nuno Penafort, up202008405
* Bernardo Campos, up202006056 (editor)
* José Silva , up201906576
* Mª Leonor Beirão, up201806798