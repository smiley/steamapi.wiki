A section of the module dedicated to user-related objects, like **[SteamUser](User#steamuser)**, **[SteamGroup](User#steamgroup)** and **[SteamUserBadge](User#steamuserbadge)**.

## SteamUser
### Methods
#### `SteamUser(self, userid=None, userurl=None)`
Initialise a new SteamUser object, associated with a user by their 64-bit Steam **userid** or their **userurl** ending (steamcommunity.com/id/`userurl`). Either of the two needs to be specified, but not both. If a URL ending is specifying, it will be resolved immediately.

### Properties
#### `avatar` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">str</font>***

A URL to the user's 32px-sized profile avatar.

#### `avatar_full` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">str</font>***

A URL to the user's full-sized (184px right now) profile avatar.

#### `avatar_medium` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">str</font>***

A URL to the user's medium-sized (64px) profile avatar.

#### `badges` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">list</font> of <font color="#458">[SteamUserBadge](User#steamuserbadge)</font>***

A list of badges the user achieved, represented as [`SteamUserBadge`](User#steamuserbadge) objects.

#### `country_code` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">str</font>***

A ISO 3166 country code representing the user's selected country.

#### `currently_playing` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">[SteamApp](App#steamapp)</font>***

The game this user is currently playing, if applicable, represented as a [`SteamApp`](App#steamapp) object. Returns *None* if the user isn't in-game.

#### `friends` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">list</font> of <font color="#458">[SteamUser](User#steamuser)</font>***

A Pythonic list of the user's friends, represented as individual [`SteamUser`](User#steamuser) objects. If [pre-caching](Caching#pre-caching) is enabled, we pre-cache the user summaries (names, real names, avatars, etc.).

#### `games` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">list</font> of <font color="#458">[SteamApp](App#steamapp)</font>***

This user's collection of games, represented as a list of [`SteamApp`](App#steamapp) objects.

#### `group` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">SteamGroup</font>***

This user's primary group, represented as a `SteamGroup` object.

#### `is_community_banned` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">bool</font>***

A boolean value indicating whether the user is banned from Steam Community.

#### `is_vac_banned` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">bool</font>***

A boolean value indicating whether the user is [VAC](http://en.wikipedia.org/wiki/Valve_Anti-Cheat)-banned.

#### `last_logoff` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">datetime</font>***

The last time this user logged off, represented as a datetime object.

#### `level` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">int</font>***

The user's current "level", decided by how many experience points (`xp`) he's racked up so far from `badges`.

#### `name` <sup>[lazy](Lazy Properties) • [permanently cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">str</font>***

The user's public name, also known as "personaname" in API documentation. Lazily-retrieved along with other `summary` properties from the web API, unless this user was obtained through another user's `friends` property.

#### `privacy` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">int</font> from enum <font color="#458">[Consts.CommunityVisibilityState](Consts#communityvisibilitystate)</font>***

The user profile's current visibility setting. Returned as a value from an API-based enum [CommunityVisibilityState](Consts#communityvisibilitystate).

#### `profile_url` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">str</font>***

The user profile's URL.

#### `real_name` <sup>[lazy](Lazy Properties) • [permanently cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">str</font>***

The user's publicly-displayed Real Name, if applicable.

#### `recently_played` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">list</font> of <font color="#458">[SteamApp](App#steamapp)</font>***

A list of games the user played in the past two weeks.

#### `state` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">int</font> from enum <font color="#458">[Consts.OnlineState](Consts#OnlineState)</font>***

This user's current presence state. Returned as a value from an API-based enum [Consts.OnlineState](Consts#onlinestate).

#### `steamid`
***Type: <font color="#458">int</font>***

The 64-bit Steam ID associated with this object.

#### `time_created` <sup>[lazy](Lazy Properties) • [permanently cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">datetime</font>***

When this user was registered.

#### `xp` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">int</font>***

The user's current experience count.

## SteamUserBadge
An object used to represent badges unlocked by a user. Usually obtained from [`SteamUser.badges`](User#badges-lazy--cached). This object is **fully-initialised** and does not have any lazy properties.

### Methods
#### `SteamUserBadge(self, badge_id, level, completion_time, xp, scarcity, appid=None)`
Initialise a new SteamUserBadge object, identified by its `badge_id`, current `level`, the time (Unix timestamp or `datetime.datetime` object) at which it was unlocked (`completion_time`), its e`xp`erience value and `scarcity` (how many users unlocked this badge). If it's a game badge, it can be linked to game by its `appid`. At this time

### Properties
#### `appid`
***Type: <font color="#458">int</font> or <font color="#458">NoneType</font>***

The Steam app ID linked to this badge, if it's a game badge. None otherwise.

#### `badge_id`
***Type: <font color="#458">int</font>***

The badge's ID. **Not** the unique instance ID, but an ID to identify the badge itself. At this time, badge IDs are not known **but** the following was observed:

Badge ID 1 is used for the "Years of Service" badge, but also for all game badges. *However,* game badges contain an `appid` while the rest (and "Years of Service") do not. If you browse user badges are browsed on <steamcommunity.com>, you can see the badge ID in the URL is either the `appid` if the badge is linked to a game, or the `badge_id` if it has no associated `appid`.

#### `completion_time`
***Type: <font color="#458">datetime.datetime</font>***

When this badge was unlocked.

#### `id`
***Type: <font color="#458">int</font>***

Usually `appid`, unless this badge has no associated `appid`, in which case it will be `badge_id`.

#### `level`
***Type: <font color="#458">int</font>***

This badge's current level. Usually ranges from 1 through 5, except for *Foil badges* which have only one level. At this time, there's no way to tell a foil badge and a regular badge apart.

#### `scarcity`
***Type: <font color="#458">int</font>***

How rare this badge is. Expressed as an amount of how many people have unlocked it.

#### `xp`
***Type: <font color="#458">int</font>***

The amount of experience this badge adds to the user's total experience count.