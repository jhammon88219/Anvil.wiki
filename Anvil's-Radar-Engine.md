# The story of the radar engine

Most weather apps show you a radar picture somebody else made. Anvil makes its own, from the same raw Level II data
the NWS radars send out. This is how that came to work, including the parts that didn't.

## Why decode it yourself?

I wanted Anvil to stand on its own. Decoding the radar on your own PC gives me more freedom in what it can do, and
it takes out a middleman that can fail. I worked on getting the returns right first, then put a lot of effort into speed.

My favorite part is that the past and the present share one engine. A storm from 2011 in PastCast is decoded, dealiased
and drawn by the same code as the one outside your window in NowCast.

I'm not trying to replace RadarScope. I want Anvil to look and feel professional, and to be something that everyday
users, weather enthusiasts and real meteorologists all enjoy.

The catch is that everything between the radar's file and the screen becomes your job.

## V1: radar in a hidden web page

Anvil started in June 2026. Its map was a web map running inside the app, so the first radar engine was written in
JavaScript and drew with WebGL, right beside the map.

It worked. It did live loops, replays, storm-relative velocity and dual-pol. But it was heavy. Each frame
became about 17 MB of shapes to draw. One 26-frame replay used so much memory that Windows' built-in browser shut the
page down.

It also produced our nastiest bug: in one loop, 3 of the 26 frames showed *another frame's* velocity. It only turned up
in the logs.

## The C# decoder we threw away

Anvil is a C# app, so moving the decoder into C# looked like an obvious win. We built one, checked that it decoded
correctly, and deleted it.

The map was still a web page. Every decoded frame had to be written out by C# and read back in by JavaScript, about
16 MB each time. That was slower than leaving the job where it was. The decoder was fine. It was in the wrong place.

## Teaching it to unfold velocity

A radar can only measure wind speed up to a limit, called the **Nyquist velocity**. Past that, the number wraps around,
like a car's odometer rolling over.

The 2013 Moore tornado shows how bad that gets. The limit on that scan was about 26 m/s. The strongest wind toward the
radar was about 60 m/s, and it was recorded as roughly 9. On raw velocity, one of the most violent tornadoes on record
looks almost calm.

Getting the real number back is called **dealiasing**. Our first method couldn't untangle Moore at all. The second, a
port of [Py-ART](https://github.com/ARM-DOE/pyart)'s region-based method, could. It groups neighbouring gates
into regions, then works out how many times each region wrapped.

It still had a weak spot: it joined regions one pair at a time, and the order could change the answer. On a few scans, a
whole slice of the sky came out wrong. Anvil now solves every region at once, so there is no order to get wrong.

For Moore, Anvil and Py-ART both find the same peak, 135 mph toward the radar, in the same gate.

## Making it true

A radar picture can look right and still be wrong. So we spent a long stretch on research and checking.

We read the NWS's public documents on how the radar data is laid out. Storm motion and KDP follow methods from published
papers: Bunkers (2000) and Ryzhkov (2005).

Then we tested the results. On 4.35 million velocity gates, Anvil matched Py-ART 99.6% of the time. We also compared our
storm motion with how rotating storms really moved in 31 past radar loops. The typical miss was 11 knots using the
radar's tracked storm cells, and 20 knots using the Bunkers estimate. That's why Anvil uses the tracked cells first.

## V2: one program, start to finish

In December 2026, Anvil got its own map engine, written in C# and Direct3D. The web page was no longer in the way, and
the idea we had thrown away was suddenly right.

V2 had one rule: **match V1 before replacing it.** For a while both engines ran side by side on the same
storms. Velocity, storm-relative velocity and KDP came out identical, gate for gate, on the test scans.

Then the web page was removed for good. Instead of 17 MB of shapes a frame, each product is now about 1.3 MB: one byte
per gate and a colour table. The first radar image shows up about three seconds after you click a site.

## The bug the README found

While writing the numbers for Anvil's front page, we checked each one before publishing it. One didn't hold up.

Since V1, Anvil had placed radar gates as if the ground around the radar were flat. Close in, you'd never know. But in
Oklahoma, an echo 230 km out was drawn up to 3.7 km from where it really was, about the width of the radar beam at that
distance. Farther north it was worse.

Every test had passed, because every test checked the *values*, which were right. None of them checked *where* the
values were drawn.

Gates are now placed using the real shape of the Earth and the bend of the radar beam. The range rings use the same
math, and new tests compare positions with independent tools to about a centimetre.

## What V3 might be

V2 changed how the engine is built. V3 would change what it understands. Today Anvil mostly looks at one tilt at a
time. Looking at all of them together would open up:

- vertical slices through a storm
- storm tops and hail estimates
- better dealiasing, by checking each tilt against the ones above and below

Nothing here is promised. It's just the direction.

## What we learned

- **Check against somebody else's answer.** Our worst mistakes were caught by real data, logs or an independent tool.
- **"It decodes correctly" isn't the finish line.** It also has to land in the right place, fast enough to use.
- **Throwing work away is fine.** The decoder we deleted turned out to be the right idea, a little early.

---

Want the numbers? See **For the nerds** in the [README](https://github.com/jhammon88219/Anvil#for-the-nerds). Think one
is wrong? [Open an issue](https://github.com/jhammon88219/Anvil/issues).

*Anvil is not for operational use. Rely on official NWS products for any safety-of-life decision.*
