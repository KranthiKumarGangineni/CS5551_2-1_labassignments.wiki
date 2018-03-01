Professor : Yug Yung Lee

Team Id : 2-1


Team Member 1: Kranthi Kumar Gangineni


Team Member 1 Mail Id: kgh68@mail.umkc.edu


Team Member 1 Class Id : 6


Team Member 1 Contribution: Developed Login, Registration Screens using Firebase, Developed Facebook Authentication using Oauth 2.0, Developed HomeActivity to use Smartphones camera to take a picture, Used Watson Visual Recognition API to use the Picture to do visual recognize of the Captured Image.


Team Member 2 : Linga Sai Yuvesh Venketa Kotiala


Team Member 2 Mail Id: lkbqc@mail.umkc.edu


Team Member 2 Class Id : 14


Team Member 2 Contribution: Login and Registration Screen using Firebase Authentication, Watson Visual Recognition API and using Camera Feature in Smartphone.

Lab3 Wiki: https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/wiki/Lab-3-Wiki


For this Lab Assignment we are going to create a Android Application which have below Features.

1) Login/Registration using Firebase Authentication.
2) Login using Facebook
3) Using any Android feature (Here, we will be using Camera)
4) Home Screen which uses any Machine Learning API (Here, using Watson Visual Recognition and using the Pictures took from Camera).
5) Proper Transitions from one page to another.

***
**TASK1 : LOGIN and REGISTRATION [Involves Firebase, Facebook Authentication using OAuth 2.0]**
***

**1) Firstly, created 3 Activites ... One for Login, One for Registration, One for main Home Activity.**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/Created3Activities.PNG)

**2) Developing Login Screen First,**


**a) Adding a Background First,**
Copied a Image from Local and pasted in “drawable” folder and used that in activity_login.xml file as below,

`android:background="@drawable/loginscreenbackground"`

**b) Now, adding a Text to UI to say it’s a Login Screen using Different Attributes i.e. gravity ‘center’ for Center Alignment of Text, adding color to Text, TextStyle to make text bold,Italic.**

`<TextView`
    `android:id="@+id/textView"`
    `android:layout_width="wrap_content"`
    `android:layout_height="wrap_content"`
    `android:layout_alignParentTop="true"`
    `android:layout_centerHorizontal="true"`
    `android:layout_marginTop="44dp"`
    `android:gravity="center"`
    `android:text="Welcome to Login Screen !!"`
    `android:textAppearance="@style/TextAppearance.AppCompat"`
    `android:textColor="@color/colorAccent"`
    `android:textSize="20sp"`
    `android:textStyle="bold|italic" />`

**c) Added Input fields for Username and Password like below,**

`<EditText`
    `android:id="@+id/loginusername"`
    `android:layout_width="wrap_content"`
    `android:layout_height="wrap_content"`
    `android:layout_alignEnd="@+id/textView"`
    `android:layout_below="@+id/textView"`
    `android:layout_marginTop="80dp"`
    `android:ems="10"`
    `android:inputType="textPersonName"`
    `android:background="@android:color/background_light"`
    `android:hint="Email Address"/>`

`<EditText`
    `android:id="@+id/loginpassword"`
    `android:layout_width="wrap_content"`
    `android:layout_height="wrap_content"`
    `android:layout_alignStart="@+id/loginusername"`
    `android:layout_below="@+id/loginusername"`
    `android:layout_marginTop="28dp"`
    `android:background="@android:color/background_light"`
    `android:ems="10"`
    `android:hint="Password"`
    `android:inputType="textPassword" />`

**d) Now creating Image Assets for Username and Password Textboxes by**

_Right Click on ‘drawable’ folder --> New --> Image Asset --> Select ‘Action Bar and Tab Icons’ under ‘Icon Type’ dropdown --> Click on ‘Clip Art’ Image  [Set Padding to 15%]_

Then we can search for Required images and add them which will be created under drawable folder.
Adding them to username, password by using below code.

`android:drawableLeft="@drawable/user_email"`
`android:drawableLeft="@drawable/user_password"`


**e) Adding a LOGIN button now,**

