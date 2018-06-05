<div>
  <h1>Users</h1>
  <table>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>null: false, primary key</td>
    </tr>
    <tr>
      <td>email</td>
      <td>string</td>
      <td>null: false, add index, unique: true</td>
    </tr>
    <tr>
      <td>first_name</td>
      <td>string</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>last_name</td>
      <td>string</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>password_digest</td>
      <td>string</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>session_token</td>
      <td>string</td>
      <td>null: false, add index, unique: true</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>datetime</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>null: false</td>
    </tr>
  </table>
  <ul>
    <li>index on email, unique: true</li>
    <li>index on session_token, unique: true</li>
  </ul>

  <h1>Tickets</h1>
  <table>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>null: false, primary key</td>
    </tr>
    <tr>
      <td>user_id</td>
      <td>integer</td>
      <td>null: false, add index, foreign key</td>
    </tr>
    <tr>
      <td>event_id</td>
      <td>integer</td>
      <td>null: false, add index, foreign key</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>datetime</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>null: false</td>
    </tr>
  </table>
  <ul>
    <li>user_id references user</li>
    <li>event_id references event</li>
    <li>index on user_id</li>
    <li>index on event_id</li>
  </ul>

  <h1>Categories</h1>
  <table>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>null: false, primary key</td>
    </tr>
    <tr>
      <td>type</td>
      <td>string</td>
      <td>null: false, add index, unique: true</td>
    </tr>
    <tr>
      <td>image_url</td>
      <td>string</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>datetime</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>null: false</td>
    </tr>
  </table>
  <ul>
    <li>index on type, unique: true</li>
  </ul>

  <h1>Events</h1>
  <table>
    <tr>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </tr>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>null: false, primary key</td>
    </tr>
    <tr>
      <td>title</td>
      <td>string</td>
      <td>null: false, add index, unique: true</td>
    </tr>
    <tr>
      <td>img_url</td>
      <td>string</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>category_id</td>
      <td>integer</td>
      <td>null: false, add index</td>
    </tr>
    <tr>
      <td>date</td>
      <td>datetime</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>start_time</td>
      <td>datetime</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>end_time</td>
      <td>datetime</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>address</td>
      <td>string</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>city</td>
      <td>string</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>zipcode</td>
      <td>string</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>price</td>
      <td>float</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>details</td>
      <td>text</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>user_id</td>
      <td>integer</td>
      <td>null: false, add index, foreign key</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>datetime</td>
      <td>null: false</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>null: false</td>
    </tr>
  </table>
  <ul>
    <li>category_id references category</li>
    <li>index on category_id</li>
    <li>user_id references the user that created the event</li>
    <li>index on user_id</li>
  </ul>
</div>
