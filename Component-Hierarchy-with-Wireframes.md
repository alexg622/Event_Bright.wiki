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

# Event 
- `EventShowContainer` 
    - Route: `/events/:id` 
    - state: `event` + `categories` + `tickets` + `User`

# Create Event 
- `EventFormContainer` 
    - Route: `/events/new` 
    - state: `events`

# My Events 
- `MyEventsContainer` 
     - Route: `/users/:id` 
     - state: `events` + `user`


![](https://www.lucidchart.com/documents/edit/2a37631e-0179-4b77-beaa-c1ee07f5e9d5/3)