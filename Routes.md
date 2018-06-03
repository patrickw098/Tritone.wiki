## Frontend Routes

* `/` - root page, renders even if logged in, has a button to go to the app.
* `/login` - login page 
* `/register` - new user page
* `/app` - loading page
* `/channels/:serverId/:channelId` - Chat server with server selection, channel selection, and the applicable messages contained in the channel
* `/channels/:userId` - user show page with friends list

## Api Endpoints

### Users
* `GET /api/users` - returns search information for the user
* `GET /api/user/:userId` - returns friends/servers for the user
* `POST /api/users` - creates a new user

### Servers
* `GET /api/servers` - gets all the servers for a user (maybe don't need to include)
* `GET /api/server/:serverId` - gets all the channels/users for a server
* `POST /api/servers` - creates a new server
* `DELETE /api/server/:serverId` - deletes specific channel

### Channels
* `GET /api/channel/:channelId` - gets all the messages for a channel
* `POST /api/channels` -creates a new channel
* `PATCH /api/channel/:channelId` - edits channel name
* `DELETE /api/channel/:channelId` - deletes specific channel

### Messages 
* `POST /api/messages` - creates a new message
* `PATCH /api/message/:messageId` - edits an existing message
* `DELETE /api/message/:messageId` - deletes a message

### Friendships
* `POST api/friendship/` - creates a new friendship
* `DELETE api/friendship/` - deletes a friendship

### Server Memembership
* `POST api/servermembership/` - joins a server
* `DELETE api/servermembership/` - leaves a server


## Sample `<HashRouter>`

* Switch:

     * Route: `/channels/` - navbar, sidebar, footer

     * Route: `/login`

     * Route: `/register`

     * Route: `/app`
     
     * Route: `/` - home page

     * Route: `/errors/` - errors 

* Switch

     * Route: exact `/channels/:serverId/:channelId`

     * Route: exact `/channels/:userId`





