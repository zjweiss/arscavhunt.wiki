# Overview

We will be maintaining a backend engine that will be hosted on AWS. We will be using this backend to have our app communicate with our database. Information will be transferred between the frontend and backend via REST API calls. Below is an overview of the API our backend will provide:

## Users API

These endpoints update and retrieve data from our Users database. The Users API handles:

### `GET /users/`
```
test
YUHH

```

### `GET /users/<user_id>/quests`

### `GET /users/<user_id>/quests/<quest_id>`

### `POST /login/`

### `POST /users/<user_id>/quests/<quest_id>/accept`

### `POST /users/<user_id>/quests/<quest_id>/locations/<location_id>/submit_checkpoint`