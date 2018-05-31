<div>
  <h1>Users</h1>
  <table>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
    <tr>
      <td>email</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>password_digest</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>session_token</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </table>

  <h1>Tickets</h1>
  <table>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
    <tr>
      <td>user_id</td>
      <td>integer</td>
      <td>not null, add index</td>
    </tr>
    <tr>
      <td>event_id</td>
      <td>integer</td>
      <td>not null, add index</td>
    </tr>
  </table>

  <h1>Categories</h1>
  <table>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
    <tr>
      <td>type</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>image_url</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </table>

  <h1>Events</h1>
  <table>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
    <tr>
      <td>title</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>img_url</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>category_id</td>
      <td>integer</td>
      <td>not null, add index</td>
    </tr>
    <tr>
      <td>date</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>time</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>location</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>price</td>
      <td>integer</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>details</td>
      <td>text</td>
      <td>not null</td>
    </tr>
  </table>
</div>
