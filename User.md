A section of the module dedicated to user-related objects, like **SteamUser** and **SteamGroup**.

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
***Type: <font color="#458">list</font> of <font color="#458">SteamUserBadge</font>***

A list of badges the user achieved, represented as `SteamUserBadge` objects.

#### `country_code` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">str</font>***

A ISO 3166 country code representing the user's selected country.

#### `currently_playing` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">SteamApp</font>***

The game this user is currently playing, if applicable, represented as a `SteamApp` object. Returns *None* if the user isn't in-game.

#### `friends` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">list</font> of <font color="#458">SteamUser</font>***

A Pythonic list of the user's friends, represented as individual `SteamUser` objects. If [pre-caching](Caching#pre-caching) is enabled, we pre-cache the user summaries (names, real names, avatars, etc.).

#### `games` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">list</font> of <font color="#458">SteamApp</font>***

This user's collection of games, represented as a list of `SteamApp` objects.

#### `group` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">SteamGroup</font>***

This user's primary group, represented as a `SteamGroup` object.

#### `is_community_banned` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">bool</font>***

A boolean value indicating whether the user is banned from Steam Community.

#### `is_vac_banned` <sup>[lazy](Lazy Properties) • [cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">bool</font>***

A boolean value indicating whether the user is [VAC](http://en.wikipedia.org/wiki/Valve_Anti-Cheat)-banned.

#### `steamid`
***Type: <font color="#458">int</font>***

The 64-bit Steam ID associated with this object.

#### `name` <sup>[lazy](Lazy Properties) • [permanently cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">str</font>***

The user's public name, also known as "personaname" in API documentation. Lazily-retrieved along with other `summary` properties from the web API, unless this user was obtained through another user's `friends` property.

#### `real_name` <sup>[lazy](Lazy Properties) • [permanently cached](/smiley/steamapi/wiki/Caching)</sup>
***Type: <font color="#458">str</font>***

The user's publicly-displayed Real Name, if applicable.