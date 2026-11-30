# Venus to Mercury

[Wiki home](https://github.com/rsparkyc/sendit/wiki)

This walkthrough starts with a fresh **10. Venus to Mercury** campaign
mission and uses the transfer planner to make a complete flight: a departure
toward Venus, a refined Venus flyby, and a second burn after Venus that aims
the spacecraft at Mercury. It follows the same steps as the
[Venus flyby](https://github.com/rsparkyc/sendit/wiki/Venus-flyby) tutorial,
then adds one burn. The game replays your plan automatically after edits; wait
for replay and refinement to finish before judging the result.

Want to skip ahead? [Open the finished flight](https://sendit.ryancaskey.com/#m=venus-to-mercury&p=UwICAOpiqHY4Cwbn9fDNQQAAAAAYioJBu73X2d982z0CB2VxdWF0b3IGOAsG5_XwzUHzm9xKMzNZQAAAAAAAaghBAAAAAADggEAAAAAAAAArQAAAAAAAAAAAAwAAAACswBJBAAAAAICc1kABAAAAAGCtT0HNzMzMzBx1QAAAAACAmtZAAAAAAAAYokABAAAAAAA4-EAAAAAAACh8QAAAAAAA4JVAAAAAAADAkkABAAAAAABAn0AAAAAAAAB0QAIAAABANQzoWuRAFyu3yipEeEABAOonq-s6_-8_Li8hT5cSjD-dAIGdgTotvwEFZWFydGgAQI5qbTpeakEyDzT5JBIVQAEAdCGZGJudxT_y4GU3PF_uPzuIc8-qAtG_AQVlYXJ0aA) in the game. The link
was made with the current game version and may stop matching these steps
after a physics update.

## 1. Choose the mission

1. Open the **Mission** tab and select **10. Venus to Mercury**. If you
   already have an edited plan for this mission, **Reset plan** returns it to
   the mission defaults after confirmation and discards your current plan.
2. In **Start**, leave the default **Equatorial reference site** and 200 km
   parking altitude. The planner will set the liftoff time and azimuth later.
3. Keep the default flight length of 450 days in **View**. The allowed time
   to accomplish the objective is shorter than the total replay length.

The goal is to fly past Venus at **300–200,000 km altitude**, then past
Mercury at **200–50,000 km altitude** and under **13 km/s**. For the
equatorial site, the displayed limits are **14,830 m/s** total delta-v,
including ascent, and **386 days** to the Mercury flyby. Other sites have
different limits.

## 2. Find a transfer to Venus

1. Open **Nodes**, then **Transfer planner…**.
2. On the **Transfer** tab, the planner fills in **Earth** for From and
   **Venus** for To, and suggests dates around the next Earth-to-Venus window
   (departing 2031-10-20 to 2031-12-18). The minimum-C3 transfer in that
   window does not lead on to Mercury, so replace the dates with this narrow
   window (your browser may display them in a different format):

   | Field | Date |
   | --- | --- |
   | Depart from | 2031-11-03 |
   | Depart to | 2031-11-05 |
   | Arrive from | 2032-03-25 |
   | Arrive to | 2032-03-27 |

3. Leave **Show** on **Departure C3**, click **Compute porkchop**, and then
   **Select minimum**.

![Transfer planner showing the selected Earth-to-Venus transfer in the narrow date window](https://raw.githubusercontent.com/wiki/rsparkyc/sendit/images/mercury-porkchop.png)

The selected transfer should depart **2031-11-03**, arrive at Venus
**2032-03-27**, and have C3 near **45.49 km²/s²** (arrival v∞ 13.54 km/s).
The window is narrow on purpose: these dates pin the transfer, so the
minimum lands in a corner of the chart.

The **Flyby chain** tab can suggest rough dates for a sequence: enter
`earth venus mercury` in **Bodies**, three dates in **Dates**, and click
**Search dates**. It is only a two-body plausibility check. In this example
it proposed 2031-10-25, 2032-03-25 and 2032-09-24; the dates in the table
above were found by trying a few nearby windows in the real N-body replay
and keeping the one that passed closest to Mercury.

## 3. Insert the departure and refine the Venus flyby

1. Scroll down in the planner to **Use this transfer**. Leave the suggested
   parking inclination (**10.8°**) and click **Insert departure burn**. The
   planner chooses the last allowed launch opportunity before departure, sets
   the launch time and azimuth, and creates a maneuver node on the Atlas V
   upper stage. In this example liftoff is **November 2, 12:40 UTC**, at
   azimuth **100.80°**, and the departure burn of about 5,121 m/s follows
   about eleven and a half hours later.
2. Under **Refine to a flyby**, enter **199000** for altitude in km, set
   **Pass** to **Retrograde**, and click **Refine**. Wait for the result.

![Refined Venus flyby at 199,000 km on the retrograde side](https://raw.githubusercontent.com/wiki/rsparkyc/sendit/images/mercury-refine.png)

A successful result reports a replayed closest approach to Venus of about
**198,998 km altitude** on **2032-03-26**, at T+145 days. This is a distant
pass, just inside the objective's 200,000 km limit, but it bends the path
enough: after this refinement the replay passes Mercury at about 332,000 km.
For these dates, a 150,000 km retrograde pass ends about 968,000 km from
Mercury, and the other pass sides end further away still.

## 4. Aim at Mercury

Rather than re-aim the departure, add a small burn after the Venus flyby and
aim that one at Mercury.

1. Click **Close planner**. In **Nodes**, click **+ Node at cursor**. In the
   new node's **Time** field, type **T+160d** and press Enter. Node #2 is now
   15 days after the Venus flyby.
2. With node #2 selected, click **Target flyby…**. The planner opens on the
   **Target flyby** tab with burn #2 selected. Set **Body** to **Mercury**,
   enter **10000** for altitude in km, leave **Keep current side**, and click
   **Target this flyby**.

![Target flyby result: burn #2 aimed at Mercury at 10,000 km](https://raw.githubusercontent.com/wiki/rsparkyc/sendit/images/mercury-target.png)

The corrector turns burn #2 into a burn of about **134.6 m/s** and reports a
replayed closest approach to Mercury of **10,000 km altitude** on
**2032-09-27**, at **12.40 km/s**. The first stage of the corrector says “not
converged” and then converges on a restart; judge the flight by the final
replay result and the mission objectives.

## 5. Check the mission

Click **Close planner**, then open **Results** or **Mission**. Wait until the
full replay finishes. The top bar should say **Mission complete**, and all
three objective checks should be green.

![Results showing mission complete and all three Venus to Mercury objectives satisfied](https://raw.githubusercontent.com/wiki/rsparkyc/sendit/images/mercury-results.png)

For this example, the replay shows a Venus closest approach of **198,998 km**,
then a Mercury closest approach of **10,000 km** at **12.40 km/s**. Total
delta-v is **14,639 m/s** (9,350 m/s ascent plus 5,289 m/s flown), and the
Mercury flyby comes after about **330 days**. The full flight still runs to
450 days: the time objective measures time to the Mercury flyby, not the end
of the replay. Values can vary slightly with rounding or game updates.

Both burns are fired by the Atlas V upper stage, which still has propellant
after the departure; the probe's own 484 m/s is left unused. The margin is
small: 191 m/s under the delta-v limit. If you move node #2 or change the
target altitude, check the delta-v objective again.

Use the timeline to scrub through the replay and **Events** to inspect the
two closest approaches. [This finished flight](https://sendit.ryancaskey.com/#m=venus-to-mercury&p=UwICAOpiqHY4Cwbn9fDNQQAAAAAYioJBu73X2d982z0CB2VxdWF0b3IGOAsG5_XwzUHzm9xKMzNZQAAAAAAAaghBAAAAAADggEAAAAAAAAArQAAAAAAAAAAAAwAAAACswBJBAAAAAICc1kABAAAAAGCtT0HNzMzMzBx1QAAAAACAmtZAAAAAAAAYokABAAAAAAA4-EAAAAAAACh8QAAAAAAA4JVAAAAAAADAkkABAAAAAABAn0AAAAAAAAB0QAIAAABANQzoWuRAFyu3yipEeEABAOonq-s6_-8_Li8hT5cSjD-dAIGdgTotvwEFZWFydGgAQI5qbTpeakEyDzT5JBIVQAEAdCGZGJudxT_y4GU3PF_uPzuIc8-qAtG_AQVlYXJ0aA) opens the
same plan in the game. **Copy share link** in Results saves a link to this
plan. If an objective fails, check the selected mission and site, dates, the
Venus altitude and pass side, and the time of node #2; reset the mission and
repeat the steps if necessary. A different site or transfer can need a
different launch and may not meet the same limits.
