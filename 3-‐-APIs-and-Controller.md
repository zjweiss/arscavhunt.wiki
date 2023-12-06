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
            "avatar_url": "https://<IP_ADDRESS>/media/users/1.jpg"
            "total_points": "50",
            "ranking": 1
        },
        ...
        {
            "user_id": 4,
            "first_name": "Zach",
            "last_name": "Weiss",
            "username": "zjweiss",
            "avatar_url": "https://<IP_ADDRESS>/media/users/4.jpg",
            "total_points": "0",
            "ranking": 2
        },
    ]
}
```


***


### [`GET /teams/<team_id>`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L329-L362)

The API endpoint is designed to return a list of users who belong to a specified team, identified through an ID. It verifies the existence of the corresponding team in the database (from the `teams` table). If the team exists, it retrieves and returns user details, including ID, first name, last name, username, and profile picture, for all members of that team. If the team does not exist, it returns a 404 status code.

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
            "avatar_url": "https://<IP_ADDRESS>/media/users/1.jpg"
        },
        ...
        {
            "id": 2,
            "first_name": "Rohan",
            "last_name": "Nagavardhan",
            "username": "rnagavar",
            "avatar_url": "https://<IP_ADDRESS>/media/users/2.jpg"
        }
    ]
}
```


***


### [`GET /users/<user_id>/quests`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L84-L139)

The API endpoint is designed to query the database (from the `quests` table) to create two sets of quests: "active quests" and "other quests" which represent quests that the user is currently participating in and quests that the user can participate in, respectively.

Both sets include details such as quest ID, name, thumbnail, description, rating, estimated time, and completion status (active and complete).

The final result combines both sets, tagging each quest with its status as either 'active' or 'inactive' to be displayed on the Home tab of our SwiftUI client.

#### Request Parameters
Key | Description | Type
-- | -- | --
`user_id` | unique ID to identify user | `int`

#### Response Code
Code | Description
-- | --
 `200` | Success | 
 `404` | `user_id` doesn't exist |

#### Returns
```js
{
   "data":[
      {
         "quest_id": 1,
         "quest_name": "Campus Study Spots",
         "quest_thumbnail": "...",
         "quest_description": "...",
         "quest_rating": "4.8",
         "estimated_time": "5400",
         "incomplete": 4,
         "complete": 1,
         "quest_status": "active"
      },
      ...
      {
         "quest_id": 2,
         "quest_name": "Campus Art & Murals",
         "quest_thumbnail": "...",
         "quest_description": "...",
         "quest_rating": "4.0",
         "estimated_time": "3000",
         "incomplete": 5,
         "complete": 0,
         "quest_status": "inactive"
      }
   ]
}
```



***

### [`GET /users/<user_id>/quests/<quest_id>`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L142-L185)

The API endpoint is designed to query the database (from the `quest_locations` table) to obtain detailed information about the quest a user has accepted. It first gets active quests before completed quests.

The retrieved details include the quest and location IDs, location name, geographical coordinates (latitude and longitude), description, thumbnail, augmented reality (AR) file information, displacement, distance threshold, status, points, associated tags, and the team code.

#### Request Parameters
Key | Description | Type
-- | -- | --
`user_id` | unique ID to identify user | `int`
`quest_id` | unique ID to identify quest | `int`

#### Response Code
Code | Description
-- | --
 `200` | Success | 
 `404` | user (`user_id`) hasn’t accepted the quest (`quest_id`) |

#### Returns
```js
{
   "data":[
      {
         "quest_id":1,
         "location_id":1,
         "name":"The Duderstadt Center",
         "latitude":"42.2912",
         "longitude":"-83.7157",
         "description":"",
         "thumbnail":"",
         "ar_enabled":true,
         "distance_threshold":"100",
         "status":"active",
         "points":"50",
         "tags":"Central Campus",
         "team_code":"cjcrjl"
      },
      "..."{
         "quest_id":1,
         "location_id":3,
         "name":"UGLI",
         "latitude":"42.2912",
         "longitude":"-83.7157",
         "description":"",
         "thumbnail":"",
         "ar_enabled":true,
         "distance_threshold":"100",
         "status":"complete",
         "points":"100",
         "tags":"Central Campus,CSE""team_code":"cjcrjl"
      }
   ]
}
```

***

### [`POST /login/`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L188-L226)

The API endpoint is designed to check if a username exists and if so query the database (from the `users` table) to retrieve user information, including `user_id`, first name, last name, username, avatar URL, and accumulated points from completed quests.

The function utilizes common table expressions (CTEs) to organize the SQL queries efficiently. If a matching user is found, the function returns a JSON response indicating a valid user status along with the user's details.  

#### Request Parameters
Key | Description | Type
-- | -- | --
`username` | name to identify user | `string`

#### Response Code
Code | Description
-- | --
 `200` | Success | 
 `404` | user (`username`) does not exist |

#### Returns
```js

{
   "status":"validUser",
   "user":[
      1,
      "Janice",
      "Liu",
      "janliu",
      "https://3.142.74.134/media/users/1.jpg",
      "50"
   ]
}

```
***

### [`POST /users/<user_id>/quests/<quest_id>/accept`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L260-L326)

The API endpoint is designed to enable a user to accept a quest individually or optionally with a friend by providing a team code. The function extracts the `user_id` and `quest_id` from the request parameters and if a team code is provided, the function verifies the existence of the team using the given code. If the team exists, the user is added to the team by inserting a record into the team_users table.

