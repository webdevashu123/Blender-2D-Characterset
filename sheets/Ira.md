# Character Sheet: Ira

## 1. Identity
- **Name:** `Ira`
- **Type / Age:** Adult — 24 years old (young traveller woman)
- **Personality:** Curious, calm, observant, resourceful, with a quiet warmth and dry sense of humour. Walks lightly, always pausing to look at landmarks and horizons.
- **Originality:** Original character design for this project.

## 2. Proportions & Silhouette
- **Height:** `1.7 m` (Adult standard)
- **Height in head lengths:** `6` head lengths (approx. `0.283 m` per head; long slim oval face)
- **Body shape:** Tall and slim, graceful shoulders, subtle waist cinch, straight posture.
- **Orientation & Scale:** `1 Blender unit = 1 m`. Faces `-Y`. Feet rest flat on `Z = 0`. Apply scale before parenting/rigging.
- **Solid-black silhouette test:** Instantly recognisable by:
  1. Short wavy asymmetrical bob framing a long oval head
  2. Tall, slim upper body with a structured high-neck collar
  3. Long flowing shawl draped over the left shoulder with front and back tails
  4. Flared mid-thigh tunic hem over slim trousers and mid-calf boots
  5. Cross-body satchel resting at the rear-right hip

## 3. Face & Hair
- **Face:** Simple graphic-novel long oval face, slightly tapered chin.
- **Eyes:** Small matte dark dot/oval eyes (`Ira_Eye_L`, `Ira_Eye_R`).
- **Brows:** Thin short curved ink arcs (`Ira_Brow_L`, `Ira_Brow_R`).
- **Nose:** Simple crisp angular wedge nose (`Ira_Nose`).
- **Mouth:** Tiny clean matte line/ribbon (`Ira_Mouth`).
- **Hair:** Short wavy rust-copper bob (`Ira_Hair`) with one distinct curved white streak (`Ira_Hair_Streak`) sweeping down the front-right temple.

## 4. Colours (Strict Base Palette — 2 tones only, flat matte)
| Part | Material Name | Base (sRGB) | Shadow (sRGB) |
|---|---|---|---|
| Skin (face, neck, hands, core) | `MAT_Skin_Tan` | `#C98B63` | `#9C6246` |
| Hair (short wavy bob) | `MAT_Hair_Rust` | `#A4532F` | `#743620` |
| Hair white streak | `MAT_Hair_White` | `#E8E4E0` | `#B9B0B4` |
| Tunic (high-neck, sleeves) | `MAT_Cloth_Teal` | `#3F6A70` | `#2A474F` |
| Shawl (long draped) | `MAT_Cloth_Ochre` | `#B9853F` | `#8A5E2C` |
| Trousers | `MAT_Cloth_Dark` | `#4A3A3A` | `#2E2226` |
| Satchel body (cloth) | `MAT_Cloth_Maroon` | `#7A3540` | `#52222D` |
| Boots, belt, satchel strap | `MAT_Leather_Brown` | `#6B4532` | `#472C21` |
| Outline (all outlined meshes) | `MAT_Outline` | `#2B1B17` | `#2B1B17` (flat unlit, backface culled) |
| Eyes / Brows / Mouth | `MAT_Ink_Dark` | `#2B1B17` | `#2B1B17` (flat unlit, no hull outline) |

> **No gloss, reflections, metallic shine, bloom, soft gradients, or photo textures.**

## 5. Clothes
- **Deep teal high-neck tunic** (`Ira_Tunic`, `Ira_Tunic_Sleeve_L`, `Ira_Tunic_Sleeve_R`): structured high collar, slim fitted bodice, subtle waist cinch, flared mid-thigh hem, sleeves ending slightly above wrists.
- **Brown leather belt** (`Ira_Belt`): slim simple belt hugging the tunic waist.
- **Long ochre shawl** (`Ira_Shawl`): wrapped around the collar and draped asymmetrically over the **left shoulder (`+X`)**, with a flowing front panel and a longer back panel.
- **Dark trousers** (`Ira_Trousers_L`, `Ira_Trousers_R`): slim tailored trousers tucked cleanly into the boots.
- **Simple brown boots** (`Ira_Boot_L`, `Ira_Boot_R`): mid-calf boots with folded cuff, rounded toe, and flat sole resting on `Z = 0`.

## 6. Special Item
- **Small maroon cloth cross-body satchel** (`Ira_Satchel`, `Ira_Satchel_Strap`): worn on the **right hip (`-X`)**, angled slightly back so the right hand stays clearly separated. Leather strap crosses diagonally over the torso to the left shoulder.

## 7. Structure & Naming (Section 5)
- **Collection:** `CHAR_Ira`
- **Root Empty:** `CTRL_Ira` at `(0, 0, 0)`
- **Head & Face (origins at head/feature pivots, parented to `Ira_Head`):**
  - `Ira_Head`, `Ira_Hair`, `Ira_Hair_Streak`, `Ira_Eye_L`, `Ira_Eye_R`, `Ira_Brow_L`, `Ira_Brow_R`, `Ira_Nose`, `Ira_Mouth`
- **Body (origins at joints, parented hierarchically under `CTRL_Ira`):**
  - `Ira_Torso` (includes neck/pelvis pivot or separate neck if needed)
  - `Ira_UpperArm_L`, `Ira_LowerArm_L`, `Ira_Hand_L`
  - `Ira_UpperArm_R`, `Ira_LowerArm_R`, `Ira_Hand_R`
  - `Ira_UpperLeg_L`, `Ira_LowerLeg_L`, `Ira_Foot_L`
  - `Ira_UpperLeg_R`, `Ira_LowerLeg_R`, `Ira_Foot_R`
- **Clothes & Special Item:**
  - `Ira_Tunic`, `Ira_Tunic_Sleeve_L`, `Ira_Tunic_Sleeve_R`, `Ira_Belt`, `Ira_Shawl`, `Ira_Trousers_L`, `Ira_Trousers_R`, `Ira_Boot_L`, `Ira_Boot_R`, `Ira_Satchel`, `Ira_Satchel_Strap`

## 8. Shape Keys (Section 7.7)
All 6 required expressions (plus `Basis`) on `Ira_Head`, `Ira_Eye_L`, `Ira_Eye_R`, `Ira_Brow_L`, `Ira_Brow_R`, and `Ira_Mouth`:
1. `blink`
2. `smile`
3. `sad`
4. `angry`
5. `surprised`
6. `mouth_open`

## 9. Technical & Render Setup (Section 6)
- **Blender version:** `5.3.1`
- **Render engine:** `BLENDER_EEVEE` (never Cycles)
- **Toon node chain:** `Diffuse BSDF` -> `Shader to RGB` -> `ColorRamp (CONSTANT, 2 stops)` -> `Emission` -> `Material Output`
- **Colour management:** `View Transform = Standard` (convert all hex colours from sRGB to linear in Python)
- **Outline modifier:** `Solidify`, `offset = 1`, `Flip Normals = True`, `material_offset` -> `MAT_Outline`, `use_backface_culling = True` (`use_backface_culling_shadow = True`), uniform thickness **`0.006 m`**
- **Lighting & Sky:** One warm sun light; soft peach-to-orange sky background
- **Test camera:** `85 mm` lens (`1080x1920`, `24 fps`)
- **Output blend file:** `D:\Blender -2d Character\characters\Ira.blend`

## 10. Status
- [x] Sheet written (`D:\Blender -2d Character\sheets\Ira.md`)
- [ ] Approved by user (waiting for OK before Step 3 blockout)
