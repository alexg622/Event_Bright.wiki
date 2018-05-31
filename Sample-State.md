```javascript 
    {
      entities: {
        events: {
          1: {
            id: 1,
            title: "Sundaze",
            category_id: 11,
            tickets: 12,
            date: "Sunday, June 10, 2018",
            time: "2:30PM-8PM",
            details: "dj, drinks, music",
            location: "55 folsom, San Francisco, CA 95510",
            price: 150,
            img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
          }
        },
        users: {
          11: {
            id: 11,
            email: "mail@mail.com",
            password_digest: "password",
            session_token: "3kl;kdjjfeioaj9",
            tickets: 2,
            events: 5
          }
        }
        tickets: {
          11: {
            event_id: 1,
            user_id: 11
          }
        categories: {
          11: {
            type: "Music Festival",
            events: 69,
            image_url: "thisisanimageurl.url"
          }
        }
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: ["Incorrect email/password combination"],
      },
      session: { id: 57 }
    }
```