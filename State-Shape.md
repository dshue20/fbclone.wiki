`{<br/>
   entities: {<br/>
      posts: {
         1: {
            id: 1,
            body: "Great day to code today! :)",
            userId: 7,
            likeIds: [1, 2, 5, 9, 13],
            commentIds: [3, 6, 13],
            createdAt: "December 10, 2019 at 7:36 AM"
         },
         2: {
            id: 2,
            body: "beep boop bop 100k salary",
            userId: 3,
            likeIds: [4, 6],
            commentIds: [1],
            createdAt: "April 19, 2016 at 4:17 AM"
         }
      },
      users: {
         3: {
            id: 3,
            email: rich$$$boi@hotmail.com,
            authoredPostIds: [2],
            authoredLikeIds: [3, 4, 8, 9, 17, 18],
            authoredCommentIds: [3, 6]
         },
         7: {
            id: 7,
            email: i<3coding@appacademy.io,
            authoredPostIds: [1],
            authoredLikeIds: [4, 5, 10, 11, 14],
            authoredCommentIds: [1, 2, 5, 7]
         }
      },
      likes: {
         4: {
            id: 4,
            user_id: 3,
            post_id: 2
         },
         9: {
            id: 9,
            user_id: 7,
            post_id: 1
         }
      },
      comments: {
         1: {
            id: 1,
            body: "I'm only making $1 :(", 
            user_id: 7,
            post_id: 2,
            createdAt: "April 19, 2016 at 4:18 AM"
         },
         9: {
            id: 9,
            body: "Great day to make money :D", 
            user_id: 3,
            post_id: 1
            createdAt: "April 19, 2016 at 9:13 AM"
         }
      }
   }
}`