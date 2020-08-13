# Frontend Routes
Our components are organized as follows:
* `Root`
   * `App`
      * `NavBar`
      * (main component goes here)
      * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
   * `Splash`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/users/:userId`
   * `ProfileComponent`
* `/channels/new`
   * `ChannelForm`
* `/channels/:channelId`
   * `ChannelShow`
* `/messages/new`
   * `MessageForm`
* `/messages/:messageId`
   * `MessageShow`
* `/messages/:messageId/edit`
   * `MessageForm`