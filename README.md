<p align="center">
  <img src="screenshots/ignite.png" width="76" alt="">
</p>

<h1 align="center">IgniteDrama Desktop</h1>
<p align="center">Watch short dramas with English and Khmer subtitles. Save episodes for the trip home.</p>
<p align="center">
  <a href="https://github.com/metatknet/IgniteDrama-Downloader/releases/latest"><strong>Download for Windows x64</strong></a>
  &nbsp; · &nbsp; <a href="#quick-start">Quick start</a>
  &nbsp; · &nbsp; <a href="#khmer-subtitles">ខ្មែរ</a>
  &nbsp; · &nbsp; <a href="GUIDE.md">Full guide</a>
</p>

![IgniteDrama home screen with a featured series and Continue Watching](screenshots/home.png)

## Quick start

1. Open [Releases](https://github.com/metatknet/IgniteDrama-Downloader/releases/latest) and download the **Setup** executable under **Assets**. The app reads `release.json` automatically.
2. Run setup, then open **Settings** to choose a download folder and subtitle language.
3. Find a series in **Discover**. Play an episode or select **Download** to save it. Some episodes require an account with access.
4. Open **Downloads → Completed** to watch saved episodes offline.

<details>
<summary>Browse the catalog by genre in Discover</summary>

![Discover search, filters and poster grid](screenshots/discover.png)

</details>

## Pick your episodes

Choose individual episodes, free episodes, or a whole series. Review the estimated size and available space before starting a batch. You can pause the queue and resume it later.

![Download options with quality, subtitle language and storage estimate](screenshots/download.png)

## Khmer subtitles

Choose **Settings → Subtitles → ខ្មែរ** for playback and new downloads. To see both languages, keep English as the main track and choose Khmer under **Second subtitle** during online playback.

If the episode already includes Khmer, IgniteDrama uses that track. Otherwise, it sends English dialogue to Google Translate over the internet. No API key is required. The translation service can limit requests. If translation fails, the app keeps English and shows a warning.

Downloaded Khmer captions use a `.km.vtt` file. Keep it beside the video for offline playback. See the [FFmpeg instructions](GUIDE.md#optional-mp4-conversion) to embed captions in an MP4.

<details>
<summary>View the Khmer interface · ភាសាខ្មែរ</summary>

Choose **Settings → Interface and playback → Interface language → ខ្មែរ**. The menu language and subtitle preference are independent.

![Home with Khmer menus and navigation](screenshots/khmer.png)

</details>

![For Coffe](screenshots/donate-coffee.jpg)

## Updates in 1.0.2

The new update dialog shows the installed version, the available version and the verified download size. Choose **Later** to keep watching or **Install and quit** to pause downloads and start setup.

![Update dialog preview showing the version change, size and installation choices](screenshots/update.png)

The installed app controls the prompt. Users updating from 1.0.1 will see the previous dialog until their next update. Portable copies require manual updates.

<sub>These previews show the 1.0.2 interface rendered in WebKit with a selection from the bundled catalog and sample viewing history, disk space and update data. Fonts and controls may differ slightly on Windows.</sub>

[Player shortcuts](GUIDE.md#player-controls) · [Download settings](GUIDE.md#customize-new-downloads) · [Troubleshooting](GUIDE.md#troubleshooting)
