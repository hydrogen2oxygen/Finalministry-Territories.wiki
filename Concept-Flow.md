# Admin
I the **administrator** want to download the application and start it as a service (microservice, spring boot) on my server, without any additional configuration (security is embedded). The database is preconfigured and for every update it handles the patches (flyway).

I the **administrator** want to login as first admin user, type in my email address and then remove the setup mode automatically. The email should make sure that I can recover my password (new password token send by email).
...

Next I want to insert all preacher names, territories and the last entries so far.
...

For some users I want to give special permission to change entries (ROLE_ ... spring security, entity role). When I do this, I insert an email address for them and they will be notified per email. They receive a token for typing in their password. Then they land on the dashboard.

Additionally I can design new maps, with special polygons for the outer limits of the entire territory, and export them as KML for Google Maps. This overview of the maps is then displayed for the selection and distribution.

# User
I the **user** want to see which territory is assigned to me. One link opens a JPEG image, another the Google Map. The Google Map can be saved as a favorite on my phone. When a territory is not anymore assigned to me, I receive a notification per email and on the dashboard is a note too.
...

If I need a territory I can request one. On the overview map I can see which one is free and which one maybe will be free in a near future (colors of polygons, from red to green). When a request is seen and accepted, the territory is reserved for me and I can see this in the dashboard.
...

I can give my territory back after a certain time. Therefore I don't need the assistance of the manager. I can do this simply on the dashboard with one click.
...

I can see my own stats on my dashboard, which territory was registered by me and when.
...

I can logout from the site and my session does not exist anymore. No action is possible with my old token.

# Ministry Servant Roles
Some of the territories will be assigned to the groups where specific servants has the role as an admin (just for the territories assigned, with limited rights). They can assign territories to their own group members. But they cannot remove a territory. This is still the responsibility of the admin of all territories of an congregation.

# Overseer role
The overseer is able to print or generate the pdf with stats and details.
