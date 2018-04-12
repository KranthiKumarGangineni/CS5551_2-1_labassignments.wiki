Professor : Yug Yung Lee

Team Id : 2-1

Team Member 1: Kranthi Kumar Gangineni

Team Member 1 Mail Id: kgh68@mail.umkc.edu

Team Member 1 Class Id : 6


Team Member 2 : Linga Sai Yuvesh Venketa Kotiala

Team Member 2 Mail Id: lkbqc@mail.umkc.edu

Team Member 2 Class Id : 14

Lab 6 Wiki:https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/wiki/Lab6-Wiki 

Heroku Deployed URL: https://protected-woodland-96818.herokuapp.com/

For this Lab Assignment we are going to deploy our Project to Heroku,

Copied Lab-5 Source code (Which is related to our Smart Shopping Project) to this and made required changes to deploy it to Heroku.

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-6%20Assignment/Documentation/HerokuCommands.PNG) 

**Ran commands from Tutorial-10 Ppt to add the code to git.Once App is deployed to Heroku,**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-6%20Assignment/Documentation/CreatedBranchHeroku.PNG)

**Created a JS file to call the required Html file,**

`var express = require('express')`
`var app = express();`

`var port = process.env.PORT || 8080;`

`app.use(express.static(__dirname));`

`app.get('/', function(req, res) {`
	`res.sendFile(__dirname+'/login.html');`
`})`

`app.listen(port, function() {`
	`console.log('app running')`
`})` 

**Created Package JSON to call the above JS file,**

`{`
  `"name": "Lab6",`
  `"version": "1.0.0",`
  `"description": "",`
  `"scripts": {`
    `"start": "node server.js"`
  `},`
  `"dependencies": {`
    `"express": "^4.16.3",`
    `"html": "^1.0.0"`
  `}`
`}`

**Procfile is created to call the required JS,**

`web: node server.js`

**Heroku UI will look like below on Successful deployment.**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-6%20Assignment/Documentation/HerokuDeployedUI.PNG)

**On Click of “Open App” it will navigate to Login Screen like below,**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-6%20Assignment/Documentation/LoginPageHeroku.PNG)

**Navigated to Register Page like below and tried to register new user,**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-6%20Assignment/Documentation/RegisteringNewUser.PNG)

**On Click of ‘Register’ it inserted a new record in Mlab,**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-6%20Assignment/Documentation/MlabSaving.PNG)

**Successful Registration message,**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-6%20Assignment/Documentation/SuccessfulReg.PNG)

**Tried to login with the registered credentials, & on successful login UI will look like below:**

![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-6%20Assignment/Documentation/SuccessfulLogin.PNG)

**It will lead to a HomePage which will show the Recipe details related to our project on search of some dish,**


![](https://github.com/KranthiKumarGangineni/CS5551_2-1_labassignments/blob/master/Lab-6%20Assignment/Documentation/HomeUISuccessfulLogin.PNG)