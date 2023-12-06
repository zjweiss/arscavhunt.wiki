# Overview

We will be maintaining a backend engine that will be hosted on AWS. We will be using this backend to have our app communicate with our database. Information will be transferred between the frontend and backend via REST API calls. Below is an overview of the API our backend will provide:

## Users API

These endpoints update and retrieve data from our Users database. The Users API handles:

### `GET /users/`
```

Returns all the users and their respective points

Example request:
curl https://3.142.74.134/users/ --insecure 

Example response:
200
{
	“data”: [
		{
		“user_id”: 1,
	“first_name”: “Janice”,
	“last_name”: “Liu”,
	“username”: “jliu”,
	“total_points”: “50”,
	“ranking”: 1
},
		...
		{
		“user_id”: 4,
	“first_name”: “Zach”,
	“last_name”: “Weiss”,
	“username”: “zjweiss”,
	“total_points”: “0”,
“ranking”: 2
},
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
GET /users/<user_id>/quests/<quest_id> ✅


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

### `POST /users/<user_id>/quests/<quest_id>/accept`

### `POST /users/<user_id>/quests/<quest_id>/locations/<location_id>/submit_checkpoint`