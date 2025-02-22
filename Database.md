[The database schema is mocked up using dbdiagram.io.](https://dbdiagram.io/) To share diagrams, you can either upgrade to a premium account (no) or export the Database Markup Language (DBML) code.

![pickwisely_db_diagram](https://github.com/user-attachments/assets/dcf359a5-6dd0-4a56-8088-ee2e9a3218cd)

Here is the current DBML the project is using:
```
Table users {
  user_id integer [primary key]
  username varchar
  role varchar
  created_at timestamp
  email varchar
}

Table privileges {
  role varchar [primary key]
  permissions varchar
  resource varchar
}

Table user_states {
  user_id integer [primary key, ref: > users.user_id]
  current_story_id integer [ref: > stories.story_id]
  character_id integer [ref: > characters.character_id]
  last_active_at timestamp
}

Table stories {
  user_id integer [ref: > users.user_id]
  story_id integer [primary key]
  // Story Metadata
  title varchar
  body text
  initial_setting integer [ref: > initial_setting.setting_id]
  status enum
  created_at timestamp
}

Table initial_setting {
  setting_id integer [primary key]
  long_text varchar
  short_summary varchar
}

Table story_logs {
  story_id integer [ref: > stories.story_id]
  story_log_id integer [primary key]
  story_level integer
  character_sanity integer
  in_progress boolean
}

Table story_choice_options {
  story_log_id integer [ref: > story_logs.story_log_id]
  choice_id integer [ref: > choices.choice_id]
  prompt_asked varchar
  was_picked boolean
  choice_order bool
  // These two columns together form the PK
  primary key (story_log_id, choice_id)  
}

Table choices {
  choice_id integer [primary key]
  sanity_weight integer
  long_text varchar
  short_summary varchar
}


Table characters {
  character_id integer [primary key]
  character_name varchar
}


Table traits {
  trait_id integer [primary key]
  trait_label varchar
}

Table character_to_trait {
  character_id integer [ref: > characters.character_id]
  trait_id integer [ref: > traits.trait_id]
}
