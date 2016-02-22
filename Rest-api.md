# Needed rest API for server communication.

## User login

Returns json data about a single user.

###  URL
/data/access
 Method:
GET
* URL Params: 
None
Data Params:
boardUnitId=[String]
secretKey=[String]
username=[String]
password=[String]

Success Response:
Code: 200 
Content: { id : 12, name : "Michael Bloom" }

Error Response:

Code: 404 NOT FOUND 
Content: { error : "User doesn't exist" }
OR

Code: 401 UNAUTHORIZED 
Content: { error : "You are unauthorized to make this request." }
Sample Call:

  $.ajax({
    url: "/users/1",
    dataType: "json",
    type : "GET",
    success : function(r) {
      console.log(r);
    }
  });