## Document Revision History
* Rev. 1.0 2019-09-24 - initial version
* Rev. 1.1 2019-10-06 - project sprint 1

## Project Abstract
_SNU VOICE_ collects SNU students’ voice. The attempts of SNU students to gather their opinions and share their information through various methods (student council, school media, school organizations) have persisted, but most have been futile and lacking in quality. To solve this problem, _SNU VOICE_ uses two microphones, _Tell Me_ and _Hear Us_, to gather, deliver, and store the voices and opinions of SNU students in a permanent, accessible form. _Tell Me_ is a wiki service only for SNU. In _Tell Me_, you will be able to access any SNU-related information. Freshmen, exchange students, those interested in double major/minor can all visit _Tell Me_ to access the newest, temporary, verified SNU-related information. _Hear Us_ is a petition service devoted to SNU. _Hear Us_ can gather the opinion of many to create a single, consistent voice that represents the student body. _Hear Us_ also offers statistical data and visual representations of vote results.

## Customer
<table>
    <thead>
        <tr>
            <th></th>
            <th><i>Tell Me</i></th>
            <th><i>Hear Us</i></th>
        </tr>
    </thead>
    <tbody>
        <tr align=center>
            <td rowspan=2>Main target audience</td>
            <td colspan=2>All SNU students</td>
        </tr>
        <tr valign=top>
            <td>
                <ul>
                    <li>Freshmen who lack campus-related knowledge</li>
                    <li>Students interested in going to exchange and/or double major</li>
                    <li>Students who don’t know specific administrative procedures for specific tasks</li>
                    <li>Those searching for a student circle that fits them</li>
                    <li>Those who wish to see campus issues (social, academic) in one simple format</li>
                    <li>Students who want to search for quality information in a swift manner</li>
                    <li>Students who want to share information that they know</li>
                </ul>
            </td>
            <td>
                <ul>
                    <li>Those who want to collect the voices and opinions of the students (concerning a social issue) </li>
                    <li>Those who want to send support to students raising their opinions</li>
                    <li>Students curious about which in-campus issues receive how much support</li>
                    <li>Student press that needs statistical data for news reports</li>
                    <li>Students who want to make a better SNU</li>
                </ul>
            </td>
        </tr>
        <tr align=center>
            <td rowspan=2>Sub-target audience</td>
            <td colspan=2>Constituent/non-constituent members interested in SNU</td>
        </tr>
        <tr valign=top>
            <td>
                <ul>
                    <li>(Non SNU, young) students who want to indirectly experience SNU through information posted by SNU students</li>
                    <li>Those who need detailed/subjective information about SNU</li>
                    <li>Faculty members that wish to share SNU-related information</li>
                    <li>Those who want to know more about SNU</li>
                </ul>
            </td>
            <td>
                <ul>
                    <li>Campus organizations that want to know the students’ demands opinions</li>
                    <li>Those curious about which in-campus issues receive how much support</li>
                    <li>(Off campus) Press that needs statistical data for news reports</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>

## Competitive Landscape
###  _Tell Me_
|  | _Tell Me_ | SNU PEDIA | Campus Community | Facebook Community | Student Council Bulletin | School Homepage | Namu.wiki | Offline Conversation
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Only for SNU? | O | O | O | O | O | O |   |   |
| Permanent? | O |   | O |   |   | O | O |   |
| Accessible? | O |   | O | O | O | O | O |   |
| Time and effort efficient in collecting/creating information? | O |   |   |   |   |   | O |   |
| Contain subjective opinions? | O |   | O | O |   |   | O | O |
| Are information verified by the mass? | O |   |   |   |   |   | O |   |
| Can user selectively blur out faces/texts when uploading photos (using ML-based technology)? | O |   |   |   |   |   |   |   |

