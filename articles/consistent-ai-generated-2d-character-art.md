# Consistent AI-Generated 2D Characters Need an Art Contract

Generating a convincing character portrait is easier than producing a set of interchangeable game-ready poses. Consistency is a production constraint, not merely a prompt adjective.

## Define the invariant parts

A reusable art specification should identify proportions, camera angle, outline hierarchy, shading complexity, light direction, color roles, and silhouette readability. Across idle, attack, hit, and defeat poses, preserve character identity, approximate scale, and a shared ground reference.

Keep effects separate from character frames when the animation system needs to control them independently. A visually impressive glow baked into one pose may make it harder to reuse the same art in gameplay.

## Test the asset at game scale

Compare all poses side by side and at the intended display size. Check feet alignment, weapon direction, hand readability, and whether major color blocks remain distinguishable against the actual battlefield background.

A background should support character readability rather than compete for attention. Detail, contrast, and lighting should be assessed in a composite gameplay scene, not only as standalone illustrations.

## Connect visuals to motion and audio

A shared character style does not automatically create convincing combat. Timing, anticipation, impact, recovery, camera movement, and sound still need their own integration checks. Separate approval of the concept sheet, pose consistency, in-engine animation, and final gameplay presentation.

## Keep the style authority separate from its derivatives

An art bible can serve as the source of truth for required constraints, preferred treatments, and permitted exceptions across characters, cards, interfaces, environments, and effects. Derive reference boards and external-generation instructions from that source rather than maintaining contradictory copies.

Approve a representative asset in context before expanding a whole category. Preserve original images, provenance, and usage conditions; generate game-specific copies for cropping, transparency, scale, and color correction. Check that external assets may be used as AI inputs before providing them to an image service. Reproducible import steps make later changes easier to compare without destroying source material.

## Inspect pose silhouettes and rigid geometry

A pose sheet should communicate state even when its details disappear at the intended display size. Compare filled silhouettes for idle, attack, hit, and defeat. A hit pose may need a different torso angle, support leg, or arm placement rather than a small facial change. Keep the scale, facing direction, ground reference, and separation between poses consistent.

Inspect character-relative left and right when placing asymmetric marks or costume parts. Verify joint motion and the geometry of rigid objects: a straight sword should have a continuous blade and grip axis. When requesting a localized correction, compare the entire result with the approved reference because the generation process may change unrelated features.

## Track objects across the cut

A costume sheet tells an artist how to draw a brass key. The script tells them who should have it. In an illustrative sequence, a courier drops the key, a gardener picks it up, and a later illustration shows the gardener unlocking a gate. The scene reads differently if the key is still hanging from the courier’s belt.

Review the last frame before the transfer, the line that explains it, and the first frame that relies on it. If an illustration stays on screen for several lines, check its pose against each one. A still of someone seated may work for the start of a conversation and contradict its final action.

After an edit, inspect the changed area and the full sequence with captions. A pixel comparison can flag unrelated changes. Reading the sequence is how a reviewer notices a missing handoff or an impossible second copy.

## Use a pose sheet to decide when separate images are worth making

A wide cloak can leave a character's face only a few pixels tall in a shared sheet. Crop the widest attack and the tallest standing pose, remove transparent margins, and place both at the intended camera scale. Compare a stable feature such as head width. Scaling each crop to fill its own rectangle may make the character shrink during the attack.

If the silhouette works but the face breaks up, keep the sheet as the pose reference and request individual images for the affected poses. Align them to a common ground point and character scale. Flip through the sequence on the game background and check the planted foot, face, weapon tip, and outer edge of the cloak. Extra resolution helps only if the shipped texture retains it.

## Limits

Generated pose sheets can still require manual cleanup, rigging, or redraws. This workflow does not establish that a particular image model can guarantee pixel-perfect pose alignment.

## Takeaway

Treat character generation as asset production with explicit invariants and acceptance tests, not as a sequence of unrelated illustrations.
