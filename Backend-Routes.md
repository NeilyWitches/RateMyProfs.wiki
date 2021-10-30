## HTML
+ `GET / StaticPagesController#root`

## API Endpoints
### **`users`** 
+ `POST /api/users` - sign up a new user, returns current user information (the new user)
+ `GET /api/users/:id` - Route containing user's show page info. The current user may only see their own show page. Contains user info, a list of the ratings they have authored, and a list of the profs they have saved. 
+ `GET /api/schools/:id/users` - List of professors who teach at a particular school.
+ `PATCH /api/users/:id` - edit a user (only when id is current user)
+ `DELETE /api/users/:id` - delete a user (deletion is permanent. authored reviews are not deleted when user is deleted. after deletion of account, users are unable to edit / delete authored reviews.)
+ `GET /api/users/search` - custom route, used with a query string, returns users matching a search

Notes: 

A particular school's show page will show a list the professors that teach at that school.

Query string passed to index route for search will also include max number of results we want to return. A query will be made to populate the search landing page.

### **`session`**
+ `POST /api/session` - log in - returns current user information
+ `DELETE api/session` - log out

### **`prof_saves`**
+ `POST /api/prof_saves`- create a new prof_save
+ `GET /api/prof_saves/:user_id` - list of prof saves belonging to a user
+ `DELETE /api/prof_saves/:id/` - delete a prof save. current user can only delete their own prof_save.

Notes:

### **`profs`**
+ `POST /api/profs/` - create a new prof
+ `GET /api/:school_id/profs` - list of profs that work at a particular school
+ `GET /api/:user_id/profs` - list of saved profs the user has saved
+ `GET /api/profs/:id` - the information contained in a prof's show page.
+ `PATCH /api/profs/:id` - update a prof.

To create a new prof, a user may click add a prof to the end of a student search.

A prof's show page is an index listing of all of the reviews written about the  prof.

The deletion of a prof is impossible.

A bonus feature will show a list of similar profs on the prof's show page.

A school's show page will list some profs. The user may click see all students and fetch from the back end a list of profs who attend that school.

Users trying to edit a prof must be logged in as that prof.

### **`prof_reviews`**
+ `POST /api/profs/:prof_id/prof_reviews/ ` - create a new prof_review
+ `GET /api/prof/:prof_id/prof_reviews` - list of reviews written about a particular student
+ `PATCH /api/profs/:prof_id/prof_reviews/:id` - update a prof review, the current user must be the author of this review
+ `DELETE /api/profs/:prof_id/prof_reviews/:id` - deletion of review if current user is author

Notes:

Prof reviews are all completely nested under profs.

A user's show page will include a list of all the prof reviews they have authored.

### **`schools`**
+ `POST /api/schools/` - create a school.
+ `GET /api/schools/:id` - the information contained in a particular school's show page.
+ `GET /api/schools/:id/profs` - list of profs who work at a particular school
+ `GET /api/schools/search` - custom route, used with a query string, returns schools matching a search

Notes:

The form to create a school is accessible the same way the form is to create a new prof: by searching for a school and cliking add school at the bottom.

Editing a school is impossible.

The deletion of a school is impossible.

### **`school ratings`**
+ `POST /api/schools/:id/school_ratings` - form to complete a school rating
+ `PATCH /api/schools/:id/school_ratings/:id` - form to edit school rating if current user is the original author
+ `DELETE /api/schools/:id/school_ratings/:id` - deletion of school rating if current user is the original author

Notes:

A list of school ratings is found on a school's show page.