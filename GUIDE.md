# IgniteDrama Downloader for Windows

Watch short dramas, save episodes for offline viewing, and pick up where you left off in **IgniteDrama Desktop**.

**[Download for Windows x64](https://github.com/metatknet/IgniteDrama-Downloader/releases/latest)** · [All releases](https://github.com/metatknet/IgniteDrama-Downloader/releases) · [Troubleshooting](#troubleshooting)

This guide covers version **1.0.2**. The app supports English and Khmer (ខ្មែរ). The instructions below use the English button names.

## Install the app

You need a 64-bit Windows PC, an internet connection to browse and download episodes, and enough free space for your videos. Some episodes require an [IgniteDrama](https://www.ignitedrama.com) account with access to that episode.

1. Open the [latest release](https://github.com/metatknet/IgniteDrama-Downloader/releases/latest) and expand **Assets**.
2. Download the **Setup** file. For version 1.0.2, choose `IgniteDrama-Setup-1.0.2.exe`. The `release.json` file is for the updater. You can skip it and both **Source code** archives.
3. Open the installer. Choose whether to **Create a desktop shortcut** and **Open IgniteDrama after setup**.
4. Click **Install**. The app installs for your Windows account.

**Prefer a portable copy?** If the release includes an `IgniteDrama-Portable-…zip` file, download it, right-click it, and select **Extract All**. Open the extracted folder and run `IgniteDrama.exe`. Keep the other files beside it. Portable copies require manual updates.

## Download your first episode

1. Open **Settings**. Next to **Download folder**, click **Change** and choose a folder you can find easily.
2. Set **Default download quality** and **Subtitles**. Try **720p** for your first download. Available qualities and languages vary by episode.
3. Open **Discover**, search for a drama, and click its poster.
4. On a series with multiple episodes, click **Select episodes**. Click **Clear**, then choose one unlocked episode.
5. Check the estimated size and click **Download Selected**.
6. Open **Downloads** to follow progress. When it finishes, open **Completed** and click **Play** or **Show in folder**.

> **Tip:** Play the first file and check its subtitles before downloading the entire series.

## Sign in and access locked episodes

1. Open **Settings → Account → Sign in**.
2. Complete sign-in on the website in the window that opens. Close that window when you finish.
3. Click **Recheck** and confirm that the app shows your account.

A lock means the episode may require additional access. Open the episode on [IgniteDrama](https://www.ignitedrama.com) with the same account and check whether you can play it there. After unlocking it, return to **Downloads** and click **Retry** on the locked item. If the episode was skipped, select it again from the drama page.

Use **Switch account** to sign out of the current account and sign in with another one. On a shared computer, choose **Sign out** when you finish.

## Find and watch dramas

- **Home** shows featured dramas and **Continue Watching**.
- **Discover** lets you search by title, filter by genre, and sort results. Use **Clear filters** if a search looks empty.
- **Drama details** shows the episode list. Choose an episode to play it, or use **My List** to save the drama for later.
- **My List → Saved** shows bookmarked dramas. **History** lets you resume a previous episode. Saving a title adds a bookmark. To keep a video offline, use **Download**.
- **Downloads → Completed** opens files you already downloaded. Use this screen to play a local copy when offline.

### Player controls

Use **Mini player** to move the video within the Watch screen. Choose **Restore player** to return to the full layout. **Picture in picture** opens a separate floating video window when available.

| Default key | Action |
| --- | --- |
| **K** | Play or pause |
| **M** | Mute or unmute |
| **F** | Toggle fullscreen |
| **C** | Toggle subtitles |
| **N** | Play the next episode |
| **I** | Jump to the configured intro timestamp |
| **O** | Skip to the end during the configured outro |
| **S** | Save a screenshot |

In **Settings → Interface and playback**, set **Intro seconds** and **Outro seconds**. For example, setting the intro to `45` makes **I** jump to 00:45. To change the shortcuts, enter eight different letters or digits separated by spaces, in the order shown above. The default sequence is `K M F C N I O S`.

To stop playback after each episode, turn off **Settings → Auto-play next episode**.

### Language and subtitles

For automatic English-to-Khmer translation, select **????? (English ? Khmer ? Google Translate)** in **Settings ? Subtitles**. New translations send dialogue to Google Translate and need an internet connection. No API key is needed. If the service is unavailable, the original English track stays selected. Keep downloaded `.km.vtt` captions next to the video.

- To change the menus, open **Settings → Interface and playback → Interface language** and select **English** or **ខ្មែរ**. Some catalog descriptions and technical messages may stay in English.
- To change the preferred caption language for playback and downloads, use **Settings → Subtitles**. Choose **Off** to disable the preference.
- Adjust subtitle size, position, and color under **Interface and playback**.
- To add a local subtitle track in the player, click **VTT +** and choose a WebVTT file (`.vtt`, up to 2 MB). The file must begin with `WEBVTT`.

## Download several episodes

| What you want | Where to click |
| --- | --- |
| A few episodes | Open the drama, choose **Select episodes**, select the episode numbers, then click **Download Selected**. |
| Free episodes only | Choose **Download → Download scope → Free episodes only**. |
| The entire series | Choose **Download**, then select all episodes under **Download scope**. Account restrictions still apply. |

On **Download All Episodes**, review the quality, subtitle language, destination folder, estimated size, and available space. Click **Download All** with the displayed episode count to start. File sizes are estimates. Leave extra space if you plan to convert videos.

### Manage the queue

Open **Downloads** to see progress, speed, and estimated time remaining. Pause, resume, or cancel individual items. Use **Pause All** and **Resume All** to control the queue together.

- **Check files and storage** checks tracked downloads for missing or changed files and potential duplicates. Older downloads may lack a checksum for comparison.
- **Clear completed** removes entries from the app and keeps the videos on disk. Use **Show in folder** first if you need to remember where they are.
- **Shut down after downloads** asks for confirmation before enabling shutdown for this session. Save your work first. New downloads join the queue, paused items delay shutdown, and failed, canceled, or removed items disarm it. Click **Cancel shutdown** to turn it off yourself.

### Customize new downloads

Set these options before adding the next batch.

| Setting | How to use it |
| --- | --- |
| **Default download quality** | Choose **Auto (best)**, **1080p**, **720p**, or **480p**. Lower resolutions generally use less space. |
| **Simultaneous downloads** | Reduce this if browsing or playback slows down. |
| **Retry limit** | Choose how many times the app should retry a failed transfer, from 0 to 8. |
| **Speed cap** | Enter a limit in KiB/s. Use `0` for unlimited speed. |
| **Start new downloads at** | Choose a start time and keep the app running with the computer awake. Clear the time to start immediately. |
| **One folder per drama** | Enable this to group episodes by series. |
| **Filename** | Try `{title} - EP{ep} - {quality}`. Keep `{ep}` in the template so episodes have distinct names. |

### Optional MP4 conversion

Some downloads arrive as `.ts` videos or with separate subtitle files. You can use FFmpeg to convert compatible videos to MP4 or include subtitles inside the MP4.

1. Get a Windows build from the [FFmpeg download page](https://ffmpeg.org/download.html). Extract the archive if necessary.
2. Open **Settings → Download rules → Choose ffmpeg.exe**. Select the executable, usually inside the extracted `bin` folder.
3. Enable **Convert TS to MP4**. Enable **Embed subtitles in MP4** if you also want available captions included.
4. Download one episode and check **Completed** for any warnings.

FFmpeg is optional and distributed separately. Conversion needs space for both the original and the new file. If conversion fails, check the original video in the download folder. Keep any separate subtitle file alongside its video.

## Update IgniteDrama

Open **Settings → Updates and backup** to see your installed version.

- **Installed editions** Enable **Automatic updates** to check at startup and every 12 hours while the app is running. Use **Check for updates** to check immediately.
- **When an update is ready** Choose **Install and quit** to pause downloads, close the app, and launch setup. Finish installation and reopen the app. Choose **Later** to keep watching.
- **Older builds without an update feed** Close the app and install the newest Setup file from [Releases](https://github.com/metatknet/IgniteDrama-Downloader/releases). This first manual installation enables future update checks.
- **Portable copies:** Download the newest portable ZIP if available, extract it into a new folder, and launch the new copy.

Setup can leave older versions installed. Check the version in **Settings** before removing an old copy.

## Back up or move to another PC

1. Open **Settings → Updates and backup → Export backup** and save `IgniteDrama-backup.json` somewhere private.
2. Copy your downloaded videos and separate subtitle files yourself.
3. On the destination PC, install IgniteDrama, open **Restore backup**, select the JSON file, and review the confirmation.
4. Sign in again, choose your download folder, and reselect FFmpeg if you use it.

**Restoring replaces your saved titles, watch history, and included preferences.** The app saves a copy of the previous data in its app data folder first. The backup excludes videos, the download queue, account sessions, collections, finished flags, and notification history.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| I only see source code on GitHub. | Look under **Assets** for a Setup file in [All releases](https://github.com/metatknet/IgniteDrama-Downloader/releases). If none is listed, a Windows installer is unavailable for that release. |
| My account still shows **Signed out**. | Finish signing in on the website, close the sign-in window, and click **Recheck**. |
| A download stays queued. | Check **Start new downloads at**, click **Resume All**, and check whether other downloads are using all available slots. |
| The download button is disabled. | Select at least one episode. For a full series, check the free-space estimate and choose a smaller batch or another drive. |
| I cannot find a completed video. | Use **Downloads → Completed → Show in folder**. If you cleared the list, open the folder shown in **Settings → Download folder** and check any series subfolders. |
| Captions are missing. | Check the language under **Subtitles**, press **C** in the player, and check whether the episode offers that language. You can also load a local file with **VTT +**. |
| The update check fails. | Check your connection and open the [release page](https://github.com/metatknet/IgniteDrama-Downloader/releases). If automatic updates are unavailable, use the latest Setup file. |
| I still see the previous version. | Close the old instance, open the newly installed version, and check the version in **Settings → Updates and backup**. |

## Uninstall

Close IgniteDrama completely, including any copy running in the system tray. Open **Windows Settings → Apps → Installed apps**, find the IgniteDrama version you want to remove, and select **Uninstall**. The installer also places `Uninstall.exe` in the application folder. Downloaded videos, preferences, and watch history are preserved.

For a portable copy, close the app and move any videos or backups you want to keep out of the extracted folder before deleting that folder.
