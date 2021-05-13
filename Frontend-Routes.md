## Organization for Frontend Components
* Root
  * App
    * `LeftSidebar`
      * `ChannelList`
      * `DirectMessageList`
    * [Main Component]
      * `RightSidebar`
        * `Description`
        * `MemberList`

## If not logged in:
* `/`
  * `SplashContent`
    * `LoginHeader`
    * `JoinPrompt`
* `/login`
  * `SessionForm`
* `/signup`
    * `SessionForm`

## If logged in:
* `/`
  * `LeftSideBar`
    * `ChannelList`   
      * `ChannelListItem`
    * `DirectMessageList`
      * `DirectMessageListItem`
  * `Header`
* `/channel/:channelId`
  * `Channel`
    * `MessagesList`
      * `MessageItem`
* `/channel/:channelId/RightSidebar`
  * `RightSidebar`
* `/channel/:channelId/RightSidebar/about`
  * `Description`
* `/channel/:channelId/RightSidebar/members`
  * `MemberList`
* `/directmessages/:directMessageId`
  * `DirectMessage`
    * `MessagesList`
      * `MessageItem`
* `/ (exact)`
  * Redirects to current user's first channel (channel at the top of the list)

## Modals:
* Creating new channels
* Inviting people to channel
* User show page