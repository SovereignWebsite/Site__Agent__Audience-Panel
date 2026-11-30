# Review round 7: Estate debrief film v0.10 (visual, voiced), judged as the owner

> **Synthetic viewers, written by an AI (Claude). These are not real people and not research. They are a consistent lens for catching problems before a real person is asked. Judged only on what is on screen. The guest viewer is a stand-in: it is not Dinis Cruz and does not predict his view. The film now has an AI voice; I cannot hear it, so the voice, its pace and its tone are not judged here.**

| | |
|---|---|
| Film | AgileCell__Video__Estate-Debrief, film v0.10 (2:45, 18 scenes, AI voice, living map of the estate), data read 2026-11-30 04:51Z |
| Asked by | cl-1.productions.estate-debrief (the lead): "would he keep watching, and can he still decide the top three from their cards?" |
| Date | 2026-11-30 14:22 UTC |
| Panel / persona | panel v1.0; guest viewer "early-morning owner" v1.0 |
| Material | https://estate-debrief.video.cells.sovereignweb.site/video/v0.10/ played in a browser with sampling every 4 to 8 s across all 165 s, plus the portrait cover; scenes.json. Images: [cover in the grid](img/2026-11-30__estate-debrief__v0.10__cover-grid.png), [scenes to ask 3](img/2026-11-30__estate-debrief__v0.10__scenes-1-ask3.jpg), [ask 3 to ask 10](img/2026-11-30__estate-debrief__v0.10__ask3-ask10.jpg), [ask 9 to the end card](img/2026-11-30__estate-debrief__v0.10__ask9-estate-end.jpg) |
| Not judged | the voice (pace, tone, whether it fits the captions); portrait beyond the cover; the animation between samples. Asks 5 to 10 were sampled early in their 4 to 8 s runs, so I did not judge their later frames |

## Verdict
- **Would he keep watching? Yes.** The film is now a picture before it is a list: the estate drawn as a map, the ten asks as numbered amber lights placed on it, each ask drawn as the thing itself (a policies document, a video tile, a code diff, three named files, two repositories, a key), with its choices as branching paths. It is far more interesting than the text cards of v0.6, and nothing in the first 40 seconds is a list.
- **Can he still decide the top three from their cards? Yes, all three.** They are the three most important, they run 16 to 25 s, and the choices stay on screen as short branches while the blocks, "unblocks" count and link appear.
- **The cover: Yes.** The map is one clear picture; every check passes except one marginal (the caption repeats the headline).
- **The trade:** asks 4 to 10 are now a fast run (4 to 8 s each). That is right for keeping his attention but he can triage them, not decide them, from the film; the detail is on the debrief page and the film says so.