#### Strongest Competitor: Namu.wiki
Namu.wiki is undeniably a great wiki service, but its broad scope of content often leads to lower quality and quantity in information concerning smaller categories. All information about SNU, in specific, are only common knowledge that are essentially useless for actual SNU members. Hence _Tell Me_ will focus its contents on SNU and SNU members, creating a permanent, accessible wiki platform that also holds some extent of subjective opinions (verified by the members). These specific traits will be able to satisfy the needs of SNU members unsolvable by other information platforms.

###  _Hear Us_
|  | _Hear Us_ | Wallposter | Student Council | Rally / Protest | Campus Community | Change.org | National Petition | Online Survey / Offline Signature
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Only for SNU? | O | O | O | O | O |   |   | O |
| Accessible? | O |   |   |   | O | O | O |   |
| Is support for a specific argument easily quantifiable? | O |   |   | O |   | O | O | O |
| Is personal information processed by a transparent, automated system? | O |   |   |   | O | O | O |   |
| Devoted to opinion expression? | O | O |   | O |   | O | O | O |
| Has utility? | O |   | O | O |   |   |   | O |
| Offers (visual) statistics? | O |   |   |   |   |   |   |   |

#### Strongest Competitor: National Petition
The National Petition site is a great web service, but its main principle is “The government answers to the people”; it focuses on issues of diverse fields and people. Posting in-campus issues on the National Petition site have been attempted but lacked utility, and such issues are relatively unrelated to the National Petition site’s principle. Rather, _Hear Us_ will focus on SNU and its members, creating an accessible “opinion expression/support” platform that further offers visual representation of vote statistics. Unlike the National Petition, where receiving the government’s answer is the main purpose, _Hear Us_ will concentrate on publicizing in-campus issues and collecting the SNU members’ voice into one.

## User Stories
### Case 1. Sign up
* Feature: Sign up for _SNU VOICE_ (valid for both _Tell Me_ and _Hear Us_).
* Actors: User(with an SNU mail account) who wants to use advanced functions in _SNU VOICE_. In this example, creating a petition in _Hear Us_.
* Precondition: User has an SNU mail account.
* Trigger: User clicks on the "Sign Up" button on the upper-right side of the _SNU VOICE_ main page.
* Scenario:
  * User wants SNU to open Sadang shuttle bus route on the way to 301 building, hence decides to sign up for _SNU VOICE_ to create a petition.
  * User goes to the main page of _SNU VOICE_ by entering _SNU VOICE_ url on the website with his/her phone.
  * User clicks on the "Sign up" button on the upper-right side of the _SNU VOICE_ main page.
  * User reads the Terms of Use and Privacy Statement and clicks on the "Accept" button.
  * User fills the required form including ID(SNU email), password, password confirmation, nickname, first name, last name, gender, student id, major.
  * User checks email and nickname duplication and clicks "Done" button.
* Exceptions:
  * User does not fill all essential blanks and click "Done" button.
  * User does not execute email & nickname duplicate validation.
  * User does not get email authentication mail since SNU mail server is down.
* Acceptance Test:
  * User clicks on "Sign Up" button for sign up.
  * After filling the required form, user clicks on "Done" button and receives alert message "Successfully signed up!".
  * After user confirm the alert by clicking on "Confirm" button, the website redirects to the previous page right before the sign up page.
  * User's state is set to be logged in.

### Case 2. Sign in
* Feature: Sign in to _SNU VOICE_.
* Actors: Someone who wants to sign in to the site.
* Precondition: User must have signed up to the site.
* Trigger: User types Email, PW in the upper-right textarea and clicks on the "Sign In" button
* Scenario:
  * He/She wants to vote for petition, so clicks the "Vote" button.
  * But he/she is not signed in, so he/she decides to sign.
  * User types Email, PW in the textarea.
  * User clicks "Sign In" button.
  * User returns to the petition site and could now vote the petition.
* Exceptions:
  * User has not yet signed up, or had not typed appropriate Email or PW.
* Acceptance Test:
  * User types Email, PW in the textarea which is on the upper-right side of the page.
  * He/She clicks "Sign In" button on the right side of the text area.
  * He/She returns to the site he/she was on.
  * "Sign In" button changes to "Sign Out" and, textarea (for ID, PW) disappears.

