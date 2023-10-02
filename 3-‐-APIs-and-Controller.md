# Overview

We will be maintaining a backend engine that will be hosted on AWS. We will be using this backend to have our app communicate with our database. Information will be transferred between the frontend and backend via REST API calls. Below is an overview of the API our backend will provide:

## User API

These endpoints update and retrieve data from our User database. The Users API handles:

### `POST` /adduser/

This API endpoint will accept the following JSON information, and will return a token that validates their identity and TTL. This endpoint will be using Google's OAuth API to verify their login information.

```
{
    "clientID": "YOUR_APP'S_CLIENT_ID",
    "idToken": "YOUR_GOOGLE_ID_TOKEN"
}
```

## Quest API

These endpoints maintain the information regarding all of the quests that exist in the ScavengAR Quest app. The various endpoints are listed below:

### GET `/allquests/`

This endpoint returns a list of all the quests that exist in the ScavengAR Quest app. An example output can be seen below:

```
[
  {
    "quest_name": "ann-arbor",
    "quest_description": "Ann Arbor is a town situated in Southeastern Michigan known for being home of the University of Michigan"
  },
  {
    "quest_name": "ann-arbor",
    "quest_description": "Ann Arbor is a town situated in Southeastern Michigan known for being home of the University of Michigan"
  }
]

```

### GET `/quest/<quest_name>/`

This endpoint returns a team_id and returns your customized list of locations to visit. An example truncated JSON response can be seen below:

```
[
  {
    "location_name": "Big House",
    "location_description": "The Big House is the largest football stadium in the United States and the third largest stadium in the world.",
    "longitude" : 42.265869,
    "latitude" : -83.750031,
    "ar_data" : <STRING OF BYTES>
  }
]

```

## Leaderboard API
This API will allow users to view the leaderboard as well as post their score to to the leaderboard.

This endpoint will be using a "leaderboard entry" which can be seen below:

```
{
"team_id" : "Jimmy and Patrick",
"score" : 44,
"quest_name" :  "ann-arbor"
}
```

This will have two endpoints:

### `GET` /leaderboard/

This endpoint will return a list of all the "leaderboard entries" sorted by descending score value.

### `POST` /leaderboard/

This endpoint will accept a new "leaderboard entry" and add it to the leaderboard database.