`<Button`
    `android:id="@+id/login"`
    `style="@android:style/Widget.Material.Button.Colored"`
    `android:layout_width="wrap_content"`
    `android:layout_height="wrap_content"`
    `android:layout_below="@+id/loginpassword"`
    `android:layout_centerHorizontal="true"`
    `android:layout_marginTop="28dp"`
    `android:text="Login"`
    `android:textColor="@android:color/background_dark"`
    `android:textSize="14sp" />`

Now, UI will look like below:

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/LoginUIUntilButton.PNG)

**f) Now, We will create a Register Button, with some text infront of the button.**

`<TextView`
    `android:id="@+id/registrationtext"`
    `android:layout_width="wrap_content"`
    `android:layout_height="wrap_content"`
    `android:layout_alignParentStart="true"`
    `android:layout_below="@+id/login"`
    `android:layout_marginStart="28dp"`
    `android:layout_marginTop="70dp"`
    `android:gravity="center"`
    `android:text="Haven't Registered Yet ?"`
    `android:textColor="?attr/colorBackgroundFloating"`
    `android:textSize="16sp"`
    `android:textStyle="bold" />`

`<Button`
    `android:id="@+id/registerbutton"`
    `style="@android:style/Widget.Holo.Button"`
    `android:layout_width="wrap_content"`
    `android:layout_height="wrap_content"`
    `android:layout_alignBaseline="@+id/registrationtext"`
    `android:layout_alignBottom="@+id/registrationtext"`
    `android:layout_alignEnd="@+id/loginpassword"`
    `android:text="Register"`
    `android:textColor="@android:color/holo_orange_dark"`
    `android:textSize="15sp"`
    `android:textStyle="bold" />`

**g) Added a message text which is Invsible, & this text will come from JAVA layer (If any errors in Login) and will be displayed in UI.**

UI:

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/LoginUIFinal.PNG)

 
**h) Added a ‘OnClick’ functionality for ‘Login’ button, which will call JAVA layer and few basic validations are done here for now.**

Firstly, adding below line of code for Importing commonlangs jar which I will be using in Code for String Empty check using "StringUtils":

`compile 'org.apache.commons:commons-lang3:3.6'`

JAVA Code:

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/BasicValidationsLoginScreen.PNG)

Error Scenario in Emulator if Login is clicked with Empty Fields:

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/LoginEmptyErrorRunningInEmulator.PNG)

**i) Now adding “Facebook” SignIn using Oauth 2.0**

Reference: https://developers.facebook.com/ 

LogIn to the above site, Created a Application and we need to select a Platform to which we will use this FaceBook login,
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookAddingPlatform.PNG)

Once platform is added, Adding Required things like below,
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookAndroidChanges.PNG)

Key Hashes will be from Gradle by running ‘report’, SHA1 value needs to be copied from this to above ScreenShot mentioned.
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookKeyHashes.PNG)


_**Once the configuration is done, we need to follow below steps,**_

_Adding Activity:_

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookAddingActivity.PNG)

_We need to add our facebook_appId, facebook login protocol scheme in our application. Added them as below in strings.xml_
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookAddInStringsXml.PNG)


_Adding below JAR in gradle.app,_
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookAddGradleProjectJar.PNG)

_As per Facebook change log, latest version Is 4.30.0:_
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookChangeLogVersion.PNG)

_Adding below lines of code in Login.Activity xml_
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookLoginXmlAddCode.PNG)

**Made changes in JAVA:**
***
Initialization of CallbackManager is done which is used for Facebook Authentication:

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookJavaInitilization.PNG)

Created a method loginWithFacebook, which is called and uses LoginManager to see the login result.

It have 3 methods that are overrided,
a) onSuccess --> If the facebook login is Successful, this method is called.
b) onCancel --> If user prompts to stop the login, this method will be called, so showing a Text message here to say that user cancelled the login.
c) onError --> If any exception occurred, we will showing the reason for the error in UI.
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookLoginJava.PNG)


**Using GraphRequest to get the Username from Facebook,**

_First we will be setting Read Permissions to Facebook, and we will use Graph Request to fetch the username alone from the JSON. Once GraphRequest is completed, we will set the Username to Intent and we will start a Redirect Activity to HomeActivity._