### Case 3. _Tell Me_ search
* Feature: Search(Find) document about some information.
* Actors: Student who wants to find information about something.
* Precondition: None.
* Trigger: User types title and clicks on the “Search” button.
* Scenario:
  * Student who is soon entering college want to find information about “Freshman OT”(새내기 배움터). 
  * But he/she know none of the seniors, so he/she decide to search for that in _Tell Me_.
  * He/she types “Freshman OT” in search box, and clicks “Search” button.
* Exceptions:
  * User does not fill anything in the search field and clicks a button.
* Acceptance Test :
  * User clicks “Search” button when he/she fills out something.
  * If there is existing titled document, _Tell Me_ shows that(“Freshman OT” document).
  * If there isn’t existing titled document, _Tell Me_ alerts “There is no such document” and shows a “Create New Document” button (recommend to create document about the search).

### Case 4. _Tell Me_ edit document
* Feature: Edit document.
* Actors: Student who experienced inconvenience due to wrong info in an existing document (so wants to edit/correct).
* Precondition: None.
* Trigger: User clicks on the “Edit” button.
* Scenario:
  * Student searched the shuttle bus time table from the document "Shuttle".
  * He/She waited for the shuttle bus according to the info that he/she found.
  * But he/she wasted time because the info was wrong.
  * He/She didn’t want others to waste their time.
  * He/She searched the document "Shuttle" and clicked on the "Edit" button.
  * He/She edited the info according to MySNU.
  * He/She clicked on the "Done" button, and checks it is right.
* Exceptions:
  * No exception
* Acceptance Test:
  * User clicks on "Edit" button in the document to edit.
  * After editing the info, clicks on "Done" button and receives alert message "Successfully edited!"
  * User can check the edited info in the document.

### Case 5. _Tell Me_ create document
* Feature: Create a document in _Tell Me_.
* Actors: User who wants to create a document in _Tell Me_ to share information about procedure of entering double major.
* Precondition: None.
* Trigger: User clicks on the "Create New Document" button.
* Scenario:
  * User who majors in Computer Science started Business double major last year.
  * After user started double major, user decides to share information about the procedure of starting a double major.
  * User goes to _TELL ME_ main page, and clicks on the "Create New Document" button.
  * User writes title(Double major) and content(procedure of entering double major) in the textbox using markdown grammar.
  * User clicks on the "Confirm" button.
* Exceptions:
  * User does not input any information in the textbox.
  * A document with the same title already exists.
* Acceptance Test: 
  * User clicks on "Create New Document" button to create new document.
  * After filling the textbox with title and content, user clicks on "Confirm" button and receives alert message "Successfully created!"
  * After user confirm the alert by clicking on "Confirm" button, the website redirects to the page which shows the detail of the document.

### Case 6. _Tell Me_ create debate
* Feature: Create a debate forum in Hear Me.
* Actors: User who wants to create a debate of a certain document.
* Precondition: User should be logged in.
* Trigger: Clicks the "Debate" button to see list of ongoing debates; if there is no debate topic the user wants, clicks on the "Create New Debate" button.
* Scenario:
  * User wants to get other users' opinions of which photo to upload as a main photo of "College of Engineering" document.
  * User clicks the "Debate" button in the "College of Engineering" document page, and website redirects to the page which shows the list of the debates.
  * User checks that there is no debate about the main photo.
  * User clicks the "Create New Debate" button, and website redirects to the page which can create new debate.
  * User fills the required form including debate title and content.
  * User clicks the "Done" button.
* Exceptions:
  * A debate about the main photo already exists.
  * User does not fill all essential blanks and click "Done" button.
* Acceptance Test: 
  * User clicks the "Debate" button.
  * User clicks the "Create New Debate" button.
  * User fills the required form including debate title and content, then clicks the "Done" button.
  * The website redirects to the page which shows the list of the debates.

