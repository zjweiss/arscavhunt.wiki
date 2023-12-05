# Story Map
<img src="https://github.com/zjweiss/arscavhunt/assets/70495470/4ce81f05-32b8-4617-b048-313d7a572a67" height="500">

# Engine Architecture
![Revised Engine drawio](https://github.com/zjweiss/arscavhunt/assets/73859158/fb3c909b-651a-4ed4-8207-76bfe2053d3a)

# Design Overview


## Frontend

### Observable Store

### Location Verification

### Augmented Reality

### Leaderboard

## Backend

### Media Storage

### All Available Quests

### Accept Quest

### Quest Checkpoint

### Leaderboard



# Database Schemas


### Visualization
Below is a high level visualization of our Database architecture for the ScavangAR app. This architecture maintains 9 unique PostgreSQL tables that interact with one another to create the real-world representations required to power the ScavangAR app. In the diagram below, you can see which database columns are related to one another. The the SQL section below, 

![ScavangAR (2)](https://github.com/zjweiss/arscavhunt/assets/30762323/487b2489-3ffd-43f3-af23-d48ce857b9aa)


### SQL

#### `users`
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
```sql
CREATE TABLE teams (
  id serial PRIMARY KEY NOT NULL,
  code varchar(8) NOT NULL
);
```

#### `team_users`
```sql
CREATE TABLE team_users (
  team_id int NOT NULL REFERENCES teams(id),
  user_id int NOT NULL REFERENCES users(id),

  PRIMARY KEY (team_id, user_id)
);
```

#### `quests`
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
```sql
CREATE TABLE locations (
  id serial PRIMARY KEY,
  name varchar NOT NULL,
  latitude decimal NOT NULL,
  longitude decimal NOT NULL,
  description text NOT NULL,
  thumbnail text NOT NULL,
  ar_file text NOT NULL DEFAULT '',
  distance_threshold decimal NOT NULL -- meters
);
```

#### `quest_locations`
```sql
CREATE TABLE quest_locations (
  quest_id int NOT NULL REFERENCES quests(id),
  location_id int NOT NULL REFERENCES locations(id),
  points decimal NOT NULL,

  PRIMARY KEY (quest_id, location_id)
);
```

#### `team_quest_locations_status`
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
```sql
CREATE TABLE tags (
  id serial PRIMARY KEY,
  name varchar NOT NULL
);
```

#### `location_tag`
```sql
CREATE TABLE location_tag (
  location_id int NOT NULL REFERENCES locations(id),
  tag_id int NOT NULL REFERENCES tags(id),

  PRIMARY KEY (location_id, tag_id)
);
```