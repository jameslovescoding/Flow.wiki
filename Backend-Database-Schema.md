# Database Schema

This is the backend database schema of Flow

![database schema](https://github.com/jameslovescoding/Flow/blob/main/database_schema/Screenshot%202023-08-08%20at%202.18.28%20PM.png?raw=true)

## Source Code

The database schema is generated using [dbdiagram.io](https://dbdiagram.io/home)

```
Table users {
  id integer [PK]
  first_name varchar
  last_name varchar
  username varchar
  hashed_password varchar
  email varchar
  bio varchar
  profile_pic_url varchar
  created_at timestamp
  updated_at timestamp
}

Table songs {
  id integer [PK]
  title varchar
  artist varchar
  album varchar
  genre varchar
  description varchar
  release_date timestamp
  lyrics varchar
  play_count integer
  duration integer
  s3_key varchar
  file_size varchar
  thumbnail_url varchar
  uploaded_by_user_id integer
  upload_date timestamp
}

Ref: "users"."id" < "songs"."uploaded_by_user_id"

Table comments {
  id integer [PK]
  song_id integer
  user_id integer
  text varchar
  created_at timestamp
  updated_at timestamp
}

Ref: "users"."id" < "comments"."user_id"
Ref: "songs"."id" < "comments"."song_id"

Table likes {
  id integer [PK]
  song_id integer
  user_id integer
  created_at timestamp
  updated_at timestamp
}

Ref: "users"."id" < "likes"."user_id"
Ref: "songs"."id" < "likes"."song_id"

Table playlists {
  id integer [PK]
  title varchar
  genre varchar
  description varchar
  created_by_user_id integer
  created_at timestamp
  updated_at timestamp
}

Ref: "users"."id" < "playlists"."created_by_user_id"

Table song_playlist {
  id integer [PK]
  song_id integer
  playlist_id integer
}

Ref: "playlists"."id" < "song_playlist"."playlist_id"
  Ref: "songs"."id" < "song_playlist"."song_id"
```