### Case 7. _Tell Me_ debate page
* Feature: Debate about the document.
* Actors: User who wants to chat with users who have different thoughts about a document.
* Precondition: Signed in to _SNU VOICE_.
* Trigger: Clicks the "Debate" button, finds the debate topic the user wants, debates with other users.
* Scenario:
  * User found a document that has some information that is different with his/her thought.
  * User wants to debate with other users with different thoughts, so he/she clicks the "Debate" button.
  * User is redirected to a page that has list of ongoing debates’ title about the document.
  * User finds the debate that he/she wants to join and clicks the title.
  * User is redirected to the page that shows former conversations in the debate.
  * User types how he/she thinks in the textarea at the bottom, and clicks “Done” button.
* Exceptions:
  * Debate could be only done by users who have signed in, but the user didn’t. or debate that user wants did not exist.
* Acceptance Test:
  * User clicks on the "Debate" button in the document.
  * User finds the debate that user wants and clicks the debate.
  * User watches chatting that had done with others.
  * User types how user thinks in the textarea at the bottom and clicks "Done" button.
  * User can check the claim that he/she posted right above the textarea.

### Case 8. _Tell Me_ upload photo
* Feature: Upload photo while making document.
* Actors: Student who wants to create document with photo file.
* Precondition: have photo file(user can upload image file only).
* Trigger: User clicks "Upload Image" button.
* Scenario:
  * Student wants to create document about ‘Graduation Photo’, and he/she wants to upload a related image.
  * He/she enters 'Graduation Photo' document create page, and he clicks ‘Upload Image’ button and is redirected to 'Upload Image' page.
  * Student picks photo, and he/she thinks that the photo needs to be blurred to secure identity of people in the photo.
  * He/she blurs photo by OCR and face detection feature using ML (which automatically create boxes on the face and words of the photo, and allow user to select which box to blur).
  * He/she writes title and description(content) of photo, and clicks "Confirm" button.
  * He/she returns to create document page, and continues editing other contents of document.
* Exceptions: File name couldn’t be identical. Content must have some texts.
  * If there are nothing to blur, photo blur feature is skipped. User picks other type of file such as text or video, when clicking "Upload Image" button.
* Acceptance Test:
  * If user confirms photo and write title/content right, he is redirected to the previous "Create Document" page and can use the photo in creating document.

### Case 9. _Hear Us_ search
* Feature: Search(find) specific petition.
* Actors: Student who wants to check if there is a petition in his/her interest.
* Precondition: None.
* Trigger: User types keyword in search bar and clicks on the "Search" button.
* Scenario: 
  * Student is interested in changing his/her major common room(과방).
  * Students wants to take action, but needs to check if such action is already in process.
  * Student types "과방" in the _Hear Us_ search text area, then clicks "Search" button.
* Exceptions:
  * If nothing is typed, nothing happens.
* Acceptance Test:
  * If an existing petition with the searched keyword exist, those petitions are listed.
  * If no petitions exist, _Hear Us_ alerts "There is no such petition" and there is a button below for "Create New Petition".

### Case 10. _Hear Us_ search petition by category
* Feature: Search petition by category.
* Actors: User who wants to find petition of specific category.
* Precondition: Petition of the category exists.
* Trigger: User clicks on the "More" button at the bottom of SNU _Hear Us_ main page, then clicks on the category he/she wants at the category tab.
* Scenario:
  * User wants to see petitions about "Human Rights" because he/she works at "인권국".
  * User clicks on the "More" button at bottom of the main page of _Hear Us_.
  * User finds "Human Rights" category at category tab on the top of the list page and clicks on it.
  * User identifies existing petitions, and he/she can also sort it by Top Votes, Latest by clicking "Top Votes", "Latest" button under the category tab.
* Exceptions:
  * None.
