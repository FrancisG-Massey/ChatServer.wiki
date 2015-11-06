Each section of the API returns data in JSON form. Where data is required to be POSTed to the server, it must be in a JSON format.
If the 'user string' is set to 'null', it is assumed that guest access is required.
The API is divided into several main sections, listed below.

==Channel Requests==
These requests relate directly to channel management. They include listing channel details, joining/leaving channels, alerting channel ranks and bans, and altering channel settings. The first parameter on all channel requests MUST be the channel ID (eg /channel/1/).
{|
|-
! URL
! Description
|-
| /channel/{id}/
| Returns basic details about the channel such as the channel name, description, owner, etc
|-
| /channel/{id}/users/
| Returns a list of people currently in the channel. The total number of users is returned, as well as the username and ID of each user
|-
| /channel/{id}/members/
| Returns a list of people who are members of the channel. The total number of members is included, and for each member, a username, userID, and group is included.
|-
| /channel/{id}/members/add/
| Allows members with the appropriate permissions to add new users to the member list. Requires a JSONObject with the user's 'session' string and either the userID ('userID') of the user they want to add or the username ('username'). 
|-
| /channel/{id}/members/update/
| Allows members with the appropriate permissions to modify a user on the member list. Only users currently on this list with a group lower than the user's own group may be altered. Requires a JSONObject with the user's 'session' string, the userID ('userID') of the user they want to modify, and the 'group' they wish to change to. 
|-
| /channel/{id}/members/remove/
| Allows members with the appropriate permissions to remove users from the member list. Requires a JSONObject with the user's 'session' string and the userID ('userID') of the user they want to remove from the list. 
|-
|}