### NAME: Yerranagula Venkata Sai teja
### CLASS ID: 58
### PARTNER: Aashish Thota
### PARTNER'S CLASS ID: 51

## Aim Of The Tutorial:
To Create your own firebase account and to enable authentication using email and password. After that the user should be able to save images to the account such that when you login again it should display the previously stored images.

## Technoloies Used:
* IONIC
* Brackets
* Ionic Devapp

## Procedure
* First we have to open firebase and create a developer account.
* After logging in, create a project.
* In the respective project go to the settings and click and open the project settings.
* In the general tab go to 'Add Firebase to your web app' and copy the code in it and paste it into your respective original index.html code.
* Now go to authentication tab and enable the email/password setting.
* Go to the database tab and create a real time database and change the rules to true for read and write for the storage of the images.
* Therefore, run your project.


## Application
![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_7/image%201.PNG)

* On running the project in ionic giving the command as ionic serve, the above firebase login page opens.

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_7/app%20icon.jpeg) 
* Download the ionic devapp from the playstore in your android mobile. The above is the icon image for the app.

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_7/i1.jpeg)
![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_7/i2.jpeg)

* After opening the app create your own account and the above screenshots displays as follows.

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_7/img%202.PNG)

*After logging into the account in the app, click on the desktop button which is shown in the previous step screenshot where we get the firebase login page. Here we have to give the username and password and first register and then login in into the account. 

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_7/img%203.jpeg)

* After logging in firebase account we get the camera to capture the images and the images are stored in the real time database ie the secure folder which is shown above.

## code snippets
![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_7/code%201.PNG)

Here the 'Add Firebase to your web app' code from settings tab is added in the script where you create your own apiKey, authDomain, databaseURL, projectId, storageBucket and messagingSenderId from creating the project in firebase.

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_7/code%202.PNG)


## REFERENCES
* Gooogle
* CS5551 Tutorial-6
* https://firebase.google.com/







