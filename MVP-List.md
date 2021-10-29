Rate My Students is a clone of Rate My Professors with a twist. The original application is a site in which students may rate / review professors they took at college so that other students may view the reviews and decide whether they would like to take that professor or not. Rate My Students  will flip the roles of the reviewer and the reviewee, but not the general audience. Students are still the primary viewer of the site, but instead view the site to be more critical of themselves, understand good study habits, and see what professors think of them.

### 1. Hosting on Heroku (0.5 days)
### 2. User Authentication (2 days)
+ Landing page from navigating to the root route will differ between logged in and logged out users
+ Users can sign up for new accounts, sign in to existing accounts, and log out from the current user
+ Users can use a demo login with full access to the site rather than creating a new account
+ After signing up, users will be directed to their profile, which they can edit at any time.
+ If an invalid input is provided at any point in the sign up or log in process, appropriate error messages will be displayed. These will be cleared on navigating away from the form's page.
+ Users cannot use certain features without logging in.
+ Users can access all other features of the site without the need to log in.
+ Can long as a student or a professor.

### 3. CRUD Prof Reviews (2 days)
+ Any user can anonymously create, update, or destroy reviews of students.
+ Any and all users can read every student review and every school page. They can also create student reviews and school ratings. Users were signed in upon creating their own review / rating, also have the option to edit and delete that review as long as they are signed in.
+ Prof reviews can be liked 
+ The show page for each prof
+ Gives a statistical summary of the prof ratings

### 4. School Page (2 days)
+ Each school will have a list of professors with links to their reviews sorted by rating (displaying a limited number), and will display average prof rating
+ Displays the overall quality rating of the school.
+ Shows a list ratings on the school given by users.

### 5. Home / Search with filters (2 days)
+ Homepage of the site primarily used to search, log in / log out / sign up / view or edit your profile
+ Search is available everywhere on the site
+ User may search for a school
+ User may search for a professor using school / dept as filters
+ Searching for a professor is the default
+ Clicking a school will take user to school page
+ Clicking a professor will take user to prof's reviews

### 6. User profile (students) (1 day)
+ Allows option to edit and displays user info.
+ Allows option to edit and displays list of authored reviews / ratings.
+ Allows option to edit and displays list of saved profs.

### 7. Production README (0.5 days)

## Bonus
### Similar Students
+ shows students with the same major who go to the same school
### Professor Verification
+ A user signing up as a professor must verify they are a real professor
+ Submitting a correction to a student's information
+ Submitting a correction to a school's page