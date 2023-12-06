# Overview

We will be maintaining a backend engine that will be hosted on AWS. We will be using this backend to have our app communicate with our database. Information will be transferred between the frontend and backend via REST API calls. Below is an overview of the API our backend will provide:

## Users API

These endpoints update and retrieve data from our Users database. The Users API handles:

### `GET /users/`
```
GET /users/ ✅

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

### `GET /users/<user_id>/quests/<quest_id>`

### `POST /login/`

### `POST /users/<user_id>/quests/<quest_id>/accept`

### `POST /users/<user_id>/quests/<quest_id>/locations/<location_id>/submit_checkpoint`