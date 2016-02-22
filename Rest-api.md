# Needed rest API for server communication.

## User login

Verifies username and password and returns information if user is admin.

<dl>
  <dt>URL:</dt>
  <dd>/data/login</dd>

  <dt>Method:</dt>
  <dd>POST</dd>

  <dt>URL Params:</dt>
  <dd>None</dd>

  <dt>Data Params:</dt>
  <dd>
      boardUnitId=[String]<br>
      secretKey=[String]<br>
      username=[String]<br>
      password=[String]
  </dd>

  <dt>Success Response:</dt>
  <dd>
      Code: 200<br>
      Content:<br>
      <code>{ "isAdmin": [Boolean] }</code>
  </dd>
  <dt>Error Response:</dt>
  <dd>
      Code: 404 NOT FOUND<br>
      Content:<br> 
      <code>{ "error": "User not found for param combination" }</code>
  </dd>

  <dt>Sample call</dt>
  <dd><pre><code>
  {
      "boardUnitId": "android2",<br>
      "secretKey": "Ninjahash",<br>
      "username": "Johny",<br>
      "password": "root"
  }
  </code></pre></dd>
  </dl>





