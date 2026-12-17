# Why a 200 m/s tracer looked like it was moving at 130 m/s

## In plain English

A tracer fired almost straight up in Second Life appeared to zigzag. Between
updates it fell behind and drifted sideways. Then it jumped back onto its path.
Was the projectile really changing course?

We recorded the positions the simulator sent. They traced a straight line at
about **200 metres per second**. The speed and direction sent alongside those
positions told a different story. They put the same tracer at **130 metres
per second**, heading slightly sideways.

The clue was a number that kept turning up. The upward speed reached exactly
128 metres per second and stayed there. That was the highest number the
message could carry for upward motion. The sideways speed still came through
correctly. Imagine drawing an arrow and shortening just its vertical part.
The arrow gets shorter and tilts sideways. That's what the viewer saw.

The fix uses two positions to see which way the tracer is going. If we also
know how fast it's moving sideways, we can work out how fast it must be
travelling along that line. The viewer can then draw a much closer prediction
between updates. This changes only what you see. The simulator still decides
where the projectile goes and what it hits.

In our recordings, the typical jump fell from **3.7 metres to 1.7 metres**.
The sideways jump fell from **57 centimetres to 15 centimetres**. Some jumps
remain because updates can arrive early, late or several at once.

## Technical details

[Five-commit patch](https://github.com/Martin-Pitt/Alchemy-Skooma/compare/85b8ea261328d0948c2e8e7071d380be4fe7e636...5357bf3c69503dbd1da05865f53dbfe321a5f81d) ·
[Recovery function](https://github.com/Martin-Pitt/Alchemy-Skooma/blob/5357bf3c69503dbd1da05865f53dbfe321a5f81d/indra/newview/llviewerobject.cpp#L7217)

### What gave it away

We recorded 11,585 updates for 165 objects over 836 frames and replayed the
viewer's motion calculations offline. The replay reproduced the recorded
positions exactly. That let us examine what the viewer knew before each snap.

All 10,522 fast updates had a velocity component pinned at 128 m/s.
The positions told a different story. A tracer covered 4.46 m per simulation
step at 45 steps per second, or about 200 m/s. Its reported velocity was
roughly (−19.9, 12.4, 128) m/s, with a magnitude of only 130 m/s.

The viewer decodes each velocity component in an ImprovedTerseObjectUpdate
from a 16-bit field spanning −128 to +128 m/s. The limit applies independently
to each axis. The vertical component had hit the ceiling while the horizontal
components still carried useful measurements. That explains both symptoms.
The tracer was about 35% too slow and its direction was off by 3.7 degrees.
Even with perfectly spaced packets, it would have needed a correction.

### Recovering speed from one surviving component

Two successive raw positions give the direction of travel. Divide the
displacement by its length to get a unit vector **d**. For straight motion,
each velocity component equals speed times the corresponding component of **d**.
One reliable component is enough to solve for speed.

For example, if the tracer travels 0.10 m west for each metre along its path
and its reported westward speed is 19.9 m/s, its total speed is about
19.9 / 0.10 = 199 m/s. Multiplying that speed by **d** restores the full
velocity vector. Packet arrival time never enters this calculation. That
matters when two updates arrive in the same frame.

The viewer applies the estimate before ping interpolation. It uses the largest
unclipped component by magnitude that agrees with the displacement and is at
least 0.5 m/s. This avoids amplifying quantisation error in a tiny component.

### When the estimate is unsafe

- Use raw positions from the same unparented object in the same region,
  at most one second apart and at least half a metre apart. Reject motion
  opposing the report or reversing a clipped axis, as can happen at a bounce.
- Treat magnitudes of 127.99 m/s or more as potentially clipped. Reject a
  ratio above 2,000 m/s or below the reported speed beyond rounding tolerance.
- A shot straight up may have no usable horizontal component. In that case,
  or if the ratio fails, use an exponentially weighted average of distance
  over arrival time for gaps of 10 ms to one second. Each new sample gets
  30% weight after initialisation. Keep at least the reported speed. Without
  a valid estimate, leave the reported velocity alone.
- Acceleration has its own ±64 m/s² range. If any component reaches 63.99 m/s²
  in magnitude, discard the whole acceleration vector. Differencing successive
  velocities did no better in replay. This check runs independently of velocity
  recovery while the option is enabled.

### What changed in the recordings

In the replay analysis the ratio worked on 10,520 of 10,521 clipped updates
and the median speed error was 0.04 m/s. In the viewer follow-up, the median
per-tracer correction fell from **3.7 m to 1.7 m**. The sideways component
fell from **0.57 m to 0.15 m**. These figures describe the tracer captures.
The replay omitted region-edge clipping.

The remaining jumps along the path have a separate cause. At 200 m/s, a
packet arriving just 17 ms early or late shifts the predicted position by
3.4 m. Recovering velocity removes the persistent underestimate. It cannot
make packets arrive evenly.

To check the effect, toggle **Develop → Network → Recover Clamped Velocities**
(`SKMotionRecoverClampedVelocity`, on by default) while watching repeated
oblique shots with one component above 128 m/s. Keep correction smoothing
off if available. Compare the sideways drift and the forward jump at each
update. As a control, repeat with every velocity and acceleration component
well within range. The viewer leaves those reports unchanged.
