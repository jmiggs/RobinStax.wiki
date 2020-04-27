# Backend Routes

### HTML
* `Get /` `StaticPagesController#root`

### API Endpoints for  the Database

##### `users`
* `GET /api/user/:userid` - returns user info, including owned assets and lists
* `POST /api/users` - signup

##### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

##### `assets`
* `GET /api/asset/:id` - returns asset
* `POST /api/assets` - for 'buying' an asset first time
* `PATCH /api/assets/:id` - for buying/selling asset
* `DELETE /api/assets/:id` - expunge asset (sell all)

##### `watchlists`
* `GET /api/lists/:id` - returns list
* `POST /api/lists` - create list
* `PATCH /api/lists/:id` - adding/removing assets to list
* `DELETE /api/lists/:id` - delete list

#### 'data'
* `GET /iex/data/:ticker_sym` - fetch asset information using ticker, using IEX 3rd party API




