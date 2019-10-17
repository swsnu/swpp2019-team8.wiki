## Document Revision History
* Rev. 1.0 2019-09-24 - initial version

## Members
허동석 , 김기완 , 이동현 , 서정록

## System Architecture
This is simple diagram about our overall architecture.
![All System arch](https://user-images.githubusercontent.com/48665246/67032833-5f97b900-f14f-11e9-816c-4111e50cb0d5.png)

We will use React and Redux for frontend view, and use Django for backend model. User can use our service by http request to our frontend. Our frontend accept that http request and parse data by json to send request to backend. Our backend take request and send data to frontend, then frontend receive http response to user.
 
We use a lot of views/models, so we explain them each other.

### Model
![System Architecture Model](https://user-images.githubusercontent.com/48665246/67032884-7807d380-f14f-11e9-8eb7-a1c3c9673e7b.png)
This is relation schema diagram about our architecture’s models. There are 7 models in our architecture. Bold attributes are primary key, and others are foreign keys.

User is our model to store our customer’s information. It is used for authorization, writing, statistics, and so on. User’s id is used a lot as a author checker.

Tell Me uses 4 models, Document, photo, debate, debate comment. Hear Us uses 2 models, Petition, Petition Comment. These models are related each others as you can see in the diagram.

### View
Here is user interface for view design.

*View Diagram

Description of functionality and requirements for each page:

* 1.Main page (‘/’)
  * Sign in
  * Click ‘TELL ME’ button to navigate to Tell Me page
  * Click ‘HEAR US’ button to navigate to Hear Us page

* 2.Sign Up page (‘/sign_up’)
  * Sign up a new user
  * Get email, password, nickname, gender, status as user inputs
  * If status is ‘Student’, user must additionally input Student ID, Department and major

* 3.Tell Me page (‘/tell_me’)
  * Search document
  * Explanation: describe Tell Me service and explain website rules

* 4.Document Search Fail page (‘/tell_me/search_fail’)
  * Search document
  * Recommend user to create new document

* 5.Document Detail page (‘/tell_me/documents/:document_title’)
  * Search document
  * Show title and content of searched document
  * Click ‘Edit’ button to navigate to Document Edit page
  * Click ‘Debate’ button to navigate to Debate List page

* 6.Document Create page (‘/tell_me/create’)
  * Create new document
  * Get document title, content as user inputs
  * There are two tabs, ‘Write’ and ‘Preview’
  * ‘Write’ tab show current inputs, and inputs are changeable
  * ‘Preview’ tab shows preview of current user inputs as if shown in Document Detail page
  * Click ‘Add Photo’ button to navigate to Photo Upload page
  * Click ‘Confirm’ button to create new document with current user inputs, and navigate to that document’s Document Detail page

* 7.Document Edit page (‘tell_me/documents/:document_title/edit’)
  * Edit existing document
  * Functions and requirements are same as Document Create page, except title and content input textareas are already filled with existing document’s title and content

* 8.Photo Upload page (‘/tell_me/photo’)
  * Upload photo
  * Allow selectively blurring out parts of photo (faces and texts)
  * Get photo image file, photo title, and photo explanation as user inputs
  * Once photo is input, There are two tabs for Photo Preview, ‘Original’ and ‘Preview’
  * In ‘Original’, the photo is shown with white rectangles over any faces/texts detecting in the photo (using OCR based ML)
  * If a rectangle is clicked, it becomes red
  * In ‘Preview’ tab, if any rectangle is clicked in ‘Original’, the corresponding area covered by that rectangle is now blurred, and the rectangle is not visible 
  * Click ‘Confirm’ button to navigate back to Document Edit page. Now, there is a link of the uploaded image (usable when writing document content) below the ‘Upload Photo’ button

* 9.Debate List page (‘/tell_me/documents/:document_title/debates’)
  * Show list of debates about chosen document
  * Click on debate title to navigate to corresponding debate’s Debate Detail page
  * Click ‘New’ button to navigate to Debate Create page

* 10.Debate Detail page (‘/tell_me/documents/:document_title/debates/:debate_id’)
  * Show debate comments
  * Get debate comment as user input
  * Click ‘Confirm’ button to post comment (input)

* 11.Debate Create page (‘/tell_me/documents/:document_title/debates/create’)
  * Create debate
  * Get debate title and debate content as user input
  * Click ‘Confirm’ to create new document with current user inputs, and navigate to that debate’s Debate Detail page

* 12.Hear Us page (‘/hear_us’)
  * Search petition
  * Show petitions 5 top voted and the 5 latest petitions are listed. 
  * Click on any ‘Category’ button to only show petitions of that corresponding category
  * Click ‘New’ button to navigate to Petition Create Page
  * Click ‘Mine’ button to navigate to My Petition page
  * Click ‘+’ button to navigate to Petition List page

* 13.Petition Search page (‘/hear_us/search’)
  * Show search results
  * If no results exist, recommend user to create new petition
  * If result exists, show available petitions
  * Available petitions can be organized in specific orders (such as latest, top votes, etc.) by pressing on corresponding tabs 
  * Click ‘Create’ to navigate to Petition Create page

* 14.Petition List page (‘/hear_us/petitions’)
  * Show petitions
  * Click on any ‘Category’ button to only show petitions of that corresponding category
  * Petitions are listed depending on current tab. Tabs include: ‘Latest’, ‘Top Votes’, ‘Almost Due’

* 15.Petition Detail page (‘/hear_us/:petition_id’)
  * Show chosen petition, its details, its progress status and vote number
  * Show statistics of chosen petition votes
  * Get Petition Comment as user input`
  * Show comments of chosen petition
  * Click ‘More Statistics’ to navigate to Petition Statistic page
  * Click ‘Copy’ button to copy distribution link of current petition
  * Click ‘Vote’ button to vote to chosen petition

* 16.Petition Create page (‘/hear_us/create’)
  * Create new petition
  * Get petition title, content, category, link and tag as user inputs
  * Click ‘Confirm’ button to create new petition and navigate to that petition’s Petition Detail page

* 17.My Petition page (‘/hear_us/my_petition/:user_id)
  * Show petitions created by current user
  * Click petition title to navigate to that petition’s Petition Detail page
  * Click ‘New’ button to navigate to Petition Create page

* 18.Petition Statistic page (‘/hear_us/:petition_id/statistics’)
  * Show pie chart/graphs of votes depending on gender, college, entrance year
  * Click ‘Download’ button to download those statistics in an excel form

### Axios
Below is the axios design.

*Axios Diagram

The views are listed on the left hand side (frontend), and related models are listed on the right hand side (backend). Rightward arrows represent http requests with user inputs from the view, and leftward arrows represent http responses with data from the model. Above the arrows are the API that the controller uses to transfer JSON data (located below the arrow).

## Design Details
### <Frontend Design>
### Frontend Component
Here is frontend components, subcomponents, and action creators. The attributes and the methods of each component are listed in each box.

*Frontend Component Diagram

### Frontend Algorithms

#### Components
*For pages that needed to be signed in(PetitionCreate, MyPetition, DebateCreate)
- ngOnInit() : Check user is signed in, if not redirect to SnuVoice page

* 1. SnuVoice
  * onClickTellMeButton() : Redirect to TellMe page
  * onClickHearUsButton() : Redirect to HearUs page
* 2. SignUp
  * onChangeEmailInput() : Change state.email(string) according to the input(email) user wrote, and check it is SnuMail or not.
  * onChangeVerifyCodeInput() : Change state.verifyCode according to the input(verify code) user wrote, and check it is right or not.
  * onChangePasswordConfirmInput() : Change state.passwordConfirm according to the input user wrote, and check it is same with the password or not.
  * onChangeNicknameInput() : Change state.Nickname according to the input(nickname) user wrote and check the nickname already exists or not.
  * onChangeGenderRadioButton() : Change state.genderRadio according to the gender user selected.
  * onChangeStatusRadioButton() : Change state.statusRadio according to the status user selected.
  * onChangeStudentRadioButton() : Change state.studentRadio according to the student(?) user selected.
  * onChangeDepartmentSelect(): Change state.selectedDepartment according to the Department user selected.
  * onChangeMajorSelect() : Change state according.selectedMajor to the Major user selected.
  * onClickAgreeToTermsChekcBox() : Change state.agreeToTerms if true to false, or vice versa.
  * onClickVerifyButton() : Check the email exists at the user list, and if not, send verify code to the email user wrote.
  * onClickSignUpConfirmButton() : Check all the inputs are correct. If they’re correct add new User, and Redirect to SnuVoice page. If not, alert which input is wrong.
  * onClickBackButton() : Redirect to SnuVoice page

* 3. TellMe
  * onClickSearchConfirmButton() : Search the document according to search_input user typed. If exists, redirect to that DocumentDetail page. Else, redirect to DocumentSearchFail page
  * onClickCreateButton() : Redirect to DocumentCreate page.

* 4. DocumentSearchFail
  * onClickSearchConfirmButton() : Search the document according to search_input user typed. If exists, redirect to that DocumentDetail page. Else, redirect to DocumentSearchFail page
  * onClickCreateButton() : Redirect to DocumentCreate page.

* 5.DocumentDetail
  * mdToText() – Change Mark Down to Text (works while first rendering)
  * onClickEditButton() – Redirect to DocumentEdit page of the document user is in
  * onClickDebateButton() – Redirect to DebateList of the document

* 6. DocumentCreate / DocumentEdit
  * mdToText() – Change Mark Down to Text (works when user clicks preview_tab _button)
  * onClickDocumentConfirmButton() – Finish creating/editing the document and Redirect to the DocumentDeail page
  * onClickDocumentCancelButton() – Redirect to the page user was in without saving
  * onClickPhotoButton() – Redirect to PhotoUpload page
  * onClickTabButton() – Write tab to Preview tab or vice versa.

* 7. PhotoUpload
  * mdToText() – Change Mark Down to Text (works when user clicks preview_content_tab _button)
  * onClickPhotoConfirmButton() – Finish uploading the photo, and Redirect to the page the user was in.
  * onClickPhotoTabButton() – Edit Photo Tab to Preview tab or vice versa.
  * onClickContentTabButton()– Write Content Tab to Preview Content Tab or vice versa
  * onClickSelectButton() – Upload the photo.(헷갈린다)

* 8. DebateList
  * onClickDeabteTitleButton() – Redirect to DebateDetail page that user clicked.
  * onClickNewDebateButton() – Redirect to DebateCreate page

* 9. DebateCreate
  * onClickDebateConfirmButton() – Finish creating the debate and Redirect to the DebateDetail page.
  * onClickDebateCancelButton() – Redirect to the page user was in without saving

* 10. DebateDetail
  * onClickCommentConfirmButton() – Add comment

* 11. HearUs
  * onClickSearchConfirmButton() : Search the petition according to search_input user typed and Redirect to PetitionList page
  * onClickCreateButton() – Redirect to PetitionCreate page
  * onClickDetailButton() – Redirect to PetitionDetail page
  * onClickListButton() – Redirect to PetitionList page.
  * onClickMyPetititonButton() – Redirect to MyPetition page
  * onClickCategoryButton() – Show petitions according to the category user clicked.

* 12. PetitionList / PetitionSearch
  * onClickSearchConfirmButton() : Search the petition according to search_input user typed and Redirect to PetitionList page
  * onClickCreateButton() – Redirect to PetitionCreate page
  * onClickDetailButton() – Redirect to PetitionDetail page
  * onClickMyPetititonButton() – Redirect to MyPetition page
  * onClickCategoryButton() – Show petitions according to the category user clicked.
  * onClickListNumberButton() – Show petitions according to the Number user clicked(뭘 써야할지 모르겠누)
  * onClickPetitionTabButton() – Ongoing Petition Tab to Finished Petition Tab or vice versa
  * onClickPetitionOrderTabButton() – Sort petitions according to the button user clicked.

* 13. MyPetition
  * onClickSearchConfirmButton() : Search the petition according to search_input user typed and Redirect to PetitionList page
  * onClickCreateButton() – Redirect to PetitionCreate page
  * onClickDetailButton() – Redirect to PetitionDetail page
  * onClickListNumberButton() – Show petitions according to the Number user clicked(뭘 써야할지 모르겠누)

* 14. PetitionDetail
  * onClickCopyButton() – copy the url of the page
  * onClickListNumberButton() – Show comments according to the Number user clicked(뭘 써야할지 모르겠누)
  * onClickVoteButton() – Vote to the petition
  * onClcikStatButton() – Redirect to PetitionStatistic page

* 15. PetitionCreate
  * onClickAgreeToTermsCheckbox() – Change state of the checkbox
  * onClickCategorySelect() – Change category of the petition
  * onClickLinkAddButton() – Add link to the petition
  * onClickLinkDeleteButton() – Delete the link that user chose
  * onClickTagAddButton() – Add tag to the petition
  * onClickTagDeleteButton() – Delete the tag that user chose
  * onClickPetitionConfirmButton() – Finish creating the petition and Redirect to the PetitionDetail page.
  * onClickPetitionCancelButton() – Redirect to the page user was in without saving

* 16. PetitionStatistic
  * onClickTrendsCheckbox() – Change the element of the trend graph.
  * onClickDownloadButton() – Download the Excel file about more specified statistic

#### Subcomponents

* 1. UpperBar
  * onClickSignInButton() : Check email and pw exists. If exists sign in or, alert “Email or Password is wrong”
  * onClickSignUpButton() : Redirect to SingUp page.
  * onClickSignOutButton() : Sign out… 머라 쓰누
  * onClickCrossOverButton() : If user is in tell-me, redirect to HearUs page., if user is in hear-us redirect to TellMe page.

#### ActionCreators
*Not yet

### Frontend Relation
Here are the relations between components.

*Component Relation Diagram

Here are the relations between reducers and components.

*Reducers Relation Diagram

## <Backend Design>
In the backend design, we use models from MVC.

Detailed specifications of RESTful APIs are as following:
### Backend APIs
| Model | API | GET | POST | PUT | DELETE
| :---: | :---: | :---: | :---: | :---: | :---: | 
| User | /sign_up | X | Create new User | X | X |
| | /sign_in | X | Log in | X | X |
| | /sign_out | Log Out | X | X | X |
| | /user/:user_id | Get specific User | X | X | X |
| | /user/:user_email | Get specific User | X | X | X |
| | /user/:user_student_id | Get specific User | X | X | X |
| | /user/:user_nickname | Get specific User | X | X | X |
| Document | /document | X | Create new Document | X | X | 
| | /document/:document_id | Get specific Document | X | Edit Document | X |
| Photo | /photo | X | Create new Photo | X | X | 
| | /photo/:photo_title | Get specific Photo | X | Edit Photo | X |
| Debate | /document/:document_id/debate | Get debates of specific Document | Create new Debate | X | X |  
| | /document/:document_id/debate/:debate_id | Get specific debate | X | X | X |
| Debate Comment | /debate/:debate_id | Get comments of specific Debate | Create new Debate Comment | X | X | 
| Petition | /petition | X | Create new Petition | X | X | 
| | /petition/:category/vote | Get petitions by vote number of specific category | X | X | X |
| | /petition/:category/vote | Get petitions by deadline of specific category | X | X | X |
| | /petition/:petition_id | Get specific petition | X | X | X |
| Petition Comment | /petition/:petition_id/comment | Get comments of specific Petition | Create new Petition Comment | X | X |
| *Statistics | | | | | | 
*Detailed specifications of RESTful APIs of statistic will be discussed later.

## Implementation Plan
Our implementation plan gives the division of work into sprints and people. Implementation plan is described based on the code similarity and each page related to user story. (e.g. List / Create & Edit / Detail)
![aaaaa](https://user-images.githubusercontent.com/48665246/67035783-498cf700-f155-11e9-8f1b-ee4381e2863a.PNG)

The dependencies between tasks plays an important part in determining the order of development. The division is according to the difficulties of tasks and the estimates of the time for tasks. First, the difficulties of tasks are expressed as numbers between 1 and 5. Second, the estimates of the time for tasks are in days.

### Implementation Plan
| Feature | Difficulties(1~5) | Times(Days) | Sprints | Person | Challenge |
| :---: | :---: | :---: | :---: | :---: | :---: | 
| Sign up | 2 | 1 | 2 | 김기완 | Mail Verification |
| Main | 1 | 1 | 2 | 김기완 | |
| Debate List | 1 | 1 | 3 | 김기완 | |
| Petition List | 2 | 1 | 3 | 김기완 | |
| Comment Component | 1 | 1 | 3 | 김기완 | |
| My Petition | 1 | 1 | 3 | 김기완 | |
| Document Create | 2 | 1 | 3 | 허동석,## Document Revision History
* Rev. 1.0 2019-09-24 - initial version

## Members
허동석 , 김기완 , 이동현 , 서정록

## System Architecture
This is simple diagram about our overall architecture.
![All System arch](https://user-images.githubusercontent.com/48665246/67032833-5f97b900-f14f-11e9-816c-4111e50cb0d5.png)

We will use React and Redux for frontend view, and use Django for backend model. User can use our service by http request to our frontend. Our frontend accept that http request and parse data by json to send request to backend. Our backend take request and send data to frontend, then frontend receive http response to user.
 
We use a lot of views/models, so we explain them each other.

### Model
![System Architecture Model](https://user-images.githubusercontent.com/48665246/67032884-7807d380-f14f-11e9-8eb7-a1c3c9673e7b.png)
This is relation schema diagram about our architecture’s models. There are 7 models in our architecture. Bold attributes are primary key, and others are foreign keys.

User is our model to store our customer’s information. It is used for authorization, writing, statistics, and so on. User’s id is used a lot as a author checker.

Tell Me uses 4 models, Document, photo, debate, debate comment. Hear Us uses 2 models, Petition, Petition Comment. These models are related each others as you can see in the diagram.

### View
Here is user interface for view design.

*View Diagram

Description of functionality and requirements for each page:

* 1.Main page (‘/’)
  * Sign in
  * Click ‘TELL ME’ button to navigate to Tell Me page
  * Click ‘HEAR US’ button to navigate to Hear Us page

* 2.Sign Up page (‘/sign_up’)
  * Sign up a new user
  * Get email, password, nickname, gender, role??? as user inputs
  * If role??? is ‘Student’, user must additionally input Student ID, Department and major

* 3.Tell Me page (‘/tell_me’)
  * Search document
  * Explanation: describe Tell Me service and explain website rules

* 4.Document Search Fail page (‘/tell_me/search_fail’)
  * Search document
  * Recommend user to create new document

* 5.Document Detail page (‘/tell_me/documents/:document_title’)
  * Search document
  * Show title and content of searched document
  * Click ‘Edit’ button to navigate to Document Edit page
  * Click ‘Debate’ button to navigate to Debate List page

* 6.Document Create page (‘/tell_me/create’)
  * Create new document
  * Get document title, content as user inputs
  * There are two tabs, ‘Write’ and ‘Preview’
  * ‘Write’ tab show current inputs, and inputs are changeable
  * ‘Preview’ tab shows preview of current user inputs as if shown in Document Detail page
  * Click ‘Add Photo’ button to navigate to Photo Upload page
  * Click ‘Confirm’ button to create new document with current user inputs, and navigate to that document’s Document Detail page

* 7.Document Edit page (‘tell_me/documents/:document_title/edit’)
  * Edit existing document
  * Functions and requirements are same as Document Create page, except title and content input textareas are already filled with existing document’s title and content

* 8.Photo Upload page (‘/tell_me/photo’)
  * Upload photo
  * Allow selectively blurring out parts of photo (faces and texts)
  * Get photo image file, photo title, and photo explanation as user inputs
  * Once photo is input, There are two tabs for Photo Preview, ‘Original’ and ‘Preview’
  * In ‘Original’, the photo is shown with white rectangles over any faces/texts detecting in the photo (using OCR based ML)
  * If a rectangle is clicked, it becomes red
  * In ‘Preview’ tab, if any rectangle is clicked in ‘Original’, the corresponding area covered by that rectangle is now blurred, and the rectangle is not visible 
  * Click ‘Confirm’ button to navigate back to Document Edit page. Now, there is a link of the uploaded image (usable when writing document content) below the ‘Upload Photo’ button

* 9.Debate List page (‘/tell_me/documents/:document_title/debates’)
  * Show list of debates about chosen document
  * Click on debate title to navigate to corresponding debate’s Debate Detail page
  * Click ‘New’ button to navigate to Debate Create page

* 10.Debate Detail page (‘/tell_me/documents/:document_title/debates/:debate_id’)
  * Show debate comments
  * Get debate comment as user input
  * Click ‘Confirm’ button to post comment (input)

* 11.Debate Create page (‘/tell_me/documents/:document_title/debates/create’)
  * Create debate
  * Get debate title and debate content as user input
  * Click ‘Confirm’ to create new document with current user inputs, and navigate to that debate’s Debate Detail page

* 12.Hear Us page (‘/hear_us’)
  * Search petition
  * Show petitions 5 top voted and the 5 latest petitions are listed. 
  * Click on any ‘Category’ button to only show petitions of that corresponding category
  * Click ‘New’ button to navigate to Petition Create Page
  * Click ‘Mine’ button to navigate to My Petition page
  * Click ‘+’ button to navigate to Petition List page

* 13.Petition Search page (‘/hear_us/search’)
  * Show search results
  * If no results exist, recommend user to create new petition
  * If result exists, show available petitions
  * Available petitions can be organized in specific orders (such as latest, top votes, etc.) by pressing on corresponding tabs 
  * Click ‘Create’ to navigate to Petition Create page

* 14.Petition List page (‘/hear_us/petitions’)
  * Show petitions
  * Click on any ‘Category’ button to only show petitions of that corresponding category
  * Petitions are listed depending on current tab. Tabs include: ‘Latest’, ‘Top Votes’, ‘Almost Due’

* 15.Petition Detail page (‘/hear_us/:petition_id’)
  * Show chosen petition, its details, its progress status and vote number
  * Show statistics of chosen petition votes

* 16.Petition Create page (‘/hear_us/create’)
  * Create new petition
  * Get petition title, content, category, link and tag as user inputs
  * Click ‘Confirm’ button to create new petition and navigate to that petition’s Petition Detail page

* 17.My Petition page (‘/hear_us/my_petition/:user_id)
  * Show petitions created by current user
  * Click petition title to navigate to that petition’s Petition Detail page
  * Click ‘New’ button to navigate to Petition Create page

* 18.Petition Statistic page (‘/hear_us/:petition_id/statistics’)
  * Show pie chart/graphs of votes depending on gender, college, entrance year
  * Click ‘Download’ button to download those statistics in an excel form

### Axios
Below is the axios design.

*Axios Diagram

The views are listed on the left hand side (frontend), and related models are listed on the right hand side (backend). Rightward arrows represent http requests with user inputs from the view, and leftward arrows represent http responses with data from the model. Above the arrows are the API that the controller uses to transfer JSON data (located below the arrow).

## Design Details
### <Frontend Design>
### Frontend Component
Here is frontend components, subcomponents, and action creators. The attributes and the methods of each component are listed in each box.

*Frontend Component Diagram

### Frontend Algorithms

#### Components
*For pages that needed to be signed in(PetitionCreate, MyPetition, DebateCreate)
- ngOnInit() : Check user is signed in, if not redirect to SnuVoice page

* 1. SnuVoice
  * onClickTellMeButton() : Redirect to TellMe page
  * onClickHearUsButton() : Redirect to HearUs page
* 2. SignUp
  * onChangeEmailInput() : Change state.email(string) according to the input(email) user wrote, and check it is SnuMail or not.
  * onChangeVerifyCodeInput() : Change state.verifyCode according to the input(verify code) user wrote, and check it is right or not.
  * onChangePasswordConfirmInput() : Change state.passwordConfirm according to the input user wrote, and check it is same with the password or not.
  * onChangeNicknameInput() : Change state.Nickname according to the input(nickname) user wrote and check the nickname already exists or not.
  * onChangeGenderRadioButton() : Change state.genderRadio according to the gender user selected.
  * onChangeStatusRadioButton() : Change state.statusRadio according to the status user selected.
  * onChangeStudentRadioButton() : Change state.studentRadio according to the student(?) user selected.
  * onChangeDepartmentSelect(): Change state.selectedDepartment according to the Department user selected.
  * onChangeMajorSelect() : Change state according.selectedMajor to the Major user selected.
  * onClickAgreeToTermsChekcBox() : Change state.agreeToTerms if true to false, or vice versa.
  * onClickVerifyButton() : Check the email exists at the user list, and if not, send verify code to the email user wrote.
  * onClickSignUpConfirmButton() : Check all the inputs are correct. If they’re correct add new User, and Redirect to SnuVoice page. If not, alert which input is wrong.
  * onClickBackButton() : Redirect to SnuVoice page

* 3. TellMe
  * onClickSearchConfirmButton() : Search the document according to search_input user typed. If exists, redirect to that DocumentDetail page. Else, redirect to DocumentSearchFail page
  * onClickCreateButton() : Redirect to DocumentCreate page.

* 4. DocumentSearchFail
  * onClickSearchConfirmButton() : Search the document according to search_input user typed. If exists, redirect to that DocumentDetail page. Else, redirect to DocumentSearchFail page
  * onClickCreateButton() : Redirect to DocumentCreate page.

* 5.DocumentDetail
  * mdToText() – Change Mark Down to Text (works while first rendering)
  * onClickEditButton() – Redirect to DocumentEdit page of the document user is in
  * onClickDebateButton() – Redirect to DebateList of the document

* 6. DocumentCreate / DocumentEdit
  * mdToText() – Change Mark Down to Text (works when user clicks preview_tab _button)
  * onClickDocumentConfirmButton() – Finish creating/editing the document and Redirect to the DocumentDeail page
  * onClickDocumentCancelButton() – Redirect to the page user was in without saving
  * onClickPhotoButton() – Redirect to PhotoUpload page
  * onClickTabButton() – Write tab to Preview tab or vice versa.

* 7. PhotoUpload
  * mdToText() – Change Mark Down to Text (works when user clicks preview_content_tab _button)
  * onClickPhotoConfirmButton() – Finish uploading the photo, and Redirect to the page the user was in.
  * onClickPhotoTabButton() – Edit Photo Tab to Preview tab or vice versa.
  * onClickContentTabButton()– Write Content Tab to Preview Content Tab or vice versa
  * onClickSelectButton() – Upload the photo.(헷갈린다)

* 8. DebateList
  * onClickDeabteTitleButton() – Redirect to DebateDetail page that user clicked.
  * onClickNewDebateButton() – Redirect to DebateCreate page

* 9. DebateCreate
  * onClickDebateConfirmButton() – Finish creating the debate and Redirect to the DebateDetail page.
  * onClickDebateCancelButton() – Redirect to the page user was in without saving

* 10. DebateDetail
  * onClickCommentConfirmButton() – Add comment

* 11. HearUs
  * onClickSearchConfirmButton() : Search the petition according to search_input user typed and Redirect to PetitionList page
  * onClickCreateButton() – Redirect to PetitionCreate page
  * onClickDetailButton() – Redirect to PetitionDetail page
  * onClickListButton() – Redirect to PetitionList page.
  * onClickMyPetititonButton() – Redirect to MyPetition page
  * onClickCategoryButton() – Show petitions according to the category user clicked.

* 12. PetitionList / PetitionSearch
  * onClickSearchConfirmButton() : Search the petition according to search_input user typed and Redirect to PetitionList page
  * onClickCreateButton() – Redirect to PetitionCreate page
  * onClickDetailButton() – Redirect to PetitionDetail page
  * onClickMyPetititonButton() – Redirect to MyPetition page
  * onClickCategoryButton() – Show petitions according to the category user clicked.
  * onClickListNumberButton() – Show petitions according to the Number user clicked(뭘 써야할지 모르겠누)
  * onClickPetitionTabButton() – Ongoing Petition Tab to Finished Petition Tab or vice versa
  * onClickPetitionOrderTabButton() – Sort petitions according to the button user clicked.

* 13. MyPetition
  * onClickSearchConfirmButton() : Search the petition according to search_input user typed and Redirect to PetitionList page
  * onClickCreateButton() – Redirect to PetitionCreate page
  * onClickDetailButton() – Redirect to PetitionDetail page
  * onClickListNumberButton() – Show petitions according to the Number user clicked(뭘 써야할지 모르겠누)

* 14. PetitionDetail
  * onClickCopyButton() – copy the url of the page
  * onClickListNumberButton() – Show comments according to the Number user clicked(뭘 써야할지 모르겠누)
  * onClickVoteButton() – Vote to the petition
  * onClcikStatButton() – Redirect to PetitionStatistic page

* 15. PetitionCreate
  * onClickAgreeToTermsCheckbox() – Change state of the checkbox
  * onClickCategorySelect() – Change category of the petition
  * onClickLinkAddButton() – Add link to the petition
  * onClickLinkDeleteButton() – Delete the link that user chose
  * onClickTagAddButton() – Add tag to the petition
  * onClickTagDeleteButton() – Delete the tag that user chose
  * onClickPetitionConfirmButton() – Finish creating the petition and Redirect to the PetitionDetail page.
  * onClickPetitionCancelButton() – Redirect to the page user was in without saving

* 16. PetitionStatistic
  * onClickTrendsCheckbox() – Change the element of the trend graph.
  * onClickDownloadButton() – Download the Excel file about more specified statistic

#### Subcomponents

* 1. UpperBar
  * onClickSignInButton() : Check email and pw exists. If exists sign in or, alert “Email or Password is wrong”
  * onClickSignUpButton() : Redirect to SignUp page.
  * onClickSignOutButton() : Sign out… 머라 쓰누
  * onClickCrossOverButton() : If user is in tell-me, redirect to Hear Us page., if user is in hear-us redirect to Tell Me page.

#### ActionCreators
*Not yet

### Frontend Relation
Here are the relations between components.

*Component Relation Diagram

Here are the relations between reducers and components.

*Reducers Relation Diagram

## <Backend Design>
In the backend design, we use models from MVC.

Detailed specifications of RESTful APIs are as following:
### Backend APIs
| Model | API | GET | POST | PUT | DELETE
| :---: | :---: | :---: | :---: | :---: | :---: | 
| User | /sign_up | X | Create new User | X | X |
| | /sign_in | X | Log in | X | X |
| | /sign_out | Log Out | X | X | X |
| | /user/:user_id | Get specific User | X | X | X |
| | /user/:user_email | Get specific User | X | X | X |
| | /user/:user_student_id | Get specific User | X | X | X |
| | /user/:user_nickname | Get specific User | X | X | X |
| Document | /document | X | Create new Document | X | X | 
| | /document/:document_id | Get specific Document | X | Edit Document | X |
| Photo | /photo | X | Create new Photo | X | X | 
| | /photo/:photo_title | Get specific Photo | X | Edit Photo | X |
| Debate | /document/:document_id/debate | Get debates of specific Document | Create new Debate | X | X |  
| | /document/:document_id/debate/:debate_id | Get specific debate | X | X | X |
| Debate Comment | /debate/:debate_id | Get comments of specific Debate | Create new Debate Comment | X | X | 
| Petition | /petition | X | Create new Petition | X | X | 
| | /petition/:category/vote | Get petitions by vote number of specific category | X | X | X |
| | /petition/:category/vote | Get petitions by deadline of specific category | X | X | X |
| | /petition/:petition_id | Get specific petition | X | X | X |
| Petition Comment | /petition/:petition_id/comment | Get comments of specific Petition | Create new Petition Comment | X | X |
| *Statistics | | | | | | 
*Detailed specifications of RESTful APIs of statistic will be discussed later.

## Implementation Plan
Our implementation plan gives the division of work into sprints and people. Implementation plan is described based on the code similarity and each page related to user story. (e.g. List / Create & Edit / Detail)
![1212](https://user-images.githubusercontent.com/48665246/67036896-688c8880-f157-11e9-9d02-01cae8c77e4d.PNG)

The dependencies between tasks plays an important part in determining the order of development. The division is according to the difficulties of tasks and the estimates of the time for tasks. First, the difficulties of tasks are expressed as numbers between 1 and 5. Second, the estimates of the time for tasks are in days.

### Implementation Plan
| Feature | Difficulties(1~5) | Times(Days) | Sprints | Person | Challenge |
| :---: | :---: | :---: | :---: | :---: | :---: | 
| Sign up | 2 | 1 | 2 | 김기완 | Mail Verification |
| Main | 1 | 1 | 2 | 김기완 | |
| Debate List | 1 | 1 | 3 | 김기완 | |
| Petition List | 2 | 1 | 3 | 김기완 | |
| Comment Component | 1 | 1 | 3 | 김기완 | |
| My Petition | 1 | 1 | 3 | 김기완 | |
| Document Create | 2 | 1 | 3 | 허동석,서정록 | Markdown Handling |
| Petition Create | 2 | 1 | 3 | 허동석 | |
| Debate Create | 1 | 1 | 3 | 허동석 | |
| Document Edit | 1 | 1 | 3 | 허동석 | |
| Photo Create | 3 | 2 | 3 | 허동석,서정록 | File Upload |
| Document Detail | 2 | 1 | 3 | 이동현,서정록 | Markdown Handling |
| Petition Detail | 1 | 1 | 3 | 이동현 | |
| Debate Detail | 1 | 1 | 3 | 이동현 | |
| Statistics | 5 | 14 | 4 | 김기완,허동석 | Making Charts, Export Excel | 
| Photo Blur (ML) | 5 | 14 | 4 | 서정록,이동현 | ML Visualize | 
| Testing | 4 | 10 | 5 | 김기완,허동석,서정록,이동현 | |
| Design | 3 | 12 | 5 | 김기완,허동석,서정록,이동현 | |

## Testing
### Unit Testing

Every components and modules should be tested. In each sprint, we would test implemented modules by following frameworks. We expect the code coverage is over 90%.

- React: Jest & Enzyme
- Django: Python unit test
### Functional Testing

Every APIs should be tested. We will use following frameworks and mock data to test. In sprint 3, we would cover test RESTful API about authentication, document, debate, comment and photo. We would also test API about reply.

- React: Jest & Enzyme
- Django: Python unit test
### Acceptance & Integration Testing

Since Cucumber automatically maps user stories into tests for user and provides testing without a human in the loop to perform the actions, we would use Cucumber for acceptance testing. We already wrote user stories in sprint 1. We would test them in sprint 5. For integration testing, we will use Travis CI.

- Acceptance Testing: Cucumber
- Integration Testing: Travis CI