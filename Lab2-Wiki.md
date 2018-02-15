Professor : Yug Yung Lee

Team Id : 2-1


Team Member 1: Kranthi Kumar Gangineni


Team Member 1 Mail Id: kgh68@mail.umkc.edu


Team Member 1 Class Id : 6


Team Member 1 Contribution: Created Oauth Login and Registration page, Used Html5 Local Storage to store data, Created Mashup Page, Created About Project and Contact Pages, Used Bootstrap and checked JS quality using JsLint tool.


Team Member 2 : Linga Sai Yuvesh Venketa Kotiala


Team Member 2 Mail Id: lkbqc@mail.umkc.edu


Team Member 2 Class Id : 14


Team Member 2 Contribution: About and Contact Pages, Mashup page

Lab1 Wiki: https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/wiki/Lab2-Wiki


_**1) Login/Registration UI along with OAUTH:**_

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/LoginUI.PNG)


_**2) If No Email, Password are given in UI:**_


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/ErrorScenario.PNG)


_**3) If Registration button is clicked with a wrong email Id format**_

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/RegisteringWithInvalidEmail.png)


_**4) Code Snippet when Registration button is Clicked with Validations and LocalStorage (To Store Credentials).**_

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/RegsitrationSnippet.PNG)


_**5) On Succesful Registration**_


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/SuccesfulRegistration.PNG)

_**6) Html5 LocalStorage is used to Store the Registered details and will be validated when User tries to Login to the Application with Credentials.**_


_**7) If Invalid Login Details are given**_

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/InvalidLogin.PNG)


**_8) Code Snippet of Login Verification where LocalStorage check will happen_**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/LoginVerficationSnippet.PNG)



_**9) Google Oauth2 Sign-In is used for Signing In with Email**_

Client Id is generated in Google and used in Application.

On Click of SignIn, a Popup will be opened which will ask for Authentication:


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/OnSignInClick.PNG)


_**10) Code Snippets of Importing Required script tags and using JS file which I created for Google Authentication.**_


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/GoogleScript.PNG)


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/ImportingReqGoogleAndOtherScripts.PNG)

_**11) An alert message is given on Successful SignIn with the Logged In email of Google user.**_


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/AlertOnSuccesfulSignIn.PNG)


_**12) Greeting on Signing In succesfully,**_

On Successful SignIn, emailId from LocalStorage will be read and displayed in the greeting like below.


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/Greeting.PNG)



Setting greetings Mail like below based on localstorage:

Code Snippet:

`$(function() {
        $("#inputError").hide();
        // Setting Greeting for Signed In user

        var signedInUser = null;
        var loginEmail = localStorage.getItem("emailId");
        if("gmailId" in localStorage){
            signedInUser = localStorage.getItem("gmailId");
        } else if(loginEmail != null){
            signedInUser = loginEmail;
        } else {
            signedInUser = "Guest";
        }
        var greeting = "Hi, "+signedInUser;
        $("#homePage").html(greeting);

    });`



_**13) Main UI:**_


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/MainUI.png)


**4 Main things in UI:**

**a) Home Page:** 

It is displayed above. As explained it is a MashUp of Google Knowledge Graph API and FacePlus API.
So,how it's gonna work is -> You search for Some text which will call Knowledge Graph API -> If records are there, it will display you some record -> A Panel will be displayed with a Image -> Next to Image a Face Detection button is present -> On Click of this, faceplus API will be called -> It will fetch Gender, Age, Ethnicity of the Image which will be displayed in another panel.


**UI: Searching with Text (Taylor Swift):**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/Knowledge_Graph.png)


**On Click of Face Detection:**


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/FaceDetectionUI.PNG)



**Code Snippets for both API's:**


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/KnowledgeGraphSnippet.PNG)


**Iterating the Loop and displaying as Panel:**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/KnowledgeGraphCodeSnippet.PNG)



**FacePlus API key is generated by signing up and verifying the email Id and it's a POST request which will accept a URL as input parameter**


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/FaceDetectionCodeSnippet.PNG)


**Error Scenario if no records fetched from Knowledge Search API**


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/IfNoKnowledgeGraphDetailseRROR.PNG)


**b) About Project**

**_UI (Developed with Bootstrap):_**


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/AboutProject.png)


_**Code Snippet:**_



![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/ProjectInfoCode.PNG)



_**c) Contact Info**_


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/ContactInfo.png)



_**Code Snippet:**_



![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/MembersInfo.PNG)


_**d) SignOut**_


Signing-Out will signout from Gmail/Login and get's you back to Login Page again.


_**5) JsLint check**_


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-2%20Assignment/Documentation/JsLintCheck.PNG)