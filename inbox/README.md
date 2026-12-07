# Inbox — publisher requests for upcoming issues

Check this folder before building the next issue of either magazine, then move handled
items to the "Done" section with the issue number.

Standing note from the publisher (11 Oct 2026): every image they send for the magazines
comes with permission to use it. Save it here, credit it in photos.json
(`{"credit": "... used with permission"}`), and ask the publisher who to credit if it's unclear.

## For the next Touchline

### 1. "Front Three Face-Off" (requested 11 Oct 2026)
The publisher sent a social-media graphic comparing club front threes' goals + assists:

| Club | Goals | Assists | (as shown on the graphic) |
|---|---|---|---|
| Barcelona | 23 | 13 | |
| Chelsea | 15 | 12 | |
| Bayern Munich | 15 | 7 | |
| Real Madrid | 10 | 7 | |

- **Permission granted (11 Oct 2026):** the publisher asked the creator, **Jules Kiano**, who
  gave permission to use the original graphic. Saved as `inbox/front-three-jules-kiano.jpg`.
  Use it in the article (copy into `issues/NNN/img/`) with the credit
  **"Graphic: Jules Kiano, used with permission"** (photos.json `{"credit": ...}`).
- Alongside it, build our own version: a Touchline-style SVG comparison (bars or stacked goals/assists),
  plus Manchester United's front three for comparison (subtle United angle), and Wikimedia
  Commons photos of the players where available.
- Re-check every number at build time from proper sources (BBC Sport / ESPN / club sites):
  the graphic doesn't say which competitions or dates it covers, so state ours clearly
  (e.g. "all competitions this season, to <date>").
- Work out which three players each club uses as its front three from current line-ups.

### 2. Barcelona's winning start: record watch (requested 11 Oct 2026)
Graphic: "Longest winning start to a LaLiga season" (ESPN FC), saved as
`inbox/barca-winning-start-espnfc.jpg` (cropped to just the graphic). The publisher says they
have permission. Credit: **"Graphic: ESPN FC, used with permission"** (confirm wording with the
publisher if they say otherwise).

What it shows: Real Madrid 1968-69 hold the record with 9 straight wins (won the league);
8-win starts: Barcelona 2026-27, Barcelona 2013-14 (runners-up), Atlético 2013-14 (won),
Real Madrid 1987-88 (won), Real Madrid 1961-62 (won).

- Use it in the La Liga article as a "record watch" feature: Barça are one win from equalling
  the record. Their next league game is Real Betis away (Sat 17 Oct), then El Clásico (25 Oct).
- At build time, check the latest result: if Barça beat Betis, the story becomes "record
  equalled, and next up is Real Madrid of all teams, with the record on the line".
- Re-check the historical list against a second source before printing it in our own words.

### 3. "The craziest half ever?": AIK 5-6 Brommapojkarna (requested 11 Oct 2026)
A short, fun article (one page) on this absurd Swedish game. The publisher sent the scoreline
graphic (goal-by-goal list, full time 5-6) **with permission**, saved as
`inbox/aik-brommapojkarna-5-6.jpg`. Use it with the credit **"Graphic: used with permission"**
(ask the publisher for the creator's name). Next to it, draw our own Touchline-style SVG,
such as a "scoreline rollercoaster" chart of the lead swinging back and forth.

Facts found on 11 Oct 2026 (re-check against a full report at build time):
- Allsvenskan, round 23, Sat 10 Oct 2026, Strawberry Arena, Solna (AIK at home).
- **0-0 at half-time, then 11 goals in the second half.**
- 0-1 Simon Strand 48' · 1-1 Abdihakin Ali 55' · 1-2 Kamilcan Sever 59' · 1-3 Wilmer Odefalk 61'
  · 1-4 Sever 65' · 1-5 Anton Kurochkin 70' · 2-5 Taha Ayari 73' · 3-5 Sixten Gustafsson 81'
  · 4-5 Gustafsson 83' · 5-5 Johan Hove 90'+7 · **5-6 Mads Hansen 90'+9** (assist Oliver Zandén).
- AIK came back from 1-5 down to 5-5 in stoppage time, then lost two minutes later.
- Claims to verify before printing: a new Allsvenskan record for goals in one half, and BP's
  first ever Allsvenskan win over AIK (both from bollsvenskan.se only so far).
- Angle: a "you had to be there" story. Anyone who left at 1-5 (70') missed 5 more goals
  (tie it to the Sydney FC "stay to the final whistle" message). Add a "what would you have
  done at 1-5?" box and Word Watch words such as *pandemonium*, *capitulate* and *improbable*.

### 4. "Trophy cabinet": A-League era major trophies (requested 13 Oct 2026)
The publisher sent a graphic (with permission), "Clubs Major Trophies so far in the A-League era (2005-2026)", saved as `inbox/aleague-trophies.jpg`. Credit: **"Graphic: used with permission"** (ask the publisher for the creator's name).

As shown: Sydney FC 11 (including an OFC Champions League and an Australia Cup), Melbourne Victory 9, Central Coast Mariners 7 (including the AFC Cup), Adelaide United 6, Melbourne City 6, Brisbane Roar 5, Newcastle Jets 3, a dark-blue club 3 (including an OFC trophy; identify it), Western Sydney Wanderers 2 (including the AFC Champions League), Macarthur FC 2 (both Australia Cups), Western United 1, Perth Glory 1, a light-blue club 1 (Australia Cup; identify it), Wellington Phoenix 0.

- **Angle:** Sydney FC, the local focus, have the most major trophies of any club in the A-League era. Make it a proud Sydney FC feature ("the trophy cabinet you can go and see": tie it to going to games this season).
- **Before printing, verify every count** against a proper source (A-Leagues/Football Australia honours lists, Wikipedia club honours):
  - which trophies count as "major" (Premierships = plates, Championships = Grand Finals, Australia Cup, AFC/OFC);
  - whether the graphic includes the 2025-26 season;
  - the two clubs not identified above.
- Draw our own Touchline SVG to go with it: a Sydney FC-focused trophy shelf, split by trophy type (Premierships, Championships, cups, continental).

## Done

- **cj002, Ali-A screenshots (7 Dec 2026).** The publisher confirmed full permission to use
  screenshots from Ali-A's video "Fortnite Infinite Is HERE! (Everything New)" (the creator
  encourages it). Used throughout Chug Jug issue 002, cropped to leave out the face-cam, and
  credited **"Screenshot: Ali-A, used with permission"** in photos.json. The video itself
  is kept out of the repo. Chug Jug issue 003 (science special) reuses screenshots from the
  same video under the same permission and credit.
- **cj002, collaboration art (7 Dec 2026).** The publisher confirmed permission to show
  collab characters (Thor and the Marvel weapons, Shakira, Drake, Star Wars). Added official
  renders, news art and screenshots to cj002, credited "Image: Epic Games / Fortnite, used
  with permission". Recorded as a standing rule in CLAUDE.md (horror collabs still skipped).
