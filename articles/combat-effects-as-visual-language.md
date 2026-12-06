# Combat Effects Are a Visual Language, Not Just Decoration

[Article index](../README.md)

A game effect should communicate what happened before it tries to impress the player. A beautiful effect that looks like a different mechanic can make combat harder to understand.

## Start with the mechanic

Describe the event in gameplay terms: who acts, who receives the effect, whether it is an immediate hit or a persistent state, and when the effect ends. A slowing effect should not look like a poison cloud unless the game's visual vocabulary deliberately connects those concepts.

Define shared cues for related mechanics. Direction, silhouette, motion, duration, contrast, and color can reinforce one another. Color alone is not enough. A follow-up hit should read as a distinct impact rather than an unrelated projectile.

## Build reusable shapes without flattening every effect

Simple neutral-colored slash, thrust, impact, ring, and burst assets can be tinted and combined when appropriate. Keep original art separate from generated or imported game copies. Use a dedicated animation when layered static shapes cannot deliver the required motion or scale.

A special attack may need its own anticipation, movement, impact, audio, and recovery sequence. Do not make every ordinary attack equally large; contrast helps the player recognize the important event.

## Isolate the effect in a developer-only viewer

A small effect viewer can expose the actor, target, effect type, playback speed, and replay controls. Use it to compare a small number of variants, check left/right orientation, verify effect cleanup, and hear the sound in isolation. Reuse the actual presentation code so the preview does not silently diverge from the game.

Then test the same effects during representative combat. Overlapping events, accelerated playback, timing, audio mixing, and input are not fully represented by a single preview. Ensure any presentation-induced pause ends correctly and does not change the combat rules.

## Limits

A developer's approval of isolated effects supports that specific visual decision. It does not establish player comprehension, device performance, or retention. Those require their own tests.

Related: [Strategy Can Be Fun While Auto-Battle Is Boring](strategy-and-spectator-fun.md).