If only the `user_id` and `quest_id` are provided, the function generates an invite code and then proceeds to register a new team in the teams table with the generated code. The initiating user is added to the team through an entry in the `team_users` table.

Furthermore, the function adds a random selection of subquests (limiting to 5) associated with the accepted quest to the `team_quest_locations_status` table, linking them to the newly formed team.

#### Request Parameters
Key | Description | Type
-- | -- | --
`user_id` | unique ID to identify user | `int`
`quest_id` | unique ID to identify quest | `int`
`team_id` (optional) | unique identifier for a team | `string` |


#### Response Code
Code | Description
-- | --
 `200` | Success | 
 `400` | Bad Request (`quest_id`, or `user_id` not provided)|
 `404` | Not Found (`team_code` doesn't exist)

### Result 
```js
{
   "team_code":"cjcrjl"
}
```

***

### [`POST /teams/<team_code>/quests/<quest_id>/locations/<location_id>/submit_checkpoint`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L230-L257)

The API endpoint is designed to check if a `quest_id` and `location_id` are provided and if so query the database (from the `teams` table) to verify the existence of the team using the given `team_code`. If the team is found, the function proceeds to update the team's quest status for the specified quest and location, marking it as 'complete' in the `team_quest_locations_status` table. 

#### Request Parameters
Key | Description | Type
-- | -- | --
`quest_id` | unique id to identify a quest | `int`
`location` | unique id to identify a location | `int`
`team_code` | code to identify a team| `string`

#### Response Code
Code | Description
-- | --
 `200` | Success | 
 `400` | Bad Request (`team_code`, `quest_id`, or `location_id` not provided)|
 `404` | Not Found (`team_code` doesn't exist)

***

### [`POST /postmedia/`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L31-L46)

The API endpoint is designed to save files in a /media directory for client use. The function retrieves the filename from the request parameters and the image content from the request's files. If an image is present, the function appends a timestamp to the filename to ensure uniqueness, saves the image using the FileSystemStorage, and returns the new filename along with its URL in a JSON response. If no image is provided, the function returns the original filename in the response.

#### Request Parameters
Key | Description | Type
-- | -- | --
 | | |

#### Request Body - `form-data`
Key | Description | Type
-- | -- | --
filename | the name of the image/thumbnail | `string` |
image | the image/thumbnail to be uploaded | `file object` |

#### Response Code
Code | Description
-- | --
 `200` | Success | 

#### Returns
```js
{
   "filename":"<filename>.jpg"
}
```

## Frontend APIs

The two main frontend APIs that we used are Apple's ARKit and MapKit. Much of the explanation of our use of these APIs is explained in our Model and Engine wiki page, but we will explain the specific API interfaces used here.

### `ARKit`

In order to use ARKit, we must first prompt the user and [ask for permission](https://github.com/zjweiss/arscavhunt/blob/a906ab50c6fa21371ec8e4485460beb0be307a74/scavengARQuest/scavengARQuest.xcodeproj/project.pbxproj#L390) to use their camera. This is accomplished by adding an entry to the `info.plist` via Xcode and requesting permission. When the app opens the camera, it will prompt the user to grant camera permission. We also added a requirement to the `info.plist` that the phone must be able to [use ARKit](https://github.com/zjweiss/arscavhunt/blob/a906ab50c6fa21371ec8e4485460beb0be307a74/scavengARQuest/scavengARQuest.xcodeproj/project.pbxproj#L396).

Once we have the camera permission, we can then begin using `ARKit` to overlay the models on the screen. Our general approach for doing this is by creating a blank `SCNScene` and then adding the model on top of it. Since the models that our app is using are stored in `.scn` files, these models are in Scenes themselves. `ARKit` can only display one scene at a time, so we open these files as their own `SCNScene` and [extract](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/scavengARQuest/scavengARQuest/ARDelegate.swift#L28) the model from that scene. There were two different structures for the models that we used, so some of them had to be ["double unwraped"](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/scavengARQuest/scavengARQuest/ARDelegate.swift#L33) as can be seen here.

Once these models are extracted, we use the [`position`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/scavengARQuest/scavengARQuest/ARDelegate.swift#L37) attribute of the model node to set its position. We then take that model node and add it as a child node to the blank `SCNScene` and set the [lighting](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/scavengARQuest/scavengARQuest/ARDelegate.swift#L24C1-L25C1) so that we could see the colors on the model. 

### `MapKit`
Our use of the MapKit API closely follows the approach given in the [Chatter Maps](https://eecs441.eecs.umich.edu/asns/maps-swiftUI) lab.

In order to use MapKit, we must first prompt the user and [ask for permission](https://github.com/zjweiss/arscavhunt/blob/a906ab50c6fa21371ec8e4485460beb0be307a74/scavengARQuest/scavengARQuest.xcodeproj/project.pbxproj#L392) to use their location. This is accomplished by adding an entry to the `info.plist` via Xcode and requesting permission.

We then create an instance of an `Observable` `LocManager` class which is what does the location tracking and gets the GPS coordinates. Whenever we want to be getting a feed of GPSCoordinates, we call [`toggleUpdates`](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/scavengARQuest/scavengARQuest/LocManager.swift#L50) which starts/stops the stream of coordinates. We access the current location [here](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/scavengARQuest/scavengARQuest/LocManager.swift#L40) via the `CLLocationUpdate.liveUpdates()` method call.