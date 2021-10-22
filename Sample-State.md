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
            24: {
                id: 18,
                name: "Elaine McGroom",,
                bio: "xoxo",
                joined: "April 2021"
            },
        },
        posts: {
            31: {
                id: 31,
                authorId: 18,
                body: "karma coyote-man",
                liked: true, // boolean indicating if current user is already liking this post can be sent with the post information from the backend to save needing to iterate through the current user's `likedPosts` array
                likes: 12, // the count of likers for this post - does not care who they are
                createdAt: "2021-04-10T15:13:50.170Z"
            },
            38: {
                id: 38,
                authorId: 24,
                body: "I used to be a coyote But I'm alright noooooOooOoOOoOOow",
                liked: true, 
                likes: 5,
                createdAt: "2021-04-14T10:03:01.130Z"
            },
            39: {
                id: 39,
                authorId: 18,
                body: "canines like me",
                liked: false, 
                likes:  3,
                createdAt: "2021-04-19T05:38:05.674Z"
            },
            42: {
                id: 42,
                authorId: 11,
                body: "A hard day's bite!",
                liked: false, 
                likes: 1,
                createdAt: "2021-05-01T11:31:03.967Z"
            },
            45: {
                id: 45,
                authorId: 18,
                body: "here comes the pun",
                liked: false, 
                likes: 0,
                createdAt: "2021-05-03T01:33:45.896Z"
            }
        },
        replies: {
            2: {
                id: 2,
                parentPostId: 38,
                body: "Nowhere to go but down, slowly, *puff*!",
                authorId: 11,
                likes: 1,
                createdAt: "2021-05-01T07:28:26.524Z"
            },
            4: {
                id: 4,
                parentPostId: 38,
                body: "You can run but you can't fly by roadrunner",
                authorId: 18,
                likes: 1,
                createdAt: "2021-05-03T08:04:05.033Z"
            },
            8: {
                id: 2,
                parentPostId: 42,
                body: "It's a dog eats dog world",
                authorId: 24,
                likes: 0,
                createdAt: "2021-05-04T02:29:07.255Z"
            },
        },
        follows: {
            21: {
                id: 21,
                followerId: 11,
                followeeId: 24
            },
            26: {
                id: 26,
                followerId: 18,
                followeeId: 11
            },
            27: {
                id: 27,
                followerId: 24,
                followeeId: 11
            },
            30: {
                id: 30,
                followerId: 18,
                followeeId: 24
            }
        },
    },
    ui: {
        loading: false,
        modal: "signup" // false if no modal is open
    },
    session: {
        currentUserId: 11,
        currentLikes: [11, 18] // we only show the actual likers/liked posts of max one post, reply, or user at a time (and when we have the opportunity to make another request for that information which can populate this array)
    },
    errors: {
        login: ["OOPS! it seems something went wrong"],
        postSubmit: ["Acme's budget has been cut! A yip must be less than 280 characters."]
    }
}