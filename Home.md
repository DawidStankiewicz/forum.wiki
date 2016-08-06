# Project Forum
The web application in Java. As the title suggests it is a web forum. 

## Current function:
- Creating a user profile at [/registration](http://localhost:8080/forum/registration).
- Display of user profiles at [/user/{username}](http://localhost:8080/forum/user/user) or [/user/id/{id}](http://localhost:8080/forum/user/id/1). Display your own profile at [/myprofile](http://localhost:8080/forum/myprofile).
- Editing your profile at [/myprofile/edit](http://localhost:8080/forum/myprofile/edit).
- Removal user profile at [/myprofile/delete](http://localhost:8080/forum/myprofile/delete). This operation requires a password confirmation.
- Display lists of on the homepage: all existing sections, recent topics, recent posts.
- Display all topics from section at [/section/{id}](http://localhost:8080/forum/section/1).
- Display topic and posts at [/topic/{id}](http://localhost:8080/forum/topic/1).