If any exception occurred, we will be showing a Text with Error.

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookLoginJava.PNG)

**UI look:**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookAndroidLoginUI.PNG)

**On Login with Facebook Click:**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookLoginOnAuth.PNG)

**Giving Credentials:**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookLoginCred.PNG)

**On Login Click, (I have a Security check where I need to enter security code), it prompted me to enter security code:**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookCodeGenForMyId.PNG)

**On Successful Code Submission,Asking for Authentication**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookPermissions.PNG)

By Clicking Continue,

**We can be able to login to Home Activity Successfully for which the Developed UI will look like below,**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/HomeActivityFbGreeting.PNG)

**On Clicking Not Now/Cancelled, a message will be thrown like below:**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookLoginCancelled.PNG)

**If Facebook User already exists and Opened app again, then Instead of showing Login Page again we will be leading the user to Home Activity using below code in LoginActivity.**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FacebookUserAlreadyExists.PNG)

***
**3) Now, Developing Register Activity, On Register Button click in Login Screen.**
***

_a) Registration Screen is comprised of fields --> Username, Email Address, Password, Confirm Password, Login Button, Register Button, Reset Button._

UI:

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/RegistrationScreenUIXml.PNG)



`Registration Text -> Welcome Message`
`EditText Fields -> Mandatory fields for Registration`
`Reset -> To reset all the fields to empty`
`Register -> Registration of user.`
`Login -> To navigate to Login page.`


_Code Snippet:_
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/RegXmlCodeSnippet.PNG)

**Register UI in Emulator:**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/RegisterUI.PNG)

**JAVA Code:**
***

**On Reset -> Fields should be Resetted.**
***

`public void resetfields(View view) {`
    `regUserName.setText("");`
    `regEmailAddress.setText("");`
    `regPassword.setText("");`
    `regConfirmPassword.setText("");`
    `regMessage.setText("");`
    `regMessage.setVisibility(View.INVISIBLE);`
`}`

**Login Click -> Redirect to Login Page will happen.**
**Register Button Click -> We will be doing below validations on click of Register**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/RegisterClickErrorValidations.PNG)

**Fields Empty:**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/RegFieldsEmptyError.PNG)

**Email Format Invalid:**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/RegInvalidEmailFormatError.PNG)

**Passwords Mismatch:**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/RegPasswordError.PNG)

**Password Length Validation:**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/RegPasswordLengthValidation.PNG)


**4) Firebase Authentication Storage:**
***

_Now, using Firebase Authentication we will be storing the Email Id and Password of the users who tries to register to this Application & When tried to login with the registered credentials we will be allowing the user to see the HomeActivity that is created._

Now, Into the Configurations….

Under Tools --> Firebase
***

_We will be configuring for Realtime Database setup which will import all the Required JAR’s for us._
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FirebaseConnection.png)

_We need to connect our App to Firebase first,_
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FirebaseCreatingProject.png)

_JAR dependencies:_
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FirebaseAddingRealTimeDatabase.png)

_Once app is created for our gmail account, we need to do few changes like below_

_Enable Sign-In for required Authentication,_
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FirebaseEnableSignInForEmail.PNG)

_We need to change Rules for Real Time Database:_
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FirebaseChangeRules.PNG) 

_Once Configurations are done, _
_Below JAR is added in gradle.app,_
***

`compile 'com.google.firebase:firebase-auth:11.0.4'`

**Then, Code changes are made like below in Login and Registration activities.**
***

_**Registration:**_
 
We will be using firebaseAuth "createUserWithEmailAndPassword" method to register the user. 
A progress dialog will be shown when registering the user and hidden later.
Toast is made to say whether Registration is successful or not.

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/RegFirebaseCode.PNG)

_**Login:**_

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FirebaseLoginCode.PNG)

We will be using FirebaseAuth signIn method to check if the user exist or not.
If Task is Successful, we will be Login to HomeActivity. Else, error message will be thrown.

**Registering a New User with Firebase:**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FirebaseRegUI.png)

