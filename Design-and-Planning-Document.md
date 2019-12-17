## Document Revision History
* Rev. 1.0 2019-10-18 - initial version
* Rev. 1.1 2019-10-20 - project sprint 2
* Rev. 1.2 2019-12-14 - project sprint 6

## System Architecture
This is simple diagram about our overall architecture.

![Poster_SNUVOICE](https://user-images.githubusercontent.com/48665265/70966342-4622d700-20d6-11ea-9fdf-5f0c25b95929.png)

We use React and Redux for the frontend view, and Django for the backend model. 

Users can use our service by sending HTTP requests to our frontend. Our frontend will accept that HTTP request and parse data (using JSON) to send request to backend. 

The backend will take requests, process it, and send response data to the frontend (if any), which will then send an HTTP response to the user.

We use Celery and redis for petition status change(changes when 1day, 21days after created), and drawing statistic graph(every 3AM and 3PM)
 
The architecture uses many Views and Models, which are explained below.

### Model

![System Architecture Model](https://user-images.githubusercontent.com/48665265/70966279-0956e000-20d6-11ea-8d26-1cffa6562aa6.png)

This is the relation schema diagram of our architecture’s models. There are 7 models in our architecture. **Bold** attributes are primary keys, and other (non-bold) attributes are foreign keys.

‘User’ is our model to store our customer’s information. It is used for authorization, writing, statistics, and so on. User’s id will be used frequently as an author checker.

_Tell Me_ uses 4 models, ‘Document’, ‘Photo’, ‘Debate’, and ‘Debate Comment’. _Hear Us_ uses 2 models, ‘Petition’ and ‘Petition Comment’. These models are related to each other as observable from the diagram.

### View
Here is user interface for view design.

![View](https://user-images.githubusercontent.com/48646713/70981539-ad518300-20f8-11ea-9e7f-264c520a9f52.png)

Below are descriptions of functionality and requirements for each page:

1. Main page (‘/’)
    * Sign in
    * Click ‘Tell Me’ button to navigate to Tell Me page
    * Click ‘Hear Us’ button to navigate to Hear Us page

2. Sign Up page (‘/sign_up’)
    * Sign up a new user
    * Get email, password, nickname, gender, status as user inputs
    * If status is ‘Student’, user must additionally input Student ID, Department, Major and Degree

3. Profile update page ('/user/edit)
    * Show current user information
    * Click 'Change Status' button to update status (major, department, etc.)
    * Click 'Change Password' button to update password

4. Tell Me page (‘/tell_me’)
    * Search document
    * Access to recently edited documents
    * Explanation: describe _Tell Me_ service and explain website rules/how-to-use instructions

5. Document Search Fail page (‘/tell_me/search_fail/:document_title’)
    * Search document
    * Show search results
    * Recommend user to create new document ('Create Button')
    * Recommend user to upload photo ('Upload Button')

6. Document Detail page (‘/tell_me/documents/:document_title’)
    * Search document
    * Show title and content of searched document
    * Show tagged petitions if they exist
    * Click ‘Edit’ button to navigate to Document Edit page
    * Click ‘Debate’ button to navigate to Debate List page

7. Document Create page (‘/tell_me/create’)
    * Create new document
    * Get document title, content as user inputs
    * There are two tabs, ‘Write’ and ‘Preview’
    * ‘Write’ tab show current inputs, and inputs are editable
    * ‘Preview’ tab shows preview of current user inputs as if shown in Document Detail page (inputs not editable)
    * Click ‘Add Photo’ button to navigate to Photo Upload page
    * Click ‘Confirm’ button to create new document with current user inputs, and navigate to that document’s Document Detail page

8. Document Edit page (‘tell_me/documents/:document_title/edit’)
    * Edit existing document
    * Functions and requirements are same as Document Create page, except title and content input textareas are already filled with existing document’s title and content

9. Photo Upload page (‘/tell_me/photo’)
    * Upload photo (Max size 5MB)
    * Allow selectively blurring out parts of photo (faces and texts)
    * Get photo image file, photo title, and photo explanation as user inputs
    * Once photo is input, it is shown on the page with red borders around detected faces (using OCR)
    * If user clicks on red boxes, the area blur/unblur
    * If user clicks on any other areas, the area around click blurs (blur size proportional to photo size)
    * Click 'Upload' button to create and redirect to the created photo document page

10. Debate List page (‘/tell_me/documents/:document_title/debates’)
    * Show list of debates about chosen document
    * Click on debate title to navigate to corresponding debate’s Debate Detail page
    * Click ‘New’ button to navigate to Debate Create page

11. Debate Detail page (‘/tell_me/documents/:document_title/debates/:debate_id’)
    * Show debate comments (user's comments are shown on left side, like normal chatting service)
    * Get debate comment as user input
    * Click ‘Confirm’ button to post comment (input)

12. Debate Create page (‘/tell_me/documents/:document_title/debates/create’)
    * Create debate
    * Get debate title and debate content as user input
    * Click ‘Confirm’ to create new document with current user inputs, and navigate to that debate’s Debate Detail page

13. Hear Us page (‘/hear_us’)
    * Search petition
    * Show petitions
    * 5 top voted and the 5 latest petitions are listed
    * Click on any ‘Category’ button to only show petitions of that corresponding category
    * Click ‘New’ button to navigate to Petition Create Page
    * Click ‘Mine’ button to navigate to My Petition page
    * Click ‘+’ button to navigate to Petition List page

14. Petition Search page (‘/hear_us/search/:petition_title’)
    * Show search results
    * If result exists, show available petitions
    * Available petitions can be organized in specific orders (such as latest, top votes, etc.) by pressing on corresponding tabs 
    * Click ‘Create’ to navigate to Petition Create page

15. Petition List page (‘/hear_us/petitions’)
    * Show petitions
    * Click on any ‘Category’ button to only show petitions of that corresponding category
    * Petitions are listed depending on current tab. Tabs include: ‘Latest’, ‘Top Votes’, ‘Almost Due’

16. Petition Detail page (‘/hear_us/petition/:petition_url’)
    * Show chosen petition, its details, its progress status and vote number
    * Show statistics of chosen petition votes
    * Get Petition Comment as user input
    * Show comments of chosen petition
    * Click ‘Share’ button to share current petition (using SNS)
    * Click ‘Vote’ button to vote to chosen petition

17. Petition Create page (‘/hear_us/create’)
    * Create new petition
    * Get petition title, content, category, link and tag as user inputs
    * Click ‘Confirm’ button to create new petition and navigate to that petition’s Petition Detail page

18. My Petition page (‘/hear_us/my_petition)
    * Show petitions created by current user
    * Click petition title to navigate to that petition’s Petition Detail page
    * Click ‘New’ button to navigate to Petition Create page


### Axios
Below is the axios design.

![Controller](https://user-images.githubusercontent.com/48665265/70966229-e3c9d680-20d5-11ea-98f8-4e7202dfc0a1.png)



The views are listed on the left hand side (frontend), and related models are listed on the right hand side (backend). Rightward arrows represent http requests with user inputs from the view, and leftward arrows represent http responses with data from the model. Above the arrows are the API that the axios uses to transfer JSON data (located below the arrow).

## Design Details
### Frontend Design
#### Frontend Component
Below are frontend components, subcomponents, and action creators. The attributes and the methods of each component are listed in each box.

![Frontend Components](https://user-images.githubusercontent.com/26313346/70849042-b6561080-1ebc-11ea-85e8-6e122942f48d.png)

#### Frontend Algorithms
##### Components
1. SnuVoice (Main)
    * onClickTellMeButton(): Redirect to TellMe page
    * onClickHearUsButton(): Redirect to HearUs page

2. SignUp
    * toggleVerifyModal/toggleConfirmModal(): Toggle modal state depends on sign in state
    * onChangeEmailInput(): Change state.email(string) according to the input(email) user wrote, and check if it is SnuMail
    * onChangeVerifyCodeInput(): Change state.verifyCode according to the input(verify code) user wrote, and check if right or not
    * onChangePasswordInput(): Change state.password(string) according to the input(password) user wrote
    * onChangePasswordConfirmInput(): Change state.passwordConfirm according to the input user wrote, and check if same with the password or not
    * onChangeNicknameInput(): Change state.Nickname according to the input(nickname) user wrote and check if the nickname already exists or not
    * onChangeGenderRadioButton(): Change state.genderRadio according to the gender user selected
    * onChangeStatusRadioButton(): Change state.statusRadio according to the status user selected
    * onChangeStudentIdInput(): Change state.studentId(string) according to the input(studentId) user wrote
    * onChangeStudentRadioButton(): Change state.studentRadio according to the Degree user selected
    * onChangeDepartmentSelect(): Change state.selectedDepartment according to the Department user selected
    * onChangeMajorSelect(): Change state according.selectedMajor to the Major user selected
    * onClickAgreeToTermsChekcBox(): Change state.agreeToTerms if true to false, or vice versa
    * onClickVerifyButton(): Check the email exists at the user list, and if not, send verification code to the email that the user wrote
    * onClickSignUpConfirmButton(): Check all the inputs are correct. If they’re correct add new user, and Redirect to SnuVoice page. If not, alert which input is wrong
    * onClickBackButton(): Redirect to SnuVoice page
    * ngOnInit(): Check whether signed in or not

3. InfoEdit
    * toggleModal(): Toggle modal state depends on sign in state
    * onChangePasswordInput(): Change state.password(string) according to the input(password) user wrote
    * onChangePasswordConfirmInput(): Change state.passwordConfirm according to the input user wrote, and check if same with the password or not
    * onChangeStatusRadioButton(): Change state.statusRadio according to the status user selected
    * onChangeStudentRadioButton(): Change state.studentRadio according to the Degree user selected
    * onChangeDepartmentSelect(): Change state.selectedDepartment according to the Department user selected
    * onChangeMajorSelect(): Change state according.selectedMajor to the Major user selected
    * ngOnInit(): Check whether signed in or not
    * onClickConfirmButton (): Edit user information

4. TellMe
    * onClickCreateButton(): Redirect to DocumentCreate page
    * onClickPhotoButton (): Redirect to PhotoCreate page

5. DocumentSearchFail
    * onClickCreateButton(): Redirect to DocumentCreate page
    * onClickPhotoButton (): Redirect to PhotoCreate page

6. DocumentDetail
    * onClickEditButton(): Redirect to DocumentEdit page of the document user is in
    * onClickDebateButton(): Redirect to DebateList page of the document

7. DocumentCreate
    * onClickDocumentConfirmButton(): Finish creating the document and redirect to the DocumentDeail page
    * onChangeDocumentTitle(): Update state of document title
    * onClickDocumentCancelButton(): Redirect to the page user was in without saving
    * onClickTabButton(): Write tab to Preview tab or vice versa

8. DocumentEdit
    * onClickDocumentConfirmButton(): Finish creating the document and redirect to the DocumentDeail page
    * onClickDocumentCancelButton(): Redirect to the page user was in without saving
    * onClickPhoto(): Redirect to PhotoUpload page
    * onClickTabButton(): Write tab to Preview tab or vice versa
    * onCompareTexts(): Compare text and display differences

9. PhotoDetail
    * onClickPhotoCancelButton(): Redirect to current page
    * onClickCopyURL(): Copy the url of the photo

10. PhotoUpload
    * onChangePhotoTitleInput(): Update state of photo title
    * onClickPhotoConfirmButton(): Finish uploading the photo, and redirect to the page the user was in
    * onClickPhotoCancelButton(): Redirect to current page
    * onClickContentTabButton(): Write Content Tab to Preview Content Tab or vice versa
    * handlePhoto(): If photo is uploaded, call fileUpload()
    * fileUpload(): Send photo to Google and get coordinates of the faces
    * getPhotoInfo(): Save coordinates information
    * drawInCanvas(): Draw boxes and blur on the photo
    * onImgLoad(): If photo is uploaded, save information of it

11. DebateList
    * onClickDeabteTitleButton(): Redirect to DebateDetail page that user clicked
    * onClickNewDebateButton(): Redirect to DebateCreate page
    * onClickDebateCancelButton(): Redirect to current page

12. DebateCreate
    * onClickDebateConfirmButton(): Finish creating the debate and redirect to the DebateDetail page
    * onClickDebateCancelButton(): Redirect to the page user was in without saving
    * ngOnInit(): Check whether signed in or not

13. HearUs
    * onClickCategoryButton(): Show petitions according to the category user clicked
    * onClickListButton(): Redirect to PetitionList page
    * onClickCreateButton(): Redirect to PetitionCreate page
    * onClickMyPetititonButton(): Redirect to MyPetiton page

14. MyPetition
    * onClickTabButton(): Change tab Author to Voter of vice versa
    * onClickDetailButton(): Redirect to PetitionDetail page
    * onClickMoreButton(): Show more/other petitions
    * ngOnInit(): Check whether signed in or not

15. PetitonList
    * onClickPetitionTabButton(): Ongoing Petiton tab to Finished Petiton tab or vice versa
    * onClickCategoryButton(): Show petitions according to the category user clicked
    * onClickPetitonOrderTabButton(): Sort petitions according to the button user clicked
    * onClickDetailButton(): Redirect to PetitionDetail page
    * onClickListPrevButton(): Show prev petitions according to the number user clicked
    * onClickListNumberButton(): Show petitions according to the number user clicked
    * onClickListNextButton(): Show next petitions according to the number user clicked
    * onClickCreateButton(): Redirect to PetitionCreate page
    * onClickMyPetititonButton(): Redirect to MyPetiton page

16. PetitionDetail
    * onClickCommentConfirmButton (): Create comment
    * onClickDownloadCsvButton(): Download the csv file about more specified statistic
    * onClickListPrevButton(): Show prev petitions according to the number user clicked
    * onClickListNumberButton(): Show petitions according to the number user clicked
    * onClickListNextButton(): Show next petitions according to the number user clicked
    * onClickCopyURL(): Copy the url of the page

17. PetitionCreate
    * ngOnInit(): Check whether signed in or not
    * onClickAgreeToTermsCheckbox(): Change state of the checkbox
    * onClickCategorySelect(): Change category of the petition
    * onClickLinkAddButton(): Add link to the petition
    * onClickLinkDeleteButton(): Delete the link that user chose
    * onClickPetitonConfirmButton(): Finish creating the petition and redirect to PetitonDetail page
    * onClickPetitonCancelButton(): Redirect to the page user was previously in without saving

##### Subcomponents

1. UpperBar
    * toggleModal(): Toggle modal state depends on sign in state
    * onKeyPress(): If enter is pressed, click 'Sign In' button
    * onClickSignUpButton(): Redirect to SignUp page
    * onClickSignInButton(): Check whether email and password is entered. If exists, sign in. If not, alert "Please check your mail or password."
    * onClickSignOutButton(): Sign out

2. TellMeSearchBar
    * onKeyPress(): If enter is pressed, search the input keyword
    * onChangeSearchInput(): Update state of search input
    * onClickSearchConfirmButton(): Show the documents and photos with title and contents containing the searched key word. If there is an exact match, the search will redirect to that page

3. HearUsSearchBar
    * onKeyPress(): If enter is pressed, search the input keyword
    * onChangeSearchInput(): Update state of search input
    * onClickSearchConfirmButton(): Show the petitions with title and contents containing the searched key word.

##### Action creators

1. User
    * postSignUp(user): Call backend signUp API, and return the result
    * postSignIn(): Call backend signIn API, and return the result
    * getSignOut(): Call backend signOut API
    * getVerifyCode(email): Call backend API to verify email, and return the verify code
    * getUserByUserId(user_id): Call backend API to get user by user id, and return the user
    * editUser(user): Call backend API to edit user information, and return the result
    * getUserToModify(user): Call backend API to modify user information, and return the user
    * getUserByEmail(email): Call backend API to get user by email, and return the user
    * getUserByStudentId(student_id):  Call backend API to get user by student id, and return the user
    * getUserByNickname(nickname): Call backend API to get user by nickname, and return the user
    * checkSignIn(): Call backend API to check whether the user has signed in, and return the result
    * checkEmailDuplicate(email): Call backend API to check whether the email is duplicated, and return the result
    * checkNicknameDuplicate(nickname): Call backend API to check whether the nickname is duplicated, and return the result
    * checkStudentIdDuplicate(student_id): Call backend API to check whether the student id is duplicated, and return the result

2. TellMe
    * postDocument(document): Call backend API to create document, and return the result
    * getDocument(document_title): Call backend API to get document by document title, and return the document
    * getLatestDocuments(): Call backend API to get documents by submit time, and return the documents
    * putDocument(document): Call backend API to edit document, and return the document
    * getPhoto(photo_title): Call backend API to get photo by photo title, and return the photo
    * checkPhotoDuplicate(photo_title): Call backend API to check whether the photo title is duplicated, and return the result
    * getDebates(document_title): Call backend API to get debates by document title, and return the debates
    * getDebateComments(debate_id): Call backend API to get debate comments by deabte id, and return the debate comments
    * postDebateComment(comment, debate_id): Call backend API to create debate comment, and result the result

3. HearUs
    * postPetition(petition): Call backend API to create petition, and return the result
    * getAllPetitions(): Call backend API, and return all the petitions
    * getPetition(petition_url): Call backend API to get petition by patition url, and return the petition
    * getPetitionByTitle(petition_title): Call backend API to get petition by patition title, and return the petition
    * getPetitionByDocument(document_title): Call backend API to get petition by document title, and return the petition
    * getMyPetitions(user_id): Call backend API to get my petitions by user id, and return the petitions
    * getMyPetitionsByComment(): Call backend API to get my petitions by voting history, and return the petitions
    * getPetitionComments(petition_url): Call backend API to get petition comments by petition url, and return the petition comments
    * putPetitionVote(petition_url): Call backend API to create petition comment, and return the result
    * getCsvFile(petition_url): Call backend API to get csv file by patition url, and return the csv file
    * getDrawGraph(petition_url): Call backend API to get graph by patition url, and return the graph

#### Frontend Relation
Here are the relations between components. First one is for Tell Me, second one is for Hear Us.

![Frontend Relations tellme](https://user-images.githubusercontent.com/48665246/70846963-3622b180-1ea2-11ea-879e-c40eb015e594.jpg)  

![Frontend Relations hearus](https://user-images.githubusercontent.com/48665246/70846965-39b63880-1ea2-11ea-9ae8-49e465e9ad0d.jpg)


### Backend Design
Detailed specifications of RESTful APIs are as following:

| Model            | API | GET | POST | PUT | DELETE |
| ---------------- | --- | --- | ---- | --- | ------ | 
| User             | /sign_up | X | Create new user | X | X |
|                  | /sign_in | X | Log in | X | X |
|                  | /sign_out | Log Out | X | X | X |
|                  | /modify | Get user's info | X | modify user's info | X |
|                  | /verifyCode/:email | Send mail with verify code | X | X | X |
|                  | /userId/:user_id | Get specific user by id | X | X | X |
|                  | /email/:email | Get specific user by email | X | X | X |
|                  | /studentId/:studentId | Get specific user by studentId | X | X | X |
|                  | /nickname/:nickname | Get specific user by nickname | X | X | X |
|                  | /check/email/:email | Check does this email already exist | X | X | X |
|                  | /check/stduentId/:studentId | Check does this studentId already exist | X | X | X |
|                  | /check/nickname/:nickname | Check does this nickname already exist | X | X | X |
|                  | /check/signin | Check does this user signed in | X | X | X |
| Document         | /document | X | Create new document | X | X | 
|                  | /document/:document_title | Get specific document | X | Edit document | X |
| Photo            | /photo | X | Create new photo | X | X | 
|                  | /photo/:photo_title | Get specific photo | X | X | X |
|                  | /photo/:photo_title/related | Get photos that have related name with title | X | X | X |
|                  | /check/:photo_title | Check does this photo's title already exist | X | X | X |
| Debate           | /document/:document_id/debate | Get debates of specific document | Create new debate | X | X |
|                  | /document/:document_id/debate/:debate_id | Get specific debate | X | X | X |
| Debate Comment   | /debate/:debate_id | Get comments of specific debate | Create new comment | X | X | 
| Petition         | /petition | X | Create new petition | X | X | 
|                  | /petition/petitions | Get "ongoing/end" petition list | X | X | X | 
|                  | /petition/petition_title/:petition_title | Search petitions by title | X | X | X |
|                  | /petition/user/:user_id | Get petitions by user_id | X | X | X | 
|                  | /petition/comment/related | Get petitions that req_user voted | X | X | X | 
|                  | /petition/document_title/:document_title | Get petitions that links Tell Me Document | X | X | X | 
|                  | /petition/:petition_url | Get specific petition by URL | X | Add 1 votes of petition | X | 
|                  | /petition/:petition_url/download | Get csv file of petition | X | X | X |
| Petition Comment | /petition/:petition_url/comment | Get comments of specific petition | Create new comment | X | X |


## Implementation Plan
Our implementation plan gives the division of work into sprints and people. Implementation plan is described based on the code similarity and each page related to user story. (e.g. List / Create & Edit / Detail)

![1212](https://user-images.githubusercontent.com/48665246/67036896-688c8880-f157-11e9-9d02-01cae8c77e4d.PNG)

The dependencies between tasks play an important part in determining the order of development. Tasks are divided according to its difficulties and the estimates time required. First, the difficulties of tasks are expressed as numbers between 1 and 5. Second, the estimates of the time required for each tasks are in days.

| Feature           | Difficulties(1~5) | Times(Days) | Sprints | Person | Challenge |
| ----------------- | ----------------- | ----------- | ------- | ------ | --------- | 
| Sign up           | 2                 | 1           | 2       | 김기완 | Mail Certification |
| Main              | 1                 | 1           | 2       | 김기완 | |
| Debate List       | 1                 | 1           | 3       | 김기완 | |
| Petition List     | 2                 | 1           | 3       | 김기완 | |
| Comment Component | 1                 | 1           | 3       | 김기완 | |
| My Petition       | 1                 | 1           | 3       | 김기완 | |
| Document Create   | 2                 | 1           | 3       | 서정록, 허동석 | Markdown Handling |
| Petition Create   | 2                 | 1           | 3       | 허동석 | |
| Debate Create     | 1                 | 1           | 3       | 허동석 | |
| Document Edit     | 1                 | 1           | 3       | 허동석 | |
| Photo Create      | 3                 | 2           | 3       | 서정록, 허동석 | File Upload |
| Document Detail   | 2                 | 1           | 3       | 서정록, 이동현 | Markdown Handling |
| Petition Detail   | 1                 | 1           | 3       | 이동현 | |
| Debate Detail     | 1                 | 1           | 3       | 이동현 | |
| Statistic         | 5                 | 14          | 4       | 김기완, 허동석 | Making Charts, Export Excel | 
| Photo Blur (ML)   | 5                 | 14          | 4       | 서정록, 이동현 | ML Visualize | 
| Testing           | 4                 | 10          | 5       | 김기완, 서정록, 이동현, 허동석 | |
| Design            | 3                 | 12          | 5       | 김기완, 서정록, 이동현, 허동석 | |

## Testing
### Unit Testing
Every components and modules must be tested. In each sprint, we will test implemented modules using the following frameworks. We expect the code coverage to be over 90%.
* React: Jest & Enzyme
* Django: Python unit test

### Functional Testing
Every APIs must be tested. We will use following frameworks and mock data to test. In sprint 3, we will cover testing RESTful API for authentication, document, debate, comment and photo. We will also test API for reply.
* React: Jest & Enzyme
* Django: Python unit test

### Acceptance & Integration Testing
Since Cucumber automatically maps user stories into tests for users and provides testing without a human in the loop to perform the actions, we will use Cucumber for acceptance testing. We already wrote necessary user stories in sprint 1. We will test them in sprint 5. For integration testing, we will use Travis CI.
* Acceptance Testing: Cucumber
* Integration Testing: Travis CI