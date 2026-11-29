In addition to list below make sure to check [list of closed issues and pull requests labeled as `wontfix`](https://github.com/runelite/runelite/issues?utf8=%E2%9C%93&q=label%3Awontfix) and [Jagex's current guidelines for third-party clients](https://secure.runescape.com/m=news/third-party-client-guidelines?oldschool=1).

Jagex has requested removal of certain features, and current discussion of feature requests on Discord and GitHub concluded that RuneLite's stance on these features are as follows:

#### Removed in the past
* AoE Plugin: Removed at Jagex's request (see [1.2.13 blog](https://runelite.net/blog/show/2018-01-25-1.2.13-Release))
* In-game Zulrah Helper: Removed at Jagex's request (see [1.2.13 blog](https://runelite.net/blog/show/2018-01-25-1.2.13-Release), relevant discussion in [#1386](https://github.com/runelite/runelite/issues/1386))
* Volcanic Mine Helper: Removed at Jagex's request (see [1.2.13 blog](https://runelite.net/blog/show/2018-01-25-1.2.13-Release))
* Demonic Gorilla plugin: [removed at Jagex's request](https://secure.runescape.com/m=news/a-message-about-unofficial-clients?oldschool=1)
* Barbarian Assault Plugin: Left-click calling removed (see [#859](https://github.com/runelite/runelite/pull/859))
* Fight Cave (Jad) Plugin: Plugin trivialises the fight against Jad (see [#6724](https://github.com/runelite/runelite/pull/6724))
* Cerberus plugin: [see Jagex statement](https://secure.runescape.com/m=news/third-party-client-guidelines?oldschool=1)
* Plugins that remove the inventory pane background or make it click-through. This was abused to trivialize click-intensive skilling methods. (see [plugin-hub/commit/b2eeb03](https://github.com/runelite/plugin-hub/commit/b2eeb03ac46f090d9ebcf105239a5004039b12d2))
* Plugins that manipulate the client's window, including, but not limited to, minimizing or changing which window is currently focused: Removed at Jagex's request (see [plugin-hub/commit/1de785b](https://github.com/runelite/plugin-hub/commit/1de785b5c51373f4e769354f540fee16efd7377c))
* Plugins that predict trap activations in Hallowed Sepulchre: Removed at Jagex's request (see [plugin-hub/commit/baca903](https://github.com/runelite/plugin-hub/commit/baca903c944b7f93b08829dafd5cc53ef6291950))

#### Not currently being considered
* RuneLite XP Drops: The vanilla client already has XP drops that can be repositioned/recolored (see [#1102](https://github.com/runelite/runelite/issues/1102))
* Spellbook resizing: Forbidden by the updated guidelines in the [2024-04-17 blog post](https://secure.runescape.com/m=news/a=13/undead-pirates-tweaks-varlamore-cas--more?oldschool=1): `Resizing components of the Spellbook interface is still prohibited.`
* Highlighting "Offline" Friends (and generic player highlighting): Not included to respect players with their messaging mode set to Private and to avoid harassing players (see [#951](https://github.com/runelite/runelite/pull/951))
* Mouse Keys: You may only use your operating system's official default mouse keys program. (see [Jagex Statement](https://services.runescape.com/m=news/mouse-keys---changes--clarification?oldschool=1))
* Dynamic Puro-Puro Spawns:  Not supported by other 3rd party clients. Removed because this could be too powerful (see [#2371](https://github.com/runelite/runelite/issues/2371))
* Opponent freeze timers: [see Jagex statement](https://secure.runescape.com/m=news/third-party-client-guidelines?oldschool=1) `Indicates how long an opponent is frozen for`
* Mobile Client: [Source](https://twitter.com/RuneLiteClient/status/1057301530569777154)
* PK/Skull warnings
* Things that can be abused for "AFK" agility training (see [#6979](https://github.com/runelite/runelite/issues/6979))
* Level-based PvP player indicators (eg. highlighting players who can be attacked, or are within X levels range)
* Any new high-end PvM boss plugins
* Hiscores for PBs and other information not on the hiscores: Same as the GE Tracker, the data could easily be spoofed, rendering it useless. 
* Presets for Camera yaw/pitch/position
* Auto-rejoin for parties: Would put undue strain on the party servers.
* Touchscreen/Controller plugins: Any plugin-hub implementations of this would likely trigger Jagex's macro detection, and thus won't be accepted.  
* ID based plugins: Plugins that use player provided IDs for the entirety of their functionality can cause moderation issues and outcomes that break Jagex's plugin rules. Due to this fact we will not be accepting any new ID based plugins. Plugins that use a specific set of IDs but do not allow user input will still be accepted. (e.g. plugins like Vardorvis Projectiles which only allows you to change a specific projectile to a set list of projectiles.)  
* Twitch/BTTV/FFZ/7TV emote plugins: Distributing the emotes for these plugins would likely require skirting over the legal agreements of these services, and thus won't be accepted.
* Plugins which expose player information over HTTP.
* Plugins which are of an adult or overtly sexual nature.
* Plugins that simulate content for any purpose. (e.g. Jagex previously requested Quest Helper's Leviathan simulation be removed.)
* Plugins which "crowdsource" data about other players, such as player locations, gear, names, etc.
* Plugins which programmatically insert text into the user's chatbox input for any reason (pasting messages, shorthand expansion, etc.). This is considered to be autotyping. The only way text can get into the chatbox is if the user is pressing keys themselves.
* Plugins which programmatically modify an outgoing chat message after user sends it (same as above).
* "Credential manager" plugins which directly store account credentials on behalf of the user (e.g. to disk, to profile) rather than through a vetted cryptographic store (e.g. Bitwarden). This constitutes an account security risk we are not willing to accept, and plugins that directly use cryptography to store credentials would require a more intensive review which we are unwilling to perform.
* Plugins that manipulate the core RuneLite UI such as:
    * Overlays or info boxes
    * Overlay/Interface anchors
    * Swing components such as the root Frame or sidebar
* Plugins which modify other plugin's configs
* Plugins that significantly alter in-game content or assets. This undermines Jagex's presentation of the game and can cause moderation issues and outcomes that break Jagex's plugin rules.
* Plugins that solely introduce standalone content or user experiences that don't meaningfully relate to or integrate with in-game activities. Plugins of this nature are out-of-scope for the hub and unnecessarily consume reviewer cycles.

#### Menu Entry Swapping
* `Conditional menu entry removing`: This can be overpowered in some cases (hiding attack options on NPCs/players based on some conditions, like it being friend or it being specific type of NPC).
  * Note, as of [Jagex's latest Third Party Client Guidelines](https://secure.runescape.com/m=news/third-party-client-guidelines?oldschool=1), we are now able to offer left-click and shift-click swaps for NPCs. See [our associated release post for info](https://runelite.net/blog/show/2022-06-17-1.8.24-Release)

#### Forbidden language features

Alternative JVM languages such as Kotlin and Scala are not allowed. All plugins **MUST** be written in Java. We do not wish to burden plugin hub reviewers with additional languages, and our build / CI tooling only works with Java.

For security, stability and reviewability reasons, hub plugins are forbidden from using the following language features, functions or patterns:

* [Java reflection](https://www.oracle.com/technical-resources/articles/java/javareflection.html)
* [JNI](https://en.wikipedia.org/wiki/Java_Native_Interface) and JNA
* Execution of external programs (e.g. subprocesses) via any means
* Downloading or otherwise vendoring external source code at runtime

* **Forbidden Java functions & classes:**
  * `Desktop.open` or `LinkBrowser.open`
  * `Desktop.browse`
      * However, `LinkBrowser.browse` is allowed
  * `Thread.interrupt` or `Thread.sleep`
  * `Client.menuAction`
    * Except for the 1 exception mentioned below
  * Use of `java.io` file APIs
      * Instead, use [`net.runelite.client.util.Filepath`](https://static.runelite.net/runelite-client/apidocs/net/runelite/client/util/Filepath.html)
  * Use of `java.lang.Runtime` or `java.lang.management`
  * Use of `java.awt.KeyboardFocusManager` or `java.awt.Robot`
  * Use of any network client other than `OkHttp` (i.e. `HttpURLConnection`, `java.net.http.HttpClient`)

* **Forbidden patterns:**
  * Creating your own instance of `Gson`
      * Instead, inject the client's instance and, if needed, use `.newBuilder()` to customize it
  * Creating your own instance of `OkHttp`
      * Instead, inject the client's instance
  * Using `net.runelite` as your package
  * Submitting code that is minified or obfuscated in any way

Violating the above requirements will prevent us from being able to fully review the source code and therefore the behavior of your plugin.

This list is not necessarily exhaustive. **As a rule of thumb, if we cannot review every single line of source code that your plugin will execute, we will not accept it.**

Also note that some older plugins are grandfathered into these rules. Just because an existing plugin does something in a certain way does not guarantee it is allowed.

#### Sensitive APIs
These may cause your plugin to need some additional review whenever you add / modify code related them but are allowed.

* Network IO
* `Client.menuAction`
    * There is currently only 1 acceptable use case for this function - fetching collection log data: `client.menuAction(-1, InterfaceID.Collection.SEARCH_TOGGLE, MenuAction.CC_OP, 1, -1, "Search", null)`
* `Client.runScript`
  * Any scripts that send server actions will throw an error by default

#### Restricted APIs
We recommend you don't use these APIs at all and the use of them will require your plugin to be manually reviewed.

* `Client.hopToWorld`
* `Filepath.Unchecked`
* `ScriptEventBuilder.setCanSendPackets`

#### Plugins which interface with paid external services

New plugins as of 10/14/2026 that have significant functionality locked behind paid external services are prohibited. This is enforced at our own discretion, with some exceptions for common services like Spotify, etc.
