```
javascript
{
    entities: {
        users: {
            // There might be different information for each user depending on how the current user has interacted with them
            // 11 is the current user, so will be the only one that might have "email" in their state
            11: {
                id: 11,
                email: "npandya@bergen.edu",
                name: "Neil Pandya",
                school_id: 1,
                date_started: "September 2017" // Our backend will send just a month/day string parsed from the `created_at` column rather than a representation of the date object as we won't need
            },
            // The current user might see another user's review without navigating to their profile, in which case they would only see this data
            18: {
                id: 18,
                name: "Elaine McGroom",
                school_id: 2
            },
            // After navigating to Elaine McGroom's profile, they have more details in their state (but NOT email)
            18: {
                id: 18,
                name: "Elaine McGroom",
                school_id: 2
                date_started: "April 2021"
            },
        },
        student_reviews: {
// on a school's page, the user can view a sample of a few reviews of students who go to that school
            31: {
                id: 31,
                body: "Ashley was a pleasure to teach. She grasped concepts very quickly and was very talented on the mathematical side to physics. The qualitative side was no her strong suit however and she was kind of a bully to the other students and even my TA.",
                quality: 4.5
                class: PHY 185
                grade: A+
                author_id: 11
                student_id: 1
                school_id: 1
                createdAt: "2021-04-10T15:13:50.170Z"
            },
            32: {
                id: 32,
                body: "I saw a lot of myself in Pierre. He had a firm grasp of every aspect of the subject from qualitative to quantitative. His ability to think critically was espeicially impressive. He had ample motivation and enthusiasm for the subject and for learning in general. He was not only exceptional at computational and logical processing but able to think deep and philosophically about a concept. He gained mastery in such a short time, he was already being creative and innovative with the concepts he'd just learned.",
                quality: 4.9
                class: PHY 185
                grade: A+
                author_id: 11
                student_id: 2
                school_id: 1
                createdAt: "2021-04-10T15:13:50.170Z"
// A user can view all of the reviews of a particular student
            33: {
                id: 33,
                body: "Kevin was a terrible student. He was rude to me and his peers. It was a wonder why he even came to class. Physically he was there, but mentally he was not. He did not take notes and it was obvious he did not study. If he knew what was good for him, he would've dropped out.",
                quality: 0.5
                class: STAT 343
                grade: D
                author_id: 18
                student_id: 6
                school_id: 2
                createdAt: "2021-04-10T15:13:50.170Z"
            },
            34: {
                id: 34,
                body: "Kevin is not as bad as they say. He just needs guidance, maturity, and to practice meditation.",
                quality: 2.5
                class: PHY 185
                grade: C
                author_id: 11
                student_id: 6
                school_id: 1
                createdAt: "2021-04-10T15:13:50.170Z"
            },
        likes: {
            2: {
                id: 2,
                type: true,
                liker_id: 18,
                review_id: 31,
                createdAt: "2021-05-01T07:28:26.524Z"
            },
            3: {
                id: 3,
                type: false,
                liker_id: 11,
                review_id: 33,
                createdAt: "2021-05-01T07:28:26.524Z"
            },
            4: {
                id: 4,
                type: false,
                liker_id: 18,
                review_id: 32,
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
                facilities: 4,
                pay: 1,
                mgmt: 1,
                location: 3,
                food: 2,
                saftey: 5,
                comment: "It's good for a community college",
                rater_id: 11,
                school_id: 1
            },
        },
    },
    ui: {
        loading: false,
        modal: "signup" // false if no modal is open
    },
    session: {
        currentUserId: 11,
        currentLikes: [11] // we only show the actual likers/liked posts of max one post, reply, or user at a time (and when we have the opportunity to make another request for that information which can populate this array)
    },
    errors: {
        login: ["OOPS! it seems something went wrong"],
        postSubmit: ["350 character limit"]
    }
}
```