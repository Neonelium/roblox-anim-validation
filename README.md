# Roblox Emote & Animation Pack Validation

**Last updated:** 9 December 2026
**Source:** Roblox's UGCValidation 1.22.9 code in Studio 0.749.0.7491426, plus Studio's live flag values.

> ⚠ These numbers come from Studio's local copy of the validation code and flags. They matched
> Roblox's upload servers when checked on 9 Dec 2026, but Roblox can change flag values at any time
> without a Studio update, so check the "Last updated" date before relying on them.

Applies to **emotes** and **animation packs** unless a section says otherwise.

Plain-text copy for pasting into Discord: [roblox-anim-validation.md](roblox-anim-validation.md)

## At a glance

| Limit | Value |
|---|---|
| Length | more than 0 s, max 10 s |
| Speed | max 51 studs/s per part |
| Distance from HRP | max 7.4 studs |
| Height | no part lower than 3.1 studs below the HRP |
| Translation (packs; emotes with bones) | 2.5 studs per part, LowerTorso 3.3 |
| Bones (fingers etc.) | rotation only, max 2.5 studs; Trusted Creators only |
| Joint rotation (packs) | under 180° from rest; ~179.99° and up fails, stay ≤ 179.9° |
| Keys | ≥ 0.0121 s apart, max 824 per curve |
| Roxie (server) | UpperTorso above the floor at 0 s; translation read ~1.42× larger |

## How it measures
- Plays the animation on the default blocky R15 rig, samples 70 times per second (+ the last frame)
- Positions = part centres, measured from the HumanoidRootPart (HRP)
- Every clip is checked, including the second idle animation

