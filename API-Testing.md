This document defines the practice and homework assignments for the "QA Automation" Course @ SoftUni.
## Test GitHub Issues API<br>
https://api.github.com
- **GET endpoints** – respond with JSON object as result.
    - GET /repos/{user}/{repo}/issues – returns the issues in given GitHub repo.
    - GET /repos/{user}/{repo}/issues/{num} – returns the specified issue.
    - GET /repos/{user}/{repo}/issues/{num}/comments – returns the comments for an issue.
    - GET /repos/{user}/{repo}/issues/comments/{id} – returns the specified comment.
- **POST / PATCH / DELETE endpoints** – all of them need authentication.
    - POST /repos/{user}/{repo}/issues – creates a new issue.
    - PATCH /repos/{user}/{repo}/issues/{num} – modifies the specified issue.
    - POST /repos/{user}/{repo}/issues/{num}/comments – creates a new comments for certain issue.
    - PATCH /repos/{user}/{repo}/issues/comments/{id} – modifies existing comment.
    - DELETE /repos/{user}/{repo}/issues/comments/{id} – deletes existing comment.

_Note:_ In GitHub API some requests (mostly retrieval requests) identify the resources **by number**. The **issue number** is the sequential number (1, 2, 3, …) inside the project issue tracker. The issue **id** / comment **id** is global identifier (such as 762541045, 843104478).
## Authentication in GitHub API
Some GitHub API endpoints need authentication. In Postman, you can use Basic authentication, using your GitHub username + a password (token) created from the "Personal Access Tokens" section in the GitHub user profile setting.
 
Once, a personal access token is created in GitHub, it can be used from Postman by adding a "Basic authentication" header for the HTTP request. 
### Create Postman Collection of Requests
1. Test "All Issues" GET Request  
- Assert that the returned status code is "200 OK".
- Assert that the returned "Content-Type" is "application/json; charset=utf-8".
- Assert that the HTTP body holds a JSON array of issues, and each issue is an object, holding id (number) and title (string).

_Note:_ The issues in this repo could be thousands and returning all of them will be too slow and the response will be huge. To optimize the speed, the GitHub API uses paging. By default, the above request will return the most recent 30 issues. You can request the others by using a request parameter "page":
2. Test "Get Issue by Number" GET Request 
- GET request for valid issue.
    - The request should return 200 OK + the requested issue as JSON object.
    - Assert that the returned data is a JSON object, with "id" and "number" properties, which hold integers.
- GET request for invalid issue (e. g. #63163341265), which should return status code 404 Not Found.

_Note:_ "issue number" (in this example 1) and "issue id" are different identifiers of the same issue. The issue id is a global unique issue identifier in the GitHub issues database. The issue number is a local identifier within the current project's issue tracker.
3. Test "Create Issue" POST Request
- POST request with valid auth data and valid JSON body.
    - The request should return status code 201 Created + the new issue as a JSON object.
    - Assert that the returned data is a JSON object, with "id" and "number" properties, which hold integers.
    - Assert that the posted issue data (e. g. the issue title) is the same as the returned issue data.
- Unauthenticated POST request (without the "Authorization" header) should return 404 Not Found.
- Invalid POST request body (when the "title" is missing) should return an error status code 422 Unprocessable Entity.
4. Test "Edit Existing Issue" PATCH Request
- PATCH request with valid auth data and valid JSON body (e. g. holding a new title):
    - The request should return 200 ОК + the modified issue as a JSON object.
    - Assert that the returned data is a JSON object, with "id" and "number" properties, which are integers.
    - Assert that the issue data from the request is the same as the issue data returned by the response (e. g. assert that the new title is correctly assigned to the existing issue).
- Patching an invalid issue (with a non-existing ID) should return 404 Not Found.
- Unauthenticated PATCH request (without the "Authorization" header) should return 401 Unauthorized.
5. Run the Postman Tests with the Collection Runner
6. Run the Postman Tests from the Console
Export the Postman collection and the environment. <br>
Install node.js<br>
Install newman<br>
> newman run [collection_name.json] -e [environment_name.json] -d [external_data] -r [prefered_reporter]

- **Retrieve All Labels for Issue** (GET https://api.github.com/repos/{{user}}/{{repo}}/issues/13/labels). The HTTP response should have status 200 OK and should hold the issue labels as response body in JSON format (array of labels). In case of no labels available for the specified issue, the HTTP response body will hold and empty JSON array: [].
- **Create a Comment for Issue** (POST https://api.github.com/repos/{{user}}/{{repo}}/issues/1/comments). The HTTP response should have status 201 Created and should hold the new comment as response body in JSON format. If you try to create a comment in a repo, where you don't have sufficient privileges, you will get 403 Forbidden.
- **Retrieve All Comments for Issue** (GET https://api.github.com/repos/{{user}}/{{repo}}/issues/10/comments). The HTTP response should have status 200 OK and should hold the issue comments as response body in JSON format (array of comments). In case of no comments available for the specified issue, the HTTP response body will hold and empty JSON array. 
- **Retrieve Comment by Id** (GET https://api.github.com/repos/{{user}}/{{repo}}/issues/comments/1126872859). The HTTP response should have status 200 OK and should hold the new issue comment in JSON format. 
Edit Existing Comment
Edit existing comment by id. The comment id is global for the entire GitHub (in this example #1126872859), but still, the user and repo for the comment are required in the request URL:
Request	PATCH https://api.github.com/repos/testnakov/test-nakov-repo/issues/comments/1126872859). The HTTP response should have status 200 OK and should hold the modified issue comment in JSON format. 

__Note:__ You can edit only your own comments. Repo admins can edit also other user's comments. If you try to edit a comment without sufficient privileges, you will get 401 Unauthorized or 403 Forbidden.
- **Delete Existing Comment** (DELETE https://api.github.com/repos/{{user}}/{{repo}}/issues/comments/{{id}}). The HTTP response should have status 204 No Content and should hold empty body. In case of non-existing comment, the above request will return 404 Not Found. 

__Note:__ You can delete only your own comments. Repo admins can delete also other user's comments. If you try to delete a comment without sufficient privileges, you will get 401 Unauthorized or 403 Forbidden.

4. Write Postman Tests
Write Postman tests for the requests from your GitHub Issues API collection.

Postman allows writing simple automated tests in JavaScript for each type of HTTP requests. The test itself is a JavaScript code, which uses the **pm** object in Postman. Postman HTTP request-level tests are based on the Chai assertion library (https://chaijs.com) and use the BDD (behavior-driven development) syntax of assertion. 

