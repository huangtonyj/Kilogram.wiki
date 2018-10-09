# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'futuretony'
        description: '📷 Sony a7rIII'
      }
      2: {
        id: 2,
        username: 'fhlin28'
        description: '💭 Full time Dreamer. 🤓 Part time Techie. 🤸‍♀️ For the Memories. Welcome to my Ordinary Life.'
      }
    },
    posts: {
      1: {
        id: 1,
        authorId: 1,
        imgUrl: 'www.aws.com',
        locationId: '1',
        createdAt: 201810040042
      },
      2: {
        id: 2,
        authorId: 1,
        imgUrl: 'www.aws.com',
        locationId: '2',
        createdAt: 201810040043
      },
      3: {
        id: 3,
        authorId: 2,
        imgUrl: 'www.aws.com',
        locationId: '1',
        createdAt: 201810040044
      },
      4: {
        id: 4,
        authorId: 2,
        imgUrl: 'www.aws.com',
        locationId: '3',
        createdAt: 201810040045
      }
    },
    comments: {
      1: {
        id: 1,
        postId: 1,
        parentCommentId: ,
        authorId: 2,
        comment: 'awesome picture!'
        createdAt: 201810040046
      } 
    },
    likes: {
      1: {
        id: 1,
        postId: 1,
        userId: 2
      },
      2: {
        id: 2,
        postId: 3,
        userId: 1
      }
    },
    follows: {
      1: {
        id: 1,
        followerId: 1,
        followeeId: 2,
      },
      2: {
        id: 2,
        followerId: 2,
        followeeId: 1,
      }
    },
    tags: {
      1: {
        id: 1,
        tag: 'HashTag'
      }
    },
    locations: {
      1: {
        id: 1,
        location: 'Boston'
      },
      2: {
        id: 2,
        location: 'San Francisco'
      }
    }
  },
  session: {
    currentUserId: 1
  },
  errors: {
    login: ["Invalid login credentials"],
    commentForm: ["Comment cannot be blank"]
  },
  ui: {
    loading: true/false
  }
}
```