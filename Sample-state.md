``` javascript
{
  entities: {
    users: {
      1: {
        email: "rizwanm76@yahoo.com",
        first_name: "Mohammad",
        last_name: "Rizwan",
        birthday: 1993-11-23,
        gender: "male"
      },
      2: {
        email: "testing.com",
        first_name: "Demo",
        last_name: "demouser",
        birthday: 1995-01-11,
        gender: "female"
      }

    },
    profiles: {
      1: {
        user_id: 1,
        bio: "This is the bio for Mohammad. Software Engineer"
      },
      2: {
        user_id: 2,
        bio: "This is the bio for Demo user. Not a Software Engineer"
      }
    },
    friends: {
      1: {      
        requester_id: 1,
        requestee_id: 2,
        accepted_request: true
      }
    },
    posts: {
      1: {
        author_id: 1,
        wall_id: 1,
        body: "This is my first post for Mohammad on Mohammad's wall."
      },
      2: {
        author_id: 2,
        wall_id: 2,
        content: "This is the first post for demo user on demo user's wall."
      },
      3: {
        author_id: 1,
        wall_id: 2,
        content: "This is the first post by Mohammad on demo user's wall."
      }
    }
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