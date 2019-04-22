# The Scoreboard
The Strawberry Pack uses The Scoreboard for information storage.

Here is a list of all scoreboards used by The Strawberry Pack

## Strawberry Pack Variables (`sp_var`)
Used for storing values such as settings and other non-player specific data

Fake Player Name | What is It | Purpose
--- | --- | ---
destructiveProjectiles | Strawberry Pack Gamerule | Whether or not Projectiles can break glass panes and pots
playerCount | The Number of Players Online | Used to determine if the sleep notification should be shown or not
seed | World Seed | Will be used for a special feature later
navInfo | Strawberry Pack Gamerule | Whether or not Coordinates should be shown when holding a compass or map 

## Player Specific Scoreboards
Some values recorded in scoreboards are specific to certain players and need their own scoreboard objectives. These are:

Objective | Purpose
--- | ---
sp_x | Player's X Coordinate
sp_y | Player's Y Coordinate
sp_z | Player's Z Coordinate
sp_WarpX | Player's Saved X Coordinate for Warp System
sp_WarpY | Player's Saved Y Coordinate for Warp System
sp_WarpZ | Player's Saved Z Coordinate for Warp System
sp_warp | Trigger for Warp System