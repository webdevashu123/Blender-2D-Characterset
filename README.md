# Blender 2D-Look 3D Character Project — Master Guide

> **For any AI agent opening this repo:**
> Read **[rules.md](rules.md)** first (source of truth, locked Read-Only), then **[shared/AI_HANDOFF.md](shared/AI_HANDOFF.md)** for the verified Blender `5.3.1` technical recipe. Do **not** delete, overwrite, or rename any existing file without the user's explicit `"yes"`.

## Copy-Paste Prompt for Any Future AI
When you want a new character later, just send this to any AI:
```text
Read `D:\Blender -2d Character\rules.md`, `README.md`, and `shared\AI_HANDOFF.md` completely first.
Follow every rule strictly: one step at a time, show screenshots, wait for my "OK", and never delete or overwrite existing files without my clear "yes".
Start with Step 1 only (`sheets\<Name>.md`) for a new character:
- Name: <one English word>
- Type/Age: <Child / Teen / Adult / Elder>
- Personality: <...>
- Colours & Clothes: <...>
- Special item: <...>
```

## The Visual Style (Exact Target Look)
- **Hand-drawn graphic-novel / Bande Dessinée look built in real 3D geometry** — never flat image planes.
- **Flat matte colours, strictly 2 tones per material:** `Base` and `Shadow`, with a **hard shadow edge** (no soft gradients on characters).
- **Zero** gloss, reflections, metallic shine, bloom, or photo textures.
- **Uniform thin dark brown outline (`#2B1B17`, never pure black)** — `0.006 m` thickness on every character.
- **Simple expressive faces:** small dot/oval eyes, thin brow arcs, simple angular nose, tiny mouth (flat `#2B1B17` ink with **no** outline hull on eyes/brows/mouth).
- **Strong black silhouette:** every character must be recognisable filled in solid black.
- **100% original designs** — never copy characters from existing films, shows, or games.

## Verified Technical Setup (Blender `5.3.1`)
- **Engine:** `BLENDER_EEVEE` (never Cycles — `Shader to RGB` requires EEVEE).
- **Colour Management:** `View Transform = Standard`, `Look = None`, `Exposure = 0.0`, `Gamma = 1.0`.
- **Toon Material Node Chain:**
  `Diffuse BSDF` (White, Roughness `1.0`) → `Shader to RGB` → `ColorRamp` (`CONSTANT`, 2 stops: `0.0` = Shadow, `0.38–0.40` = Base) → `Emission` (`Strength = 1.0`) → `Material Output`.
  *(Convert every sRGB hex colour to linear RGB in Python before setting `ColorRamp` stops.)*
- **Inverted-Hull Outline (`Outline_Hull`):**
  - Material slot `0` = toon material; slot `1` = `MAT_Outline` (`#2B1B17`, flat `Emission`).
  - On `MAT_Outline`: enable `use_backface_culling`, `use_backface_culling_shadow`, and `use_backface_culling_lightprobe_volume`.
  - `SOLIDIFY` modifier: `thickness = 0.006`, `offset = 1.0`, `use_flip_normals = True`, `material_offset = 1`, `use_rim = False`, **`use_even_offset = False`** (prevents spikes on curved ribbons/cloth), `use_quality_normals = True`.
- **Lighting & Sky:** One warm sun (`energy = 3.0`, `#FFD6A3`, sharp angle `~0.02 rad` from low side-front for crisp 2-tone cel split) + soft peach-to-orange sky gradient (`#FFD6B5` → `#F3A97E` → `#E89470`, camera strength `1.0`, ambient lighting strength `0.42`).
- **Camera & Video:** Test camera `85 mm` lens (approx. `5.6 m` away cleanly frames a `1.7 m` adult in vertical `1080x1920`). Final video: `1080x1920`, `24 fps`.

## Base Palette & Reusable Library (`shared/materials.blend`)
Reuse materials directly from `D:\Blender -2d Character\shared\materials.blend` (do not create duplicates):

