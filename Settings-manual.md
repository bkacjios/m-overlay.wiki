### Settings

*Here you can find a list of all the settings found in the `escape` menu and what they do.*

| General | Description |
|---------------|------------|
| Port in title | Displays the port number currently being displayed in the title bar of the application |
| Always show port | Will always display the port number currently being displayed in the bottom left portion of the overlay window |
| Show D-PAD | Enables the D-PAD in the overlay |
| Show Start | Enables the Start Button in the overlay |
| High-contrast | Makes all buttons, joysticks, and analog sliders have a solid black background |
| Transparency | Adjusts how transparent the background of overlay is when captured with OBS [Windows](https://github.com/bkacjios/m-overlay/wiki/OBS-Setup---Windows) [Linux](https://github.com/bkacjios/m-overlay/wiki/OBS-Setup---Linux) |
| Debug console | Opens a console window with debug text for troubleshooting issues (Windows only) |

| Slippi | Description |
|---------------|------------|
| <ol><li>Off</li><li>Rollback/Netplay</li><li>Replay/Mirror</li></ol> | <ul><li>When set to Rollback/Netplay, the overlay will be forced into `Super Smash Bros. Melee` mode, breaking automatic game detection and enabling extra features such as `Auto detect port`</li><li>When set to Replay/Mirror mode, the overlay will be able to display a players inputs when watching a replay or mirroring from a Wii console using [Slippi Desktop App](https://github.com/project-slippi/slippi-desktop-app/releases)</li></ul> |
| ~~Auto detect port~~ **(Removed in 1.7.4)** | This option is now always on when in `Replay/Mirror` mode. ~~When enabled and playing Unranked netplay using [Project Slippi](https://slippi.gg/), this option will automatically change the port to whatever port you have been randomly assigned between matches.~~ |



| Melee | Description |
|---------------|------------|
| Music | When enabled, it will play any `.mp3` `.ogg` or `.wav` files in `%APPDATA%/m-overlay/Melee` for the current state of the game. |
| <ol><li>Playlist mode</li><li>Loop menu</li><li>Loop stage</li><li>Loop all</li></ol> | *This setting is only available when `Music` is enabled* <ul><li>**Playlist mode**: When a song ends, it will play another song in a random order. Each time a track is played, it will reorder the playlist in such a way that the next few songs will always be played in a random order.</li><li>**Loop menu**: Will play one random song on a loop when in menu system.</li><li>**Loop stage**: Will play one random song on loop when playing on a stage.</li><li>**Loop all**: Will play one random song on a loop when in the menu system or playing on a stage.</li></ul> |
| Skip music button | This button allows you to set a button combination on your controller to skip the current song.<br>*Defaults to **`D_DOWN`**.*
| Music Volume | The volume of the music player. |