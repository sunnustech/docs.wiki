# General

- Improve failed password response
- Recover (not reset) password via email
- Error pages
  - Expo/local errors
  - Firebase errors
- Splash screen (1s on first launch)
- __firebase:__ Get user info on log in, and save it to cache
- Emergency button (send team name + location to admin, optional call button)
- Database snapshot tool

# SOAR

- Timer
  - __firebase:__ send timestamp
  - __react:__ add a context for local time-keeping
  - __firebase:__ if react context somehow has no time, pull start time from firebase and calculate time difference with SGP time from internet.
- QR event handlers
  - __firebase:__ send timestamp with event type (one of "start", "pause", "resume", or "stop")
  - __react:__ update local context
- QR code generator (unique to team, for Facilitators to scan and give points)

# TSS

- Schedule screen
  - __firebase:__ append user-specific events
  - __firebase:__ live-update event day resuls
- Knockout table screen
  - __css:__ display the tree itself
  - __css:__ animate celebration and progression

# Stage

- Scoreboard screen
- Voting screen

# Admin console

OCOMM's control panel

- Broadcast notifications
- __SOAR:__ give points to team
- __TSS:__ add/edit match results
- Admin User's Guide
