## Document Revision History
* Rev. 1.0 2019-09-24 - initial version
* Rev. 1.1 2019-10-06 - project sprint 1
* Rev. 1.2 2019-10-18 - project sprint 2
* Rev. 1.3 2019-12-14 - project sprint 6
* Rev. 1.4 2019-12-17 - project sprint 6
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
* Scenairio: User wants to Sign up for _SNU VOICE_ (valid for both _Tell Me_ and _Hear Us_).
* Acceptance Test:
  1. User is on the sign-up page
  2. When the user fills out all required fields (including SNU mail verification)
  3. The user clicks on the "Done" button
  4. The user account is created and sign-in automatically
  5. And the user is redirected to the page the user was in.
* Exceptions:
  * User does not fill all essential blanks(including SNU mail verification) and clicks "Done" button.
  * Then the user gets an alert to check inputs again.

### Case 2. Sign in
* Scenario : User wants to Sign in to _SNU VOICE_ to servied for registered user
* Acceptance Test:
  1. User is not logged in.
  2. When the user clicks "sign-in" button in the upper-bar.
  3. Modal that has inputs for email and password pops up the page
  4. The user fills inputs and clicks the "sign-in" button.
  5. The user is signed-in and modal disappears.
* Exceptions:
  * User has not yet signed up, or had not typed appropriate Email or PW.
  * Then the user sees the "Check you email or password" message.

### Case 3. Info Edit(sprint 6)
* Scenario : User wants to edit info, due to changing major extra.
* Acceptance Test:
  1. User is logged in.
  2. User clicks on the picture on the upper-bar, and clicks "Change profile"
  3. User redirects to info edit page.
  4. User changes information user wants and clicks confirm button.
  5. User's info successfully changed and redirects to the page user was in.
* Exceptions:
  * User does not change information properly and clicks confirm button.
  * User gets an alert "Check you inputs again"

### Case 4. _Tell Me_ search
* Scenario : User wants to Search(Find) document about some information.
* Accepntance Test:
  1. User fills the input with the info user wants and presses enter
  2. If document that has exact same title, the user redirects to the document page. 
  3. Or redirects to page that has document/photo list that includes the word in title or content.
* Exceptions:
  * User does not fill anything in the search field and clicks a button.
  * Then nothing happens

### Case 5. _Tell Me_ edit document
* Scenario: User wants to edit document.
* Acceptance Test:
  1. User is in the document detail page.
  2. The user wants to change the wrong info.
  3. The user clicks "edit" button.
  4. After changing the info, clicks the "Done" button
  5. The user redirects to the document page the user edited.
* Exceptions:
  * Other user edit the document while the user was editing. (_Case 6_.)

### Case 6. _Tell Me_ edit document - resolve conflict (sprint 5)
* Scenario: While user is editing document, other user edited it first. 
* Acceptance Test:
  1. User is in edit document test.
  2. User finishes editing and clicks confirm button.
  3. User gets an alert "Someone has edited it first."
  4. User could see current document(in the db) on left side, and textarea on the right side.
  5. User could see which part is different between two documents and resolves conflict.
  6. User clicks confirm button and redirects to the document detail page.
* Exception:
  * None

### Case 7. _Tell Me_ create document
* Scenario: User wants to create document.
* Acceptance Test:
  1. User is on the _TELL-ME_ main page
  2. User clicks on the "Create" button and redirects to document create page.
  3. User writes down title and content and clicks "Done" button.
  4. Documents is successfully created, and the user redirects to the document page.
* Exceptions:
  * User does not input any information in the textarea.
  * User gets an alert that says "Blank is not allowed in title or content"
  * A document with the same title already exists.
  * User gets an alert "Title already exists"

### Case 8. _Tell Me_ create debate
* Scenario: User wants to Create a debate.
* Acceptance Test:
  1. User is on the document page, and signed in.
  2. User clicks on the "debate" button, and redirects to the debate list page.
  3. User clicks on "New" button, and redirects to debate create page.
  4. User fills the title and content and clicks "Done" button.
  5. Debate is successfully created, and user redirects to the debate detail page.
* Exceptions:
  * User is not signed in and clicks "New" button.
  * User gets an alert "You must logged in to create debate"
  * User does not fill all essential blanks and click "Done" button.

### Case .9 _Tell Me_ debate
* Scenario: User wants to chat with users who have different thoughts about a document.
* Acceptance Test:
  1. User is signed in and in the debate detail page.
  2. User writes his/hers thinking and clicks "Done" button.
  3. Comment is successfully added and the user could see it.
* Exceptions:
  * User is not signed in and clicks "Done" button.
  * User gets an alert "You must logged in"

### Case 10. _Tell Me_ upload photo
* Scenario : User wants to Upload photo while making document.
* Acceptance Test:
  1. User is in the upload photo page.
  2. User uploads the photo and checks whether image needs to be blurred or not. ( Face is detected by google API)
  3. After blur image, user fills title and content and clicks on "Done" button.
  4. Photo is successfully uploaded and user redirects to the photo detail page.
  5. User clicks "URL" button and gets an url about image to use in the document(by markdown)
* Exceptions:
  * User clicks "Done" button with existing title.
  * User gets an alert "Photo already exists"

### Case 11. _Hear Us_ search
* Scenario: User wants to search(find) specific petition.
* Acceptance Test: 
  1. User is in _Hear-Us_ page.
  2. User writes an word to search and presses Enter
  3. User redirects to petition_search page, and petitions that contain an word in the title are shown.
* Exceptions:
  * If nothing is typed, nothing happens.

### Case 12. _Hear Us_ new petition
* Scenario: User who wants to create new petition.
* Acceptance Test:
  * (Given the user has filled out all required fields to create new petition).
  * When the user clicks on the "New Petition" Button, the user is redirected to the created petition page.
  * User could share the petition by KakaoTalk, Facebook etc by link sharing.
* Exceptions:
  * User is not logged in, and user redirects to _hear-us_ main page by force.
  * The user does not fill out all the required fields to create a petition (e.g. title, content).

### Case 13. _Hear Us_ download CSV file (sprint 4)
* Scenario: User wants to know about specific detail about voters.
* Acceptance Test:
  1. User is in the petition detail page.
  2. User clicks on "download CSV" button.
  3. User gets an csv file that has some info about voters
  (Vote date, gender, studentId( like 2017, 2018), status, degree, department, major) 
* Exceptions:
  * None.

### Case 14. _Hear Us_ vote
* Scenario: User who wants to vote for an existing petition.
* Acceptance Test:
  1. User is logged in and in the detail page.
  2. User clicks "Vote" button
  3. The petition's number of votes increase by one.
  4. User receives alert message "Successfully voted!".
* Exceptions:
  * If he/she isn’t logged in, and clicks on "vote" button
  * User gets an alert "You must logged in to "vote"

### Case 15. Sign Out
* Scenario: User wants to sign out
* Acceptance Tests:
  * Once sign-out button is pressed and successfully done, sign-out button is changed to a sign-in button.
* Exceptions:
  * No exceptions, because if the user is not signed in, there will be no sign out button.

## User Interface Requirements
![View](https://user-images.githubusercontent.com/48665246/67038166-e05bb280-f159-11e9-81a9-a26d6a83e042.png)