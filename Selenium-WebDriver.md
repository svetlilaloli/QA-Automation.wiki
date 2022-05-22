This document defines the homework assignments from the QA Automation" Course @ SoftUni

## Search for “QA” in Wikipedia
- Write a test that opens a browser and navigates to https://wikipedia.org/.
- Then type "QA" in the search box and click [Enter].
- Assert that the browser opens the following URL: https://en.wikipedia.org/wiki/QA.
     
## Automated Tests for the "Number Calculator" App
1. Write Data-driven tests using Selenium WebDriver for the following app: https://sum-numbers.nakov.repl.co/
- Find the first text field and type some number
- Find the second text field and type some number
- Find the [Calculate] button and click on it
- Find the result box and take the text from it.
- Assert that the text is as expected, e. g. "Result: 22".

2. Test whether the [Reset] button works correctly
- Open the "Number Calculator" app
- Fill the form and click [Calculate]
- Assert that all fields are non-empty
- Click [Reset] to clear all fields
- Assert that all fields are empty

## Automated Test for the "URL Shortener" App
You are assigned to write automated tests for the "URL Shortener" Web app: https://shorturl.nakov.repl.co/.
The app holds a collection of URLs, accessible by a shortcode. It supports the following operations:
- Add a new URL - generates a short URL by given URL + shortcode
- Redirect from a short URL to the original URL (by clicking a short URL from the "Short URLs" table)
- View statistics: URL | Short URL | Date Created | Visits (from the "Short URLs" table)
   
Your task is to write automated UI tests to cover the following test scenarios:
### Test Home Page
- Open the home page 
- Assert that the title holds the text "URL Shortener".
### Test "Short URLs" Page
1. Open the "Short URLs" page: https://shorturl.nakov.repl.co/urls 
2. Assert the page title (CSS selector main > h1) is "Short URLs".
3. Find all table cells (CSS selector table tr > td).
4. Assert the first cell found holds https://nakov.com/.
5. Assert the second table cell holds https://shorturl.nakov.repl.co/go/nak
### Test "Add URL" Page
1. Create a new short URL from the [Add URL] with invalid data.
- Open the "Add URL" page
- Fill the form with invalid data
- Click the [Create] button
- Assert the red error message "Invalid URL!" is shown on the page
2. Create a new short URL from the [Add URL] with invalid data.
- Open the "Add URL" page
- Fill the form with valid data
- Ensure your testing data is unique. You can use DateTime.Now.Ticks
- Submit the form
- Ensure your Url is listed by finding all elements by link text. Use your uniquely generated URL as link text. 
- Assert the matching elements are exactly 1.
### Test "Visits"
To test the "visits" functionality, you should implement two automated tests:
- Visit an existing short URL and ensure that the visits' counter increases.
- Visit non-existing short URL and ensure an error is displayed.

__Hints:__
- When you click on a certain URL, it will open in a new tab. You may need to switch the Selenium driver to operate on the new tab, e. g. by `driver.SwitchTo().Window(driver.WindowHandles[1])`.
- To return back to the previous tab, you may use the following code: `driver.SwitchTo().Window(driver.WindowHandles[0])`.