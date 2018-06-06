```javascript
    {
      entities: {
        events: {
          1: {
            id: 1,
            title: "Sundaze",
            categories: 23, 
            userId: 11,
            tickets: 12,
            starTime: "March 5, Tuesday, 2:30PM",
            endTime: "March 5, Tuesday, 8PM"
            details: "dj, drinks, music",
            address: "55 folsom",
            city: "San Francisco",
            zipcode: "94155"
            price: 150,
            imgUrl: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
          }
        },
        users: {
          11: {
            id: 11,
            email: "mail@mail.com",
            firstName: "Alex",
            lastName: "Gonzalez"
            tickets: 2,
            events: 5
          }
        }
        bookmarks: {
          33: {
            id: 33, 
            user_id: 11, 
            event_id: 1
          }
        }
        tags: {
          42: {
            id: 42, 
            event_id: 1, 
            category_id: 11
          }
        }
        tickets: {
          11: {
            id: 11,
            eventId: 1,
            userId: 11
          }
        categories: {
          11: {
            id: 11,
            type: "Music Festival",
            events: 69,
            imageUrl: "thisisanimageurl.url"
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
