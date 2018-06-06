# React Component Hierarchy

## Functional Component Hierarchy 

- `Root` 
     - `App` 
         - `NavBar` 
         - `MainPage`
## NavBar
- NavBar  
    - `SessionsContainer` 
    - state: `session`

# Events 
- `EventIndexContainer` 
    - Route: `/events` 
    - state: `events`

![](https://github.com/alexg622/Event_Bright/blob/master/app/assets/images/Copy%20of%20Blank%20Diagram%20-%20Page%201.png)

# Event 
- `EventShowContainer` 
    - Route: `/events/:id` 
    - state: `event` + `categories` + `tickets` + `User`

![](https://github.com/alexg622/Event_Bright/blob/master/app/assets/images/Copy%20of%20Blank%20Diagram%20-%20Page%202.png)

# Create Event 
- `EventFormContainer` 
    - Route: `/events/new` 
    - state: `event`

![](https://github.com/alexg622/Event_Bright/blob/master/app/assets/images/Copy%20of%20Blank%20Diagram%20-%20Page%204.png)

# My Events 
- `MyEventsContainer` 
     - Route: `/users/:id` 
     - state: `events` + `user` + `tickets`

![](https://github.com/alexg622/Event_Bright/blob/master/app/assets/images/Copy%20of%20Blank%20Diagram%20-%20Page%203.png)

![](https://www.lucidchart.com/documents/edit/2a37631e-0179-4b77-beaa-c1ee07f5e9d5/3)