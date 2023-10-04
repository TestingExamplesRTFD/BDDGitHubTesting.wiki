# User Stories:

## 1. As a user, I want to retrieve a list of repositories in the organization.******

### API Test:

Verify that a GET request to the organization's repositories endpoint (/orgs/:org/repos) returns a list of repositories.
Check that the response includes relevant repository information (e.g., name, description, URL).

_Exit Criteria for API Test:_

The GET request returns a status code of 200 OK.
The API response contains a list of repositories.
The list includes relevant repository information such as name, description, and URL.

### UI Test:

Navigate to the organization's repository page on the Git UI.
Ensure that the displayed repositories match the ones retrieved via the API.

_Exit Criteria for UI Test:_

The UI allows navigation to the organization's repository page.
The list of repositories displayed in the UI matches the list retrieved via the API.

## 2. As a user, I want to view detailed information about a specific repository.

### API Test:

Send a GET request to a specific repository's endpoint (/repos/:org/:repo) and verify the details.

_Exit Criteria for API Test:_

The GET request returns a status code of 200 OK.
The API response includes detailed information about the specific repository.
The details in the API response match the expected repository information.

### UI Test:

Navigate to the specific repository's page on the Git UI.
Verify that the details (e.g., name, description, owner) match the information retrieved via the API.

_Exit Criteria for UI Test:_

The UI allows navigation to the specific repository's page.
The repository details displayed in the UI match the details retrieved via the API.

## 3. As a user, I want to create a new repository in the organization.

### API Test:

Send a POST request to the organization's repositories endpoint with the required data to create a new repository.
Confirm that a new repository is created with the provided details.

_Exit Criteria for API Test:_

The POST request returns a status code of 201 Created.
The API response includes the newly created repository's information.
A query to fetch the newly created repository returns the expected data.
The new repository is correctly persisted in the database.

### UI Test:

Navigate to the "Create Repository" page on the Git UI.
Fill in the necessary information and create a new repository.
Check that the new repository appears in the organization's repository list.

_Exit Criteria for UI Test:_

The UI allows navigation to the "Create Repository" page.
The UI successfully creates a new repository when the required information is provided.
After creation, the new repository is displayed in the organization's repository list.

## 4. As a user, I want to edit the details of an existing repository.

### API Test:

Send a PATCH request to update the details of an existing repository.
Confirm that the repository's details are updated as expected.

_Exit Criteria for API Test:_

The PATCH request returns a status code of 200 OK.
The API response includes the updated repository details.
A query to fetch the repository's details returns the updated information.
The updated details are correctly reflected in the database.

### UI Test:

Navigate to the repository's settings or edit page on the Git UI.
Modify the repository's details and save the changes.
Verify that the changes are reflected in the repository's information.

_Exit Criteria for UI Test:_

The UI allows users to edit and save repository details.
After saving, the UI displays the updated repository information.
The updated details match the information entered by the user.
The changes are reflected in the API response when retrieving the repository details.

## 5. As a user, I want to delete a repository from the organization.

### API Test:

Send a DELETE request to delete a specific repository.
Confirm that the repository is deleted, and it no longer appears in the list.

_Exit Criteria for API Test:_

The DELETE request returns a status code of 204 No Content.
A query to fetch the deleted repository returns a not found error.
The deleted repository is no longer listed in the organization's repositories.

### UI Test:
Navigate to the repository's settings or delete page on the Git UI.
Confirm the deletion of the repository and verify that it is removed from the organization's repository list.

_Exit Criteria for UI Test:_

The UI allows navigation to the repository's settings or delete page.
The UI successfully deletes the repository when confirmed.
After deletion, the repository is no longer listed in the organization's repository page.