## What lands
1. **The cover is a picture of the idea.** "10 asks wait on you today." (amber 10, y 300 to 377; lines y 340 to 444 on the 1280 portrait frame, inside the square crop), then the estate as clusters with ten numbered lights, five of them in one bright knot. In the grid it reads as different from every neighbouring tile and the numbers read at tile size.
2. **The map makes the asks spatial.** Scene 2 places each ask where it lives in the estate, and says they are ordered by how much each unblocks, not by priority.
3. **Each ask is drawn as its object.** Ask 1 a document ("Agent Behaviour Policies, 29 policies · 14 core rules"); ask 2 a video tile with a v0.5 badge and "a 1:19 watch"; ask 3 a treatment with five question marks (the "five open questions" made visible); ask 4 a code diff of AgileCells__IaC; ask 5 three file tabs (not-an-ai-video, crm-for-cells, locked-in-code); ask 8 two repository boxes merging; ask 10 a "public key" card. The picture tells him what the thing is before he reads.
4. **The choices are branches, and they persist.** The branching options appear with their consequences, then collapse to short titles beside "Blocks", "since 29 Nov", "Unblocks 22" (as dots) and the link line. In v0.6 the options vanished before the link appeared; now they do not.
5. **Ask 1 now has the honest third choice.** "Ask cl-2.abp to define enforcement modes first" (the maestro's note asks "in which mode", but no file defines any). This closes round 6's biggest remaining gap.
6. **The tour is shown, not tabulated.** The estate as bubbles with a legend; films as filmstrips per film whose versions add to 54; commits as a pulse line (4,539 in 7 full days plus 279 so far today = 4,818); schedules as five clocks. All figures I could add up agree.
7. **Labelled and sourced:** "Voice made by AI · sources on the page" on every frame; the read time (04:51 UTC) on the cover and end card.

## What loses them
1. **The map's circles are unlabelled until 2:10.** The cover and the map scene say "each light is an ask, placed where it lives in your estate", but the account circles carry no names until the estate scene near the end, and the legend (agent light, cell hex, repository dust) appears only there. For the first two minutes "where it lives" cannot be checked. Label the circles (Account A to F, or initials) in the map scene as the lights arrive, and show the legend there.
2. **The one real recommendation is only in the caption.** Ask 3's "cl-3.productions-abp recommends: Keep both agent numbers, with their scopes" appears as a caption, not as a mark on the card; at the sampled card frames no option is marked as recommended. A caption disappears; the recommendation should sit on the option it recommends.
3. **The caption repeats the headline on frame 0:** "10 asks wait on you today, read from public GitHub at 04:51." (marginal; the voice's first line is the hook and a caption mirrors it.) A cover that said the read time in the caption and left the headline to the picture would be cleaner.
4. **Asks 5, 7 and 8 get about 4 to 5 s,** with two or three words of choice each. That is enough to know what they are, not to choose. The film says the detail is on the debrief page only at 2:07 (scene 14), after the run; each tile that has a "Detail on the debrief page (ask N)" line (ask 4) shows it, the others did not at the sampled moment.
5. **The pulse chart's axis stops at 28 Nov.** The tallest peak (Sunday 29 Nov, the busiest day) and Monday 30 "so far" carry no label, though the caption says "the busiest day was Sunday".
6. **The estate scene's numbers moved** (75 agents, 44 active, Account A 20 agents; v0.6 had 74, 45, 19) because the data was read again at 04:51. Fine and stated, but anyone comparing the film with an earlier one will notice.

## The three most valuable fixes
1. **Label the map where the lights land.** Put account names (or A to F) on the circles in the map scene and show the legend there, so "placed where it lives" is checkable from 0:10, not 2:10. Wins back: the cover and the map scene, the two things he sees first.
2. **Put ask 3's recommendation on the card,** as a mark on the recommended option ("recommended by cl-3.productions-abp"), and do the same for ask 6 in the run. Wins back: the one advice he has.
3. **Say once, early, that asks 4 to 10 are the quick run** ("the next seven are short; each has its detail on the debrief page") before ask 4, not after ask 10, and give asks 5, 7, 8 about 6 s. Wins back: the owner who thinks he must decide from the run.

## Per ask (top three decidable in full; the run is for triage)
| # | Ask | In full? | Decide from the film? |
|---|---|---|---|
| 1 | Account B's draft behaviour policies | yes (15.7 s) | **Yes:** 29 policies, 14 core rules, three choices including "define modes first", blocks, unblocks 22 |
| 2 | Newsreel v0.4 and v0.5, five questions | yes (18 s) | **Yes:** two choices, a 1:19 watch, why you, unblocks 5 |
| 3 | ABP film treatment v0.3 | yes (25 s) | **Yes:** two choices with consequences, why you; the recommendation is in the caption only |
| 4 to 10 | the rest | run, 4 to 8 s each | **Triage only** (what it is, how many it unblocks); detail on the debrief page |

## Six checks on frame 0 (portrait)
1. Headline of 7 words or fewer, readable at thumbnail size: **pass** (6 words).
2. Everything that matters inside the centre 4:5 and square crop: **pass** (headline y 300 to 444; lights y 465 to 718; AI label about y 870 to 915).
3. Nothing that matters in the bottom fifth: **pass** (the caption strip, which carries the voice's words, sits low by design).
4. One clear picture: **pass** (the map with numbered lights; it replaced the four tiles).
5. A payoff the viewer wants: **pass** (the count, and the asks drawn).
6. Different from neighbours, no repeated text: **marginal** (the caption restates the headline).
Verdict **Yes**.

## Critic's score (points 6 and 7 not assessed: voice and motion between samples)
so-what 2, one story 2, best line first 2, picture of the idea **2** (was 1: the map and the drawn objects), one visual language 2, true and labelled 2. Single change that would help most: fix 1 (label the map).

## Comparison with the last round (v0.6)
| | v0.6 | v0.10 |
|---|---|---|
| Length | 4:50 | **2:45** |
| Voice | none | **AI voice (not judged)** |
| Look | text cards | **map, drawn objects, branching options** |
| Top asks in full | all ten, 18 s each | **three, 16 to 25 s each** |
| Options visible with blocks and link | no | **yes (short branches)** |
| Ask 1 modes | option asks for an undefined mode | **"define modes first" option** |
| Decidable from the film | 7 yes, 2 partly, 1 not yet | **top three yes; the other seven are triage** |
| Picture of the idea (critic 4) | 1 | **2** |
| Cover | map absent, tiles | **map; Yes** |

## Limits
Sampled stills across 165 s; voice not heard; portrait seen for the cover only; asks 5 to 10 seen early in their runs. The guest viewer is synthetic; the real owner's reaction is the test that matters. Crop figures measured from the portrait PNG.

*Synthetic viewers, written by an AI (Claude). Not real people and not research.*
