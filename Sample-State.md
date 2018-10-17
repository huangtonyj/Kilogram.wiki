# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'futuretony'
        description: '📷 Sony a7rIII',
        followees: {
          1: true,
          3: true
        },
        followers: {
          2: true,
          3: true
        },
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
        likers: {
          1: true
          2: true
          4: true
        },
        createdAt: 201810040042
      },
      2: {
        id: 2,
        authorId: 1,
        imgUrl: 'www.aws.com',
        locationId: '2',
        likers: {
          1: true
          3: true
          5: true
        },,
        createdAt: 201810040043
      },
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
    }
  },
  session: {
    id: 1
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