---
sidebar_position: 20
---

# Download Your Gym's Data

Your gym's data on Crux belongs to your gym. While your gym is on a **trial or a paid plan**, its **admins** can download a copy of it at any time, for free, as a zip file.

## How to download your gym's data

1. Open your gym's **Settings** and tap **Download the gym's data**.
2. Choose what to include (everything is ticked to start with):
   - **Gym profile and settings**: name, address, contact details, grade scheme, tags, foot rules, info page, and your staff (names and roles).
   - **Analytics**: the numbers on your [Analytics page](./gym-analytics) for the last 90 days, and all-time totals. Only on plans that include analytics.
   - **Walls**: every wall and wall photo, with the hold outlines.
   - **Climbs**: your gym's climbs (official climbs, competition climbs, and climbs your staff posted), with their hold outlines, sends, comments, likes and rating.
   - **Comments**: public comments on your gym's climbs, and replies to them, with each commenter's public name.
   - **Announcements**, **Lists** and **Competitions**: your gym's posts, lists, and competitions' settings, categories and climbs.
   - **Photos and videos**: the files of your wall photos, climb photos, and the photos and videos on comments and announcements. Leave this out for a much smaller download: the files are then listed as links instead.
3. Tap **Continue** to see a summary of what the download will hold (for example "1,325 climbs, 14 walls, 3,210 photos") and roughly how big it will be.
4. Tap **Email me the download**. We make the file in the background and email you a link when it's ready. A large gym's download with all its photos and videos can take a few hours. You can leave the page.

The link works for **7 days**, and only while you're still one of the gym's admins. The download page lists the gym's recent downloads, and any of its admins can download them there while they last. A gym can have one download in progress at a time, and up to 3 a day.

## What's in the zip

A **README.md** file at the top explains every file. In short:

| Folder | What's in it |
|---|---|
| `gym/` | Your gym's profile and settings (`gym.json`) and info page. |
| `analytics/` | The Analytics report (`analytics.json`). |
| `walls/` | Your walls (`walls.json`), wall photos (`photos.json`), and each photo's holds (`photos/<photo id>/holds.json`). |
| `climbs/` | Your climbs (`climbs.json`, `climbs.csv`) and each climb's holds (`holds/<climb id>.json`). |
| `comments/`, `posts/`, `lists/`, `competitions/` | Comments and replies, announcements, lists and competitions. |
| `media/` | Photos and videos (wall photos are `media/walls/photos/<photo id>.jpg`), and `manifest.json`, which lists every photo and video with its web address. |

Data is in **JSON** and **CSV**, open formats that spreadsheets, scripts and other apps can read. Walls, photos and climbs use the same fields as the [Crux API](/api-documentation/intro).

### Hold outlines

Each hold is a polygon: a list of `[x, y]` points in the pixels of its photo (`image.width` x `image.height`). A hold has the same `id` on its photo and in every climb that uses it, so you can match a climb's holds to the photo. A climb's holds also have `photo_mask`, the same outline in its wall photo's pixels.

## What's not included

Climbers' own data stays private: their emails, private notes, sends' details and their own custom climbs aren't included. Comments show only the commenter's public name, as anyone sees it on your gym's page. Other gyms' data is never included.
