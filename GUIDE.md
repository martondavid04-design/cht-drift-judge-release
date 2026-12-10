# CHT Drift Judge – guide

CHT Drift Judge is a drift scoring and judging system for Assetto Corsa (Custom Shaders Patch). It scores runs by the
Drift Masters 2025 rules, measures tandems, and runs competitions: qualifying, bracket, battles, judges' votes. It
comes with a broadcast view, Discord pictures, a shared TOP list and a championship.

Magyarul: [UTMUTATO.md](UTMUTATO.md) · Licence agreement: [LICENSE_AGREEMENT.md](LICENSE_AGREEMENT.md) · Privacy:
[PRIVACY.md](PRIVACY.md)

## 1. What you get with the purchase

An e-mail with:
- your **community id** (e.g. `drift-club`): your runs, TOP, ghosts, layouts, competitions and Discord messages live in
  it; no other community sees them;
- the **licence key**: it goes on the server, or into the program without a server;
- the **owner key** (secret): it sets Discord and the language in the program.

Both keys are yours. Do not pass them on (see 12).

## 2. Installing on a server

You do not upload anything. Every server uses the same public link; the key tells whose it is.

1. Open the server's CSP settings:
   - **AssettoServer:** `cfg/csp_extra_options.ini`
   - **Content Manager server:** the CSP extra options part of the server preset
2. Add (your own key goes into the `licence` line):

   ```ini
   [SCRIPT_1]
   SCRIPT = 'https://raw.githubusercontent.com/martondavid04-design/cht-drift-judge-release/main/online/cht_drift_judge.lua'
   licence = 'YOUR-LICENCE-KEY'
   ```

   If there is a `[SCRIPT_1]` already, use the next free number (`[SCRIPT_2]` …).
3. Restart the server. Players get the program when they join. Main window: Ctrl+Shift+D, HUD: Ctrl+Shift+H.
4. Check: in the program Settings → Community and Discord: “This copy belongs to the community …”. If there is a
   “Licence-less mode” strip at the top of the main window, it says why.

Updates come by themselves: the server always delivers the newest program (players just rejoin).

### More server settings (optional, same section)

| Line | Meaning | Default |
| --- | --- | --- |
| `layout = 'Name'` | the layout to load on this track | the first found |
| `judges = '7656…, 7656…'` | the judges' Steam IDs (comma separated) | – (the server admin can also assign them in game) |
| `broadcasters = '7656…'` | the broadcaster PC(s) Steam ID | – |
| `pilotScores = 0` | only judges and the broadcaster see the score (competitions) | 1 (pilots see it) |
| `sendResults = 0` | runs are not sent to the other PCs | 1 |
| `showWelcome = 0` | no short welcome on joining | 1 |
| `upload = 0` | runs do not go to the shared sheet (no TOP, no ghosts) | 1 |

## 3. Without a server (installed app)

For practice or making layouts without a server:
1. Download the zip from the release page (`dist/CHT_DriftJudge_v….zip`).
2. Unpack it into the Assetto Corsa main folder (where `acs.exe` is), or drop it on the Content Manager window.
3. In the program: Settings → Community and Discord → **Licence key (for use without a server)** → type the key → Check.

## 4. First setup (the community owner)

In the program: **Settings → Community and Discord**.
1. **Owner key:** type it and press Enter (or **Get the state**). Ticking “Remember on this PC” keeps it on this PC, and next
   time the channels' state loads by itself.
2. Under each channel's field you always see **what is set** (the address shortened, the channel's name) and whether the
   last message went out.
3. **Discord channel webhook:** in Discord channel settings → Integrations → Webhooks → New webhook → Copy webhook URL.
   Paste it into:
   - **TOP channel:** TOP 5, track record (one message per track: if the same pilot improves again within an hour, the picture is updated quietly; if someone else breaks it, the old message is deleted and a new one comes), weekly summary;
   - **Competition channel:** announcement, qualifying, bracket, final result.

   Each channel is saved by the **Save** button next to its field (or Enter): the sheet asks Discord whether the webhook
   exists and sends a test message – the result shows under the field at once (“✓ Saved. The test message arrived…”, or in
   red, what is wrong). An address that is not a webhook address is not even sent. **Test message:** another one;
   **Switch off:** no more messages go to that channel.
4. **Language of the pictures** (Magyar / English), **Pictures** on/off (off: a text card), **TOP message**: per track or
   one shared. A click saves it to the shared sheet at once (for every PC of the community); under it you see what the
   sheet has now. With English the test message is English too.
5. **Changing a channel:** the new webhook address into the field, **Save** – it replaces the old one. With a wrong or
   empty address Save tells why it did not save.
6. **Server chat language:** the program's messages in the server chat (competition, old program warning) – per PC; the
   race director's PC counts.
7. **Logo at the top of the HUD:** your community's logo picture address (`https://…png` or `jpg`; right-click the
   picture → Copy image address) → **Save**. Every PC of the community shows it at the top of the HUD in place of the
   “CHT DRIFT HUD” title (on their next join; on this PC at once), with a preview below. **Delete:** the title again.
   The Facebook picture uses this logo too.

