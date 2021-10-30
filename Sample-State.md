```
javascript
{
    entities: {
        users: {
            // There might be different information for each user depending on how the current user has interacted with them
            // 11 is the current user, so will be the only one that might have "email" in their state
            11: {
                id: 1,
                email: "ajin98@gmail.com",
                firstName: "Ashley",
                lastName: "Jin",
                gradYr: 2019,
                schoolId: 1,
                profId: 11,
            },
            18: {
                gradYr: 2018,
                schoolId: 1,
                profId: null,
            },
            // Users cannot know more about other users since reviewers are anonymous.
        },
        profReview: {
            31: {
                id: 31,
                body: "Dr. Pandya is just like Ted from "How I met your mother". Coming from a communications background I never thought I would be interested in physics, but this professor really made me want to become an Einstein. This class is HARD. H. A. R. D. but if you put the work in you'll know as much as Newton... And then some!",
                quality: 4.0,
                difficulty: 4.0,
                class: PHY 185,
                grade: 'Rather not say.',
                schoolId: 1,
                tag1: 'get ready to read',
                tag2: 'skip class? you won't pass.',
                tag3: 'extra credit.',
                forCredit: true,
                attendance: false,
                takeAgain: true,
                txtBook: false
            },
            32: {
                id: 32,
                body: "Neil was admirable professor, with a great power of lucid exposition. His understanding is expressed in how tangible he makes the course content to students. I had no prior physics experience and he helped me grasp the concepts with ease. It is a college physics class though and nothing less than your best effort should be exerted.",
                quality: 5.0,
                difficulty: 3.0,
                class: PHY 185,
                grade: 'A+',
                schoolId: 1,
                tag1: 'inspirational',
                tag2: 'skip class? you won't pass.',
                tag3: 'test heavy',
                forCredit: true,
                attendance: false,
                takeAgain: true,
                txtBook: true
            },
        likes: {
            2: {
                id: 2,
                type: true,
                liker_id: 1,
                review_id: 31,
                createdAt: "2021-05-01T07:28:26.524Z"
            },
        },
        schools: {
            1: {
                id: 1,
                name: "Bergen Community College",
                city_state: "Paramus, New Jersey",
                website: "https://bergen.edu/"
            },
            2: {
                id: 2,
                name: "New Jersey City University",
                city_state: "Jersey City, New Jersey",
                website: "https://www.njcu.edu/"
            },
        },
        school_ratings: {
            5: {
                id: 1,
                internet: 5,
                facilities: 5,
                reputation: 5,
                opportunitites: 5,
                location: 5,
                food: 5,
                clubs: 5,
                social: 5,
                happiness: 5,
                gradYr: 2023,
                comment: "It's good for a community college",
                school_id: 1
            },
        },
        schools: {
            1: {
                id: 18,
                firstName: "Neil",
                lastName: "Pandya",
                subject: "Physics,"
                schoolId: 1,
            },
        },
        profSaves: {
            1: {
                saverId: 1,
                profSavedId: 18,
            },
        },
    ui: {
        loading: false,
        modal: "signup" // false if no modal is open
    },
    session: {
        currentUserId: 11,
    },
    errors: {
        login: ["OOPS! it seems something went wrong"],
        studenReviewSubmit: ["350 character limit"]
        schoolRatingSubmit: ["350 character limit"]
    }
}
```