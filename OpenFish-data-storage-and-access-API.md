# Overview
OpenFish provides an API to access stored marine footage, and video annotations / labels, allowing clients to retrieve and filter the data.
Clients can download segments of footage or video annotations by querying by location, time, and other parameters.

OpenFish's API has three types of resources it deals with: capture sources, video streams and annotations. Capture sources are cameras that produces video streams, and each has a name, location, camera hardware information and an optional unique identifier - site ID. Video streams are captured videos and have a start time, end time, stream URL and linked capture source. Annotations are used for labeling interesting things in videos. They store a linked video stream, a bounding box, a start and end time, the observer's name, and the observations themselves. Observations have a flexible format, they use key-value pairs so you can add all sorts of different information. Most commonly used is `species=<species name>`.



# API documentation

## General Usage Notes
OpenFish's API uses URLs with a resource type and resource ID for fetching single resources:

**Request**
```
GET /api/v1/<resource>/<resource ID>
```
For a list of resources, use the following where offset is the number of items to skip and limit is the total number of items to fetch:

**Request**
```
GET /api/v1/<resource>?offset=0&limit=20
```
**Response (JSON, HTTP 200)**
```js
{
  "results": [
    /* result 1 */
    /* result 2 */
    /* result 3 */
  ],
  "offset": 0,
  "limit": 20,
  "total": 3
}
```

To select only the data you need, use format to specify what keys from the JSON you need:

**Request**
```
GET /api/v1/<resource>/<resource ID>?format=key 1, key 2
or
GET /api/v1/<resource>?offset=0&limit=20&format=key 1, key 2
```

Many APIs can filter data - see specific examples.

## Capture sources
### Fetching a single capture source
**Request**
```
GET /api/v1/capturesources/<capture source ID>
```
**Response (JSON, HTTP 200)**
```js
{
    "id": /* capture source ID */,
    "name": "Stony Point Cuttle Cam",
    "location": "-32.12345,139.12345",
    "camera_hardware": "pi cam v2 (wide angle lens)",
    "site_id": 246813579,
}
```

### Querying capture sources
This will filter only those capture sources that have name=`Stony Point Cuttle Cam` and location=`-32.12345,139.12345`

**Request**
```
GET /api/v1/capturesources?name=Stony Point Cuttle Cam&location=-32.12345,139.12345
```


### Creating capture sources
**Request**
```
POST /api/v1/capturesources HTTP/1.1
Content-Type: application/json

{
  "name": "Camera 1",
  "location": "-37.12345678,140.12345678",
  "camera_hardware": "rpi cam v2 - wide angle lens",
  "site_id": 10192840284
}
```

**Response (JSON, HTTP 200)**
```js
{
  "id": /* ID of newly created capture source */
}
```

### Updating a capture source
Only include the data you wish to update. Successful update operation will return 200 OK.

**Request**
```
PATCH /api/v1/capturesources/<capture source ID>
Content-Type: application/json

{
  "name": <new name here>
}
```
**Response (HTTP 200)**

### Deleting a capture source 
Successful delete will return 200 OK.

**Request**
```
DELETE /api/v1/capturesources/<capture source ID>
```
**Response (HTTP 200)**

## Video Streams
### Fetching a single video stream
**Request**
```
GET /api/v1/videostreams/<video stream ID>
```
**Response (JSON, HTTP 200)**
```js
{
  "id": 4586454965551104,
  "startTime": "2023-06-07T08:00:00Z",
  "endTime": "2023-06-07T16:30:00Z",
  "stream_url": "https://www.youtube.com/watch?v=abcdefghijk",
  "capturesource": 6636835711221760
}
```

### Querying video streams
Video streams can be filtered by a start and an end time, and also by the capture source that produced it.

**Request**
```
GET /api/v1/videostreams?timespan[start]=2023-05-24T00:00:00Z&timespan[end]=2023-06-01T00:00:00Z&capturesource=<capture source ID>
```
**Time spans explained**

