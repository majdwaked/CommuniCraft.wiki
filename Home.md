# CommuniCraft API Documentation
Welcome to the official documentation for the CommuniCraft API. This comprehensive guide provides detailed information on how to interact with the various endpoints of the CommuniCraft API, enabling users to efficiently manage and engage with a wide range of crafting-related activities, including managing craft interests, skills, materials, tools, and projects.

## Base URL
The base URL for all API requests is http://localhost:8081. This is the root URL that you will use to access the CommuniCraft API. All endpoints documented here should be appended to this base URL to form the complete URL for each request.

## CommuniCraft API Endpoints
1. Register
Method: POST
Endpoint: /api/v1/auth/register
Description: This endpoint is used for user registration. It requires the user's email, name, password, and a bio.
Example Request Body:
{
  "email": "test@gmail.com",
  "name": "test",
  "password": "123456789",
  "bio": "hello world"
}


2. Login
Method: POST
Endpoint: /api/v1/auth/login
Description: This endpoint is used for user login. It requires the user's email and password.
Example Request Body:
{
  "email": "admin@gmail.com",
  "password": "123456789"
}


3. Create Craft Interest
Method: POST
Endpoint: /api/v1/admin/craft-interest
Description: Allows the creation of a new craft interest. Requires authentication.
Example Request Body:
{
  "interestName": "test21"
}


4. Get Craft Interests
Method: GET
Endpoint: /api/v1/craft-interests
Description: Retrieves a list of all craft interests. Requires authentication.


5. Edit Craft Interest
Method: POST
Endpoint: /api/v1/admin/craft-interest/{id}
Description: Edits a specified craft interest by ID. Requires authentication.
Example Request Body:
{
  "interestName": "test15"
}


6. Update Craft Skill
Method: POST
Endpoint: /api/v1/admin/craft-skill/{id}
Description: Updates a specific craft skill by ID. Requires authentication.
Example Request Body:
{
  "skillName": "test1"
}


7. Create Craft Skill
Method: POST
Endpoint: /api/v1/admin/craft-skill
Description: Creates a new craft skill. Requires authentication.
Example Request Body:
{
  "skillName": "test22"
}


8. Get Craft Skills
Method: GET
Endpoint: /api/v1/craft-skills
Description: Retrieves a list of all craft skills. Requires authentication.


9. Create Material
Method: POST
Endpoint: /api/v1/material
Description: Allows the creation of a new material. Requires authentication.
Example Request Body:
{
  "materialName": "test",
  "quantityAvailable": 10
}


10. Update Material
Method: POST
Endpoint: /api/v1/material/{id}
Description: Updates a specified material by ID. Requires authentication.
Example Request Body:
{
  "materialName": "test2",
  "quantityAvailable": 12
}


11. Get Materials
Method: GET
Endpoint: /api/v1/materials
Description: Retrieves a list of all materials. Requires authentication.


12. Delete Material
Method: DELETE
Endpoint: /api/v1/material/{id}
Description: Deletes a specified material by ID. Requires authentication.


13. Get Project Categories
Method: GET
Endpoint: /api/v1/project-categories
Description: Retrieves a list of all project categories. Requires authentication.


14. Create Project Category
Method: POST
Endpoint: /api/v1/admin/project-category
Description: Creates a new project category. Requires authentication.
Example Request Body:
{
  "categoryName": "test1"
}


15. Update Project Category
Method: POST
Endpoint: /api/v1/admin/project-category/{id}
Description: Updates a specified project category by ID. Requires authentication.
Example Request Body:
{
  "categoryName": "test0"
}


16. Create Tool
Method: POST
Endpoint: /api/v1/tool
Description: Allows the creation of a new tool. Requires authentication.
Example Request Body:
{
  "toolName": "test",
  "quantityAvailable": 10
}


17. Update Tool
Method: POST
Endpoint: /api/v1/tool/{id}
Description: Updates a specified tool by its ID. Requires authentication.
Example Request Body:
{
  "toolName": "test2",
  "quantityAvailable": 12
}


18. Get Tools
Method: GET
Endpoint: /api/v1/tools
Description: Retrieves a list of all tools. Requires authentication.


19. Delete Tool
Method: DELETE
Endpoint: /api/v1/tool/{id}
Description: Deletes a specified tool by its ID. Requires authentication.


20. Get User Profiles
Method: GET
Endpoint: /api/v1/profiles
Description: Retrieves a list of user profiles. Requires authentication.


21. Create User Profile
Method: POST
Endpoint: /api/v1/profile
Description: Allows the creation of a new user profile. Requires authentication.
Example Request Body:
{
  "profileName": "test2"
}


22. Update User Profile
Method: POST
Endpoint: /api/v1/profile/{id}
Description: Updates a specified user profile by its ID. Requires authentication.
Example Request Body:
{
  "profileName": "test3"
}


23. Delete User Profile
Method: DELETE
Endpoint: /api/v1/profile/{id}
Description: Deletes a specified user profile by its ID. Requires authentication.


24. Get User Projects
Method: GET
Endpoint: /api/v1/projects
Description: Retrieves a list of user projects. Requires authentication.


25. Create Project
Method: POST
Endpoint: /api/v1/project
Description: Allows the creation of a new project with various details like name, description, difficulty level, and more. Requires authentication.
Example Request Body:
{
  "projectName": "DIY Handmade Greeting Cards",
  "description": "Learn to make beautiful handmade greeting cards using various crafting techniques.",
  "difficultyLevel": "beginner",
  "groupSize": 4,
  "categoryID": 1,
  "profileID": 4,
  "skills": [3, 4],
  "interests": [14, 15]
}


26. Delete Project
Method: DELETE
Endpoint: /api/v1/project/{id}
Description: Deletes a specific project by its ID. Requires authentication.


27. Update User Project
Method: POST
Endpoint: /api/v1/project/{id}
Description: Updates a specified project by its ID with details like name, description, difficulty level, etc. Requires authentication.
Example Request Body:
{
  "projectName": "DIY Handmade Greeting Cards",
  "description": "Learn to make beautiful handmade greeting cards using various crafting techniques.",
  "difficultyLevel": "beginner",
  "groupSize": 4,
  "categoryID": 1,
  "profileID": 2,
  "skills": [3, 4],
  "interests": [16]
}


28. Get Project Collaborators
Method: GET
Endpoint: /api/v1/project/{projectId}/collaborators
Description: Retrieves a list of collaborators for a specific project by its ID. Requires authentication.


29. Create Project Collaborators
Method: POST
Endpoint: /api/v1/project/{projectId}/collaborator
Description: Adds collaborators to a specific project by its ID. Requires authentication.
Example Request Body:
{
  "userIDs": [2]
}


30. Delete Project Collaborator
Method: DELETE
Endpoint: /api/v1/project/{projectId}/collaborator/{userId}
Description: Removes a specific collaborator from a project. Requires authentication.


31. External API Get External Materials
Method: GET
Endpoint: /api/v1/external/materials
Description: Retrieves a list of external materials from an external API. Requires authentication.


32. External API Get External Tools
Method: GET
Endpoint: /api/v1/external/tools
Description: Retrieves a list of external tools from an external API. Requires authentication.


33. External API Get Project Ideas
Method: GET
Endpoint: /api/v1/external/project-ideas
Description: Retrieves a list of project ideas from an external API. Requires authentication.