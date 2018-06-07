

- `GET / StaticPagesController#root` - route to main page


<h1>API Endpoints</h1>

<h2>Users</h2>

- `GET /api/users` - get all users
- `POST /api/users` - signs up user

<h2>Session</h2>

- `POST /api/session` - Logs in user
- `DELETE /api/session` - Logs out user

<h2>Events</h2>

- `GET /api/events` - Gets events
- `POST /api/events` - Creates an event
- `DELETE /api/events/:id` - Deletes an event
- `PATCH /api/events/:id` - Updates and event

<h2>Categores</h2>

- `GET /api/categories` - Gets categories
- `GET /api/categories/:id` - Gets all events for that category

<h2>Tickets</h2>

- `POST /api/events/:event_id/tickets` - creates a ticket for an event
- `DELETE /api/tickets/:id` - deletes a ticket
  </ul>
<h2>Bookmarks</h2>

- `POST /api/events/:event_id/bookmarks` - bookmark event for user
- `DELETE /api/bookmarks/:id` - remove bookmark

<h2>Tags</h2>

- `POST /api/events/:event_id/tags` - Creates a category for an event and event for a category


<h1>Frontend Routes</h1>

- `/` - Home page with events and all categories
- `/login` - Logs in user
- `/signup` - signs up user
- `/users/:id` - users profile page
- `/events/:id` - event show page
- `/categories` - shows all categories
- `/categories/:id` - category show page

