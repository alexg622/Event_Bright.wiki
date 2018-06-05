<h1>HTML</h1>
<ul>
  <li>GET / StaticPagesController#root</li>
</ul>

<h1>API Endpoints</h1>
<br>
<h2>Users</h2>
<ul>
  <li>GET /api/users - get all users</li>
  <li>POST /api/users - signs up user</li>
</ul>
<h2>Session</h2>
  <ul>
    <li>POST /api/sessions - Logs in user</li>
    <li>DELETE /api/sessions - Logs out user</li>
  </ul>
<h2>Events</h2>
  <ul>
    <li>GET /api/events - Gets events</li>
  </ul>
<h2>Categores</h2>
  <ul>
    <li>GET /api/categories - Gets categories</li>
  </ul>
<h2>Tickets</h2>
  <ul>
    <li>POST /api/events/:event_id/tickets/:id</li>
    <li>DELETE /api/events/:event_id/tickets/:id</li>
  </ul>
<br>
<br>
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
