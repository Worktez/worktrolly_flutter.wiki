## Getting started with flutter-
1. Install Flutter for your Operating System from [Flutter-dev Install](https://flutter.dev/docs/get-started/install)
2. Add Flutter to the PATH environment variable:
    * From the Start search bar, enter ‘**env**’ and select **Edit environment variables for your account**.
    * Under **User** variables check if there is an entry called **Path**:
        * If the entry exists, click on ‘**edit**’ and add a new entry by pasting the full path to **flutter\bin** 
        * If the entry doesn’t exist, create a new user variable named **Path** with the full path to **flutter\bin** as its value.
3. Android Setup-
    * Download and install Android Studio from [Download Android Studio and SDK tools](https://developer.android.com/studio)
    * Complete the setup by keeping the defaults on the **Android Studio Setup Wizard**
    * Go to **SDK manager**> **SDK tools** and install **Android SDK Command-line Tools** to avoid errors later.
    * Go to **AVD manager** and create a Virtual device emulator
4. Run command `flutter doctor` on your command prompt. If you encounter a warning regarding the Android toolchain, run command `flutter doctor --android-licenses` and accept all licenses that are prompted.

***

## Setup for worktrolly_flutter project-
1. Fork the [worktrolly_flutter](https://github.com/Worktez/worktrolly_flutter) repository.
2. Clone your fork: `git clone <your forked repository>`
3. Add Upstream: `git remote add upstream  <Original Repository>`
4. Check the upstream: `git remote -v`
5. Firebase project setup-
    * Use ‘com.example.worktrolly_flutter’ as **Package name** and ‘worktrolly_flutter’ as the **App nickname**
    * Download the **google-services.json** into worktrolly_flutter > android > app
6. Run the command `./gradlew signingReport`
7. Copy the generated 'SHA1' under the **SHA certificate fingerprints** in your Firebase project
8. Then download and replace the **google-services.json** in worktrolly_flutter > android > app
9. Run command `flutter pub get`
10. Start the emulator and run the app using `flutter run`