* Acceptance Test:
  * User clicks on the "More" button at bottom of the main page of _Hear Us_.
  * User is redirected to Petition lists page and sees list of petitions.
  * User clicks on "{category}" button he/she wants at the category tab.
  * User can identify which petitions of the category are ongoing.
  * User can sort it by Top Votes, Latest by clicking the Top Votes or Latest button under the category tab.
  * Petitions are sorted according to what the user has clicked. 


### Case 11. _Hear Us_ statistics
* Feature: View statistics of a certain petition in _Hear Us_
* Actors: User who wants to estimate SNU members' interest in certain issue within the school by viewing statistics of a certain petition in _Hear Us_.
* Precondition: Petition must exist.
* Trigger: User clicks on the "More Details" button in the detail page of a certain petition, right under the overview of statistics of the petition exists.
* Scenario:
  * User wants to see how much students majoring in Computer Science voted for the petition about Prof. A.
  * User clicks on the "More Details" button in the detail page of the petition, right under the overview of statistics of the petition exists.
  * User identifies how much Computer Science students voted by looking at the chart and data in the "Major" tab.
* Exceptions:
  * None.
* Acceptance Test:
  * User clicks on the "More Details" button in the detail page of a certain petition, right under the overview of statistics of the petition.
  * User can identify chart and data in the "Major" tab.

### Case 12. _Hear Us_ vote
* Feature: Voting for an existing petition.
* Actors: One who wants to vote to a petition that he/she agrees with.
* Precondition: User must be logged in, petition must exist.
* Trigger: User clicks on the "Vote" button in his/her chosen petition.
* Scenario:
  * Someone found that his/her major room's air conditioner didn't work, and wants to fix this through raising awareness.
  * He/she visits _Hear Us_, and he finds an existing petition that matches his idea.
  * He logs in and clicks "Vote" button.
  * That petition's number of votes increase.
* Exceptions:
  * If he/she isn’t logged in, "Vote" button doesn't work.
* Acceptance Test:
  * User clicks "Vote" button while logged in.
  * The petition's number of votes increase by one.
  * User receives alert message "Successfully voted!".

### Case 13. _Hear Us_ new petition
* Feature: Create new petition.
* Actors: One who wants to gather the students’ voices and express it.
* Precondition: User must be logged in.
* Trigger: User clicks on the "New Petition" button.
* Scenario:
  * An SNU student feels uncomfortable due to long Sadang shuttle bus interval.
  * He/She notices that lots of his/her SNU friends feel the same thing, and decides to create new petition named "Please shorten Sadang shuttle bus interval."
  * He/she selects "traffic" category in the category tab at the top of the page.
  * He/She fills in "Content" about why SNU students want the school to shorten the Sadang shuttle bus interval.
  * If user wants, he/she types related link and tags in "link" and "tag" textarea (at the bottom of the page).
  * He/She clicks on the "Create" button.
  * New petition is created.
* Exceptions:
  * The user does not fill out all the required fields to create a petition (e.g. title, content).
* Acceptance Test:
  * (Given the user has filled out all required fields to create new petition).
  * When the user clicks on the "New Petition" Button, the user is redirected to the created petition page.

### Case 14. Sign Out
* Feature: Sign out of _SNU VOICE_ (log-out)
* User who (temporarily) finished using _SNU VOICE_.
* Precondition: User must be signed in.
* Trigger: User clicks on sign out button.
* Scenario:
  * User is logged in through another person’s computer.
  * After finished using _SNU VOICE_, user wants to sign out for security reasons.
  * User clicks on “Sign Out” button on the top right of the screen.
* Exceptions:
  * No exceptions, because if the user is not signed in, there will be no sign out button.
* Acceptance Tests:
  * Once sign-out button is pressed and successfully done, sign-out button is changed to a sign-in button.

## User Interface Requirements
![UI_1](https://user-images.githubusercontent.com/26313346/66265286-fd85ac80-e84e-11e9-809e-792ec53040e7.png)
![UI_2](https://user-images.githubusercontent.com/26313346/66265287-feb6d980-e84e-11e9-99d9-031aa107f0a5.jpg)