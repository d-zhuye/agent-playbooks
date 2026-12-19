# Countdown audio cuts out on a phone

- Seen: 2026-12-18, while-we-wait
- What happened: The owner heard uneven ticking on a phone across two implementations even though timing tests passed.
- Tried: Playing each hit on a JavaScript timer, then changing the speed of a short native loop during playback → both sounded inconsistent on the phone.
- Tried: Rendering a full track per pace setting and playing once from the elapsed position → decoded tracks had no missing ticks and tests showed no mid-play updates. Phone listening is pending.
- Status: open
