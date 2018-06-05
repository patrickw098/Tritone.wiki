# Wireframes
## Functional Component Hierarchy
* `Root`
   * `App`
        * `NavBar`
        * `LeftSideBar`
        * `RightSideBar`
        * MainContent 
        * `Footer`
## Home Page (`/`)
* `NavBar` 
     * Logo
     * Credentials
     * Login Button (Redirect to `login`)
* MainContent
     * `CreateUserContainer`
          * Route `/signup`
     * `SessionFormContainer`
          * Route `/login`
     * `LoginForm`
     * Register Button (Redirect to `signup`)

![](https://s33.postimg.cc/x992lpz9r/Home_Page.png)
![](https://s33.postimg.cc/cdms9zxsf/Login_Page.png)

## Friends View `/channels/:userId/...`
* `NavBar`
* `LeftSideBar`
     * `ServerListContainer`
     * `ServerList`
     * To `Friends` Button
     * Select `Server` Buttons
     * Create `Server` Button
     * `Friends` List
          * `FriendsListContainer`
          * `FriendsList`
* MainContent
     * `Friends` and Mutual Servers
          * `DetailedFriendsListContainer`
          * `DetailedFriendsList`
* `Footer` 
    * `User` Info
    * Logout Button

![](https://s33.postimg.cc/mnp79lqcf/Friends_View.png)

# Channels View  `/channels/:serverId/...`
* `NavBar`
* `LeftSideBar`
    * `ServerListContainer`
    * `ServerList`
    * To `Friends` Button
    * Select `Server` Buttons
    * Create `Server` Button
    * `Server` Name
    * `Server` Options Dropdown
    * `Channels`
          * `ChannelsListContainer`
          * `ChannelsList`
* MainContent
     * `Channels` Messages
          * `ChannelMessagesContainer`
          * Route `.../:channelId`
          * `ChannelMessages`
          * Route `.../:channelId`
     * Send Messages/Gifs Input
          * `MessageInputContainer`
          * `MessageInput`
* `RightSideBar`
    * `Channel` Members
         * `MemberListContainer`
         * `MemberList`
* `Footer`
    * `User` Info
    * Logout Button

![](https://s33.postimg.cc/727vpo99b/Channels_View.png)

