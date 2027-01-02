# Add your first source

The app starts with an empty library. After installing the [right edition for your device](README.md#downloads), connect a Jellyfin server, an IPTV service or both. You can browse them together or keep them separate. Use only sources you have permission to access. Windows also supports local video folders.

> **Enter access details only in the player.** A playlist link can include a password. You can start without a Tmsa7 account, activation code or payment. The Android TV Downloader code is only for installation.

## Choose a sign-in method

- **[Jellyfin](#connect-jellyfin)** — Connect to a home or remote server with your account or Quick Connect.
- **Xtream Codes** — If you received a server address, username and password, enter each in its own field. Include the port if your provider specifies one.
- **M3U URL** — Paste the full M3U or M3U8 link. Preserve the path and everything after the question mark. Links can contain private credentials.
- **Stalker / MAG** — Enter your authorized portal URL and the MAC address registered with that provider. Contact the provider privately if either is missing. This address is separate from the player itself.
- **Windows local video** — Open the local library and choose **Add folder**. Select the folder containing your videos. You can skip the provider steps below.

## Save a profile

1. Give the profile a short, recognizable name, such as **Living room**. Avoid putting a password or link in the name.
2. Check the address and select **Connect**. Use your provider’s HTTPS address when available. Plain HTTP can expose credentials and traffic to others on the network.
3. Choose **Live TV**, **Movies** or **Series**. Available sections depend on your source. A playlist may contain only live channels.

## Connect Jellyfin

1. Choose **Jellyfin** on the first screen or in **Settings → Add another account**.
2. Enter the complete server address, including any port and path. For example, `https://media.example.org/jellyfin`. For a server outside your home, use an HTTPS address that your device can reach. A home network address usually works only on that network.
3. Enter your Jellyfin username and password. If the server allows **Quick Connect**, you can approve the code from another signed-in Jellyfin app instead. Keep the code private.
4. Open **Movies** or **Series**. Live TV uses your IPTV account.

When you have one IPTV account and one Jellyfin account, their libraries can appear together automatically. In playback settings, choose a specific partner if you have several accounts, or select **Separate** to keep them independent. In a combined library, opening an IPTV movie can send its title to Jellyfin to look for another copy.

## Choose a movie

Select a movie to open its details. Switch between matching IPTV and Jellyfin copies at the top. Use the small buttons below Play to change audio, subtitles and playback quality. If a Jellyfin movie has several files, choose a version first. Availability of artwork, cast, audio, text tracks and quality controls depends on the source and device. A language preference applies when a matching track is available.

Choose **Play**, **Resume** or **Start over**. Changing the source keeps each copy’s progress separate. **Back** returns to the previous movie or list.

## Continue Watching

Open **Movies** or **Series**. Choose **Continue Watching** to resume a title immediately or **Watch History** to open its details first.

- **Continue Watching** generally picks up a new title after two minutes of playback. You get one place in each series. When an episode ends, the next available one can take its place. Rewatching an older episode keeps your later place in the series. Use **Back** to return to the list.
- **Watch History** includes finished titles. Look for the date and episode number. Replaying a movie or episode updates its entry. Older saved lists may have less information.
- A movie selected in the regular catalog still opens its details. Recent live channels tune in directly and have no resume point.

### Card options

The date or time left appears across the top of the cover. Choose **⋯** in the opposite corner to see your progress and card actions. On Windows you can also right-click the cover. On a TV with a compatible remote, try **Menu** or **Info** on the card. You can also use just the arrows and **OK**.

1. Move up from the first row to Search.
2. Press **Right** (**Left** in Arabic) to highlight **⋯ Options** and press **OK**.
3. Highlight a title and press **OK** to open its menu. **Back** cancels the selection.

Choose **View details**, **Start over**, change favorites or mark a title as watched. **Remove from Continue Watching** hides the card and keeps the history entry. **Remove from history** hides the local entry without resetting your resume point or clearing the server’s history.

IPTV progress belongs to the profile on this device. Jellyfin can resume across devices on the same server account, subject to server settings. The player tries to use the same source and restore available audio and subtitle choices. Missing files, unavailable tracks and removed titles can affect playback. Keep the same installation and profile.

## Subtitles and timing

Downloaded subtitles move with the playback controls and return to their usual position when the controls hide. Use the timing controls only if you need to change when a line appears.

**Before you play a movie**

1. If both IPTV and Jellyfin have the movie, select the source and version first. Switching either clears any subtitle file you prepared for the previous copy.
2. Open **Subtitles**. Choose a listed track, **Automatic** or **Off**. If the stream only reveals its tracks after playback starts, choose a preferred language here and check **CC** while watching.
3. For an online subtitle, choose **Search** and a language, then select a result. Opening the movie page alone does not start a subtitle search.
4. To use your own SRT or WebVTT file, choose **Add subtitle file** on Windows or on Android and Fire TV devices with a compatible file picker. Samsung and LG support online search and do not have a local file picker.

Online searches on the movie page and in the player can include results from Jellyfin providers when the server allows it. A linked IPTV movie can use this search if the IMDb ID or the title and year match. Choosing an online result loads it in the player without adding a file to the server library.

**During playback**

1. Play a movie or episode. Open **Subtitles / CC** in the player. On Fire TV, press **Up** or **Menu**. On Android TV, the **Menu** key is also a shortcut where available.
2. First check the embedded tracks. On Windows choose **CC → Embedded subtitles** or press **C**. If your language is missing, choose online search, pick your language and download a result. Match the episode and release if the service lists several versions. Check [what a search shares](PRIVACY.md#when-the-player-connects-to-other-services).
3. If the downloaded subtitles start too early or too late, wait for a clear line of dialogue. Open the subtitle menu and choose **Auto-sync** as you hear the line. The player compares subtitle timings locally when enough embedded cues are available.
4. If you see a list, select the line you heard when you pressed **Auto-sync**. Take your time choosing. The player remembers the moment you pressed the button.
5. Use the manual timing controls for fine adjustments. If the delay keeps changing, try a subtitle for another cut of the same film.

Search can return multiple editions of the same translation. Check the release name and source. If one file is missing or out of sync, try a different release or provider. [How to switch Windows tracks](guides/windows.md#watching-and-subtitles).

## Playback switches

In **Settings → Playback & libraries**, change **Resume playback** or **Play next episode** with a tap, click or **OK**. With a remote, use **Left** or **Right** to move the switch. Blue means on and gray means off. Choose **Save** to keep changes for this profile, or **Cancel** to discard them.

On Android Mobile, **Screen orientation** applies to this device across profiles. Browse either way and let Smart open videos in landscape, or choose another mode and save it. See [touch lock, episode controls, mini player and Play in background](guides/android.md#player-controls).

## Manage profiles and updates

Open **Settings** to switch, edit, remove or add a profile. Removing a local profile does not cancel your provider subscription. Keep your original access details in a safe place before uninstalling or resetting a device.

Checks run in the background. After a successful check with no update, the next routine check is due in 12 hours. To check now, open **Settings → Check for updates**.

From version 3.0.1, a pending update appears on Home. On Windows or an Android phone, use the shortcut beside the welcome message. On a TV, open the **Settings** card and press **Up** from the first account.

- **Windows from GitHub** downloads updates in the background. Standard installations install verified updates on normal exit by default. Choose **Install update** to start now, or change the exit preference in Settings.
- **Android phones, Android TV and Fire TV** download automatically on unmetered networks. Choose **Install update** and confirm the system prompt. On metered networks, choose **Download update** or wait for an unmetered connection.
- **Samsung** opens [TV-Store](guides/samsung.md#update-an-existing-copy) when available. Otherwise, use the QR download for an available update.
- **LG** shows a QR code. Scan it and [install the IPK](guides/lg.md#updates).
- **Only see On GitHub?** [Install the current edition](README.md#downloads) over your existing copy to enable the newer update options.

For network, playback or setup problems, see [Troubleshooting](TROUBLESHOOTING.md). Read [Privacy and your data](PRIVACY.md) before setting up a shared device.
