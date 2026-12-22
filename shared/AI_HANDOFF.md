# AI Handoff — 2D-Look 3D Graphic-Novel Pipeline

Always read `D:\Blender -2d Character\rules.md` **first** (it is locked Read-Only and backed up on GitHub). Never edit or delete `rules.md`.

## Verified Environment
- **Blender version:** `5.3.1`
- **Live Bridge (optional):** `Antigravity Live Bridge` addon on `127.0.0.1:9876` (supports `ping`, `get_scene_info`, `execute_code`). Headless `blender.exe --background --python <script>` also works cleanly.
- **Render engine:** `BLENDER_EEVEE` (never switch to Cycles — `Shader to RGB` requires EEVEE).
- **Colour management:** `View Transform = Standard`, `Look = None`, `Exposure = 0.0`, `Gamma = 1.0`.
- **Video / Test render spec:** `1080x1920`, `24 fps`, test camera `85 mm` lens.
  - Framing tip: with `85 mm` lens on default `36 mm` sensor in vertical `1080x1920`, placing the camera ~`5.6 m` away cleanly frames a `1.7 m` tall adult with comfortable breathing room top and bottom.

## Reusable Material Library
Append materials from `D:\Blender -2d Character\shared\materials.blend` instead of recreating duplicates (all have `use_fake_user = True`).

### Node Chain (every toon material)
`Diffuse BSDF` (White `#FFFFFF`, Roughness `1.0`) → `Shader to RGB` → `ColorRamp` (`CONSTANT`, 2 stops: `0.0` = Shadow, `0.38–0.40` = Base) → `Emission` (`Strength = 1.0`) → `Material Output`

Always convert sRGB hex values to **linear** RGB in Python before assigning to `ColorRamp` stops:
```python
def srgb_to_linear(c):
    return c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4
```

### Materials Saved in `shared\materials.blend`
| Material | Base (sRGB) | Shadow (sRGB) |
|---|---|---|
| `MAT_Skin_Light` | `#E9B48F` | `#C4866A` |
| `MAT_Skin_Tan` | `#C98B63` | `#9C6246` |
| `MAT_Skin_Deep` | `#8A573C` | `#66392A` |
| `MAT_Hair_Rust` | `#A4532F` | `#743620` |
| `MAT_Hair_Dark` | `#4A3A3A` | `#2E2226` |
| `MAT_Hair_White` | `#E8E4E0` | `#B9B0B4` |
| `MAT_Cloth_Teal` | `#3F6A70` | `#2A474F` |
| `MAT_Cloth_Maroon` | `#7A3540` | `#52222D` |
| `MAT_Cloth_Ochre` | `#B9853F` | `#8A5E2C` |
| `MAT_Cloth_Dark` | `#4A3A3A` | `#2E2226` |
| `MAT_Leather_Brown` | `#6B4532` | `#472C21` |
| `MAT_Outline` | `#2B1B17` (flat Emission, backface culling ON) | — |
| `MAT_Ink_Dark` | `#2B1B17` (flat Emission, no outline hull — for eyes/brows/mouth) | — |

## Exact Inverted-Hull Outline Setup (tested in Blender 5.3.1)
1. Material slot `0` = toon material; slot `1` = `MAT_Outline`.
2. On `MAT_Outline`, set:
   - `mat.use_backface_culling = True`
   - `mat.use_backface_culling_shadow = True` (prevents hull self-shadowing face!)
   - `mat.use_backface_culling_lightprobe_volume = True`
3. Add `SOLIDIFY` modifier named `Outline_Hull`:
   - `thickness = 0.006` (`0.006 m`, equal across all characters!)
   - `offset = 1.0`
   - `use_flip_normals = True`
   - `material_offset = 1`
   - `use_rim = False`
   - **`use_even_offset = False`** (important: avoids giant spikes on thin curved ribbons like shawls/hair!)
   - `use_quality_normals = True`
4. Do **not** add `Outline_Hull` to tiny flat ink features (`*_Eye_L/R`, `*_Brow_L/R`, `*_Mouth`).

## Lighting & Sky Background
- **Sun (`SUN_Warm`):** `energy = 3.0`, color `#FFD6A3`, `angle = 0.02 rad` (~1.1° sharp shadow edge), pointing along `(0.64, 0.66, -0.38)` normalized (warm low side-front key for crisp 2-tone cel split).
- **World Sky:** vertical gradient `#FFD6B5` → `#F3A97E` → `#E89470` via `TexCoord(Generated)` → `SeparateXYZ(Z)` → `MapRange(-0.15..0.65)` → `ColorRamp`.
  - Use `LightPath(Is Camera Ray)` to feed `Background(Strength=1.0)` for camera view and `Background(Strength=0.42)` for scene lighting so shadow edges stay crisp and high-contrast.

## Reference Character Status
- **First reference character:** `Ira`
  - Sheet: `D:\Blender -2d Character\sheets\Ira.md`
  - Versions saved: `characters\Ira.blend` (Step 3 blockout), `characters\Ira_v002.blend` (Step 4 face/hair/clothes), `characters\Ira_v003.blend` (Step 5 toon materials + `0.006 m` outline)
  - Remaining workflow steps (awaiting user OK one step at a time):
    - Step 6: origins at joints + parent to `CTRL_Ira`
    - Step 7: shape keys (`blink`, `smile`, `sad`, `angry`, `surprised`, `mouth_open`)
    - Step 8: wave & short walk test frames
    - Step 9: final save as `characters\Ira.blend` (only with user approval before replacing)
