---
categories:
  - "[[Projects]]"
  - "[[University]]"
publish: true
modified: 2026-12-22T22:27:49.000Z
status: Complete
urls:
  - https://kieranknowles.itch.io/vindolanda-vr
---
![[Vindolanda VR Project Proposal.html]]
360 views of the fort today, with a button to see what it might have looked like. As historically accurate as possible. An educational purpose.

Dual rendering for transition between present day and Rome. Need to be mindful about performance and motion sickness. Could use [Portal Reloaded](https://store.steampowered.com/app/1255980/Portal_Reloaded/) time portals as inspiration.

**Have 3 months** be careful about scope creep.

Maybe do "a day in the life", and go into further detail about one or two areas.

Performance is essential. Most headsets require 90-120fps for two viewports. Drivers add reprojection automatically which should only be used as a fallback.

# Workflows
## Animations
Animations are sourced from [Mixamo](https://mixamo.com)
- Download animation WITHOUT SKIN
- Import to unity
- Set animation type to **Humanoid**
- Set avatar definition to **Copy  from Other Avatar** and source to `Soldier01Avatar`
- If applicable, enable **Animation** -> **Loop Time**
## Human Meshes
Humanoid meshes are created using [MakeHuman](http://www.makehumancommunity.org/content/downloads.html) with the following process:

It's a bit long, but I can't be bothered to automate it.
- Design a character model
- Assign the Unity skeleton from the MakeHuman community repository
- Export as FBX with Scale units set to `meter`
- Upload to Mixamo
- Download rigged mesh from Mixamo and import to Unity
- Set Model -> Normals to `Calculate`
- Set Animation -> Animation Type to `Humanoid`
- Set Animation -> Avatar Definition to `Create from this model`
- Extract materials and set specular values to 0.1.
- Create prefab variant from mesh
- Unpack variant
- Replace `Unity Compliant Skeleton` with prefab version
- Set root animation controller to `DefaultHuman`
- Disable animator `Apply Root Motion`
- Add `ActorAnimator` component
