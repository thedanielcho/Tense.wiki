Tense is a clone of Slack, which allows users to communicate to groups of people through channels or in small groups through direct messages. I plan to include a feature to make the app a bit more 'tense' by having all messages update live while they are being typed instead of only after being sent.

### 1. Host on Heroku (.5 days)

### 2. Account creation and authentication (2 days)

* Sign in, sign out, sign up
  * Sign up requires email, password, and display name.
    * Trying to sign up with an email already in the database will redirect the user back to the sign up page with an error message
    * Trying to sign up with a password with a length less than 6 will redirect the user back to the sign up page
  * After signing up, users are automatically logged in until they log out
  * Sign in attempts with invalid credentials will redirect the user back to the log in screen with an error message flash
* Can't access main app without signing in
  * Will prompt users to sign in/create an account on home page
* Demo account exists for trial purposes


### 3. Channel creation and usage (2 days)
* Users can create channels
  * Users need a channel name, and a status of public or private, and optionally a description
  * Creator of channel becomes the admin of the channel
* Admins can delete the channel or rename it, and also they can appoint another user as an/the admin
* Members of the channel can invite other users to join
* Users can belong to multiple channels
  * Sidebar with list of channels the user is in
* Description in toggleable navbar to right

### 4. Live chatting (2 days)
* Send and receive messages in channels
* The chat history and sent messages appear without having to refresh for all users, not just sender
* Can see the chat history by scrolling up
* Can edit or delete old messages
* Should display name, profile picture and timestamp along with each message

### 5. Direct messaging (2 days)
* Search for other users and message them directly one on one or in a small group
* Only people in the DM/group chat will see these messages
* Adding people will create a new group chat with everyone from previous DM/group chat and the added people
* Sidebar shows all the direct messages/group chats the user is in 

### 6. Search bar (1 day)
* Top search bar to search through channels and users, and messages in either channels or DMs

### 7. Production README (0.5 days)

## BONUS

### 8. Live typing
* Have each message/post be updated live as the user is typing it rather than after sending/finishing it to make things more tense
* Messages will be ordered by creation date, and if more people start a message before you are done, their messages will come after yours
* If your message is empty after finishing it, it will be deleted and removed

### 9. Threads
* Add the ability to reply to specific messages and create threads
* Threads will be displayed in the right sidebar

### 10. Update information
* Add the ability for the user to update their display name, email, password, or avatar images.
* Add the ability for a user to update channel information, including name, description