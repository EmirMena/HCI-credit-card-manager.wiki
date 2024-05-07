# **Interaction Design **

Regarding the most valuable interactions, and how we selected them, the process was more or less as follows. The development team focused on the application's differentiators (compared to others in the same genre), namely, the fact that it is precisely focused on credit cards. Thus, two of the most valuable interactions are precisely adding a credit card and adding expenses to each one. In addition to being differentiators, they are two important interfaces, as they represent, functionally speaking, a large part of the user interaction with the application. The success of other interfaces, such as the expense graph, has more to do with the automated process being carried out correctly. On the other hand, and precisely addressing the issue of interfaces that require more interaction with the user, the "sign in," "sign up," and "password recovery" interfaces are also among the most important in terms of simplicity and easy digestion of information. And, thus, guided, again, precisely according to the interactions that were, functionally and interactionally, heavier, we end up with the following: 

* Sign Up 
* Sign In 
* Add Credit Card 
* Add Expense 
 
*For all the following use cases, the main and only actor is the user. 

## **Use Case: Sign Up **

Objective: Allow a new user to register in the application. 

Preconditions: 

* The user has access to the Internet. 
* The finance application is running. 

Main flow: 

1. The user opens the application. 
2. The system displays a registration form requesting the following information: 
      - Name (does not have to be the full name, as it is not specified). 

      - Email 

      - Password (and password confirmation).  

3. The user completes the form by providing the requested information in the corresponding fields. 
4. The system validates the information entered by the user, verifying that the email is not associated with another account and that the passwords match. 
5. Once the data is validated, the system creates the account, using the information already provided by the user. 
6. The user receives a notification of successful registration and is redirected to the home screen ("My wallet"). 
  
Postconditions: 

* The user's account information is saved in the system's database. 
* The user has completed the registration process and now has access to all the application's functionalities (adding a card, adding payment, etc.).  
 

Alternative flows: 

* If the system detects that the email provided by the user is already associated with an existing account, an error message is displayed asking the user to enter a different email.  
* If the password entered by the user does not match the second one, the user will be asked, through an error message, that the passwords do not match.  
* If the user leaves any mandatory field blank or provides an invalid email, the system will display an error message indicating the fields that need to be corrected before continuing with the registration. *   

## **Use Case: Sign In**

Objective: Allow a user who is already registered to access their account. 

Preconditions: 

* The user has an account registered in the application.  
* The application is available and functioning correctly.  
* The user has access to the Internet. 

Main flow: 

1. The user opens the application. 
2. The login form requests the user's email and password. 
3. The user enters their email and password in the corresponding fields. 
4. The application validates the credentials entered by the user. 
5. If the credentials are valid, the application authenticates the user and grants access. 
6. The application redirects the user to the main screen of the application ("My Wallet"). 

Alternative flows: 

* If the credentials entered by the user are not valid (email and/or password), the application displays an error message. 
* If the user forgets their password, they can select the "Forgot your password?" option on the login screen. The application will ask the user to enter their email address and will send them a link to reset their password. 
* If the user leaves any field blank, the system will display an error message indicating the fields that need to be corrected before continuing with the registration. 

## **Use Case: Add Card **

Objective: Allow a user who is already registered to access their account. 

Preconditions: 

* 1. The user has an account registered in the application. 
* 2. The application is available and functioning correctly.
* 3. The user has access to the Internet. 
* 4. The user intends to enter a credit card into the system. 

Main flow: 

1. The user, already within the "My Wallet" screen, clicks on the "+". 
2. The form for adding a card asks the user for the card's name, cut-off date, and payment date. 
3. The user enters the requested data in the corresponding fields. 
4. If the data is valid (the dates are correct and the bank and product exist), the application registers the card. 
5. The application redirects the user to the main screen of the application ("My Wallet"). 

Alternative flows: 

* If the dates entered by the user are not valid (email and/or password), and/or the bank or product does not exist, the application displays an error message. 
* If the user leaves any field blank, the system will display an error message indicating the fields that need to be corrected before continuing with the registration. 

## **Use Case: Add Expense **

Objective: Allow a user who already has registered cards to add payments to one or more. 

Preconditions: 

The user has an account registered in the application. 
The application is available and functioning correctly. 
The user has access to the Internet. 
The user already has credit cards registered in the application. 

Main flow: 

1. The user, already within the "My Wallet" screen, clicks on the credit card. 
2. The form for adding a card asks the user for the expense concept, the amount, and the date it was made. 
3. The user enters the requested data in the corresponding fields (considering that the amount and date are mandatory). 
4. The application redirects the user to the main screen of the application ("My Wallet"). 

Alternative flows: 

* If the user leaves the amount or date field blank, the system will display an error message indicating the fields that need to be corrected before continuing with the registration. 

 

 