# Worktez – Documentation
This document aims to ease new developers into understanding the current design and flow of the project by outlining the present-day status of the project.

Worktez is a Flutter based Application developed for Android and iOS devices. It aids the firms in solving problems related to task allocations. Worktez helps them allocate the tasks to individuals along with all the necessary details of the task, as well as to monitor the updates on the said task.

# Introduction
This project is generated with Flutter version 2.2.3 and Dart 2.13.4

The  metadata required by pub package to specify its dependencies is present in a file named pubspec.yaml that’s written in the YAML language.
The environment field in the pubspec indicates the versions of the Dart platform it supports by using an SDK constraint. The following constraint in our pubspec.yaml implies that this package works with any Dart SDK that’s version 2.12.0 or higher:  
<pre>
environment:
  sdk: ">=2.12.0 <3.0.0"
</pre>
The dependencies field in the pubspec.yaml file lists each package required by the project in order to work smoothly.
<pre>
dependencies:
  flutter:
    sdk: flutter
  universal_platform: ^1.0.0
  firebase_core: "^1.5.0"
  firebase_auth: "^3.0.2"
  firebase_auth_web: ^3.0.1
  google_sign_in: "^5.0.7"
  cloud_firestore: "^2.5.1"
  cloud_functions: "^3.0.2"
</pre>
The dependencies that are only needed in the development phase of the package itself are listed under the dev_dependencies field in the pubspec as follows:
<pre>
dev_dependencies:
  flutter_test:
    sdk: flutter
</pre>

# Workflow
## 1) main.dart
The main.dart file is the starting point of the application from where the execution of the user code begins.This file consists of a single method void main(), which shall be invoked on boot.

It calls the runApp() function which builds the application. 
_MyAppState is a Stateful Widget which uses FutureBuilder to build the application. It gets the Theme data from themeService to set the background color.
* #### Custom Services Used:
  * ThemeService
  * ApplicationService
* #### Location: 
  * worktrolly_flutter/lib/main.dart

## 2) app.dart
The app.dart file containing a Stateful widget App which takes a key. On initialization, the getAuthState() function from authService is called.
* #### Custom Services Used:
  * AuthService
* #### Location: 
  * worktrolly_flutter/lib/app.dart

## 3) environment
This file has the boolean value USE_EMULATOR, which tells the app to use the localhost emulators if true or the connected firebase project.\
It has an enum which defines the types of devices as iOS, web or android.
* #### Location: 
  * worktrolly_flutter/lib/environment/environment.dart

## 4) error-component
The ErrorComponent class extends a Stateless Widget that builds the application to display an error message
* #### Location: 
  * worktrolly_flutter/lib/error-component/ErrorComponent.dart

## 5) common-tools
Common Tools directory consists of the loader and some custom built widgets that are used throughout the code.
### a. loading-component
The LoadingComponent.dart file generates a loader that is displayed while the pages load.
* #### Location: 
  * worktrolly_flutter/lib/common-tools/loading-component/LoadingComponent.dart
### b. widgets
Flutter comes with a suite of powerful basic widgets. Here we define the style of some of our custom-built widgets that are used in our application.
    i. flat-button
* #### Custom Services Used:
  * ThemeService
* #### Location: 
  * wortrolly_flutter/lib/common-tools/widgets/flat-button/flatButton.dart

## 6) services
Services  are classes that we write to do some specialized task in our app. The purpose of a service is to isolate some tasks which run in background without user interaction.
### a. ApplicationService
This service mainly deals with the device on which the application is running and the emulator. 
* #### Location: 
  * worktrolly_flutter/lib/services/ApplicationService/applicationService.dart
### b. AuthService
The AuthService handles the authentication of the user. 
* #### Custom Services Used:
  * ApplicationService
  * NavigatorService
  * ThemeService
* #### Custom Interfaces Used:
  * userInterface
* #### Location:
  * worktrolly_flutter/lib/services/AuthService/authservice.dart
### c. NavigatorService
The NavigatorService handles the routing of pages in the application.
* #### Custom Services Used:
  * AuthService
* #### Location:
  * worktrolly_flutter/lib/services/NavigatorService/NavigatorService.dart
### d. ThemeService
The ThemeService is where the colors used in the application are defined by using the required color’s hexcolor.
* #### Location:
  * worktrolly_flutter/lib/services/ThemeService/ThemeService.dart

## 7) Interface
An interface defines the syntax that any entity must hold. They define a set of methods available on an object.
### a. userInterface
The userInterface defines the data of the user’s details. An object is created here which will be used in various places of the application.
* #### Location: 
  * worktrolly_flutter/lib/interface/userInterface.dart

## 8) pages
The pages in the project design and give structure to every component. Each component has a <component>.dart, <componentHead>.dart and <componentBody.dart> file.  The <component>.dart file assembles the head and body files by the assistance of page-layout and navigators
### a. home-component 
The home-component is the page that first appears when a user visits the app.
* #### Custom Services Used:
  * NavigatorService
* #### Custom Interfaces Used:
  * userInterface
* #### Location: 
  * worktrolly_flutter/lib/pages/home-component
### b. login-component
The login-component deals with the user login by means of login with google.
* #### Custom Services Used:
  * NavigatorService
  * AuthService
  * ThemeService
* #### Custom Widgets Used:
  * flat-button
* #### Location: 
  * worktrolly_flutter/lib/pages/login-component
### c. Page-layout
The page-layout component brings together the <componentHead> and <componentBody>
* #### Custom Services Used:
  * NavigatorService
  * ThemeService
* #### Location: 
  * worktrolly_flutter/lib/pages/page-layout