**Once Registration is done…**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FirebaseRegSuccessful.PNG)

**If user already exists…**
***
 
![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FirebaseUserAlreadyExist.PNG)

**Data in Firebase Console…**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FirebaseRegDataUI.PNG)

**Now, we will try to Login with the Registered User,**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FirebaseLoggingInDialog.png)

**After Successful Login,**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FirebaseSuccessfulLogin.PNG)

**If Unsuccessful Login,**
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/FirebaseInvalidLogin.PNG)


***
**TASK2 : Using SmartPhone Feature and Machine Learning API [Involves taking Picture and using Picture for Visual Recognition]**
***

_For these tasks we will be using Smartphone Camera Feature for Capturing an Image and using that Image we will use Watson Visual Recognition API to detect the Image which we have Taken_

Firstly, Setup for Camera…

**1) Camera:**
***

_Adding Permissions for Camera, _
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/CameraPermissions.PNG)

_Home Activity Xml (Part of the code) is shown below,_
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/HomeActivityXml.PNG)

_In this for Take a Picture,we have a OnClick function for which we will have interaction with JAVA_
***

`// On Click of Take Picture...`
`public void takePicture(View view) {`
    `// To take Picture..`
    `cameraHelper.dispatchTakePictureIntent();`
`}`


Where CameraHelper is initialized in “onCreate” method.

In the app run, it will ask for Permissions first when the Button is clicked, then only we can be able to take pictures..
Now, into Watson API part where we gonna use this image to show in UI and use it to get Visual Recognition details.

**First, Configurations**
***

We should generate API key first using Watson Visual Recognition

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/WatsonVisionAppKeyGen.PNG)

API key is added in ‘strings.xml’

`<!-- Watson Vision API Key -->`
`<string name="watson_api_key">6c1238ee9b590598c213c40a5fb69634ed7d87af</string>`


_This key will be used in JAVA. Adding Required JARs in gradle.app_
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/WatsonJars.PNG)

_Into Coding now_
***

_First we will Instantiate the Required class (VisualRecognition) in our case._

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/WatsonCodeInitilization.PNG)

Now we need to show the Image on UI and get the visual recognition details

`// Extracting Picture in form of BitMap Object`
`final Bitmap bitmap = cameraHelper.getBitmap(resultCode);`
`final File file = cameraHelper.getFile(resultCode);`

`// Setting the Preview`
`ImageView imageView = findViewById(R.id.imagepreview);`
`imageView.setImageBitmap(bitmap);`

Using above code to get the BitMap and File once the Picture is Take.BitMap is set to the ImageView to show it on UI..

_Below is the main code to fetch the Visual Recognition Details:_
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/WatsonVisualRecognitionMainCode.png)

Passing the Image to classify method in code to fetch the details from Image.
“ImageClassification” works on multiple images at a time, as we are currently working only on 1 Image,we will be using “.get(0)”

Looping Visual Class Objects and displaying the names of only whose score is > 70% and displaying the output finally.
If no data found, then a message will be thrown as shown above.

_**Running the HomeActivity in Android Smartphone gave below outputs:**_

_After logging in --> On Click of ‘Take a Picture’ -->_

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/WatsonAccessToCamera.jpg)

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/WatsonAccessToStorage.jpg)


_Taking Picture after allowing Access -->_

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/WatsonPictureTaken.jpg)

_On Click of ‘Ok’ --> Image taken is read by Watson Visual Recognition and details of the Image are showed as below._
***

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-3%20Assignment/Documentation/WatsonVisualOutput.jpg)

***
TASK 3: Others
***

1) Created all the activities properly with proper backgrounds and Validations
2) Used Firebase Authentication, Watson Visual Recognition API, Camera access
3) Transitions are properly present between:

`Login -> Register page`

`Register -> Login Page`

`Login -> Home Page`

`HomePage -> Login Page [Using LOGOUT button]`


Bibliography: https://developers.facebook.com/docs/facebook-login/android
https://www.youtube.com/watch?v=0NFwF7L-YA8
https://www.ibm.com/blogs/watson/2017/04/build-unique-visual-recognition-apps-watson-4-easy-ways-get-started/