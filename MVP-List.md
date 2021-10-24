Rate My Students is a clone of Rate My Professors with a twist. The original application is a site in which students may rate / review professors they took at college so that other students may view the reviews and decide whether they would like to take that professor or not. Rate My Students  will flip the roles of the reviewer and the reviewee, but not the general audience. Students are still the primary viewer of the site, but instead view the site to be more critical of themselves, understand good study habits, and see what professors think of them.

### 1. Hosting on Heroku (0.5 days)
### 2. User Authentication (2 days)
+ Landing page from navigating to the root route will differ between logged in and logged out users
+ Users can sign up for new accounts, sign in to existing accounts, and log out from the current user
+ Users can use a demo login with full access to the site rather than creating a new account
+ After signing up, users will be directed to their profile, which they can edit at any time.
+ If an invalid input is provided at any point in the sign up or log in process, appropriate error messages will be displayed. These will be cleared on navigating away from the form's page.
+ Users cannot use certain features without logging in (creating, updating, and deleting reviews of students, and updating profile).
+ Users can make searches and from there, access some features of the site without the need to log in such as viewing school pages, reviews of students, and professor profiles.
+ Cannot log in as a student, only as a professor

### 3. CRUD Student Reviews (2 days)
+ Logged in users can create, update, or destroy reviews of students
+ Any and all users can read every student review and every school page
+ Each logged in user can like each review only once

### 4. School Page (2 days)
+ Each school will have a list of professors with links to their profiles
+ Each school will have a list of students sorted by rating (displaying a limited number) and will display average student rating
+ Displays the overall quality rating of the school.
+ Shows a list ratings on the school given by professors. Only users who have worked at the school may give rating.

### 5. Splash / Search with filters (2 days)
+ Homepage of the site primarily used to search, log in / log out / sign up / view or edit your profile
+ Available everywhere on the site
+ User may search for a school
+ User may search for a student using school / major as filters
+ User may search for a professor
+ Searching for a student is the default
+ Clicking a school will take user to school page
+ Clicking a student will take user to student's reviews
+ Clicking a professor will take user to professor profile

### 6. Professor profile (1 day)
+ Will include list of all authored reviews
+ list of students the professor taught

### 7. Production README (0.5 days)

## Bonus
### Similar Students
+ shows students with the same major who go to the same school
### Professor Verification
+ A user signing up as a professor must verify they are a real professor
+ Submitting a correction to a student's information
+ Submitting a correction to a school's page