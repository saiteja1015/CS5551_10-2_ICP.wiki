# ICP-4
 
### NAME: Yerranagula Venkata Sai teja
### CLASS ID: 58
### PARTNER: Aashish Thota
### PARTNER'S CLASS ID: 51

## Aim Of The Tutorial:
To create an android application wherein a user has to login using his credentials and after that he should be able to select two languages and translate from one language to another. After that when he logs out, he should return to the login page.

## Technologies Used:
* Android Studio

## Working Of The Application
* Firstly we created a simple login page in our main activity. Here we have two inputs, username and password. When we provide the credentials and login we reach to our second activity(Translate Activity).

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_4/icp4_1.PNG)

* Here we see a input field, a drop down menu and two buttons. The input field is for the word or the sentence which we want to translate. In the drop down menu we choose our destination language. The first button is named translate in which will translate our text to the destination language.

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_4/icp4_3.png)

* The second button is named Logout. When the user clicks on logout, he will be redirected to the login page.

## INPUT
* Username & Password

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_4/icp4_2.png)

* The word/Sentence, select the destination language and click on translate.

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_4/icp4_4.png)

## OUTPUT
* The translated language

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_4/icp4_5.png)

## CODE SNIPPETS
* Main_Activity.java

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_4/icp4_code%201.png?raw=true)

* Translate_Activity.java

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_4/ICP4_CODE%202.png)

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_4/icp4%20code%203.png)


## QUESTIONS

### Difference Between Relative ,Linear, Constrained and Framework:
* In Linear Layout we have two sub types: vertical linear and horizontal linear. In vertical part a objects are position in horizontal way i.e side by side. In horizontal part the objects are positioned in vertical way i.e one below the other.

* In constrained Layout we give Constrains to the object i.e we specify the distace between objects and the screen frame.

* In relative Layout we position the object beside other object i.e set the position of the object relative to other object.

* In Framework Layout we have the option to position objects one over the other i.e overlap.

### Do Android App have Main Method?
* Android appilactions does not have a main function but istead they have a main activity . The main activity is customized in the Main_Activity.xml file.

### Difference Between implicit and explicit Intends
* Explicit Intends are used when we know which activity class to run in our own app but whereas in implicit intent we specify general action which can be handled by another app component also.

## REFERENCES
* Gooogle
* CS5551 Tutorial-4
* https://www.tutorialspoint.com/android/index.htm
* https://alvinalexander.com/android/android-cheat-sheet-main-concepts

### My Partner's Wiki Page: https://github.com/saiteja1015/CS5551_10-2_ICP/wiki/ICP-3_DOCUMENTATION