---
sidebar_position: 20
---

# Download Your Data

Your data on Crux is yours. You can download a copy of it at any time, for free, as a zip file.

## How to download your data

1. Open **Settings** (from your profile) and tap **Download your data**.
2. Choose what to include (everything is ticked to start with):
   - **Profile and settings**: your account details, privacy and notification settings, and the gyms you follow.
   - **Logbook**: your sends, attempts, sessions, star ratings and grade suggestions.
   - **Climbs**: the climbs you posted, including drafts, with their hold outlines.
   - **Comments**: your comments, replies, posts and private notes.
   - **Lists**: your lists of climbs, including your likes.
   - **Photos and videos**: the files of the photos and videos in your data. Leave this out for a much smaller download: the files are then listed as links instead.
3. Tap **Continue** to see a summary of what the download will hold (for example "169 sends, 45 sessions, 36 photos") and roughly how big it will be.
4. Tap **Email me the download**. We make the file in the background and email you a link when it's ready, usually within an hour (a download with many videos can take longer). You can leave the page.

The link works for **7 days**. After that the file is deleted, and you can ask for a new one. The download page also lists your recent downloads, with a **Download** button while the link works.

You can ask for up to 3 downloads a day, one at a time.

## What's in the zip

A **README.md** file at the top explains every file. In short:

| Folder | What's in it |
|---|---|
| `profile/` | Your account and settings (`profile.json`). |
| `logbook/` | Your sends (`sends.json` and `sends.csv`), attempts, sessions, ratings and grade suggestions, as spreadsheet-friendly CSV files. |
| `climbs/` | The climbs you posted (`climbs.json`, `climbs.csv`) and their holds (`holds/<climb id>.json`). |
| `comments/` | Your comments, replies, private notes and posts. |
| `lists/` | Your lists. |
| `media/` | Your photos and videos, and `manifest.json`, which lists every photo and video with its web address. |

Data is in **JSON** and **CSV**, open formats that spreadsheets, scripts and other apps can read. Climbs use the same fields as the [Crux API](/api-documentation/intro).

### Hold outlines

Each hold of a climb is a polygon: a list of `[x, y]` points. `mask` is in the pixels of the image the climb was marked up on, and `photo_mask` is in the pixels of the climb's wall photo, so you can draw a climb's holds on its photo.

## What's not included

Only your own data is included. Other climbers' comments, sends and private details are not, even on your climbs: your climbs show how many sends and comments they have.

Gym staff can download their gym's data from the gym's settings: see [Download your gym's data](/documentation-for-gym-staff/managing-your-gym-on-crux/download-your-gyms-data).
