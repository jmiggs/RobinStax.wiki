Welcome to the RobinStax wiki!
Here is the working schema for RobinStax:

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
* 