Requests will return all video streams that overlap with the specified time span, not just those contained within it.
In this scenario we are querying for video streams from 4pm til 7:30pm. This request will therefore return video streams 1, 2, 3 & 4 but not 5.
```
          |         :<-- Query  -->:
          |         :              :
Stream 1: |   •-----:-------•      :
Stream 2: |         :  •--------•  :
Stream 3: |         :       •------:-------•
Stream 4: |  •------:--------------:-------•
Stream 5: | •---•   :              :
          |         :              :
          '---------'---------'---------'---------'     (Time)
          2pm       4pm       6pm       8pm       10pm
```


### Creating a video stream
**Request**
```
POST http://localhost:3000/api/v1/videostreams
Content-Type: application/json

{
  "stream_url": "https://www.youtube.com/watch?v=abcdefghijk",
  "capturesource": 5661542255165440,
  "startTime": "2023-06-07T08:00:00.00Z",
  "endTime": "2023-06-07T16:30:00.00Z"
}
```
**Response (JSON, HTTP 200)**
```js
{
  "id": /* ID of newly created videostream*/
}
```

### Live streams
Live streams are different to uploading an existing video. This is because we don't know the end time when we start it. The API has the `/api/v1/videostreams/live` endpoint for handling these scenarios.

To start a stream use POST. It takes the current time as the start time.

**Request**
```
POST /api/v1/videostreams/live
Content-Type: application/json

{
  "stream_url": "https://www.youtube.com/watch?v=abcdefghijk",
  "capturesource": 5970800033136640
}
```
**Response (JSON, HTTP 200)**
```js
{
  "id": /* ID of newly created videostream*/
}
```

To finish a stream use PATCH. It uses the current time as the end time.

**Request**
```
PATCH  /api/v1/videostreams/<video stream id>/live
```
**Response (HTTP 200)**

### Updating a video stream
Updating a video stream is used if it was to move to a new URL.

**Request**
```
PATCH /api/v1/videostreams/<video stream ID>
Content-Type: application/json

{
  "stream_url": "http://newurl.com.au/hello"
}
```
**Response (HTTP 200)**


### Deleting a video stream
Successful delete will return 200 OK.

**Request**
```
DELETE /api/v1/videostreams/<video stream ID>
```

## Annotations
### Fetching a single annotation
**Request**
```
GET /api/v1/annotations/<annotation ID>
```
**Response (JSON, HTTP 200)**
```js
{
  "id": /* annotation ID */,
  "videostreamId": 4586454965551104,
  "timespan": {
    "Start": "0001-01-01T00:00:00Z",
    "End": "0001-01-01T00:00:00Z"
  },
  "observer": "scott@ausocean.org",
  "observation": {
    "common_name": "Zebrafish",
    "species": "Girella Zebra"
  }
}
```

### Querying annotations
Annotations can be queried by the presence of an observation key `observation[<key>]=*` or a key-value pair ``observation[<key>]=<value>`
Annotations can be filtered to show only those made by a given user. They can also be filtered to return only those for a given video stream or for a given location (Work in progress)

**Requests**
```
GET /api/v1/annotations?observation[common_name]=Giant Cuttlefish&observation[behaviour]=*
GET /api/v1/annotations?observer=scott@ausocean.org
GET /api/v1/annotations?videostream=<videostream id>
GET /api/v1/annotations?location=-37.12345678,140.12345678
```

### Creating annotations
Annotations have a flexible format which gives you options when creating one. An annotation must have a video stream ID, timespan and observer, but a bounding box is optional, and the observation can be any amount of key-value pairs.

**Request**
```
POST /api/v1/annotations
Content-Type: application/json

{
  "videostreamId": 4586454965551104,
  "timespan": { "start_time": "2023-06-07T16:30:00.00", "end_time": "2023-06-07T16:30:02.00" },
  "boundingBox": {"x1": 84, "y1": 160, "x2": 205, "y2": 295},
  "observer": "scott@ausocean.com",
  "observation": {
    "common_name": "Giant Cuttlefish",
    "species": "Sepia Apama",
    "behaviour": "Eating"
  }
}
```
**Response (JSON, HTTP 200)**
```js
{
  "id": /* annotation ID */
}
```

### Updating an annotation
Work in progress

### Deleting an annotation
Work in progress

