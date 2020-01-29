I the **administrator** want to download the application and start it as a service (microservice, spring boot) on my server, without any additional configuration (security is embedded). The database is preconfigured and for every update it handles the patches (flyway).

I the **administrator** want to login as first admin user, type in my email address and then remove the setup mode automatically. The email should make sure that I can recover my password (new password token send by email).
...

Next I want to insert all preacher names, territories and the last entries so far.
...

For some users I want to give special permission to change entries (ROLE_ ... spring security, entity role). When I do this, I insert an email address for them and they will be notified per email. They receive a token for typing in their password. Then they land on the dashboard.

I the **user** want to see which territory is assigned to me. One link opens a JPEG image, another the Google Map. The Google Map can be saved as a favorite on my phone. When a territory is not anymore assigned to me, I receive a notification per email and on the dashboard is a note too.

