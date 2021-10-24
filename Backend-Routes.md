## HTML
+ `GET / StaticPagesController#root`

## API Endpoints
### **`users`** 
+ `POST /api/users` - sign up a new user, returns current user information (the new user)
+ `GET /api/users/:id` - User's show page. Show's the professor's name, the shool(s) at which they work, and a list of the reviews they wrote.
+ `GET /api/schools/:id/users` - List of professors who teach at a particular school.
+ `PATCH /api/users/:id` - edit a user (only when id is current user)
+ `DELETE /api/users/:id` - delete a user (deletion is permanent. authored reviews are not deleted when user is deleted. after deletion of account, users are unable to edit / delete authored reviews.)
+ `GET /api/users/search` - custom route, used with a query string, returns users matching a search

Notes: 

Seeing a list of the professors who liked / disliked a review of a student will be done on the front end.

A particular school's show page will show a list of users: the professors with accounts on the site that teach at that school.

Query string passed to index route for search will also include max number of results we want to return. A query will be made to populate the search landing page.

### **`session`**
+ `POST /api/session` - log in - returns current user information
+ `DELETE api/session` - log out

### **`students`**
+ `POST /api/students`- form to create a new student
+ `GET /api/students/:id/student_reviews` - list of reviews written about the student
+ `GET /api/schools/:id/students` - list of students who go to a particular school
+ `GET /api/students/search` - custom route, used with a query string, returns students matching a search with search filters applied

Notes: 

To create a new student, a logged in user may click add a student to the end of a student search.

A student's show page is an index listing of all of the reviews written about the student.

The deletion of a student is impossible.

A bonus feature is purely on the front end which will show a list of similar students on the student's show page.

A school's show page will list some students, but this will be handled on the front end. The user may click see all students and be redirected on the back end to a list of students who attend that school. 

For now editing a student is impossible, but as a potential bonus feature, might add the feature of submitting a correction to a student.

### **`student_reviews`**
+ `POST` /api/students/:id/student_reviews/ ` - form to create a new student_review
+ `GET /api/students/:id/student_reviews` - list of reviews written about a particular student
+ `PATCH /api/students/:id/student_reviews/:id` - form to edit a student review, the current user must be the author of this review
+ `DELETE /api/students/:id/student_reviews/:id` - deletion of review if current user is author

Notes:

Student reviews are all completely nested under students.

A professor's show page will include a list of all the student reviews they have authored.

A paraticular school's show page will show a few reviews of students who go to that school.

### **`schools`**
+ `POST /api/schools/` - form to create a school.
+ `GET /api/schools/:id` - a particular school's show page. shows list of school ratings.
+ `GET /api/schools/:id/students` - list of students who go to a particular school
+ `GET /api/schools/:id/users` - List of professors who teach at a particular school.
+ `GET /api/schools/search` - custom route, used with a query string, returns schools matching a search

Notes:

The form to create a school is accessible the same way the form is to create a new student: by searching for a school and cliking add school at the bottom.

For now editing a student is impossible, but as a potential bonus feature, might add the feature of submitting a correction to a student.

The deletion of a school is impossible.

A professor's show page will list the schools at which they have taught or teach, and a student's show page (their list of reviews) will show the schools the student has atteneded.

### **`school ratings`**
+ `POST /api/schools/:id/school_ratings` - form to complete a school rating
+ `PATCH /api/schools/:id/school_ratings/:id` - form to edit school rating if current user is the original author
+ `DELETE /api/schools/:id/school_ratings/:id` - deletion of school rating if current user is the original author

Notes:

A list of school ratings is found on a school's show page.