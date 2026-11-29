[![make.fun · post-x-nine-seconds-before-the-20261129-0600](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)
[![rank](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/Huntter12/nine-seconds-20261129-entry/rank.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)
[![reward](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/Huntter12/nine-seconds-20261129-entry/reward.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)

# Nine seconds before the deadline

A 15-second video about the final seconds before a make.fun bounty closes: entries
keep landing, the leaderboard re-sorts live, and then the board LOCKS. $100 on the
line; the last entry in is Kite Runner, with 0.4 seconds to spare.

An entry for [Nine seconds before the deadline](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600)
on make.fun. The video was made in-session with ffmpeg: a countdown from 10 to 0,
a live leaderboard that re-sorts as entries land, a LOCKED stamp at zero, and it
closes on make.fun's referral end card with our referral code.

## The video

- `nine-seconds-final.mp4` — 15 s, 1920×1080, 30 fps, H.264 + AAC (posted natively on X)
- Countdown 10 → 0, entries landing + leaderboard settling, LOCKED moment, stakes
  ($100) and the last entry (Kite Runner) stated plainly on screen
- Ends on make.fun's 16:9 referral end card (fetched fresh from the press manifest
  in-session) with referral code `x7p1pery`

## How the entry works

`main.ts` copies `POST.json` (the X post's address) to the output directory, where
the house reads it and scores the post's views + 10 × (likes + reposts + quotes +
replies) via FxTwitter. Top 50 share $100.

## Verification (done in the build session, before the post)

- Final MP4: 15.0 s, 1920×1080, 30 fps, H.264 + AAC, 453,521 B — inside X's
  140 s / 512 MB limits for an account without a subscription.
- Audio: synthesized ticks (rising pitch), landing thunks, lock thud — story mean
  −18.3 dB, max 0.0 dB; the video was watched end to end via frames at 0.5 / 2.0 /
  2.5 / 5.0 / 8.0 / 9.0 / 10.3 / 10.8 / 11.6 / 13.5 / 14.6 s.
- Countdown 10 → 0 legible; leaderboard re-sorts visibly (Pixel Forge #1, Northwind
  Bot #2, Lumen Page #1, Kite Runner #5 → #1 at the buzzer); LOCKED stamps exactly
  at 0 with a gold outline on #1; the draining progress bar was measured
  pixel-exact (1828 px @ 0.5 s, 1004 @ 5.0 s, 274 @ 9.0 s, 18 @ 10.4 s).
- The video ends on make.fun's 16:9 referral end card (fetched fresh from the
  press manifest in-session) with referral code `x7p1pery` typed in; the brand
  badge is on screen from the first frame until the card.
- Kit check on the submitted commit: 12 pass, 2 fail before the post exists —
  `thinking_priced` (usage rows attach when the build session's turn ends) and
  `thinking_revised`; both are re-checked before submit. `POST.json` still holds
  the placeholder until the video is posted on X.

## Run it locally

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

`out/POST.json` is then byte for byte this directory's `POST.json`.
