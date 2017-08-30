# Scoreboard
URL:

`/get-score-board`

Format:

`JSON`

Parameters:

* `identifier` - unique id
* `team_name` - team name
* `driver_name` - current driver name
* `gap` - time to team ahead in seconds
* `last_lap` - last lap time in seconds
* `best_lap` - best lap time
* `average_lap_time` - average lap time in seconds
* `average_lap_time_30_min` - average lap time for last 30 min in seconds ???

# Team list
URL:

`/get-team-list`

Format:

`JSON`

Parameters:

* `identifier` - unique id
* `team_name` - team name
* `driver_name` - current driver name

# Team laps
URL:

`/get-team-laps?laps_count=10`
laps_count=10 - count of the last laps

Format:

`JSON`

Parameters:

* `identifier` - unique id
* `team_name` - team name
* `driver_name` - current driver name
* `lap_time` - lap time in seconds

# Grid last lap
Get last lap time of each team

URL:

`/get-grid-last-lap`

Format:

`JSON`

Parameters:

* `identifier` - unique id
* `team_name` - team name
* `driver_name` - current driver name
* `lap_time` - lap time in seconds

# Grid best laps
Get best lap time of each team

URL:

`/get-grid-best-laps`

Format:

`JSON`

Parameters:

* `identifier` - unique id
* `team_name` - team name
* `driver_name` - driver name who set the time
* `lap_time` - lap time in seconds
* `race_time` - when the best time was set