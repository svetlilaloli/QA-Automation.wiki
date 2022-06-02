This document defines the homework assignments from the QA Automation Course @ SoftUni

## Appium Automated Tests for the "Summator" Android App

Implement Appium UI automated tests for the following sample Android mobile app "Summator":
 https://github.com/nakov/AndroidApp-Summator/releases/tag/v1.0.

The Automated Testing Scenario
1. Open the Summator app
2. Test with valid and invalid data
- With valid data: assert that result is correct
- With invalid data: assert that "error" is displayed in the result field

Get ids of elements, using Appium, connected to an Android Virtual Device in Android Studio.
    
Use C#, NUnit, Appium, Android Driver, Android SDK (for the Android Device Emulator).




## Appium Automated Tests for the "Contact Book" Android App

Implement Appium UI automated tests for the "Contact Book" Android app:
- APK's download release: https://github.com/nakov/ContactBook-AndroidClient/releases
- RESTful API live demo: https://contactbook.nakov.repl.co/api

The Automated Testing Scenario
1. Open the Contact Book app
2. Test with existing and non-existing contact name
- With valid data and a single result: assert that result is correct
- With valid data and multiple results (in our case multiple contacts): assert that result is correct
- With invalid data: assert that "Contacts found: 0" is displayed

Get ids of elements, using Appium, connected to an Android Virtual Device in Android Studio.
  	 
Use C#, NUnit, Appium, Android Driver, Android SDK (for the Android Device Emulator).



 
## Appium Automated Tests for the "Vivino" Android App

Implement Appium UI automated tests for the "Vivino" mobile app:

"Vivino" is a popular wine catalog and community app for wine lovers. We shall use specific app version to ensure the tests will run exactly as in this specific version:
- "Vivino" app for Android, version 8.18.11, which can be downloaded as APK package from: https://www.apkmirror.com/apk/vivino/vivino-wine-scanner/vivino-wine-scanner-8-18-11-release/vivino-buy-the-right-wine-8-18-11-3-android-apk-download/download

The Automated Testing Scenario
1. Run the Vivino app in the Android emulator.
2. Register in Vivino to create your own email + password, which you will use for the app testing. This registration is done by hand (not by the unit tests), one time only.
3. Login with pre-registered email + password.
4. Click on the [Search] tab.
 	 
5. Enter the following keywords for searching: "Katarzyna Reserve Red 2006".
6. Click on the first search result.
   
7. Assert that the wine name is correct: "Reserve Red 2006".
8. Assert the wine rating is a number in the range [1.00 ... 5.00].
9. Assert the wine highlights contain "Among top 1% of all wines in the world".
10. Assert the wine facts hold "Grapes: Cabernet Sauvignon, Merlot".
