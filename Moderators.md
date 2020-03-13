Currently, to create a new moderator you must insert one into the SQL database mods table
```INSERT INTO mods (fk_name) VALUES ("Verniy");``` Of course this requires the user to already exist in the users table.

This will allow a link to show up in the users sign in page to go to ```/mod``` where they are given the moderator dashboard.

## Mod Tools
Mods are given access to individual deletes, deletes by name, shadow realm bans and hard bans.

### Individual Deletes
These delete a given banner of the moderator's choosing

### Deletes by Name
As it suggests, delete all removes all from that user's name.

### Hard Ban
Given that most people know how to switch IPs, delete cookies and modify local storage the existence of this feature is just a legacy idea that won't do much good against anything other than automated bots. It's effects log out the user on the next request, prevent him from sending more messages, removes his banners from the rotation and prevents him from logging in.

### Shadow Realm(AKA Shadow Banning)
If the .env option ```ALLOW_BANNED_USER_POOL``` is set to true, then when an abuser is given a softban they are put into a separate group with other banned users. In /all they may see other banned poster's banners, but normal users can not. If this flag is disabled then soft-banned users will be isolated from one another.
In addition to this, when a user is banned and creates a new account he will still be able to see any banners under his IP address. This is done as a way to hopefully further confuse the abuser who will never be able to tell weather his spam is coming through without doing an IP change. In effect, the shadow ban makes the abuser have to work harder to verify that he's having an impact.

## Things it doesn't have
### IP Bans
If you wish to ban subnet or do an IP ban then you should set up NGINX and do it in the conf.d/default file.
```
deny 1.2.3.4;
deny 91.212.45.0/24;
deny 91.212.65.0/24;
```