# Overview

We will be maintaining a backend engine that will be hosted on AWS EC2. This backend will facilitate communication between our app and PostgreSQL database. Following the REST protocol, below are the various endpoints exposed to our SwiftUI client: 

## [`GET /users/`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L49-L81)
This endpoint returns all the users and their information (i.e. first name, last name, username, profile picture, and points). A user's points are computed by summing all their completed sub-quests (*marked as `complete`) stored in the `team_quest_locations_status` table. Furthermore, the ranking of each user is computed on this endpoint using the `DENSE_RANK` window function in PostgreSQL.

#### Request Parameters

Key | Description | Type
-- | -- | --
 | | |

#### Response Code
Code | Description
-- | --
 `200` | Success | 
 `500` | Server Error |


#### Returns
```
{
    "data": [
        {
            "user_id": 1,
            "first_name": "Janice",
            "last_name": "Liu",
            "username": "jliu",
            "total_points": "50",
            "ranking": 1
        },
        ...
        {
            "user_id": 4,
            "first_name": "Zach",
            "last_name": "Weiss",
            "username": "zjweiss",
            "total_points": "0",
            "ranking": 2
        }
    ]
}
```

### `GET /users/<user_id>/quests`

```
Returns all the quests that the user has accepted
Returns all quests also available to the user

Example request:
curl https://3.142.74.134/users/1/quests/ --insecure 

Example response:
200
{
	“data”: [
		{
                "quest_id": 1, 
	"quest_name": "Campus Study Spots", 
	"quest_thumbnail": "", 
	"quest_description": "", 
	"quest_rating": "4.8", 
	"estimated_time": "5400", 
	"incomplete": 6, 
	"complete": 1, 
	"quest_status": "active"
},
		{
		"quest_id": 2,
	"quest_name": "Campus Art & Murals",
	"quest_thumbnail": "",
	"quest_description": "",
	"quest_rating": "4.0", 
	"estimated_time": "3000",
	"incomplete": 4, 
	"complete": 0,
	"quest_status": "inactive"
}
	]
}

404 - if no user with user_id exists

```

### `GET /users/<user_id>/quests/<quest_id>`
```

Returns all the specific details of the quest that a user has accepted
Each subquest, its completion status, geodata, and other info (see below)
Note: Will return ‘active’ subquests before ‘complete’ ones

Example request:
curl https://3.142.74.134/users/1/quests/1 --insecure

Example response:
200
{
	“data”: [
		{
		"quest_id": 1,
	"location_id": 1,
	"name": "The Duderstadt Center",
	"latitude": "42.2912",
	"longitude": "-83.7157",
	"description": "",
	"thumbnail": "",
	"ar_enabled": true,
	"distance_threshold": "100",
	"status": "active",
	"points": "50",
	"tags": "Central Campus",
	"team_code": "cjcrjl"
},
		...
		{
		"quest_id": 1,
	"location_id": 3,
	"name": "UGLI",
	"latitude": "42.2912",
	"longitude": "-83.7157",
	"description": "",
	"thumbnail": "",
	"ar_enabled": true,
	"distance_threshold": "100",
	"status": "complete",
	"points": "100",
	"tags": "Central Campus,CSE"
	"team_code": "cjcrjl"
}
	]
}

404 - if user (user_id) hasn’t accepted the quest (quest_id)


```

### `POST /login/`

```

Validates that the username is in the database in some capacity
Returns all user information (i.e. user_id, name, points, username)

Example request:
curl -X POST -d ‘{ “username”: “jliu”}’ https://3.142.74.134/login --insecure

Example response:


200
{
	status: “validUser”,
	user: [
    1,
    "Janice",
    "Liu",
    "janliu",
    "https://3.142.74.134/media/users/1.jpg",
    "50"
	      ]
}

404
{
	status: “noUser”,
	user: nil/null
}

```

### `POST /users/<user_id>/quests/<quest_id>/accept`
```
The locations in a quest are added to the users_quest_locations_status table with status ‘active’ (needs to be complete)
The team_id field will either be the team_id of the team that they are joining, or the team_id to invite players to their game

Example request:
curl -X POST https://3.142.74.134/users/1/quests/2/locations/3/submit_checkpoint --insecure

Example JSON Payload (optional):
{
	team_code: “cjcrjl”
}

Example response:
200 - Ok

{
	team_code: “cjcrjl”
}


400 - Bad Request (user_id or quest_id, not provided)
404 - Not found (The team code provided in the JSON body doesn’t exist)

```

### `POST /users/<user_id>/quests/<quest_id>/locations/<location_id>/submit_checkpoint`

```
Marks that a location is complete
Allocates the required points for the user

Example request:
curl -X POST https://3.142.74.134/teams/crxfg/quests/2/locations/3/submit_checkpoint --insecure

Example response:
200 - Ok
400 - Bad Request (team_code, quest_id, or location_id not provided)
404 - Not found (team_id does not exist)

```

### `GET /teams/<team_id>`

```
Returns all users that are part of a team (using invite code)
This will be useful for user avatars!

Example response:
200
{
  "data": [
    {
      "id": 1,
      "first_name": "Janice",
      "last_name": "Liu",
      "username": "janliu",
	“avatar_url”: “https://3.142.74.134/media/users/1.jpg”
    },
    {
      "id": 2,
      "first_name": "Rohan",
      "last_name": "Nagavardhan",
      "username": "rnagavar"
    }
  ]
}

400 - team_id not provided
404 - team_id doesn’t exist
```

***
