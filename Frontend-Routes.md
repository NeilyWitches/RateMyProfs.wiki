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
+ `/schoolRatings/new`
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
+ `/profReviews/new`
    + `NewProfReviewForm`
## Logged In:
+ `/home`
    + `Header`
        + `ProfileButton` (includes logout)
+ `/users/:userId`
    + `AccountHeader`
+ `/users/:userId/profile`
    + `EditProfile`
+ `/users/:userId/settings`
    + `EditSettings`
    + `DeleteUser`
+ `/users/:userId/ratings`
    + `ProfReviewsIndex`
    + `SchoolRatingsIndex`
    + `EditProfReview`
    + `EditSchoolRating`
+ `/users/:userId/savedProfs`
    + `ProfIndex`
+ `/profReviews/:profReviewId/edit`
    + `EditProfReviewForm`
    + `DeleteProfReview`
+ `/schoolRatings/:schoolRatingId/edit`
    + `EditSchoolRatingForm`
    + `DeleteSchoolRating`
## Modals:
+ deleteUserConfirmation
+ deleteProfReviewConfirmation
+ deleteSchoolRatingConfirmation