## `users`

| column name  | data type      | details       |
| :---         | :---           | :---          |
| id           | integer        | not null, primary key     |
| username     | string         | not null, indexed, unique |
| first_name     | string         | not null |
| last_name     | string         | not null |
| session_token| string         | not null, indexed, unique |
| password_digest| string       | not null      |

* `has many` campsites
* `has many` bookings
* `has many` reviews
* `has many` left_reviews

## `campsites`

| column name  | data type      | details       |
| :---         | :---           | :---          |
| id           | integer        | not null, primary key |
| title        | string         | not null, indexed      |
| description  | text           | not null               |
| type         | string         | not null               |
| owner_id     | integer        | not null, indexed, foreign key |
| max_guests   | integer        | not null, indexed      |
| daily_rate   | integer        | not null, indexed      |
| address      | string         | not null               |
| state        | string         | not null, indexed      |
| zipcode      | string         | not null               |
| country      | string         | not null, indexed      |
| lat          | float          | not null               |
| lng          | float          | not null               |
| pets_allowed | boolean        | not null, default: false |
| lake_nearby  | boolean        | not null, default: false |
| fire_pits    | boolean        | not null, default: false |
| toilets      | boolean        | not null, default: false |
| showers      | boolean        | not null, default: false |
| portable_water | boolean      | not null, default: false |
| RV_hookup    | boolean        | not null, default: false |
| RV_sanitation| boolean        | not null, default: false |
| picnic_table | boolean        | not null, default: false |
| trash        | boolean        | not null, default: false |
| wifi         | boolean        | not null, default: false |

* `belongs to` user (owner_id) 
* `has many` reviews
* `has many` bookings

## `bookings`

| column name  | data type      | details       |
| :---         | :---           | :---          |
| id           | integer        | not null, primary key |
| campsite_id  | integer        | not null, foreign key |
| camper_id    | integer        | not null, foreign key |
| num_campers  | integer        | not null    |
| arrival_date | date           | not null, unique to each campsite |
| depart_date  | date           | not null, unique to each campsite |

* `belongs to` user (camper_id) 
* `belongs to` campsite  

## `reviews`

| column name  | data type      | details       |
| :---         | :---           | :---          |
| id           | integer        | not null, primary key |
| body         | text           | not null       |
| author_id    | integer        | not null, foreign key |
| campsite_id  | integer        | not null, foreign key |
| location | integer | not null |
| host  | integer | not null |
| bathrooms  | integer | not null |
| check-in  | integer | not null |

* `belongs to` user (author_id)
* `belongs to` campsite

