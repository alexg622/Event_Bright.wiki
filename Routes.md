<h1>HTML</h1>
<ul>
  <li>GET / StaticPagesController#root</li>
</ul>

<h1>API Endpoints</h1>

<h2>Users</h2>
<ul>
  <li>GET /api/users - get all users</li>
  <li>POST /api/users - signs up user</li>
</ul>
<h2>Session</h2>
  <ul>
    <li>POST /api/session - Logs in user</li>
    <li>DELETE /api/session - Logs out user</li>
  </ul>
<h2>Events</h2>
  <ul>
    <li>GET /api/events - Gets events</li>
    <li>POST /api/events - Creates an event</li>
    <li>DELETE /api/events/:id - Deletes an event</li>
    <li>PATCH /api/events/:id - Updates and event</li>
  </ul>
<h2>Categores</h2>
  <ul>
    <li>GET /api/categories - Gets categories</li>
    <li>GET /api/categories/:id - Gets all events for that category</li>
  </ul>
<h2>Tickets</h2>
  <ul>
    <li>POST /api/events/:event_id/tickets</li>
    <li>DELETE /api/tickets/:id</li>
  </ul>
<h2>Bookmarks</h2>
<ul>
  <li>POST /api/events/:event_id/bookmarks - bookmark event for user</li>
  <li>DELETE /api/bookmarks/:id - remove bookmark</li>
</ul>
<h2>Tags</h2>
<ul>
  <li>POST /api/events/:event_id/tags - Creates a category for an event and event for a category</li>
</ul>

<h1>Frontend Routes</h1>
<ul>
  <li>/ - Home page with events and all categories</li>
  <li>/login - Logs in user</li>
  <li>/signup - signs up user</li>
  <li>/users/:id - users profile page</li>
  <li>/events/:id - event show page</li>
  <li>/categories - shows all categories</li>
  <li>/categories/:id - category show page</li>
</ul>
