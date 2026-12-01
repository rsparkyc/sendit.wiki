# Venus to Mercury

[Wiki home](https://github.com/rsparkyc/sendit/wiki)

This walkthrough starts with a fresh **10. Venus to Mercury** campaign
mission and flies it the way Mariner 10 did in 1974: a gentle departure from
Earth, a close pass of Venus that bends the path in toward the Sun, and a
small trim by the probe on the way to Mercury. It uses the transfer planner
like the [Venus flyby](https://github.com/rsparkyc/sendit/wiki/Venus-flyby)
tutorial, then adds a separation and one probe burn. The game replays your
plan automatically after edits; wait for replay and refinement to finish
before judging the result.

Want to skip ahead? [Open the finished flight](https://sendit.ryancaskey.com/#m=venus-to-mercury&p=UwICAOpiqHYW1dfvVjTMQQAAAAAYioJBu73X2d982z0CB2VxdWF0b3IGFtXX71Y0zEGjjw6vzMxbQAAAAAAAaghBAAAAAADggEAAAAAAAAArQAAAAAAAAAAAAwAAAACswBJBAAAAAICc1kABAAAAAGCtT0HNzMzMzBx1QAAAAACAmtZAAAAAAAAYokABAAAAAAA4-EAAAAAAACh8QAAAAAAA4JVAAAAAAADAkkABAAAAAABAn0AAAAAAAAB0QAMAAABAaAIBDeNAKykZnEgkdUABALY_u9tf_-8_T4N-bE1Mib8UyN6yj743vwEFZWFydGgBAAAAAAAY9UAAQGtE-Z16cEFddnBB93FDQAIAddFCBnVE6L9S_1yj8hnevyog_99G4tw_AQVlYXJ0aA) in the game. The link
was made with the current game version (mission version 5) and may stop
matching these steps after a physics or mission update.

## Why Venus?

Flying straight from Earth to Mercury reaches Mercury at about 16 km/s,
far too fast for this mission's 12.5 km/s limit, and leaving Earth that way
costs more. Venus fixes both. The departure only has to reach Venus (C3
about 20 km²/s², well within the Atlas V Centaur), and a close Venus pass,
a few thousand km up, turns the path by about 30° and drops it in to
Mercury's orbit for free. Because the spacecraft falls in from Venus rather
than from Earth, it arrives at Mercury slowly, about 10.9 km/s.

## 1. Choose the mission

1. Open the **Mission** tab and select **10. Venus to Mercury**. If you
   already have an edited plan for this mission, **Reset plan** returns it to
   the mission defaults after confirmation and discards your current plan.
2. In **Start**, leave the default **Equatorial reference site** and 200 km
   parking altitude. The planner will set the liftoff time and azimuth later.
3. Keep the default flight length of 450 days in **View**. The time
   objective measures time to the Mercury flyby, not the end of the replay.

The goal is to fly past Venus at **300–30,000 km altitude**, then past
Mercury at **200–50,000 km altitude** and under **12.5 km/s**. For the
equatorial site, the displayed limits are **13,920 m/s** total delta-v,
including ascent, and **346 days**. Other sites have different limits.

## 2. Find the dates

The **Flyby chain** tab in the planner gives a quick two-body estimate of
the whole Earth–Venus–Mercury sequence.

1. Open **Nodes**, then **Transfer planner…**, then the **Flyby chain** tab.
2. Enter `earth venus mercury` in **Bodies** and
   `2029-12-28 2030-06-10 2030-10-24` in **Dates**, then click
   **Search dates**.

![Flyby chain search for Earth, Venus and Mercury](https://raw.githubusercontent.com/wiki/rsparkyc/sendit/images/mercury-chain.png)

It settles on **2029-12-28**, **2030-06-15** and **2030-10-24**: departure
C3 **20.33 km²/s²**, and a ballistic Venus pass at about **5,822 km**
altitude that turns the path by **30.7°**. That is the plan to fly.

## 3. Find a transfer to Venus

1. Switch to the **Transfer** tab. The planner fills in **Earth** and
   **Venus** and suggests a window departing 2029-12-27 to 2030-02-24.
   Narrow it to the chain's dates (your browser may display them in a
   different format):

   | Field | Date |
   | --- | --- |
   | Depart from | 2029-12-28 |
   | Depart to | 2029-12-29 |
   | Arrive from | 2030-06-15 |
   | Arrive to | 2030-06-16 |

2. Leave **Show** on **Departure C3**, click **Compute porkchop**, and then
   **Select minimum**.

![Transfer planner showing the selected Earth-to-Venus transfer](https://raw.githubusercontent.com/wiki/rsparkyc/sendit/images/mercury-porkchop.png)

The selected transfer departs **2029-12-28**, arrives at Venus
**2030-06-15** after 168 days, with C3 **20.26 km²/s²** and arrival v∞
**8.69 km/s**.

## 4. Insert the departure and refine the Venus pass

1. Scroll down to **Use this transfer**, leave the suggested parking
   inclination (**21.2°**) and click **Insert departure burn**. In this
   example liftoff is **2029-12-28 00:31 UTC** at azimuth **111.20°**, and
   the Centaur's departure burn of about **4,105 m/s** follows at
   T+10:53:11.
2. Under **Refine to a flyby**, enter **5800** for altitude in km, set
   **Pass** to **Retrograde**, and click **Refine**.

![Refined Venus flyby at 5,800 km on the retrograde side](https://raw.githubusercontent.com/wiki/rsparkyc/sendit/images/mercury-refine.png)

The replay now passes Venus at about **5,800 km** on 2030-06-14 at
11.42 km/s. The retrograde side is the one that slows the spacecraft
relative to the Sun, so Venus bends the path inward. But the **Retrograde**
choice lies flat in the ecliptic, and the pass that leads to Mercury is
tilted about 25° out of it; flown as it is, this path misses Mercury by
millions of km, far more than the probe can fix.

## 5. Tilt the Venus pass

The tilt comes from a tiny out-of-plane change to the departure, then a
retarget that keeps the new side.

1. Click **Close planner**. In **Nodes**, select node #1. Its **Normal**
   delta-v reads about **-55.6435** m/s. Type **-53.95** and press Enter.
2. With node #1 still selected, click **Target flyby…**. Set **Body** to
   **Venus**, enter **5800** for altitude, set **Pass** to **Keep current
   side**, and click **Target this flyby**.

![Venus pass retargeted to 5,800 km, keeping the tilted side](https://raw.githubusercontent.com/wiki/rsparkyc/sendit/images/mercury-venus.png)

The result again reports **5,800 km** at Venus (2030-06-14 23:54 UTC,
11.42 km/s); the departure burn is now 4,122.9 m/s. That 1.7 m/s sideways
nudge at Earth moves the pass by thousands of km at Venus, and the path
after Venus now runs close to Mercury. The value matters to a few
hundredths of a m/s: -53.9 or -54.0 leave too large a miss.

## 6. Separate and aim the probe at Mercury

1. Click **Close planner**. Click **✂ Separation at cursor**, type
   **T+1d** in its time field and press Enter. The Centaur is dropped a day
   after the departure (with 1,208 kg of propellant left), and later burns
   are flown by the probe.
2. Click **+ Node at cursor**, type **T+200d** in the new node's **Time**
   field and press Enter. Node #2 belongs to the spacecraft (**SC**).
3. With node #2 selected, click **Target flyby…**. Set **Body** to
   **Mercury**, enter **1000** for altitude, leave **Keep current side**,
   and click **Target this flyby**.

![Target flyby result: the probe trim aimed at Mercury at 1,000 km](https://raw.githubusercontent.com/wiki/rsparkyc/sendit/images/mercury-target.png)

The corrector turns node #2 into a probe burn of **56.1 m/s** at
T+199d 23:51 (2030-07-16), and reports a replayed closest approach to
Mercury of **1,000 km** on **2030-10-24 21:51 UTC**, at **10.90 km/s**.
Its first attempts report “not converged”, then a restart converges; judge
the flight by the final result.

## 7. Check the mission

Click **Close planner**, then open **Results**. The top bar should say
**Mission complete**, and all three objective checks should be green.

![Results showing mission complete and all three objectives satisfied](https://raw.githubusercontent.com/wiki/rsparkyc/sendit/images/mercury-results.png)

For this example, the replay shows Venus at **5,800 km**, then Mercury at
**1,000 km** and **10.90 km/s**. Total delta-v is **13,578.7 m/s** (9,400
m/s ascent plus 4,179 m/s flown) of the **13,920** allowed, and Mercury is
reached after **300.89 days** of 346. That is just under the reference
solution (13,585 m/s, 300.9 days), for a score of 10,001. The probe uses
only 56 m/s of its 484 m/s. Values can vary slightly with game updates.

Use the timeline to scrub through the replay and **Events** to inspect the
two closest approaches. [This finished flight](https://sendit.ryancaskey.com/#m=venus-to-mercury&p=UwICAOpiqHYW1dfvVjTMQQAAAAAYioJBu73X2d982z0CB2VxdWF0b3IGFtXX71Y0zEGjjw6vzMxbQAAAAAAAaghBAAAAAADggEAAAAAAAAArQAAAAAAAAAAAAwAAAACswBJBAAAAAICc1kABAAAAAGCtT0HNzMzMzBx1QAAAAACAmtZAAAAAAAAYokABAAAAAAA4-EAAAAAAACh8QAAAAAAA4JVAAAAAAADAkkABAAAAAABAn0AAAAAAAAB0QAMAAABAaAIBDeNAKykZnEgkdUABALY_u9tf_-8_T4N-bE1Mib8UyN6yj743vwEFZWFydGgBAAAAAAAY9UAAQGtE-Z16cEFddnBB93FDQAIAddFCBnVE6L9S_1yj8hnevyog_99G4tw_AQVlYXJ0aA) opens the same plan in
the game. **Copy share link** in Results saves a link to your own plan. If
an objective fails, check the selected mission and site, the dates, the
Venus altitude and side, the Normal value on node #1 and the time of node
#2; reset the mission and repeat the steps if necessary. A different site
needs a different launch and may not meet the same limits.
