## Organization for Frontend Components:
+ Root
    + App
        + `Header`
        + `LeftBar`
        + [ Main Component ]
        + `Footer`

***
The following routes will be defined in the App Component.

## If not logged in:
+ `/home`
    + `HomeSignUp`
+ `/`
    + `Header`
    + `LogInSignUp`
+ `/signup`
    + `SignUpForm`
+ `/login`
    + `LogInForm`

***

## Either:
+ `/` (exact)
    + Redirects to `/home`
+ `/`
    + `Header`
        + `HomeButton`
        + `HeaderSearch`
        + `Socials`
    + `LeftBar`
        + `LeftProfs`
            + `SearchBy`
            + `SearchByName`
            + `SearchBySchool`
            + `ProfIndex`
        + `LeftSchool`
            + `Search`
            + `Sort`
            + `SchoolIndex`
        + `LeftRate`
            + `RateA`
            + `RateAProfessor`
            + `RateASchool`
+ `/home`
    + `HomeSearch`
    + `HomeInfo`
+ `/schools/:schoolId`
    + `SchoolSummary`
    + `Top Profs`
    + `SchoolStats`
    + `SchoolRatingIndex`
+ `/schools/new`
    + `NewSchoolForm`
+ `/schools/:schoolId/newSchoolRating`
    + `NewSchoolRatingForm`
+ `/schools/:schoolId/profs`
    + `ProfIndex`
+ `/search`
    + `AddProf`
    + `AddSchool`
+ `/search/profs/:profSearchQuery`
    + `ProfIndex`
+ `/search/schools/:schoolSearchQuery`
    + `SchoolIndex`
+ `/profs/:profId`
    + `ProfSummary`
    + `SimilarProfs` (Bonus)
    + `ProfReviewIndex`
+ `/profs/new`
    + `NewProfForm`
+ `/profs/:profId/newProfReview`
    + `NewProfReviewForm`
## Logged In:
+ `/home`
    + `Header`
        + `ProfileButton` (includes logout)
+ `/:userId`
    + `AccountHeader`
+ `/:userId/profile`
    + `EditProfile`
+ `/:userId/settings`
    + `EditSettings`
    + `DeleteUser`
+ `/:userId/ratings`
    + `ProfReviewsIndex`
    + `SchoolRatingsIndex`
    + `EditProfReview`
    + `EditSchoolRating`
+ `/:userId/savedProfs`
    + `ProfIndex`
+ `/:userId/ratings/profReviews/:profReviewId/edit`
    + `EditProfReviewForm`
    + `DeleteProfReview`
+ `/:userId/ratings/profReviews/:profReviewId/edit`
    + `EditSchoolRatingForm`
    + `DeleteSchoolRating`
## Modals:
+ deleteUserConfirmation
+ deleteProfReviewConfirmation
+ deleteSchoolRatingConfirmation