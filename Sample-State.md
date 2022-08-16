``` javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "rizwanm76@yahoo.com",
        firstName: "Mohammad",
        lastName: "Rizwan",
        birthday: 1993-11-23,
        gender: "male",
        bio: "software engineer"
      },
      2: {
        id: 2,
        email: "testing.com",
        firstName: "Demo",
        lastName: "demouser",
        birthday: 1995-01-11,
        gender: "female",
        bio: "i am a demo user"
      }

    },
    friends: {
      1: {
        id: 1,      
        requesterId: 1,
        requesteeId: 2,
        accepted_request: true
      }
    },
    posts: {
      1: {
        id: 1,
        authorId: 1,
        wallId: 1,
        body: "This is my first post for Mohammad on Mohammad's wall."
      },
      2: {
        id: 2,
        authorId: 2,
        wallId: 2,
        content: "This is the first post for demo user on demo user's wall."
      },
      3: {
        id: 3,
        authorId: 1,
        wallId: 2,
        content: "This is the first post by Mohammad on demo user's wall."
      }
    },
    comments: {
         1: {
            id: 1,
            authorId: 1,
            postId: 1,
            body: "First comment on first post by Mohammad"
          },
          2: {
            id: 2,
            authorId: 2,
            postId: 2,
            body: "First comment by demo user on first post by Mohammad"
          }
    },
  }
  ui: {
    loading: false,
    modal: false
  }
  errors: {
    signUpError: ["That email is already taken."],
    logInError: ["Invalid credentials, username or password is incorrect."]
  }
  session: {
    currentUserId: 1
  }
}
```