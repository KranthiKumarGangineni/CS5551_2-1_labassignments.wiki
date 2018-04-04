Professor : Yug Yung Lee

Team Id : 2-1

Team Member 1: Kranthi Kumar Gangineni

Team Member 1 Mail Id: kgh68@mail.umkc.edu

Team Member 1 Class Id : 6

Team Member 1 Contribution: Login and Register Pages, Kairos & Google Translate API, Karma Jasmine, Yslow

Team Member 2 : Linga Sai Yuvesh Venketa Kotiala

Team Member 2 Mail Id: lkbqc@mail.umkc.edu

Team Member 2 Class Id : 14

Team Member 2 Contribution: Login Page, Kairos Api, Karma Jasmine, Deployment.

Lab 4 Wiki:https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/wiki/Lab5-Wiki

For this Lab Assignment we are going to create a ionic Application which have below Features. In this lab, we will be creating 3 Screen i.e.. Login, Registration, Main Screen.


***
**Lab-5 **
***

**1)	Login and Registration page**

Created Login and Registration pages using Bootstrap, Jquery, Angular JS.

**Login UI:**

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/LoginUI.PNG)

Registration UI:

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/RegisterPage.PNG) 

Now, SignUp successful Login:
On “Register” button click we will be interacting with Mongo DB and insert data into Database.

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/SuccessfulRegistrationAlert.PNG)

If emailId already exists, we will be having an error like below:

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/RegisterEmailAlreadyExist.PNG)

**Code for the Register Button Click:**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/RegisterCode.PNG) 

First, we will be checking if the user exists already and throw error if present,
Else, we will be inserting a Record into database.

**Successful Registration Data in Mlab:**

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/InsertedRecordMlab.PNG)

**Invalid Email Id in Login Screen:**

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/InvalidEmailAlert.PNG)

**Invalid Password, but valid Email Id:**

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/InvalidPassword.PNG)

**Successful Login:**

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/SuccessfulLogin.PNG)

**Code for Login Click:**

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/LoginCode.PNG)

First, we will be checking if Email Exist, Else error is thrown as shown above.
Next, validating if password is correct for the Email Id, Else error is thrown as shown above.


**Html Code:**
 
![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/LoginHtmlCode.PNG)

We will be navigating to HomePage as shown once Successful Login.
Proper transitions are present between Login and Register Pages.

**Database:**

Created a Collection related to Smart Shopping Users in Mlab which is used to store/update user info. Saving, Retrieving, Updating User Info is present in our Project.
 
![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/MlabSmartShoppingUsersCollection.PNG)

**HomePage:**

HomePage on Successful Login will look like below:

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/MainHomeUI.PNG) 

There will be a Greeting, Edamam Recipe Search and a Side Navigation which will look like below on openNav.

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/NavigationUI.PNG)

It have 3 Sections:

**1)	Home:**
In this user can be able to search for the Recipe details (Used my tutorial reference).

On Search of some Input, UI will be like below for HomePage.

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/RecipeHomePageSearch.PNG)


2)	Edit my Profile:
CRUD
Create  This operation Is already performed in Register UI.
Read  On Click of Edit my Profile in Side Navigation it will first read the data of the user from Mlab which will look like below, Code is same as Login except removing emailId, password checks.

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/EditMyProfileClick.PNG)

Update  User can make changes and can update his Profile, On modifying the data and on click of Update my Profile an alert is displayed with a Success message.

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/ProfileUpdated.PNG)

Profile Updated in Mlab:

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/ProfileUpdatedMlab.PNG)

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/HtmlCode.PNG)
 

First, on click of Edit My Profile, we will be hiding recipe details div and displaying editProfile div and we will be updating the user details using below snippet.



![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/UpdateCode.PNG)

**Node Module:**

Included Paypal module in this,
Created a Paypal account like below:
 
![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/paypal%20account%20generation.PNG)

Got credentials,

 
![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-5%20Assignment/Documentation/paypal%20credentials.PNG)

