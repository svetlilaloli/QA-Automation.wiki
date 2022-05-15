This document defines the practice and homework assignments for the "QA Automation" Course @ SoftUni.
1. The Project for Testing: GitHub Issues API<be>
**GitHub Issues** is a popular issue tracking software, coming with all GitHub repositories. It is available for free, after a free registration in GitHub. 
2. API Endpoints for GitHub Issues

GitHub Issues provides the standard RESTful **API endpoints**, which can be accessed with Postman HTTP client from https://api.github.com:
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

3. Create Postman Collection of Requests

The Postman collection should hold all HTTP requests for the GitHub API, related to issues and issue comments. The Postman collection may be structured in folders and the requests should have appropriate names.

- **Retrieve All Issues from Repo** (GET https://api.github.com/repos/{{user}}/{{repo}}/issues). 

_Note:_ The issues in this repo could be thousands and returning all of them will be too slow and the response will be huge. To optimize the speed, the GitHub API uses paging. By default, the above request will return the most recent 30 issues. You can request the others by using a request parameter "page":
- **Retrieve Issue by Number** (GET https://api.github.com/repos/{{user}}/{{repo}}/issues/1). 

_Note:_ "issue number" (in this example 1) and "issue id" are different identifiers of the same issue. The issue id is a global unique issue identifier in the GitHub issues database. The issue number is a local identifier within the current project's issue tracker.

If you try to retrieve a non-existing issue from the GitHub API (for example issue #0), you will get 404 Not Found.
- **Create a New Issue** (POST https://api.github.com/repos/{{user}}/{{repo}}/issues). 
In case of success, the HTTP response should have status 201 Created and should hold in the response body a JSON object, holding the number of the new issue, together with other issue details. In case you don't provide valid authentication for the GitHub API for the HTTP request, you will get an error response: 401 Unauthorized or 404 Not Found.
Sometimes GitHub returns 404 Not Found when you request a resource without proper authentication instead of the correct HTTP status code. This is semantically incorrect, but GitHub returns this to avoid "information disclosure". Be warned that if you get 404 Not Found from GitHub, this may mean "Unauthorized access".
- **Edit Existing Issue** (PATCH https://api.github.com/repos/{{user}}/{{repo}}/issues/10). On success, the HTTP response should have status 200 OK and should hold the edited issue as response body. 

__Note:__ You can edit only your own issues. Repo admins can edit also other user's issues. If you try to edit an issue without sufficient privileges, you will get 403 Forbidden. 
- **Close Existing Issue** (PATCH https://api.github.com/repos/{{user}}/{{repo}}/issues/15). The HTTP response should have status 200 OK and should hold the edited issue as a response body. 

__Note:__ You can edit / close only your own issues. Repo admins can edit or close user's issues. If you try to close an issue without sufficient privileges, you will get 403 Forbidden.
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