## Motion limits (emotes + packs)
- **Length:** more than 0 s, max 10 s
- **Speed:** max 51 studs/s per part
  (speed, distance and height sample the 15 R15 parts only; bones such as fingers aren't sampled)
- **Distance:** every part centre within 7.4 studs of the HRP
- **Height:** no part centre lower than 3.1 studs below the HRP (~0.1 stud under the floor)
- **Translation** (packs always; emotes only if they contain bones):
  each part's Position keys stay within 2.5 studs of its value at 0 s (LowerTorso 3.3).
  Only key times are checked, not in-between frames.
- **Bones** (fingers, spine, toes, HeadBase): rotation only, max 2.5 studs translation
- **Joint rotation** (packs only): each joint's Rotation must stay under 180° from its rest pose.
  A flip of exactly 180° fails: float rounding makes it read 180.0000050°, shown as
  "rotation angle of 180.00 degrees". Anything from ~179.99° fails, so keep it ≤ 179.9°.

## Keys & data
- No negative key times
- Keys on one curve at least 0.0121 s apart (~82 keys/s max)
- Max 824 keys per curve
- No NaN / infinite values
- Max 1 MarkerCurve, max 1 marker in it, marker text ≤ 64 characters
- Max 600 instances inside the CurveAnimation
- Max 50 FaceControls (FloatCurves only)

## CurveAnimation setup (emotes + packs)
- Must be a CurveAnimation, not a KeyframeSequence
- Exactly 1 body-part folder (or HumanoidRootPart) at the top
- Exactly 1 AnimationRigData, valid R15 (valid R15+ if bones are used)
- MarkerCurve and AnimationRigData can't have children
- Folders follow the R15 chain (HRP > LowerTorso > UpperTorso > ...), no duplicates
- At least one body-part folder has both a Position (Vector3Curve) and a Rotation
  (EulerRotationCurve) curve; they can be empty
- At least one curve, Position or Rotation, has keys
- Only allowed classes: Folder, Vector3Curve, EulerRotationCurve, FloatCurve, MarkerCurve, AnimationRigData
- No scripts, no tags (except one numeric timestamp tag, ≤ 30 digits), no attributes
- Bones only for trusted creators; each bone needs its parent bone
  (Chest needs Spine, finger 2 needs finger 1, etc.)

## Roxie checks (server only)
Not in Studio's validation code. Seen in server upload errors (animation pack upload, 8 Dec 2026).
Studio does ship the Roxie test rigs (`content/avatar/ugcValidation/CurveAnimTemplateRig*.rbxm`),
but no client code uses them.
- The server also plays the animation on the Roxie avatar
- **Floor:** "UpperTorso is N studs below the floor at 0.00 s on Roxie" checks frame 0 only.
  For a looping clip, starting the loop at a point where the body is higher fixes it.
- **Translation:** the reported distance is the Position key offset × ~1.42 (Roxie scale), against
  the same 2.5 max. Keep Position key offsets ≤ ~1.6 studs to pass both checks.

## Animation pack only
- Model with 7 animations, each an R15Anim folder with these StringValues:
  climb · fall · idle · jump · run · walk · swim + swimidle (together)
- 1 Animation per StringValue (idle can have 2, each with an optional Weight > 0)
- No other children in the Model
- No duplicate animation IDs in the pack
- Loop = ON for every animation except Jump
- All animation IDs yours (or your group's) and moderation-approved
- No version pins on animation IDs (remove `&version=N`)

## Emote only
- Upload a single Animation instance
- Allowed children: Thumbnail NumberValues only
  (CharacterRotation, HorizontalOffset, Keyframe, VerticalOffset, Zoom, Time, FieldOfView)
- Loop not required
- Body parts may move freely (unless bones are used), but the motion limits still apply
- Hidden emote attributes (`RBXisUGCEmote`, `RBXmaxPartTranslation`) are set on publish and
  re-checked against the animation; if you get an attribute error, republish

## Finger support (emotes + packs)
- **Status:** built in but gated. Only Trusted Creator accounts pass server upload;
  in-experience uploads always reject bones. The error text still says "not yet supported".
- **Finger bones:** 5 per hand × 3 segments, as Folders under LeftHand / RightHand:
  `LeftHandIndex1 > LeftHandIndex2 > LeftHandIndex3` (same for Middle, Ring, Pinky, Thumb;
  the right side mirrors with `RightHand...`)
- Each segment needs its parent segment in the animation (Index2 needs Index1, etc.)
- Rotation only: max 2.5 studs translation per bone (from its value at 0 s)
- Using any bone also turns on the body-part translation limit for emotes (2.5 / LowerTorso 3.3)
- AnimationRigData must pass the R15+ check (instead of the plain R15 check)
- Fingers are not sampled by the speed, distance or height checks (R15 parts only)
- **Playback:** the default blocky R15 rig has no bones, so finger keys don't show on it;
  with retargeting off, R15+ bones are flattened into the hand
- **Body side** (groundwork, not required yet): R15+ bodies with a HumanoidRigDescription
  (+ DigitsRigDescription for fingers) are allowed; not yet enforced
- **Engine flags already on:** finger/toe tracks in swim animations, finger/toe animation LOD,
  adaptive-animation hand rig

## General
- Select exactly 1 instance; everything Archivable
- Asset size ≤ 32 KB

## Not enforced right now
- Rotation speed limit (1750°/s)
- "Only LowerTorso may change position" check (limit set to 170 studs, can't fail in practice)

## Changelog

### 9 December 2026
- Fixed: setup needs both a Position and a Rotation curve on one body part, but keys on only one of them
- Fixed: the 180° joint rotation limit does fail for exact flips (packs only); moved to Motion limits
- Added: Roxie checks (server only)
- Added: plain-text copy of the sheet (`roblox-anim-validation.md`)
- Removed the Studio-vs-server warning: results with local validation switched on match exactly

### 8 December 2026 (Studio 0.749, UGCValidation 1.22.9)
- Distance 5 → 7.4 studs
- Translation 1.5 → 2.5 studs (LowerTorso 2.0 → 3.3); bones 1.5 → 2.5
- Studio speed check 30 → 51 studs/s (now same as server)
- All clips checked (second idle animation included)
- Corrected: finger bones are not part of the speed check
- Added: finger support section
- Added to this sheet (may not be new in Roblox): no version-pinned animation IDs,
  no extra children in the pack Model, R15+ rig data for bones, 30-digit timestamp tag

### November 2026
- First version
