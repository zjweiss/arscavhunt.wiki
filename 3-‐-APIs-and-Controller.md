# Overview

We will be maintaining a backend engine that will be hosted on AWS EC2. This backend will facilitate communication between our app and PostgreSQL database. Following the REST protocol, below are the various endpoints exposed to our SwiftUI client.

## Backend APIs

### [`GET /users/`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L49-L81)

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
```js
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
        },
    ]
}
```


***


### [`GET /teams/<team_id>`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L329-L362)

The API endpoint is designed to return a list of users who belong to a specified team, identified through an invite code. It checks if a team code is provided and verifies the existence of the corresponding team in the database (from the `teams` table). If the team exists, it retrieves and returns user details, including ID, first name, last name, username, and avatar URL, for all members of that team. If the team does not exist, it returns a 404 status code. In case no team code is provided, a 400 status code is returned.

#### Request Parameters
Key | Description | Type
-- | -- | --
`team_id` | unique identifier for a team | `int` |

#### Response Code
Code | Description
-- | --
 `200` | Success | 
 `404` | `team_id` doesn't exist |

#### Returns
```js
{
    "data": [
        {
            "id": 1,
            "first_name": "Janice",
            "last_name": "Liu",
            "username": "janliu",
            "avatar_url": "https://3.142.74.134/media/users/1.jpg"
        },
        ...
        {
            "id": 2,
            "first_name": "Rohan",
            "last_name": "Nagavardhan",
            "username": "rnagavar",
"avatar_url": "https://3.142.74.134/media/users/2.jpg"
        }
    ]
}
```


***


### [`GET /users/<user_id>/quests`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L84-L139)

***

### [`GET /users/<user_id>/quests/<quest_id>`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L142-L185)


***

### [`POST /login/`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L188-L226)

***

### [`POST /users/<user_id>/quests/<quest_id>/accept`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L260-L326)

***

### [`POST /teams/<team_code>/quests/<quest_id>/locations/<location_id>/submit_checkpoint`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L230-L257)

***

### [`POST /postmedia/`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L31-L46)

#### Request Parameters
Key | Description | Type
-- | -- | --
 | | |

#### Request Body - `form-data`
Key | Description | Type
-- | -- | --
filename | TODO | `string` |
iamge | TODO | `file object` |

#### Returns

## Frontend APIs