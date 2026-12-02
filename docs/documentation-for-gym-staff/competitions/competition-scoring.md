---
sidebar_position: 2
---

# Competition Scoring

You choose **how climbs get their points** once, when you create the competition: the same for every climb, by grade, or going up by climb number. Every climb then shows exactly what it's worth on the competition's **Climbs** screen, and you can still give any climb its own points.

---

## How a Climb Is Scored

Each climb is worth up to four things:

| | What it means |
|---|---|
| **Top** | Points for topping the climb. |
| **Flash** *(optional)* | Points for topping it on the first attempt, instead of the top's. |
| **Per extra attempt** *(optional)* | Points taken off the top for each attempt after the first. A top never scores less than the zone. |
| **Zone** *(optional)* | Points for reaching the zone without topping the climb. |

On each climb, a climber scores **the best thing they reached**: a flash, a top (minus any points for extra attempts) or the zone. Points aren't added up, so a top doesn't also earn the zone's points. A climber's score is the total over all their climbs.

Points can have one decimal place, so formats like World Climbing's work (Top 25, Zone 10, 0.1 off for each extra attempt).

---

## Choosing How It's Scored

When you create a competition, **How is it scored?** offers three ways to give climbs their tops:

- **Same for every climb**: every climb's top is worth the same, say 100.
- **By grade**: harder grades are worth more. Crux lists your gym's grades, starting at 100 for the easiest and adding 100 for each grade up. Change any of them, or use **Start at … then + … Fill** to fill them all in one go. **Ungraded** is what climbs score before you grade them: 0 by default.
- **By climb number**: climb #1's top is worth what you enter, and each next climb is worth a step more (#1 100, #2 200, #3 300…).

<img src="/img/competitions/competition-scoring-rule.png" alt="Choosing how a competition is scored in Crux: by grade, with points for each of the gym's grades" class="screenshot" />

Then, whichever you picked, add any of these to every climb:

- **Zone**: a fixed number of points (*50*), or a share of the top (*50% of the top*).
- **Flash bonus**: points added to the top (*+50*), or the top multiplied (*×1.25*, so a 1,000-point climb flashes for 1,250).
- **Per extra attempt**: points taken off the top for each attempt after the first (*−1*), the same on every climb.

**What climbs are worth** shows a few example climbs, and **Climbers score** what a climber gets on each attempt, so you can check the numbers before you create the competition.

<img src="/img/competitions/competition-scoring-extras.png" alt="A competition's zone, flash bonus and per-attempt penalty in Crux, with what climbs will be worth" class="screenshot" />

For example, *V10 is worth 1,000 points, a flash ×1.25, and every extra attempt costs 1 point* is: **By grade** with V10 at 1,000, **Flash bonus → Multiply ×1.25**, and **Per extra attempt −1**.

---

## The Climbs Screen

The competition's **Climbs** screen shows how it's scored at the top (tap **Change** to change it) and every climb's points, like *F 150 · T 100 · Z 50*.

<img src="/img/competitions/competition-climbs.png" alt="A competition's climbs in Crux: how it's scored, and each climb's points" class="screenshot" />

Climbs keep up with the scoring by themselves:
- **Adding a climb** gives it the points it should have (by grade, an ungraded climb scores what *Ungraded* is until you grade it).
- **Grading a climb** (when scoring by grade) gives it that grade's points, and **re-grading** it changes them.
- **Removing a climb** moves the climbs after it up a number, and (when scoring by climb number) their points follow their new numbers.
- **Changing the scoring** (under **Edit setup → Scoring**) changes every climb's points.

When scoring by grade, Crux points out climbs that score 0 because they have no grade yet, on the Climbs screen and when you publicize the competition.

### Giving a climb its own points

Tap a climb, then turn on **Its own points** and set its top, zone, flash and penalty. The climb shows **Own points** in the list, and from then on it keeps those points whatever happens to the scoring or its grade. Turn **Its own points** off again to put it back on the competition's scoring.

<img src="/img/competitions/competition-climb-points.png" alt="Editing a competition climb in Crux: what the scoring makes it worth, and the switch to give it its own points" class="screenshot" />

### Changing points during a competition

Scores are always worked out from the climbs' current points, so changing the scoring, a climb's grade or a climb's points **re-scores everyone** who has climbed it. If anyone has already scored, Crux tells you how many competitors' scores and leaderboard places will change, and asks before saving.

---

## More Scoring Settings

Under **Edit setup → Scoring**, below how climbs get their points:
- **Stop taking points off after a few attempts**: only a climber's first few extra attempts on a climb cost points. For example, with 10 points off per attempt and a limit of 3, a top is never worth less than 70 on a 100-point climb.
- **Only count each climber's best climbs**: only each climber's best N climbs count towards their score.

---

## Ties

Climbers are ranked by:
1. Higher score.
2. More tops.
3. Fewer attempts on the climbs that counted.

Climbers who are still tied share the place (1, 1, 3).
