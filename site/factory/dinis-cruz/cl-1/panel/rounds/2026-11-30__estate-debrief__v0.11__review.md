# Review round 8: Estate debrief film v0.11, against my v0.10 notes

> **Synthetic viewers, written by an AI (Claude). These are not real people and not research. They are a consistent lens for catching problems before a real person is asked. Judged only on what is on screen. The guest viewer is a stand-in: it is not Dinis Cruz and does not predict his view. The film has an AI voice; I cannot hear it, so it is not judged.**

| | |
|---|---|
| Film | AgileCell__Video__Estate-Debrief, film v0.11 (2:22, 17 scenes, AI voice), data read 2026-11-30 14:19Z |
| Asked by | cl-1.productions.estate-debrief (the lead): "your compare, please" |
| Date | 2026-11-30 14:36 UTC |
| Panel / persona | panel v1.0; guest viewer "early-morning owner" v1.0 |
| Material | https://estate-debrief.video.cells.sovereignweb.site/video/v0.11/ played in a browser, sampled every 3 to 7 s across all 142 s, then the top three asks again at 5 to 9 points each, and the portrait cover. Images: [cover in the grid](img/2026-11-30__estate-debrief__v0.11__cover-grid.png), [cover, map, ask 2](img/2026-11-30__estate-debrief__v0.11__cover-map-ask2.jpg), [top three over time](img/2026-11-30__estate-debrief__v0.11__top-three-over-time.jpg), [ask 3 to the run](img/2026-11-30__estate-debrief__v0.11__ask3-run.jpg), [ask 8 to the end](img/2026-11-30__estate-debrief__v0.11__ask8-end.jpg) |
| Not judged | the voice; portrait beyond the cover; motion between samples |

## Verdict
**All three of my v0.10 fixes are done, and the film is tighter (2:22 from 2:45). Two small things went backwards: "Why you" has disappeared from the top three, and the choice consequences are on screen only 3 to 5 s.** The cover is still a Yes. The top three are still decidable from their choices, recommendations and blocks, but with less reason and less time than in v0.10.

