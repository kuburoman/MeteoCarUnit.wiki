# Needed rest API for server communication.

## User login

Returns json data about a single user.

<dl>
  <dt>URL:</dt>
  <dd>/data/login</dd>

  <dt>Method:</dt>
  <dd>POST</dd>

  <dt>URL Params:</dt>
  <dd>None</dd>

  <dt>Data Params:</dt>
  <dd>boardUnitId=[String]</dd>
  <dd>secretKey=[String]</dd>
  <dd>username=[String]</dd>
  <dd>password=[String]</dd>

  <dt>Success Response:</dt>
  <dd>Code: 200</dd>
  <dd>Content: { id : 12, name : "Michael Bloom" }</dd>

  <dt>Error Response:</dt>
  <dd>Code: 404 NOT FOUND</dd>
  <dd>Content: { error : "User doesn't exist" }</dd>

  <dt>Sample call</dt>
  <dd>
<pre>
<code>
    $.ajax({
       url: "/users/1",
       dataType: "json",
       type : "GET",
       success : function(r) {
          console.log(r);
      }
  });
</code>
</pre>
</dd>
</dl>

#### Sample Call:





