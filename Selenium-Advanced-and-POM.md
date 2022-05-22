This document defines the homework assignments from the QA Automation course @ SoftUni 

## Automated Testing of "Student Registry" App
Write automated Selenium UI tests for the following app, which holds a registry of users: https://mvc-app-node-express.nakov.repl.co/
  
## Test Project Structure
Create an NUnit Test Project. As we will use the Page Object Model, we will have Page Object classes and test classes. Separate them into folders. 
 
### Create Page Object Classes
Create Page Object classes for each "Students Registry" App page. You should have a base PO class with common properties and methods for all PO child classes. The other PO classes – the "HomePage", the "ViewStudentsPage", and the "AddStudentPage" classes should inherit the "BasePage" base class.

1. Create the "BasePage" Page Object Class, containing:
- Field: IWebDriver driver (protected and readonly)
- Constructor: BasePage(IWebDriver driver)
- Virtual property: PageUrl
- Properties: LinkHomePage, LinkViewStudentsPage, LinkAddStudentsPage, ElementTextHeading
- Method: Open() => driver.Url = this.PageUrl;
- Method: IsOpen() => driver.Url == this.PageUrl;
- Methods: GetPageTitle(), GetPageHeading()

2. Create "HomePage" Page Object Class that inherits BasePage and contains:
- Constructor: HomePage(IWebDriver driver) 
- Properties: inherited + PageUrl (assigned correctly) + ElementStudentsCount
- Methods: inherited + GetStudentsCount()

3. Create "ViewStudentsPage" Page Object Class that inherits BasePage and contains:
- Properties: inherited + PageUrl (assigned correctly) + ListItemsStudents (of type ReadOnlyCollection<IWebElement>)
- Methods: inherited + GetStudentsList() (returns string[])
  
4. Create "AddStudentPage" Page Object Class that inherits BasePage and contains:
- Properties: inherited + PageUrl (assigned correctly) + ElementErrorMsg
- Form field properties: FieldStudentName, FieldStudentEmail, ButtonAdd
- Methods: AddStudent(string name, string email), GetErrorMsg()
 
### Write Selenium POM Tests

1. Create "BaseTest" class

The "BaseTest" class is a base class for all other test classes. It has the `OneTimeSetUp()` and `OneTimeTearDown()` methods, which initialize and quit the `ChromeDriver()`. 

2. Create "HomePageTests" class
  
- Test_HomePage_Content() test will open the "Home" page and assert that it has a correct title, heading and students count. 
- Test_HomePage_Links() test will check whether the "Home" page links open the correct pages. 
 
3. Create "ViewStudentsPageTests" class
- Test_ViewStudentsPage_Content() method should check the page content 
- Test_ViewStudentsPage_Links() method should check the links to the other pages.
  
4. Create "AddStudentPageTests" class
- Test_AddStudentPage_Content()
- Test_AddStudentPage_Links()
- Test_AddStudentPage_AddValidStudent() 
- Test_AddStudentPage_AddInvalidStudent()

### Run Tests
Run all tests and ensure they work correctly.