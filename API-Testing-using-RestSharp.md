1. Create a NUnit project in VisualStudio
2. Install RestSharp NuGet package

### Test "All Issues" GET Request
- Assert that the returned status code is **200 OK**.
- Assert that the HTTP body holds a **JSON array** of issues, and each issue is an object, holding **id** (number) and **title** (string).
### Test "Get Issue by Number" GET Request
- GET request for valid issue.
    - The request should return **200 OK** and the requested issue as a JSON object.
    - Assert that the returned data is a JSON object, with "**id**" and "**number**" properties, which hold positive integers.
- GET request for invalid issue (e. g. #63163341265), which should return status code **404 Not Found**.
### Test "Create Issue" POST Request
- POST request with valid auth data and valid JSON body.
    - The request should return status code **201 Created** and the new issue as a JSON object.
    - Assert that the returned data is a JSON object, with "**id**" and "**number**" properties, which hold integers.
    - Assert that the posted issue data (e. g. the issue title) is the same as the returned issue data.
- Unauthenticated POST request (without the "Authorization" header) should return **404 Not Found**.
- Invalid POST request body (when the "title" is missing) should return an error status code **422 Unprocessable Entity**.
### Test "Edit Existing Issue" PATCH Request
- PATCH request with valid auth data and valid JSON body (e. g. holding a new title):
    - The request should return **200 ОК** and the modified issue as a JSON object.
    - Assert that the returned data is a JSON object, with "**id**" and "**number**" properties, which are integers.
    - Assert that the issue data from the request is the same as the issue data returned by the response (e. g. assert that the new title is correctly assigned to the existing issue).
- Patching an invalid issue (with a non-existing ID) should return **404 Not Found**.
- Unauthenticated PATCH request (without the "Authorization" header) should return **401 Unauthorized**.
