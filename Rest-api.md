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
      <code>{ 
                "status": "ok"
                "isAdmin": [Boolean] 
            }</code>
  </dd>
  <dt>Error Response:</dt>
  <dd>
      Code: 200<br>
      Content:<br>
      <code>{ 
                "status": "error"
                "isAdmin": false 
            }</code>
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

## Send data

Verifies username and password and returns information if user is admin.

<dl>
  <dt>URL:</dt>
  <dd>/data/access</dd>

  <dt>Method:</dt>
  <dd>POST</dd>

  <dt>URL Params:</dt>
  <dd>None</dd>

  <dt>Data Params:</dt>
  <dd>
  <pre><code>
{
   "boardUnitId": [String],
   "secretKey": [String],
   "trip": [String],
   "user": [String],
   "records":[
      {
         "time": [Number],
         "code": [String],
         "json":{
            "value": [Number]
         }
      }
   ]
}

if code == gps then 
      {
         "time": [Number],
         "code": "gps",
         "json":{
            "lat": [Number],
            "lng": [Number],
            "alt": [Number],
            "acc": [Number],
            "speed": [Number]
         }
      }

if code == acc then 
      {
         "time": [Number],
         "code": "acc",
         "json":{
            "x": [Number],
            "y": [Number],
            "z": [Number]
         }
      }

  </code></pre>
  </dd>

  <dt>Success Response:</dt>
  <dd>
      Code: 200<br>
      Content: None
  </dd>
  <dt>Error Response:</dt>
  <dd>
      Code: 403 Forbidden<br>
      Content:<br> 
      <code>{ "error": "BoardUnit with SecretKey not recognized" }</code>
  </dd>

  <dt>Sample call</dt>
  <dd><pre><code>
{
   "boardUnitId":"secretUnitName",
   "secretKey":"secretUnitkey",
   "trip":"big102555",
   "user":"pepa",
   "records":[
      {
         "time":"1451047180526",
         "code":"obd_speed",
         "json":{
            "value":"125"
         }
      },
      {
         "time":"1451047180528",
         "code":"gps",
         "json":{
            "lat":"14.59887445",
            "lng":50.485789788,
            "alt":"450",
            "acc":"16",
            "speed":"100"
         }
      },
      {
         "time":"1451047180536",
         "code":"acc",
         "json":{
            "x":"0.18784413",
            "y":"0.55343541",
            "z":"0.05684684"
         }
      }
   ]
}
  </code></pre></dd>
  </dl>

## Get OBD codes

Returns all obd codes for board unit.

<dl>
  <dt>URL:</dt>
  <dd>/data/obdCodes</dd>

  <dt>Method:</dt>
  <dd>GET</dd>

  <dt>URL Params:</dt>
  <dd>
  updateTime= [Number]<br>
  boardUnitId= [String]
  </dd>

  <dt>Data Params:</dt>
  <dd>none</dd>

  <dt>Success Response:</dt>
  <dd>
      Code: 200<br>
      Content:<br>
      <pre><code>
{
   "codes":[
      {
         "name": [String],
         "tag": [String],
         "pidCode": [String],
         "formula": [String],
         "min": [Number],
         "max": [Number],
         "active": [Boolean],
         "updateTime": [Number]
      }
   ]
}

      </pre></code>
  </dd>
  <dt>Error Response:</dt>
  <dd>
      Code: 404 Not found<br>
      Content:<br> 
      <code>{ "error": "BoardUnit not found" }</code>
  </dd>

  <dt>Sample responce</dt>
  <dd><pre><code>
 {
   "codes":[
      {
         "name": "Rychlost",
         "tag": "obd_speed",
         "pidCode": "010D1",
         "formula": "A",
         "min": "-40",
         "max": "255",
         "active": true,
         "updateTime": "1255520000"
      },
      {
         "name": "Otacky",
         "tag": "obd_rpm",
         "pidCode": "010C2",
         "formula": "((A*256)+B)/4",
         "min": "0",
         "max": "16384",
         "active": true,
         "updateTime": "1255520025"
      }
   ]
}
  </code></pre></dd>
  </dl>