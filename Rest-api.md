# Needed rest API for server communication.

## For all request
<dl>
  <dt>Error Response:</dt>
  <dd>
      Code: 401<br>
      Code: 400<br>
      Content: 
<code>
{
   "code": [String],
   "message": [String]
}
</code></dd>
<dt>Possible Error Codes</dt>
<dd>WRONG_USER_CREDENTIALS: User with given username and password not found.</dd>
<dd>WRONG_BOARD_UNIT: Board unit with given name and secret key not found.</dd>
<dd>WRONG_USER_FOR_BOARD_UNIT: User doesnt belong to given board unit.</dd>
<dd>USER_NOT_FOUND: User not found.</dd>
<dd>INVALID_JSON: Invalid json</dd>
<dd>BOARD_UNIT_IS_NOT_LINKED_WITH_CAR: Board unit is not linked with car.</dd>
<dd>NEWER_OBD_PIDS_ARE_STORED: Newer OBD Pids are stored.</dd>
<dd>WRONG_QUERY_PARAMETER: </dd>
<dd>TRIP_DOESNT_EXIST: </dd>
  <dt>Header param</dt>
  <dd>
      Secret-Key=[String]
  </dd>
</dl>



## User login
Verifies username and password and returns information if user is admin.

<dl>
  <dt>URL:</dt>
  <dd>/boardUnit/{boardUnitName}/login</dd>

  <dt>Method:</dt>
  <dd>POST</dd>
 
  <dt>URL Params:</dt>
  <dd>None</dd>

  <dt>Data Params:</dt>
  <dd>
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


  <dt>Sample call</dt>
  <dd><pre><code>
  {
      "username": "Johny",<br>
      "password": "root"
  }
  </code></pre></dd>
  </dl>

## Send trip data

Verifies username and password and returns information if user is admin.

<dl>
  <dt>URL:</dt>
  <dd>/boardUnit/{boardUnitName}/trips</dd>

  <dt>Method:</dt>
  <dd>POST</dd>

  <dt>URL Params:</dt>
  <dd>None</dd>

  <dt>Data Params:</dt>
  <dd>
  <pre><code>
{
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

  <dt>Sample call</dt>
  <dd><pre><code>
{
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

Returns all OBD Pid codes for board unit.

<dl>
  <dt>URL:</dt>
  <dd>/boardUnit/{boardUnitName}/obdpids</dd>

  <dt>Method:</dt>
  <dd>GET</dd>

  <dt>URL Params:</dt>
  <dd>
  updateTime= [Number]
  </dd>

  <dt>Data Params:</dt>
  <dd>none</dd>

  <dt>Success Response:</dt>
  <dd>
      Code: 200<br>
      Content:<br>
      <pre><code>
{
   "records":[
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

## Create OBD codes

Creates OBD Pid codes for board unit.

<dl>
  <dt>URL:</dt>
  <dd>/boardUnit/{boardUnitName}/obdpids</dd>

  <dt>Method:</dt>
  <dd>POST</dd>

  <dt>URL Params:</dt>
  <dd>none</dd>

  <dt>Data Params:</dt>
  <dd>{
   "records":[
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
}</dd>

  <dt>Success Response:</dt>
  <dd>Code: 200</dd>

  <dt>Sample call</dt>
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

## Create FilterSettings

Creates Filter seetings for board unit.

<dl>
  <dt>URL:</dt>
  <dd>/boardUnit/{boardUnitName}/filterSettings</dd>

  <dt>Method:</dt>
  <dd>POST</dd>

  <dt>Data Params:</dt>
  <dd><pre><code>{
   "records":[
      {
         "OBDPidTag": [String],
         "filterCode": [String],
         "active": [Boolean],
         "updateTime": [Number]
      }
   ]
}</code></pre></dd>

  <dt>Success Response:</dt>
  <dd>Code: 200</dd>
  </dl>

## Create Filter Settings

Creates Filter settings for board unit.

<dl>
  <dt>URL:</dt>
  <dd>/boardUnit/{boardUnitName}/filterSettings</dd>

  <dt>Method:</dt>
  <dd>GET</dd>

  <dt>URL Params:</dt>
  <dd>
  lastUpdateTime= [Number]
  </dd>

  <dt>Data Params:</dt>
  <dd>none</dd>

  <dt>Success Response:</dt>
  <dd>
      Code: 200<br>
      Content:<br>
      <pre><code>
{
   "records":[
      {
         "OBDPidTag": [String],
         "filterCode": [String],
         "active": [Boolean],
         "updateTime": [Number]
      }
   ]
}
      </pre></code>
  </dd>
  </dl>