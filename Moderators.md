Currently, to create a new moderator you must insert one into the SQL database mods table
```INSERT INTO mods (fk_name) VALUES ("Verniy");``` Of course this requires the user to already exist in the users table.

This will allow a link to show up in the users sign in page to go to ```/mod```.<br/>
In ```/mod``` moderators are given the ability to delete individual and all by this username, but also softban and hardban users. In both cases, banned users will not show up in the banner rotation or the master list. A softban does not let the user know he's been banned as it puts abusers into a separate pool of users who can only interact with themselves, but the hardban will display a message on login and remove him from his current session.