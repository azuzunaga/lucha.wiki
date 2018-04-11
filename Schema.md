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
user_id     | integer   | not null, foreign key (references users), indexed |


## routes
column name | data type | details                                           |
------------|-----------|---------------------------------------------------|
id          | integer   | not null, primary key                             |
name        | string    | not null                                          |
description | text      | not null                                          |
author_id   | integer   | not null, foreign key (references users), indexed |
polyline    | text      | not null (enconded polyline from google)          |
image_url   | text      | not null (maps static api url)                    |
big_image_url   | text      | not null (maps static api url)                    |
distance    | real      | not null (in miles, two decimal digits)           |
elevation   | integer   | not null (in feet, no decimals)                   |
duration    | integer   | not null (in seconds)                             |
sport        | string    | not null (in seconds)                             |

## comments
column name  | data type | details                                                |
-------------|-----------|--------------------------------------------------------|
id           | integer   | not null, primary key                                  |
body         | text      | not null                                               |
commenter_id | integer   | not null, foreign key (references users), indexed      |
activity_id  | integer   | not null, foreign key (references activities), indexed |

## likes
column name | data type | details                                                |
------------|-----------|--------------------------------------------------------|
id          | integer   | not null, primary key                                  |
liker_id    | integer   | not null, foreign key (references users), indexed      |
activity_id | integer   | not null, foreign key (references activities), indexed |

## follows
column name | data type | details                                           |
------------|-----------|---------------------------------------------------|
id          | integer   | not null, primary key                             |
follower_id | integer   | not null, foreign key (references users), indexed |
followee_id | integer   | not null, foreign key (references users), indexed |

## waypoints
column name | data type | details                                            |
------------|-----------|----------------------------------------------------|
id          | integer   | not null, primary key                              |
lat         | string    | not null                                           |
long        | string    | not null                                           |
sequence    | integer   | not null                                           |
route_id    | integer   | not null, foreign key (references routes), indexed |

## images
column name | data type | details                                           |
------------|-----------|---------------------------------------------------|
id          | integer   | not null, primary key                             |
url         | string    | not null                                          |
user_id     | integer   | foreign key (references users), indexed, unique   |
route_id    | integer   | foreign key (references routes), indexed, unique  |
activity_id | integer   | foreign key (references activities), indexed      |

## statistics
column name    | data type  | details                                              |
---------------|------------|------------------------------------------------------|
id             | integer    | not null, primary key                                |
activity_id    | integer    | foreign key (references activities), indexed, unique |
route_id       | integer    | foreign key (references routes), indexed             |
duration       | time       |                                                      |
start_datetime | timestampz |                                                      |
distance       | numeric    | not null                                             |
elevation      | numeric    | not null                                             |
units          | string     | not null                                             |
type           | string     | not null                                             |
