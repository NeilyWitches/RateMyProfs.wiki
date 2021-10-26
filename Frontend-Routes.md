## Organization for Frontend Components:
+ Root
> + App
> > + `Header`
> > + `LeftBar`
> > + [ Main Component ]
> > + `Footer`

***
The following routes will be defined in the App Component.

## If not logged in:
+ `/home`
> + `HomeSignUp`
+ `/`
> + `Header`
> > + `LogInSignUp`
+ `/signup`
> + `SignUpForm`
+ `/login`
> + `LogInForm`

***

Note: The sign up / sign in form has a backend route rather than a frontend route.

## Either:
+ `/` (exact)
> + Redirects to `/home`
+ `/`
> + `Header`
> > + `HomeButton`
> > + `HeaderSearch`
> > + `Socials`
> + `LeftBar`
> > + `LeftProfs`
> > > + `SearchBy`
> > > + `SearchByName`
> > > + `SearchBySchool`
> > + `LeftSchool`
> > > + `Dept`
> > > + `Sort`
> > > + `Index`
> > + `LeftRate`
> > > + `RateA`
> > > + `RateAProf`
> > > + `RateASchool`
+ `/home`
> + `HomeSearch`
> + `HomeInfo`
+ `/professors/:userId`
> + `UserInfo`
> + `SchoolIndex`
> + `AuthoredReviews`
+ `/schools/:schoolId`
> + `SchoolSummary`
> + `Top Students`
> + `SchoolStats`
> + `SchoolRatingIndex`
> + `/schools/:schoolId/professors`
> > + `ProfIndex`
> + `/schools/:schoolId/students`
> > + `StudentIndex`
+ `/search`
> + `ProfIndex`
> + `StudentIndex`
> + `SchoolIndex`
+ `/studentreviews/:studentId`
> + `StudentSummary`
> + `SchoolIndex`
> + `SimilarStudents` (Bonus)
> + `StudentReviewIndex`
## Logged In:
+ `/home`
> + `Header`
> > + `ProfileButton` (includes logout)
> + `MyRatingsButton`
+ `/account`
> + `AccountHeader`
+ `/account/profile`
> + `EditProfile`
+ `/account/settings`
> + `EditSettings`
> + `DeleteUser`
+ `/account/ratings`
> + `StudentReviewsIndex`
> + `SchoolRatingsIndex`
> + `EditStudentReview`
> + `EditSchoolRating`
+ `/search`
> + `AddStudent`
> + `AddSchool`
+ `/studentreviews/new`
> + `NewStudentReviewForm`
+ `/studentreviews/edit/:studentReviewId`
> + `EditStudentReviewForm`
> + `DeleteStudentReview`
+ `/students/new`
> + `NewStudentForm`
+ `/schools/new`
> + `NewSchoolForm`
+ `/schoolsratings/new`
> + `NewSchoolRatingForm`
+ `/schoolratings/edit/:schoolRatingId`
> + `EditSchoolRatingForm`
> + `DeleteSchoolRating`
## Modals:
+ deleteUserConfirmation
+ deleteStudentReviewConfirmation
+ deleteSchoolRatingConfirmation