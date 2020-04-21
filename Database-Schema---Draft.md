# RobinStax DB Schema
#### Notes:
* not sure if it's better to have a database table for each ticker symbol but that would mean that the database will need to update every 24 hours (or at a interval of my choosing). Database will then get very large...
* I thought it would be better to just save the ticker symbol (since those are unique) as assets are 'watched' or 'bought' (hence the ticker columns in the Asset and WatchListItem tables). The relevant data of the assets could then be dynamically updated only when needed through request to the 3rd party API. *Will need clarification.*
* It may be possible to combine WL item and Asset into one table. *Will need clarification*


## Users
| column name   | datatype      | details |
| ------------- |:-------------:| -------:|
| id            | integer       | not null, primary key   |
| username      | string        | not null, indexed, unique   |
| email         | string        | not null, indexed, unique   |
| password_digest| string       | not null |
| session_token | string        | not null, indexed, unique |
| created_at    | datetime      | not null |
| updated_at    | date          | not null |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Watchlists
| column name   | datatype      | details |
| ------------- |:-------------:| -------:|
| id            | integer       | not null, primary key   |
| user_id       | integer       | not null, foreign key   |
| name          | string        | not null |
| created_at    | datetime      | not null |
| updated_at    | date          | not null |

* user_id references users (as the owner of the watch list)
* index on user_id

## WatchlistItem
| column name   | datatype      | details |
| ------------- |:-------------:| -------:|
| id            | integer       | not null, primary key   |
| list_id       | integer       | not null, foreign key   |
| ticker        | string        | not null, indexed, unique  |
| created_at    | datetime      | not null |
| updated_at    | date          | not null |

* list_id references WatchList
* index on list_id
* index on ticker, unique: true

## Asset
| column name   | datatype      | details |
| ------------- |:-------------:| -------:|
| id            | integer       | not null, primary key   |
| user_id       | integer       | not null, foreign key   |
| ticker        | string        | not null, indexed, unique  |
| created_at    | datetime      | not null |
| updated_at    | date          | not null |

* user_id references users (as the owner of the asset)
* index on used_id
* index on ticker, unique: true

#### Notes:
* not sure if it's better to have a database table for each ticker symbol but that would mean that the database will need to update every 24 hours (or at a interval of my choosing).
* I thought it would be better to just save the ticker symbol (since those are unique) as assets are 'watched' or 'bought' (hence the ticker columns in the Asset and WatchListItem tables). The relevant data of the assets could then be dynamically updated only when needed through request to the 3rd party API. Will need clarification.



