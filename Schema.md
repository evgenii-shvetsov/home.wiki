# Postgres Database Schema

## users

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| ```id```        | bigint        | not null, primary key     |
| ```username ``` | string        | not null, indexed, unique |
| ```email```     | string        | not null, indexed, unique |
| ```password_digest```| string        | not null                  |
| ```session_token```   | string        | not null, indexed, unique |
| ```updated_at```      | datetime      | not null                  |
| ```created_at```     | datetime      | not null                  |

- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true
- has_many favorites
- has_many listings

## listings

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| ```id```           | bigint        | not null, primary key          |
| ```owner_id```     | integer       | not null, indexed, foreign key |
| ```status```       | string        | not null                       |
| ```deal_type```    | string        | not null                       |
| ```description```   | string        | not null                       |
| ```zip```          | varchar(5)    | not null                       |
| ```state```        | string        | not null                       |
| ```city```         | string        | not null                       |
| ```address```      | string        | not null                       |
| ```latitude```     | float         | not null                       |
| ```longitude```     | float         | not null                       |
| ```bedroom```      | integer       | not null                       |
| ```bathroom```     | integer       | not null                       |
| ```size```         | integer       | not null                       |
| ```year_built```   | integer       | not null                       |
| ```price```        | integer       | not null                       |
| ```listing_type``` | string        | not null                       |
| ```created_at```   | datetime      | not null                       |
| ```updated_at```   | datetime      | not null                       |

- **owner_id** references **users**
- index on **owner_id**
- belongs_to **owner**

## favorites

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| ```id```              | bigint        | not null, primary key          |
| ```owner_id```        | bigint        | not null, indexed, foreign key |
| ```listings_id```     | integer       | not null, indexed, foreign key |
| ```created_at```      | datetime      | not null                       |
| ```updated_at```      | datetime      | not null                       |

- **owner_id** references **users**
- **listings_id** references **listings**
- index on [:owner_id, :listings_id], unique: true
- belongs_to owner
- belongs_to listings
