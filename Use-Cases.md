# Use Cases:

###Name: Login

Primary Actor: User
Actors: Site Admin

Stakeholders and Interests:
* User – to access profile settings
* Adim – to access account statistics

Preconditions:
* Web Server is running
* Website has not been previously accessed/ cached
* Internet Connection
* User is viewing the Home page of the site

Postconditions:
* User is logged in and directed to the profile editing page
* Admin is directed to the statistics page

Main Success Scenario (BASIC FLOW)
<table>
    <tr>
        <td> 1.User types in email </td>
        <td> </td>
    </tr>
    <tr>
        <td>2.User types in password </td>
        <td></td>
    </tr>
    <tr>
        <td>3.User clicks submit </td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td>4.System checks username exists </td>
    </tr>
    <tr>
        <td></td>
        <td>5.System checks password matches password for username</td>
    </tr>
    <tr>
        <td></td>
        <td> 6.System forwards user to profile editor page</td>
</table>

Extensions (Alternate Flow)
 1. Username Does Not Exist
      Occurs at step 4:
      1. System returns to home page with error saying username/password are not valid
      2. Return to step 1
 2. Password Does Not Match
    Occurs at step 5:
     1. System returns to home page with error saying username/password are not valid
     2.	Return to step 1

***

###Name: Update Profile

Primary Actor: User

Stakeholders and Interests:
•	User – to change profile settings

Preconditions:
•	Web Server is running
•	Website has not been previously accessed/ cached
•	Internet Connection
•	User is logged in successfully
•	System has loaded successfully all known information about the user

Postconditions:
•	User ‘s content is saved


Main Success Scenario (BASIC FLOW)
1.	User changes data
2.	User clicks the save button	


3.	System checks for mandatory fields
4.	System checks for changed fields
5.	System saves changed data
6.	System reloads profile editor page and prompts message data was saved

Extensions (Alternate Flow)
1.	Mandatory Field is not Valid
        Occurs at step 3:
i.	System reloads profile editor page with error beside mandatory page
ii.	Return to step 1
2.	Non-Mandatory Field is Empty
    Occurs at step 5:
i.	System uses default information for field data
ii.	Return to step 5
***
###Name:  Delete Account via Admin

Primary Actor: Admin

Stakeholders and Interests:
•	Admin– to make system changes

Preconditions:
•	Web Server is running
•	Internet Connection
•	Admin is logged in successfully
•	Admin page has loaded all website content

Postconditions:
•	Account is deleted


Main Success Scenario (BASIC FLOW)
1.	Admin Selects delete option beside account



3.	Admin clicks confirm	


2.	System prompts for confirmation of the pending deleted account


4.	System deletes users profile and account settings
5.	System reloads page with new list of accounts

Extensions (Alternate Flow)
1.	Admin does not click confirm. Clicks cancel instead
        Occurs at step 3:
i.	System reloads the page and does not delete the account
ii.	Return to step 1