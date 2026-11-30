# Venus flyby

[Wiki home](https://github.com/rsparkyc/sendit/wiki)

This walkthrough starts with a fresh **7. Venus flyby** campaign mission and
uses the transfer planner to make a complete flight. The game replays your
plan automatically after edits; wait for replay and refinement to finish before
judging the result.

Want to skip ahead? [Open the finished flight](https://sendit.ryancaskey.com/#m=venus-flyby&p=UwICAOpiqHYe8xXq1YzKQQAAAABgbHVBu73X2d982z0CC3RhbmVnYXNoaW1hBh7zFerVjMpBuAW_dJhJXEAAAAAAAGoIQQAAAAAA4IBAAAAAAAAAK0AAAAAAAAAAAAMAAAAArMASQQAAAACAnNZAAQAAAABgrU9BzczMzMwcdUAAAAAAgJrWQAAAAAAAGKJAAQAAAAAAOPhAAAAAAAAofEAAAAAAAHylQAAAAAAAQJ9AAQAAAAAAQK9AAAAAAAAAdEABAAAAwN1nMNHgQORiV1OGBnNAAQAgqZ0QsO_vP9S9Bt9OJbC_dnuNpLgATT8BBWVhcnRo) in the game. The link
was made with the current game version and may stop matching these steps
after a physics update.

## 1. Choose the mission

1. Open the **Mission** tab and select **7. Venus flyby**. If you already have
   an edited Venus plan, **Reset plan** returns it to the mission defaults
   after confirmation and discards your current plan.
2. In **Start**, leave the default **Tanegashima Space Center Yoshinobu LP-1**
   site and 200 km parking altitude. The planner will set the liftoff time
   and azimuth later.
3. Keep the default flight length of 260 days in **View**. The allowed time
   to accomplish the objective is shorter than the total replay length.

The goal is to fly past Venus at **300–30,000 km altitude**. For Tanegashima,
the displayed limits are **13,580 m/s** total delta-v, including ascent, and
**198 days** to the flyby. Other sites have different limits.

## 2. Find a transfer

1. Open **Nodes**, then **Transfer planner…**.
2. On the **Transfer** tab, the planner fills in the transfer from the
   mission: **Earth** for From, **Venus** for To, and date ranges around the
   next Earth-to-Venus window after liftoff that arrive within the mission's
   time limit. The status line names the window it found. You should see
   these dates (your browser may display them in a different format):

   | Field | Date |
   | --- | --- |
   | Depart from | 2028-03-20 |
   | Depart to | 2028-05-18 |
   | Arrive from | 2028-07-10 |
   | Arrive to | 2028-10-06 |

   If you have changed the dates or bodies, **Suggest dates** restores them.
3. Leave **Show** on **Departure C3**, click **Compute porkchop**, and then
   **Select minimum**. C3 measures departure energy; darker regions of this
   chart are lower-energy transfers.

![Transfer planner showing the selected Earth-to-Venus minimum and date ranges](https://raw.githubusercontent.com/wiki/rsparkyc/sendit/images/venus-porkchop.png)

The selected transfer should depart around **2028-03-25**, arrive around
**2028-09-13**, and have C3 near **9.18 km²/s²**. These are the departure from
Earth and the arrival at Venus, not the liftoff time.

## 3. Insert and refine the departure

1. Scroll down in the planner to **Use this transfer**. Leave the suggested
   parking inclination (about **37.4°**) and click **Insert departure
   burn**. The planner chooses the last allowed launch opportunity before
   departure, sets the launch time and azimuth, and creates a maneuver node
   on the Atlas V upper stage. In this example liftoff is about **March 25,
   13:12 UTC**, at azimuth **113.15°**; the departure burn follows about
   nine and a half hours later.
2. Under **Refine to a flyby**, enter **1000** for altitude in km, leave
   **Keep current side**, and click **Refine**. Wait for the result.

![Refined Venus flyby showing the requested altitude and measured closest approach](https://raw.githubusercontent.com/wiki/rsparkyc/sendit/images/venus-refine.png)

The initial burn is an approximation; refinement adjusts it using the
N-body model. A successful result here reports a replayed closest approach of
about **1,001 km altitude**. Individual intermediate corrector attempts can
say “not converged”; use the final replay result and mission objectives to
judge the flight.

## 4. Check the mission

Click **Close planner**, then open **Results** or **Mission**. Wait until the
full replay finishes. The top bar should say **Mission complete**, and all
three objective checks should be green.

![Results showing mission complete and all three Venus flyby objectives satisfied](https://raw.githubusercontent.com/wiki/rsparkyc/sendit/images/venus-results.png)

For this example, the replay shows a Venus closest approach of roughly
**1,001 km**, total delta-v of **13,336 m/s** (ascent plus flight), and about
**172 days** to the flyby. The full flight can still run to 260 days: the
time objective measures time to the flyby, not the end of the replay.
Values can vary slightly with rounding or game updates.

Use the timeline to scrub through the replay and **Events** to inspect the
closest approach. [This finished flight](https://sendit.ryancaskey.com/#m=venus-flyby&p=UwICAOpiqHYe8xXq1YzKQQAAAABgbHVBu73X2d982z0CC3RhbmVnYXNoaW1hBh7zFerVjMpBuAW_dJhJXEAAAAAAAGoIQQAAAAAA4IBAAAAAAAAAK0AAAAAAAAAAAAMAAAAArMASQQAAAACAnNZAAQAAAABgrU9BzczMzMwcdUAAAAAAgJrWQAAAAAAAGKJAAQAAAAAAOPhAAAAAAAAofEAAAAAAAHylQAAAAAAAQJ9AAQAAAAAAQK9AAAAAAAAAdEABAAAAwN1nMNHgQORiV1OGBnNAAQAgqZ0QsO_vP9S9Bt9OJbC_dnuNpLgATT8BBWVhcnRo) opens the
same plan in the game. **Copy share link** in Results saves a link to this plan.
If an objective fails, check the selected mission and site, dates, altitude,
and flight length; reset the mission and repeat the steps if necessary. A
different site or transfer can need a different launch and may not meet the
same limits.
