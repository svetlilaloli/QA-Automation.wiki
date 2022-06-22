# QA Automation Exam: "Contact Book"
Exam assignment for the "QA Automation" Course @ SoftUni.
## The "Contact Book" System
"Contact Book" is a simple information system for managing contacts. Each contact consists of **first name**, **last name**, **email**, **phone**, and **comments**. Users can view the contacts, search by keyword, and add new contacts. You are given the **RESTful API + Web client app + Desktop client app + Android mobile app client** for the contact management system. Your task is to write API tests and UI automated tests for the system.

## Web App Functionality
The "ContactBook" Web app supports the following operations:
- Add a new contact by given contact data
- View all contacts
- View contact details
- Search contacts by keyword

## Resetting the App
The app does not have persistent database storage, so you can reset it with a simple restart (stop & start).
- After restart, you will lose all changes, and the default sample data will be populated automatically.

## API Endpoints
- GET /api – list all API endpoints
- GET /api/contacts – list all contacts (returns JSON array of contacts)
- GET /api/contacts/:id – view contact details by id (returns JSON object)
- GET /api/contacts/search/:keyword – find contact by keyword
- POST /api/contacts – create a new contact
    - Post a JSON object in the request body, e. g.
```
{
    "firstName":"Marie", <br>
    "lastName":"Curie", <br>
    "email":"marie67@gmail.com", <br>
    "phone":"+1 800 200 300", <br>
    "comments":"Old friend" <br>
}
```
    - Fields firstName, lastName, and phone are mandatory
- DELETE /api/contacts/:id – delete a contact by id

## 1. ContactBook RESTful API: Automated API Tests 
- List contacts and assert that the first contact is "Steve Jobs".
- Find contacts by keyword "albert" and assert that the first result holds "Albert Einstein".
- Find contacts by keyword "missing{randnum}" and assert that the results are empty.
- Try to create a new contact with invalid data, and assert an error is returned.
- Create a new contact with valid data, and assert the new contact is added and is properly listed in the contacts list.
## 2. ContactBook Web App: Automated Selenium UI Tests 
Write Selenium-based automated UI tests for the "ContactBook" app. You should implement the following automated UI tests:
- List contacts and assert that the first contact is "Steve Jobs".
- Find contacts by keyword "albert" and assert that the first result holds "Albert Einstein".
- Find contacts by keyword "invalid2635" and assert that the results are empty.
- Try to create a new contact with invalid data, and assert an error is shown.
- Create a new contact with valid data, and assert the new contact is added and is properly listed at the end of the contacts page.
## 3. ContactBook Mobile App: Automated Appium UI Tests 
Write Appium-based automated mobile UI tests for the "ContactBook" Android mobile app. Implement the following automated testing scenario:
- Open the app.
- Connect to your backend API service.
- Search for the keyword "steve".
- Assert that "Steve Jobs" is returned as result.
## 4. ContactBook Desktop App: Automated Appium UI Tests 
Write Appium-based automated Windows UI tests for the "ContactBook" Windows desktop app. Implement the following automated testing scenario:
- Start the app.
- Connect to your backend API service.
- Search for the keyword "steve".
- Assert that "Steve Jobs" is returned as result.