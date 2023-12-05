# Story Map
<img src="https://github.com/zjweiss/arscavhunt/assets/70495470/4ce81f05-32b8-4617-b048-313d7a572a67" height="500">

# Engine Architecture
![Revised engine drawio](https://github.com/zjweiss/arscavhunt/assets/30762323/6375f9fa-f215-4e7b-8a7f-65f73426341a)



# Design Overview


## Frontend

### Observable Store
We maintained an [observable store class ](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/scavengARQuest/scavengARQuest/ScavengarStore.swift#L11)on the frontend that helped maintain the overall state of the app and reduce any points where there might be multiple views that are referencing the same data. This observable store followed the [singleton](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/scavengARQuest/scavengARQuest/ScavengarStore.swift#L12) design approach which guaranteed that there is only one version of this object (and that all the data is consistent). Any updates to the state of this object were conducted by helper methods that were a part of this class. The data model for accessing parts of the observable store was to use the quest_id or the location_id (as applicable) to access the information of that quest or location. An example of getting the location data can be seen [here](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/scavengARQuest/scavengARQuest/ActiveQuestListRow.swift#L27). We passed around the id numbers as a lightweight and uniquely identifiable value for each location/quest.


### Location Verification
Location verification was implemented by [tracking](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/scavengARQuest/scavengARQuest/LocationVerification.swift#L214) the users location while they were on the location verification page. The app took in a [constant stream](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/scavengARQuest/scavengARQuest/LocManager.swift#L40) of live updates, and when the user pressed the "verify" button their most recent location was stored and the distance in meters between the sets of coordinates was [computed](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/scavengARQuest/scavengARQuest/geodata.swift#L20) if the distance was less than the required threshold, then we deemed their location valid.


### Augmented Reality
The Augmented Reality engine was powered by Apple's [ARKit](https://developer.apple.com/augmented-reality/) library partially for compatibility reasons but also because it better provided the features that we were looking for. Apple's newer [RealityKit](https://developer.apple.com/augmented-reality/realitykit/) API provides more advanced features, however, there were two downsides that made us choose ARKit. The first downside was that RealityKit was not being shipped with Xcode 15, and you needed a special Apple developer account to be eligible to download it. The second downside was that RealityKit requires `.usdz` files which are a proprietary filetype by Pixar/Apple, and these files are harder to work with/create.

Augmented Reality was implemented by [opening](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/scavengARQuest/scavengARQuest/ARDelegate.swift#L27) the `.scn` file whose filename was passed to the frontend by the server. We would then [extract](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/scavengARQuest/scavengARQuest/ARDelegate.swift#L28) the model itself from the larger scene, and [anchor](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/scavengARQuest/scavengARQuest/ARDelegate.swift#L54) it to a particular spot on the screen. Each model was given a different anchor point, as each model was a different size and should be anchored appropriately (so that it looked "right").

### Leaderboard
The leaderboard functions by making a request to the `/users/` endpoint which returns a list of all of the users that are a part of the app. These users are sorted in descending order by the number of points that they have. The list of users also has their "place" computer on the backend. As a result, the frontend simply has to [unwrap](https://github.com/zjweiss/arscavhunt/blob/776459ee4e6515b55b261d9f01d75987d6eebbc0/scavengARQuest/scavengARQuest/LeaderboardPage.swift#L144) the list of users and display them. The only computation that the frontend does is that it will highlight the currently logged in user in a different color so that it is easier for a user to see their ranking. This is done in the [LeaderboardRow](https://github.com/zjweiss/arscavhunt/blob/776459ee4e6515b55b261d9f01d75987d6eebbc0/scavengARQuest/scavengARQuest/LeaderboardRow.swift#L44) struct.

## Backend
The backend of the server did not perform any powerful computations beyond maintaining an accessible API so that the frontend could access the database. All of the API endpoints merely returned data from the database without any meaningful additional computations. Below, we will discuss some of the more notable parts of the backend engine.


### Media Storage
All of the image media is stored on the backend server under the `SERVER_IP/media/*` path, and all of the media files currently stored can be seen [here](https://github.com/zjweiss/arscavhunt/tree/bf22a9672b778522896c3ed89d09968c9e0d3a3f/server/media). We created an API endpoint `/postmedia/` to allow developers to [upload images](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/server/app/views.py#L31) to the server. Some of the images were uploaded by SSH, as it is easier to do bulk uploads via SSH rather than the individual post requests. 

This endpoint serves all of the images required to help power the app, and the images are accessible to other (non app) users too. There is no verification that the media request is originating from the app.


### Available Quests
The available quests are returned to the frontend of the server via an API endpoint, and the backend determines which quests a user has active/inactive by looking at the user's user ID and [determining](https://github.com/zjweiss/arscavhunt/blob/776459ee4e6515b55b261d9f01d75987d6eebbc0/server/app/views.py#L102) which teams they are on and which quests those teams are working on. This metadata about the quest as a whole (i.e. not about specific locations in the quest) is then simply returned to the frontend.

### Accept Quest
The backend quest acceptance can handle two different types of quest acceptances. The first type of quest acceptance contains [no body data](https://github.com/zjweiss/arscavhunt/blob/776459ee4e6515b55b261d9f01d75987d6eebbc0/server/app/views.py#L267) in the `POST` request, and this type of request corresponds to when a user is joining a quest solo and they have not inputted a team code. This request generates a new [UIUD](https://github.com/zjweiss/arscavhunt/blob/776459ee4e6515b55b261d9f01d75987d6eebbc0/server/app/views.py#L25) to be used as the team code via the [shortUIUD library](https://pypi.org/project/shortuuid/). An entry to the `teams` table is added to add that `team_code` and get an internally used `team_id`. The user is the added to the team by [adding](https://github.com/zjweiss/arscavhunt/blob/776459ee4e6515b55b261d9f01d75987d6eebbc0/server/app/views.py#L305) an entry to the `team_users` table. Finally, that team is then added to a quest by [adding 5 entries](https://github.com/zjweiss/arscavhunt/blob/776459ee4e6515b55b261d9f01d75987d6eebbc0/server/app/views.py#L319C29-L319C56) to the `team_quest_locations_status` for each location that the team was randomly assigned.

If the POST request contains a body, the body is then [decoded](https://github.com/zjweiss/arscavhunt/blob/776459ee4e6515b55b261d9f01d75987d6eebbc0/server/app/views.py#L269) to get the team_code. The only other thing that needs to be done is to add user is the added to the team by [adding](https://github.com/zjweiss/arscavhunt/blob/776459ee4e6515b55b261d9f01d75987d6eebbc0/server/app/views.py#L305) an entry to the `team_users` table.


### Quest Checkpoint
The decision on whether a user has successfully arrived at a location is determined on the frontend of the app. Once the app has successfully verified the users location, it will then [dispatch](https://github.com/zjweiss/arscavhunt/blob/776459ee4e6515b55b261d9f01d75987d6eebbc0/scavengARQuest/scavengARQuest/LocationVerification.swift#L99) a API call to the backend to update the persistent state. 

Once this request arrives on the backend it simply updates the entry in the `team_quest_locations_status` table for that location to have a `status` column of complete.

### Leaderboard
The leaderboard is powered on the backend by the `/quests/` API endpoint. This endpoint returns a list of all the users in sorted order by the total number of points that they have. It determines the [number of points](https://github.com/zjweiss/arscavhunt/blob/40bd0b7272eb02ef93f707cc20b487b9aec743a8/server/app/views.py#L63) that they have by `SUM`ing up all the locations that they have a status of complete on, and adding the correct number of points for that location. It then orders all of the users by the number of points they have and computes the ranking (ie 1st place, 2nd place, etc...) on the backend using Postgres's [`dense_rank`](https://www.postgresql.org/docs/current/functions-window.html) method.


# Database Schemas


### Visualization
Below is a high level visualization of our Database architecture for the ScavangAR app. This architecture maintains 9 unique PostgreSQL tables that interact with one another to create the real-world representations required to power the ScavangAR app. In the diagram below, you can see which database columns are related to one another. The the SQL section below, will describe each of the tables and how they help *power* the ScavangAR **engine**.

![ScavangAR (2)](https://github.com/zjweiss/arscavhunt/assets/30762323/487b2489-3ffd-43f3-af23-d48ce857b9aa)


### SQL

#### `users`
The `users` table contains all of the metadata for each of the users in the app. This includes the user id which is used to uniquely identify a user as a member of a team and verify their team membership. This user id field is also used in the rendering of the [leaderboard](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/scavengARQuest/scavengARQuest/LeaderboardPage.swift#L145C33-L145C47) to uinquely identify a user and the number of points they had. Prior to the implementation of the the multi-player mode, this user ID was also used in `submit_checkpoint` API endpoint to submit a quest for a user.

```sql
CREATE TABLE users (
  id serial PRIMARY KEY NOT NULl,
  first_name varchar NOT NULL,
  last_name varchar NOT NULL,
  username varchar NOT NULL,
  avatar_url text NOT NULL
);
```

#### `teams`
The `teams` table contains the identifying metadata about each of the teams. The `id` primary key is the value that is used to represent the team internally while the `code` is the externally accessible team code that the user must input to join a team in multi player mode. The `code` value is created when the user [accepts](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/server/app/views.py#L295) a quest.

```sql
CREATE TABLE teams (
  id serial PRIMARY KEY NOT NULL,
  code varchar(8) NOT NULL
);
```

#### `team_users`
The `team_users` table maintains the mapping of which users are on a particular team. If users with id 1 and 3 are on `team_id` 441, then there will be two rows with team_id 441. If a user joins an existing team, then an entry wills simply [be added](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/server/app/views.py#L279) to this table for the new member.

```sql
CREATE TABLE team_users (
  team_id int NOT NULL REFERENCES teams(id),
  user_id int NOT NULL REFERENCES users(id),

  PRIMARY KEY (team_id, user_id)
);
```

#### `quests`
The `quests` table maintains the high level metadata for the quest as a whole. This table does not deal with any particular quests, but contains information for the quest as a whole. This table contains information such as the name, description, and thumbnail for the quest. The `id` column is the id that is used internally to identify the quest, and is not exposed to the user. The `id` column is used in API requests to identify the quest.

```sql
CREATE TABLE quests (
  id serial PRIMARY KEY,
  name varchar NOT NULL,
  thumbnail text NOT NULL,
  description text NOT NULL,
  rating decimal NOT NULL,
  estimated_time decimal NOT NULL -- stored in seconds
);
```

#### `locations`
The `locations` table contains all of the metadata and information for a specific location. An entry in the locations table is not linked with a particular quest, as some locations could be in multiple quests (in the MVP, each location is unique to a quest, but we were looking towards future growth of the app). This table contains metadata such as the longitude and latitude of the landmark as well as the distance_threshold in meters to recieve credit for going to that location. Most locations have a distance_threshold of ~300 meters. The `ar_file` column is used to identify if a location has AR enabled, and if so which file to use. The AR files are stored on the device itself as some of files can be rather large (~12 Mb). If the `ar_file` column contains the empty string, then AR is disabled. The `ar_displacement` column contains the information on how far in the "Z" axis the AR model should be placed on the screen. A larger number implies that the model should be placed further away. The `ar_unwrap` column portrays whether the AR model needs to be unwrapped from its scene prior to adding it to the view. Some of the models that we use require it to be unwrapped.

```sql
CREATE TABLE locations (
  id serial PRIMARY KEY,
  name varchar NOT NULL,
  latitude decimal NOT NULL,
  longitude decimal NOT NULL,
  description text NOT NULL,
  thumbnail text NOT NULL,
  ar_file text NOT NULL DEFAULT '',
  ar_displacement decimal NOT NULL DEFAULT 0.0,
  ar_unwrap boolean NOT NULL DEFAULT false,
  distance_threshold decimal NOT NULL -- stored in meters
);
```

#### `quest_locations`
The `quest_locations` table is the table that maps a particular location/`location_id` and adds it to a quest. It also specifies how many points a location is worth. Each quest has between 6-15 locations, but only a subset are returned for each team.

```sql
CREATE TABLE quest_locations (
  quest_id int NOT NULL REFERENCES quests(id),
  location_id int NOT NULL REFERENCES locations(id),
  points decimal NOT NULL,

  PRIMARY KEY (quest_id, location_id)
);
```

#### `team_quest_locations_status`
The `team_quest_locations_status` table is crucial to a lot of the "business logic" of the app. This table maintains the "state" of each teams status on a quest. When a user submits a checkpoint, it will [update](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/server/app/views.py#L244) this table to reflect that they have successfully visited that location. This table is also used on the active quest details page to display which locations have been completed, as well as, on the leaderboard page to [calculate ](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/server/app/views.py#L67)a user's score.

```sql
CREATE TABLE team_quest_locations_status (
  team_id int NOT NULL REFERENCES teams(id),
  quest_id int NOT NULL REFERENCES quests(id),
  location_id int NOT NULL REFERENCES locations(id),
  status location_status NOT NULL DEFAULT 'active',

  PRIMARY KEY (team_id, quest_id, location_id)
);
```

#### `tags`
The `tags` table defines all of the possible "tags" that location can be tagged with. These tagged are displayed as the [blue bubbles](https://github.com/zjweiss/arscavhunt/blob/bf22a9672b778522896c3ed89d09968c9e0d3a3f/scavengARQuest/scavengARQuest/LocationDetails.swift#L65) on the location details page. The approach of having a `tags` table and the `location_tag` table was chosen to make the tags more reusable and applicable for additional locations, but in retrospect it might have been easier to just hardcode the tags into the `locations` table as a new column of comma separated values.

```sql
CREATE TABLE tags (
  id serial PRIMARY KEY,
  name varchar NOT NULL
);
```

#### `location_tag`
The `location_tag` table maps the id from the `tags` table to a specific location id. This table is what actually populates a location with a tag.

```sql
CREATE TABLE location_tag (
  location_id int NOT NULL REFERENCES locations(id),
  tag_id int NOT NULL REFERENCES tags(id),

  PRIMARY KEY (location_id, tag_id)
);
```