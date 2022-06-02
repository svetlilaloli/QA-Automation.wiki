This document defines the homework assignments from the QA Automation Course @ SoftUni.

## Appium Automated Tests for "Summator" App

Implement Appium UI automated tests for the following sample Windows desktop app "Summator":
https://github.com/nakov/WindowsFormsApp-Summator.
 
_Use C#, NUnit, Appium, and WinAppDriver._

Automated Testing Scenario
1. Open the Summator app
2. Test with valid and invalid data
- With valid data: assert that result is correct
- With invalid data: assert that “error” is displayed in the result field

Get ids of elements, using WAD UI Recorder.

## Appium Automated Tests for 7-Zip Windows App

Implement Appium UI automated tests for the 7-zip file archiver.
The target app version for testing is 7Zip version 19.00. Download it from: https://www.7-zip.org/.
 
_Use C#, NUnit, Appium, and WinAppDriver._

7-Zip Testing Scenario
1. Create a 7-Zip archive, holding all the files from the 7-Zip program folder with LZMA2 maximum compression level
2. Extract the archive
3. Compare the original and the extracted files. They should be the same file size and content.

Select the following maximum compression options:
- 7z file format
- Ultra compression level
- LZMA2 algorithm
- Dictionary size 1536MB
- Word size 273