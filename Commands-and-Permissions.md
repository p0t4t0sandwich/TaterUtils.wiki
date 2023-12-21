# Alert

`/alert <message>`

Sends an alert broadcast to all players on the server/network

# GameMode

`/gm <mode> [player]`

Changes a player's (or your own) gamemode

Acceptable values for `mode`: `survival`, `s`, `0`, `creative`, `c`, `1`, `adventure`, `a`, `2`, `spectator`, `sp`, `3`

Aliases: `gms`, `gmc`, `gma`, `gmsp`

Permissions: `taterutils.command.gamemode`, `taterutils.command.gamemode.others`, `taterutils.command.survival`, `taterutils.command.creative`, `taterutils.command.adventure`, `taterutils.command.spectator`

# GodMode

`/godmode [player]`

Changes a player's (or your own) godmode status

Aliases: `god`

Permissions: `taterutils.command.godmode`, `taterutils.command.godmode.others`

# Home

## Usage

`/home [name | del | set | list] [name]`

`/home` - teleports you to your default home (named `home`)

`/home [name]` - teleports you to the home with the name `name`

`/home set [name]`

`/home add [name]` - sets the location of the home with the name `name`

`/home del [name]`

`/home delete [name]`

`/home rm [name]`

`/home remove [name]` - deletes the home with the name `name`

`/home list` - lists your available homes

## `/sethome [name]`

Functionally identical to `/home set [name]`

Aliases: `addhome`, `createhome`

## `/delhome [name]`

Functionally identical to `/home del [name]`

Aliases: `deletehome`, `rmhome`, `removehome`

# Ping

`/ping [player]`

Gets the ping of a player

Permissions: `taterutils.command.ping`, `taterutils.command.ping.others`

# Send

`/send <player> <server>`

A proxy command to send a `player` to the specified `server`

# Spawn

`/spawn`

Teleports you to the configured spawn location

## `/setspawn`

Sets the server's spawn location

Aliases: `addspawn`, `createspawn`

## `/delspawn`

Remove the server's spawn location

Aliases: `deletespawn`, `rmspawn`, `removespawn`

# TPA

`/tpa <player>` - sends a teleport request to the player `player`

## `/tphere <player>`

Sends a request to teleport `player` to you

Aliases: `tpahere`

## `/tpaccept`

Accepts a pending teleport request

## `/tpdeny`

Denies a pending teleport request

# Warp

## Usage

`/warp [name | list]`

`/warp [name]` - warps you to the warp with the name `name`

`/warp list` - lists the available warps

## `/setwarp [name]`

Sets the location of a warp with the name `name`

Aliases: `addwarp`, `createwarp`

## `/delwarp [name]`

Deletes the warp with the name `name`

Aliases: `deletewarp`, `rmwarp`, `removewarp`
