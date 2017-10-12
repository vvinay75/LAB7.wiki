ADVANCED SOFTWARE ENGINEERING - LAB ASSIGNMENT 7

Name: VINAY CHANDRA VASAMSETTI

CLASS ID: 42

UMKC Student ID: 16252878

***
## Completed the following tasks
## `Extended my application which is created in Lab tutorial 6 with the following:`

* Used at least one Cordova plugin related to my project

* Used Yslow to analyze the performance of all my HTML

* Deployed my application to my android device

## 1. Used at least one Cordova plugin related to my project

> ## `Cordova Date Picker:`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/registration%20entry%20page.png?raw=true)

> ## `When the user tries to fill in the DOB, the date picker plugin pops up with an option to scroll and select a date which also picks the day. The time is the additional feature and can be implemented based on the requirement.`
> ## ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/DATE%20PICKER.png?raw=true)

> ## `After the user selects the date using the date picker the respective date must be placed in the date column. To achieve this the date is assigned with a ng-model and using the scope of the variable, the output of the date picker is assigned to the date value.`
> ## ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/Screenshot_2017-10-11-00-08-36-45.png?raw=true)

> ## `code snippet`
> ## ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/code_dateplugin.JPG?raw=true)


## Additional plugins implemented and incorporated in the application

> ## `App Version`

> ## `Flash Light`

> ## `Battery Status`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/plugins%20page.png?raw=true)

> ## `App Version: On clicking the app version button, a pop up will be shown displaying the installed version of the application.`

> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/version.jpeg?raw=true)

> ## `code snippet`

> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/code_appversion.JPG?raw=true)

# FlashLight:

> ## `Flash on button switches the flashlight to ON mode.`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/code_flashon.JPG?raw=true)

> ## `Flash off button switches the flashlight to OFF mode.`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/code_flashoff.JPG?raw=true)


## Battery status: This plugin features the option to view the battery status whenever the power cable is plugged in and plugged out.

> ## `Plugged in: A pop-up alerts the user displaying the mode of charging and the battery percentage status`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/battery%20alert.jpeg?raw=true)

> ## `Plugged out: A pop-up alerts the user displaying the charging has been removed and the battery percentage status.`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/charger%20removed%20battery.jpeg?raw=true)

> ## `code snippet`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/code_batteryplugin.JPG?raw=true)


# 2 - Use Yslow to analyze the performance of all your HTML

## `YSlow analyzes web pages and suggests ways to improve their performance based on a set of rules`

> ## `a) YSlow for login page`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/yslowlogin%20page.png?raw=true)

> ## `b) YSlow for register page: When user prefers to create an account, he/she can view the register page`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/yslow%20registerpage.png?raw=true)

> ## `c) Yslow for the plugins page`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/plugin%20webpage%20yslow.png?raw=true)

> ## `d) Yslow for GRADE and STASTICS for the Home page where the user can search any audio album `
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/search%20and%20menu%20y%20slow.png?raw=true)
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/yslow%20searchpage.png?raw=true)

> ## `e) YSlow for the Sign out page`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/yslow%20signout%20page.png?raw=true)


# 3 - Deploying my application to your android device

> ## `Login Page: Login page contains 2 buttons, “Login” and “Create a new account and credentials entered”`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/enteredloginpage.png?raw=true)

> ## `Register Page: Register page allows user to create a new account`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/registration%20entry%20page.png?raw=true)


> ## `User can provide all the basic details, DOB using Cordova date picker and sign up which redirects to home page.`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/enteredregistration%20page.png?raw=true)

> ## `Plugins page: This page has 5 cordova plugins implemented`
> ![](https://github.com/vvinay75/LAB7/blob/master/Documentation/mbl%20plugin%20page.jpeg?raw=true)


***

## The application uses two API

### 1- SoundCloud API - https://developers.soundcloud.com

### 2- SoundCloud SDK

 > ### The home page looks like below:
![](https://github.com/vvinay75/LAB6/blob/master/Documentation/searchpage.JPG?raw=true)

> ### The menu tab contains various options. When the user clicks on search option, it shows as below where user can search either the albums or singers.
![](https://github.com/vvinay75/LAB6/blob/master/Documentation/menu%20and%20search%20web.png?raw=true)

> ### If the user searches with pop singer name, it gives the result as below.
![](https://github.com/vvinay75/LAB6/blob/master/Documentation/singer%20search.png?raw=true)

> ### When the user selects the particular song, a pop up shows up with the option to play and user can either pause the song or close the pop-up window by hitting close option on right corner of the pop-up
![](https://github.com/vvinay75/LAB6/blob/master/Documentation/popup%20of%20singer%20search%20video.png?raw=true)

> ### When user hits the browse option in the menu on left hand side: The result displays with various options like different kinds of music. User have an option directly to select and listen to the music.
![](https://github.com/vvinay75/LAB6/blob/master/Documentation/different%20languages%20web.png?raw=true)

> ### About us option from the menu bar will take the app to the developer site of the Sound cloud
![](https://github.com/vvinay75/LAB6/blob/master/Documentation/soundcloud.com.png?raw=true)

> ### On clicking the Sign out option, user can log off and has the option to go back to the home page.
![](https://github.com/vvinay75/LAB6/blob/master/Documentation/logoutweb.png?raw=true)

## VALIDATIONS

> ### Login page in mobile
![](https://github.com/vvinay75/LAB6/blob/master/Documentation/logincredentials.jpeg?raw=true)