Every change goes to the shared sheet's log (the webhook address masked).

## 5. Roles: judges, broadcaster

- **Admin view and user view:** the server admin (the server's Admins list, or `/admin <password>` in the chat) sees
  everything; the pilots do not see the Track tab, the Drivers tab, managing the competition and the advanced settings
  (scoring, Community and Discord, Advanced). With the **View** button in the top row the admin can see what the pilots
  see.
- The server admin assigns the judge or broadcaster role in game, in the **Drivers** tab (or with the `judges` /
  `broadcasters` lines in the server settings).
- Judges see the scores, vote in battles and can deduct. The broadcaster PC gets a full-screen broadcast view (Settings →
  Broadcast HUD).

## 6. Layouts

- The server's layout loads by itself.
- Make your own in the **Track** tab in 7 steps (free camera: F7). “Upload for everyone”: every PC of your community gets
  it.

## 7. Running a competition

In the **Competition** tab the race director (server admin or a judge):
1. qualifying (2 runs per pilot, the better counts; two rounds: everyone's 1st run first, then everyone's 2nd run in the
   same order; the order is the reversed championship standings, otherwise drawn);
2. bracket (Top 4–32);
3. battles: arm the run, or the pilots stand in the LEAD and CHASE boxes (3-2-1-GO); the 2nd run comes by itself;
4. judges vote (A / B / One More Time). While voting, the pair's two runs play by themselves on the judges' PCs in 3D,
   with the real cars, and from above.

Standings and the final result go to the Competition channel (if set). During the competition everyone's screen shows
who runs now and who is next. **Close the competition for everyone** closes it on every PC.

In the Competition tab's **Settings** the competition's settings can be saved as a **template** (loaded with one click
next round), and the **tandem thresholds** are set there too (① door, ② mirror, the 2 / 5 m bands, the suggestion's
weights) – the same on every PC during the competition. If the race director's PC is silent for 30 s, the next judge's PC
offers to take over. The broadcast shows the call to the start („CALLED · 3-2-1”) and, in qualifying, how many points
are needed to go through.

## 8. Practice

- **Live tab:** score, angle, zones during the run; tandem practice in pairs (the pairs go to the shared sheet, with a
  tandem practice ranking). Crossing START with someone within 15 m, the program measures it as a tandem by itself; after
  the run a proximity graph shows where the chase fell back.
- **Solo tandem:** a ghost car of an earlier run leads, you chase (yours, the followed pilots’, or anyone’s in your
  community). With start boxes the ghost stands in the LEAD box: stand next to it in the CHASE box, and after 3-2-1 you go
  together. Standing in alone, after 4 s your best run becomes the ghost by itself.
- **Result tab:** run details, map, 3D replay; personal best per car; zone statistics from this PC or from the shared
  sheet. After a zero run the 5 seconds that caused it replay by themselves in the corner of the screen.
- **Hotkeys for judges:** Ctrl+Shift+1 camera on the LEAD, Ctrl+Shift+2 on the CHASE, Ctrl+Shift+V on your own car.
- **TOP:** your community's best per track.

## 9. Updates

On a server they come by themselves. For the installed app the version is shown at the bottom of the main window; with a
newer zip just overwrite (settings, layouts and runs stay).

## 10. Troubleshooting

| Problem | Solution |
| --- | --- |
| “Licence-less mode” strip | The strip says why. On a server the `licence` line is missing or wrong; without a server the key goes into Settings. Without internet everything works for 7 more days. With a suspended licence write to the seller. |
| The program does not appear on the server | The `[SCRIPT_…]` part, the link and the quotes must be exactly as in section 2; then restart the server. |
| The TOP does not show | It needs internet and a valid (non-zero) run on the track; a few minutes after a new run. |
| The Discord setting is not saved | The owner key comes first. Each channel's webhook is saved by its own Save button (or Enter), with a test message; under the field you see what is set and, if something is wrong, why. |
| The layout does not load | Track tab → step 1: the server's layouts. If empty, none is uploaded, or there is no internet. |
| The score differs on two PCs | The official score is the pilot's PC's; once it arrives, every PC shows it. |
| The game slows down | Settings → Advanced: performance and error log. Switch off what you do not use, or the track drawing (Ctrl+Shift+Z). |

## 11. Help

- In the program: **Info tab → I need help**. The answer comes at once from the known solutions, and the question (with
  the error log) also reaches the seller.
- Or reply to the e-mail you got with the purchase.

## 12. The licence rules in short

- One licence belongs to **one community**: its servers and members.
- Passing on, sharing or selling the program, the licence key or the owner key is **forbidden**, and so is reverse
  engineering or modifying the program.
- Every use can be traced: the server address, the program version, the licence key.
- On a breach the licence can be **suspended without a refund**.
- Details: [LICENSE_AGREEMENT.md](LICENSE_AGREEMENT.md).

## 13. Data

The program sends the runs' data (driver name, Steam ID, car, track, score, the run's recording), the logins and the error
log to the shared sheet. Recordings are deleted after 60 days, the bests stay. Details: [PRIVACY.md](PRIVACY.md).

© 2026 buberix · All rights reserved.
