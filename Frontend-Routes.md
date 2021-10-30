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
> > > + `ProfIndex`
> > + `LeftSchool`
> > > + `Search`
> > > + `Sort`
> > > + `SchoolIndex`
> > + `LeftRate`
> > > + `RateA`
> > > + `RateAProfessor`
> > > + `RateASchool`
+ `/home`
> + `HomeSearch`
> + `HomeInfo`
+ `/schools/:schoolId`
> + `SchoolSummary`
> + `Top Profs`
> + `SchoolStats`
> + `SchoolRatingIndex`
+ `/schools/:schoolId/profs`
> + `ProfIndex`
+ `/schools/:schoolId/students`
> + `StudentIndex`
+ `/search`
> + `ProfIndex`
> + `SchoolIndex`
+ `/profReviews/:profId`
> + `ProfSummary`
> + `SimilarProfs` (Bonus)
> + `ProfReviewIndex`
+ `/profReviews/:profId/new`
> + `NewProfReviewForm`
## Logged In:
+ `/home`
> + `Header`
> > + `ProfileButton` (includes logout)
+ `/account`
> + `AccountHeader`
+ `/account/profile`
> + `EditProfile`
+ `/account/settings`
> + `EditSettings`
> + `DeleteUser`
+ `/account/ratings`
> + `ProfReviewsIndex`
> + `SchoolRatingsIndex`
> + `EditProfReview`
> + `EditSchoolRating`
+ `/account/savedProfs`
> + `ProfIndex`
+ `/search`
> + `AddProf`
> + `AddSchool`
+ `/profReviews/edit/:profReviewId`
> + `EditProfReviewForm`
> + `DeleteProfReview`
+ `/prof/new`
> + `NewProfForm`
+ `/schools/new`
> + `NewSchoolForm`
+ `/schoolRatings/new`
> + `NewSchoolRatingForm`
+ `/schoolratings/:schoolRatingId/edit`
> + `EditSchoolRatingForm`
> + `DeleteSchoolRating`
## Modals:
+ deleteUserConfirmation
+ deleteProfReviewConfirmation
+ deleteSchoolRatingConfirmation