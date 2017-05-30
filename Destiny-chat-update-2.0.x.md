# Destiny chat update 2.0.x

Some love for the chat ...

# Changes

* `/tag [<nick>[ <color>]]` `/untag` attach a colored indicator to specific nicks.
* `/stalk <nick>`,`/s <nick>` and `/mentions [<nick>]`, `/m [<nick>]` similar to BDGG
* store your settings in.the.cloud + some new settings to go with the features
* left / right layout for bigscreen
* whisper rework in chat
* combo gui update
* login/logout gui update
* everyone can multi-emote
* removed messages are no longer forced
* no more ban screens, ban info is now in profile
* various other bug fixes

# Emotes

* New emotes from BDGG `FeelsAmazingMan` `FeelsBadMan` `FeelsGoodMan` `OhMyDog` `Wowee` `haHAA` `POTATO` `NOBULLY` `ChibiDesti`

# BDGG

* The plugin will almost entirely break.
* I have discussed it with the devs extentively.
* I have implemented changes that make the transition less bad.


# For Devs

* Build is no longer done using grunt, instead we use webpack.
* All code has been migrated to es6.
* All dependencies (except for php) are pulled using npm.