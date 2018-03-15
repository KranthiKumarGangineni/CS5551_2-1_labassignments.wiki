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

Lab 4 Wiki:https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/wiki/Lab4-Wiki 

For this Lab Assignment we are going to create a ionic Application which have below Features.
 In this lab, we will be creating 3 Screen i.e.. Login, Registration, Main Screen.

 1.Login/Registration using Firebase Authentication.

 2.In Main Screen we will have mashup of 2 web services.

 3.We will use Yslow to analyze the performance and a Camera Plugin which our team-2 will be using in our Project.

 4. Using Karma Jasmine for Testing.


***
**Lab-4 (Ionic)**
***


_1)	Login and Registration Screens:_
Login and Registration Screens are developed using Ionic.
Created a Project:

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/IonicProjectCreation.PNG)
 

_2)	Created Login, Register Pages using Below commands:_

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/IonicLoginRegisterGeneratedPages.PNG)



_3)	Into Configuration:_
As we have created 2 new pages, and we should have LoginPage as root page, so made below change in “app.component.ts” to do that,

rootPage:any = LoginPage;

Then, we will be using these pages in “app.module.ts”:

declarations: [
  MyApp,
  LoginPage,
  RegisterPage,


entryComponents: [
  MyApp,
  LoginPage,
  RegisterPage,


That’s all for the configuration.

_4)	Into Coding:_
Created a Login UI which will look like below:

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/LoginUI.PNG)
 
**Html Code Snippet:**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/LoginHtmlCode.PNG)
 

Created 2 Textbox fields, and 2 button fields using above code.

**CSS used:**
Css is added for the ionic elements to make UI look good.
 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/LoginCss.PNG)

**Type Script Code on Login Click:**
 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/LoginUITsCode.PNG)

First, we will be importing “ViewChild” like below:

import { Component,ViewChild } from '@angular/core';

Using this, we will be fetching the text field values from Login UI and use those fields for Validation.

First, we will be checking if fields are empty and throw an alert if not empty.

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/LoginFieldsEmpty.PNG)
 
If Invalid Credentials are given, again we will be giving an Alert saying Invalid Login:

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/LoginInvalidCredentials.PNG)
 
**On Register Button Click:**

register(){
  this.navCtrl.push(RegisterPage);
}

We will be navigating to RegisterPage which will look like below:

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/RegisterUI.PNG)

Same CSS which are used in Login Page are re-used here as well.
As used above, we will be Importing ViewChild and using those we will be fetching the textbox fields of Register Page.

**Html Code Snippet:**

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/RegUICode.PNG)

**Type Script Code:**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/RegUITsCode.PNG) 

**Validations:**

**Fields Empty --> Check if all the fields are empty or Not.**

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/RegUIFieldsEmpty.PNG)

**Passwords Mismatch:** If there is a mismatch between password and Confirm Password.

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/RegUIPasswordError.PNG)
 
**Successful Registration**  We will be using LocalStorage to set the Items of ‘emailId’ and ‘password’ and a Alert is given on Successful Registration.

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/RegUISuccessful.PNG)

**Plugins**

Added Cordova Camera Plugin like below,

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/IonicAddCameraPlugin.PNG)

The Camera plugin will be used in our Project (Smart Shopping)

**Home Page**

Created a HomePage (MainPage) like below:

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/IonicCreateMainUI.PNG)

 
Now, we will be having two Services used.. where we gonna use Camera plugin to capture a Picture and use that picture to pass to Kairos API which will analyze and send us the Data.
& Using that data we will be using Google Translate API for text to Speech Conversion.

a)	**Registered for Kairos:**
 
![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/KairosApi.PNG)

We will be using above API keys in our Ionic App.

**Main UI:**

As seen in Login Type Script, we will be validating if user passed Valid Login Credentials and If Successful MainPage will be displayed which will look like below:

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/MainUI.PNG)
 
On Click of ‘Take Picture’ button, we will be using Camera Plugin like below which we will be using to show Image on UI:

**Html Code Snippet:**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/MainUICode.PNG) 

**Type Script Code:**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/MainTsCode.PNG)

 
On Click of take picture we will be allowing User to take a Picture and will be stored as a base64Image and displayed in UI along with a Button ‘Get Face Anaysis’:

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/MainUIPictureTaken.PNG)

On Click of Face Analysis, Kairos Face API will be called like below,

`getFaceAnalysis(base64Image){`
  `// Adding Header Fields for Kairos POST Request`
  `let header = new Headers();`
  `header.append('Content-Type','application/json');`
  `header.append('app_id' ,'5c47b40a');`
  `header.append('app_key','2ae69b733e7951a5dc84b4c6740b11ad');`
  `// Setting Body JSON`
  `let body = {'image' : base64Image, 'selector' : 'ROLL'};`
  `this.http.post('http://api.kairos.com/detect',body, {headers : header}).map(res => res.json()).subscribe(data =>`
  `{`
    `console.log(data);`
    `this.imagesArray = data.images;`
    `this.errorArray = data.Errors;`
  `}, error => {`
    `let alert = this.alertCtrl.create({`
      `title: 'Failure',`
      `subTitle: error,`
      `buttons: ['OK']`
    `});`
    `alert.present();`
    `console.log(error);// Error getting the data`
  `});`
`}`


This is a POST request, so setting all the required headers, Body fields as said in Kairos documentation.
https://kairos.docs.apiary.io/#reference/face-recognition/detect/post?console=1 

& Data will be sent to Html where we will iterating JSON to get the Required Fields for this Application i.e.. Age and Gender.

**Valid Face Detection:**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/MainUIFaceDetection.PNG)
 
**If No Faces Found**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/MainUINoFacesFound.PNG)
 

**Google Translate API:**
2nd Mashup service is Google Text to Speech API where we will be able to listen to the content of the Face Analysis done by Kairos.

<audio controls>
  <source src="http://translate.google.com/translate_tts?tl=en&q=Uploaded Image persons is a {{face.attributes.gender.type}} & age is {{face.attributes.age}}&client=tw-ob" type="audio/mp4">
</audio>



 
In UI, it will look like above.

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/GoogleTranslate.PNG)

**DEPLOYMENT**

Deployment is done into IOS using Ionic DevApp, All Form Screenshots above are in Ionic DevApp only.

**YSlow Performance**

Performance is analyzed using YSlow like below. First, added an Extension ‘Yslow’ in Chrome.

**For Login Page** 

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/YSlowLogin.PNG)

 

**Yslow Registration** 

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/YSlowReg.PNG)

 

**YSlow Main UI** 

 ![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/YSlowMainUI.PNG)


**TESTING**

Installed Karma Jasmine using Tutorial-6 reference.
3 Unit Test Cases are written and ran using Karma Jasmine,

a) To Check if both Username and password empty.

b) To check if username is empty.

c) To check if Password is empty.

**Testing Snippet:**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-4%20Assignment/Documentation/Testcase.PNG)

