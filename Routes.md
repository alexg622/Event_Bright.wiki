<h1>HTML</h1>
<ul>
  <li>GET / StaticPagesController#root</li>
</ul>

<h1>API Endpoints</h1>
<br>
<h2>Users</h2>
<ul>
  <li>GET /api/users/:id - gets users information</li>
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
    <li>GET /api/events/:id - Gets event</li>
  </ul>
<h2>Categores</h2>
  <ul>
    <li>GET /api/categories - Gets categories</li>
    <li>GET /api/categories/:id - Gets category</li>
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
  <li>/login</li>
  <li>/signup</li>
  <li>/users/:id</li>
  <li>/events/:id</li>
  <li>/categories</li>
  <li>/categories/:id</li>
</ul>
