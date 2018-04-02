# Schema Information
## users
column name     | data type | details                   |
----------------|-----------|---------------------------|
id              | integer   | not null, primary key     |
username        | string    | not null, indexed, unique |
password_digest | string    | not null                  |
session_token   | string    | not null, indexed, unique |
first_name      | string    | not null                  |
last_name       | string    | not null                  |

## activities
column name | data type | details                                           |
------------|-----------|---------------------------------------------------|
id          | integer   | not null, primary key                             |
title       | string    | not null                                          |
stat_id     | integer   | not null, foreign key (references stats), indexed |
user_id     | integer   | not null, foreign key (references users), indexed |
route_id    | integer   | foreign key (references routes)                   |
