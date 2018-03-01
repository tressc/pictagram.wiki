# Sample State

```js
{
  entities: {
    images: {
      1: {
        id: 1,
        img_url: "https://www.google.com/43243.jpg",
        author_id: 11,
        likes: 12,
        current_user_likes: false
        comment_ids: [47]
      },
      2: {
        id: 2,
        img_url: "https://www.google.com/123132.jpg",
        author_id: 31,
        likes: 40,
        current_user_likes: true
        comment_ids: [23, 56]
      },
    },
    users: {
      11: {
        id: 11,
        username: "colin",
        img_url: "https://www.google.com/9493.jpg"
      }
      31: {
        id: 31,
        username: "hanna_123",
        img_url: "https://www.google.com/34545.jpg"
      },
    },
    comments: {
      23: {
            id: 23,
            body: "great shot!"
            user_id: 11
          },
      47: {
            id: 47,
            body: "beautiful"
            user_id: 31
          },
      56: {
            id: 56,
            body: "good use of shadow"
            user_id: 57
          },
    }
  },
  ui: {
    modal: true/false,
    user-search: []
  },
  errors: {
    login: ["Incorrect username/password combination"],
    comment: ["comment body cannot be blank"],
  },
  session: {
    currentUser: {
      id: 57,
      username: "sleep_okay",
      img_url: "https://www.google.com/423.jpg"
    }
  }
}
```