| Material | Base (sRGB) | Shadow (sRGB) |
|---|---|---|
| `MAT_Skin_Light` | `#E9B48F` | `#C4866A` |
| `MAT_Skin_Tan` | `#C98B63` | `#9C6246` |
| `MAT_Skin_Deep` | `#8A573C` | `#66392A` |
| `MAT_Hair_White` | `#E8E4E0` | `#B9B0B4` |
| `MAT_Hair_Dark` | `#4A3A3A` | `#2E2226` |
| `MAT_Hair_Rust` | `#A4532F` | `#743620` |
| `MAT_Cloth_Teal` | `#3F6A70` | `#2A474F` |
| `MAT_Cloth_Maroon` | `#7A3540` | `#52222D` |
| `MAT_Cloth_Ochre` | `#B9853F` | `#8A5E2C` |
| `MAT_Cloth_Dark` | `#4A3A3A` | `#2E2226` |
| `MAT_Leather_Brown` | `#6B4532` | `#472C21` |
| `MAT_Outline` | `#2B1B17` (flat unlit, backface culled) | — |
| `MAT_Ink_Dark` | `#2B1B17` (flat unlit, no outline hull) | — |

## Proportions & Naming
| Type | Height | Head Lengths |
|---|---|---|
| Child | `1.1 m` | `4.5` |
| Teen | `1.5 m` | `5.5` |
| Adult | `1.7 m` | `6` |
| Elder | `1.6 m` | `5.5` (slight stoop) |

- `1 Blender unit = 1 metre`, faces `-Y`, feet flat on `Z = 0`, scale applied before rigging.
- Collection: `CHAR_<Name>` · Root Empty: `CTRL_<Name>`
- Body parts: `<Name>_Head`, `<Name>_Hair`, `<Name>_Eye_L/R`, `<Name>_Brow_L/R`, `<Name>_Nose`, `<Name>_Mouth`, `<Name>_Torso`, `<Name>_UpperArm_L/R`, `<Name>_LowerArm_L/R`, `<Name>_Hand_L/R`, `<Name>_UpperLeg_L/R`, `<Name>_LowerLeg_L/R`, `<Name>_Foot_L/R`.

## 9-Step Character Workflow (stop & wait for OK after each step)
1. Write `sheets\<Name>.md` (read all existing sheets first; differ from earlier characters in at least 3 of: height, body shape, face shape, hairstyle, main colour, special item).
2. Wait for user approval of the sheet.
3. Block out body with simple shapes → screenshot front, side, three-quarter (`85 mm`).
4. Add face, hair, clothes & special item → save `_v002.blend` → screenshot.
5. Apply toon materials & `0.006 m` `#2B1B17` outline → save `_v003.blend` → screenshot.
6. Set origins at joints & parent to `CTRL_<Name>` (no complex armature unless asked).
7. Add 6 shape keys: `blink`, `smile`, `sad`, `angry`, `surprised`, `mouth_open`.
8. Test a wave and a short walk → show frames.
9. Save final file as `characters\<Name>.blend` and report the verified full path.

## Folder Structure
```text
D:\Blender -2d Character\
  rules.md                 (Read-Only master rules)
  README.md                (This guide + copy-paste AI prompt)
  shared\
    materials.blend        (All 13 reusable Base palette materials)
    AI_HANDOFF.md          (Exact Blender 5.3.1 technical recipe)
  characters\              (One .blend per character, versioned _v002, _v003...)
  sheets\                  (One .md design sheet per character)
  sets\                    (Backgrounds & environments)
  props\                   (Objects characters use)
  scenes\                  (scene_01.blend, scene_02.blend...)
  render\                  (PNG sequences, one folder per scene)
  reference\               (User drawings & reference images — read only)
```

## GitHub Backup
- Repository: `https://github.com/webdevashu123/Blender-2D-Characterset.git` (branch `main`)
- Contains `rules.md`, `README.md`, `shared/materials.blend`, `shared/AI_HANDOFF.md`, and saved character sheets/files.
