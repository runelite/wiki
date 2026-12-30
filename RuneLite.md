# RuneLite Configuration

<img width="232" alt="" src="img/runelite/runelite_config.png">

## Window Settings

### Game size

Allows you to resize your client.

### Resize type

The way the game should open and close the sidebar.

### Lock window size

Don't allow window to resize.

### Contain in screen

Makes the client stay contained in the screen when attempted to move out of it. **'Always'** only works on Windows and if custom window chrome is enabled.

### Remember client position

Save the position and size of the client after exiting.

### Enable custom window chrome

Use RuneLite's custom title and borders.

### Window opacity

Set the window's opacity.

### Always on top

The client will stay visible in front of other windows.

### Exit warning

A confirmation box will prevent you from accidentally closing the client. Can be configured to only apply when logged in.

### Show display name in title

Show display name of last logged-in account in the title bar.

### Sidebar side

Choose which edge of the window to show the sidebar.

### Sidebar toggle key

The key that will toggle the sidebar. Accepts modifiers.

### Plugin panel toggle key

The key that will toggle the current or last opened plugin panel. Accepts modifiers.

## Notification Settings

### Enable tray icon
Enables icon in system tray. Disabling this may limit your ability to receive tray notifications.
Please restart your client after changing this setting.

### Enable tray notifications

Enables tray notifications.

### Request focus

Configures the window request type on notification.
* **Request:** Requests user attention. Brings window to the front (Windows); Bounces RuneLite dock icon (MacOS).
* **Taskbar:** Requests attention via the taskbar. (Windows only)
* **Force:** Forces window to the front.

### Notification sound

Determines what sound to use for system notifications triggered by RuneLite.

* **Native:** Use default system notification sound
* **Custom:** The custom notification sound can be placed in `%userprofile%\.runelite` on Windows or `~/.runelite/` on Linux/MacOS. The notification must be called `notification.wav` and be in .wav format.

For configuring individual custom notification sounds, see [Notification Customization](https://github.com/runelite/runelite/wiki/General-Features#notification-customization).

### Notification volume

Configures the volume of custom notifications (does not control native volume).

### Notification timeout

How long notification will be shown in milliseconds. A value of 0 will make it use the system configuration. (Linux only)

### Game message notifications

Adds a notification message to the chatbox.

### Flash

Flashes the game frame when a notification is triggered. Can be configured to flash or stay solid, and for either 2 seconds or until cancelled.

### Send notifications when focused

Toggles whether to send notification if you have the client focused.

### Notification flash color

Sets the color of the notification flashes.

## Overlay Settings

### Dynamic overlay font

Choose which font to use for in-game overlays such as player names, ground items, etc. Can be customized, see [Custom Cursor/Font/Sound/Login Screen](https://github.com/runelite/runelite/wiki/General-Features#custom-cursorfontsoundlogin-screen)

### Tooltip font

Choose which font is used for in-game tooltips such as food stats and NPC names. Can be customized, see [Custom Cursor/Font/Sound/Login Screen](https://github.com/runelite/runelite/wiki/General-Features#custom-cursorfontsoundlogin-screen)

### Interface font

Choose which font is used for in-game interface overlays such as opponent info, clue scrolls etc. Can be customized, see [Custom Cursor/Font/Sound/Login Screen](https://github.com/runelite/runelite/wiki/General-Features#custom-cursorfontsoundlogin-screen)

### Infobox font

Configures what font is used for infoboxes. Can be customized, see [Custom Cursor/Font/Sound/Login Screen](https://github.com/runelite/runelite/wiki/General-Features#custom-cursorfontsoundlogin-screen)

### Tooltip position

Configures whether to show the tooltip above or below the cursor.

### Display infoboxes vertically

Deprecated: use the flip option in the menu when Shift + right clicking an infobox

### Infobox size

Configures the size of infoboxes in pixels (px).

### Outline infobox text

Draw a full outline instead of a simple shadow for infobox text.

### Overlay color

Configures the background color of infoboxes and overlays.

## Other

### Block extra mouse buttons

Blocks extra mouse buttons (4 and above).

### Use actively traded price

Use actively traded prices, sourced from the RuneScape wiki, for item prices.

### Drag hotkey

Configures the hotkey used to drag UI elements around. Default: <kbd>Alt</kbd>