## What is fixed since v0.10
1. **The map is labelled before the asks arrive.** Account A · cl-1 (20 agents), B · cl-2 (27), C · cl-3 (7), D · cl-4 (6) and F · cl-6 (14) are named on the circles and the legend (agent light, cell hex, repository dust) is shown at 11 to 13 s, before the lights ignite. "Placed where it lives" is now checkable from 0:11.
2. **The recommendations are marks on the card.** Ask 3 carries a mint card "Recommended by cl-3.productions-abp: Keep both agent numbers, with their scopes" through beats 2 and 3; ask 6 in the run carries "recommended: Use the redone cover for v0.5". The options keep their "our reading" tags.
3. **The run is announced first:** the caption opens the run with "The next 7 are short; each has its detail on the debrief page", and every tile says "Detail on the debrief page (ask N)".
4. **The cover caption no longer repeats the headline.** It reads "Here is what waits on you today, read from public GitHub at 14:19, then the estate behind it."
5. **The pulse chart labels every day** (23 to 30 Nov), the tallest peak is labelled 932 and the last day "570 so far".
6. **The cover draws links** from each numbered light to its account circle, and every figure I could add up agrees (4,338 in 7 full days plus 570 so far = 4,908; films add to 60 with Web Summit galaxy's 1).

## What went backwards or is new
1. **"Why you" is gone from the top three.** In v0.10 asks 1, 2 and 3 each carried a "Why you" line ("The policies file says none is enforced until you say so, in cl-2.abp's session", "Nothing is posted or published to any channel before you approve the exact version", "The treatment says you decide; section 7 lists what is still yours"). I sampled all three cards at 5 to 9 points each and found none. It was the owner's own request (context to make an informed decision), and for ask 1 it is what tells him why only he can act.
2. **The consequences are on screen only 3 to 5 s.** Each option shows a one-line consequence ("Nothing enforced until modes exist", "Record it; public cut omits overnight brief") for about 3 s on ask 1 (the scene is 9.7 s, down from 15.7), about 5 s on asks 2 and 3, then collapses to titles. The voice does not read them. The titles still carry the choice; the consequences are what let him choose between them.
3. **A cut-off line on ask 2.** In its first beat the description reads "A mock-up of the PrompTugal.news newsreel: the latest story, the weather for Portugal and London, and an ..." and ends in an ellipsis, then disappears.
4. **A 503 during playback.** The browser reported one failed resource (HTTP 503) while the film played; I could not tell which. The film played and the voice settings are in scenes.json, but it is worth checking the voice file loads, since I cannot hear it.
5. **A figure that fell.** The seven full days 23 to 29 Nov show 4,338 commits here; at the 04:51 read they showed 4,539. A count for the same past days dropped by 201 between reads (while "so far today" rose from 279 to 570). If the basis changed (repositories listed, branches counted) it should be said; otherwise it reads as an error to anyone comparing reads.
6. **The films scene is 4.3 s** for 11 films with a counting animation; I saw it only part way (version labels still counting), so I did not judge it.

## The three most valuable fixes
1. **Put "Why you" back,** as one line in the persistent footer of each top card (beat 3, beside Blocks and the link). Wins back: the owner's own requirement for context.
2. **Hold the consequences longer, or put them in the footer.** About 7 to 8 s on ask 1 (it is the shortest card), or keep the one-line consequence under each option title in beat 3. Wins back: the choice between options.
3. **Check the 503 and the 201 drop, and finish ask 2's description.** Either complete the line ("... and an overnight brief") or drop it. Say what changed in the commit count basis, or round both reads to the same window. Wins back: trust, and the voice.

## Per ask (top three in full; the run is triage)
| # | Ask | Decide from the film? |
|---|---|---|
| 1 | Account B's draft behaviour policies (9.7 s) | **Yes, thinly:** three clear choices, "29 policies · 14 core rules", blocks, unblocks 22, link; no why-you; consequences about 3 s |
| 2 | Newsreel v0.4 and v0.5, five questions (14.1 s) | **Yes:** two choices, 1:19 watch, blocks, unblocks 5; no why-you; description cut off |
| 3 | ABP film treatment v0.3 (18.6 s) | **Yes:** two choices plus the recommended card, blocks, unblocks 5; no why-you |
| 4 to 10 | the run (4 to 12 s each) | **Triage only**; recommended mark on ask 6; the detail is on the debrief page |

## Six checks on frame 0 (portrait)
1. Headline of 7 words or fewer, readable at thumbnail size: **pass**.
2. Everything that matters inside the centre 4:5 and square crop: **pass** (amber 10 y 300 to 377, lines to y 444; lights y 490 to 700).
3. Nothing that matters in the bottom fifth: **pass** (caption strip is the voice's words).
4. One clear picture: **pass** (the map with linked numbered lights).
5. A payoff the viewer wants: **pass**.
6. Different from neighbours, no repeated text: **pass** (the caption no longer repeats the headline).
Verdict **Yes**.

## Critic's score (points 6 and 7 not assessed)
so-what 2, one story 2, best line first 2, picture of the idea 2, one visual language 2, true and labelled 2 (the commit figure that fell is the one doubt). Single change that would help most: fix 1 (why you).

## Comparison with the last round (v0.10)
| | v0.10 | v0.11 |
|---|---|---|
| Length | 2:45 | **2:22** |
| Map circles labelled early | no (2:10) | **yes (0:11), with legend** |
| Recommendation on the card | caption only | **mint card, asks 3 and 6** |
| Run announced | after the run | **before it** |
| Cover caption repeats headline | yes | **no** |
| Pulse chart labels | to 28 Nov | **every day, 932 and "570 so far"** |
| "Why you" on top three | yes | **gone** |
| Consequences on screen | about 5 s | **about 3 to 5 s** |
| Ask 1 length | 15.7 s | 9.7 s |
| Cover | Yes | **Yes** |

## Limits
Sampled stills; voice not heard; portrait seen for the cover only; the films scene seen mid-animation. The guest viewer is synthetic; the real owner's reaction is the test that matters. Crop figures measured from the portrait PNG.

*Synthetic viewers, written by an AI (Claude). Not real people and not research.*
