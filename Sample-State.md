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
        comments: [23, 47, 90]
      },
      2: {
        id: 2,
        img_url: "https://www.google.com/123132.jpg",
        author_id: 31,
        likes: 40,
        current_user_likes: true
        comments: [23, 47, 90, 91, 92, 100]
      },
    },
    users: {
      11: {
        id: 11,
        username: "colin",
        img_url: "https://www.google.com/9493.jpg"
      }
      31: {
        id: 23,
        username: "hanna_123",
        img_url: "https://www.google.com/34545.jpg"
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