# RULES: 2D-look 3D character project

Project folder: `D:\Blender -2d Character` (the folder name contains spaces, so always quote the path).

**Saransh (Hinglish):** Saare characters asli 3D honge, par dikhne mein hand-drawn 2D jaise. AI ek baar mein ek kaam karega, screenshot dikhayega, aapki "OK" ka wait karega, aur bina pooche kuch delete nahi karega.

Every AI agent must read this whole file before doing any work. If a request conflicts with these rules, stop and ask.

## 1. Safety rules (never break)

1. Never delete, overwrite or rename an existing file or object without my clear "yes".
2. Work only inside the project folder. Never change anything outside it.
3. Inspect the open scene and the folder before making anything.
4. Before editing an existing .blend file, save a new version: `name_v002.blend`, `name_v003.blend`.
5. Do one task at a time. Show screenshots, then wait for my approval.
6. Never say a task is done or saved without checking. Report the full file path.
7. If something fails, show the exact error. Do not hide it or silently use a different method.
8. Do not download assets or install add-ons without asking.
9. Check the Blender version first and use the Python API that matches it.

## 2. Folder structure

    D:\Blender -2d Character\
      rules.md
      characters\    one .blend per character
      sheets\        one .md design sheet per character
      sets\          backgrounds and environments
      props\         objects characters use
      scenes\        scene_01.blend, scene_02.blend ...
      render\        PNG sequences, one folder per scene
      reference\     my drawings and reference images (read only)
      shared\        materials.blend (common materials)

## 3. Art style

- Hand-drawn graphic-novel look, built as real 3D geometry. No flat image planes as characters.
- Flat matte colours. Two tones only: base and shadow. Hard shadow edge, no soft gradients on characters.
- No gloss, reflections, metallic shine, bloom or photo textures.
- Thin dark brown outline (#2B1B17), never pure black.
- Faces are simple: small dot or oval eyes, angular simple nose, small mouth.
- Each character needs a silhouette that is recognisable in solid black.
- Every character is original. Never copy a character from an existing film, show or game.

### Base palette

| Use | Base | Shadow |
|---|---|---|
| Light skin | #E9B48F | #C4866A |
| Tan skin | #C98B63 | #9C6246 |
| Deep skin | #8A573C | #66392A |
| White hair | #E8E4E0 | #B9B0B4 |
| Dark hair | #4A3A3A | #2E2226 |
| Teal cloth | #3F6A70 | #2A474F |
| Maroon cloth | #7A3540 | #52222D |
| Ochre cloth | #B9853F | #8A5E2C |
| Rust cloth | #A4532F | #743620 |
| Boots, leather | #6B4532 | #472C21 |

## 4. Proportions

| Type | Height | Height in head lengths |
|---|---|---|
| Child | 1.1 m | 4.5 |
| Teen | 1.5 m | 5.5 |
| Adult | 1.7 m | 6 |
| Elder | 1.6 m | 5.5, slight stoop |

1 Blender unit = 1 metre. Character faces -Y. Feet rest on Z = 0. Apply scale before rigging.

## 5. Naming

- Character name: one English word, for example `Ira`.
- Collection: `CHAR_Ira`. Root Empty: `CTRL_Ira`.
- Parts: `Ira_Head`, `Ira_Hair`, `Ira_Eye_L`, `Ira_Eye_R`, `Ira_Brow_L`, `Ira_Brow_R`, `Ira_Nose`, `Ira_Mouth`, `Ira_Torso`, `Ira_UpperArm_L`, `Ira_LowerArm_L`, `Ira_Hand_L`, `Ira_UpperLeg_L`, `Ira_LowerLeg_L`, `Ira_Foot_L` (and the `_R` side).
- Materials: `MAT_Skin_Tan`, `MAT_Cloth_Teal`, `MAT_Outline`. Reuse them; do not make duplicates.

## 6. Materials, outline, camera, light

- Toon material: Diffuse BSDF -> Shader to RGB -> ColorRamp (Constant, 2 stops) -> Emission -> Material Output.
- Shader to RGB needs EEVEE. Do not switch to Cycles.
- Outline: Solidify modifier, offset 1, Flip Normals on, material offset pointing to `MAT_Outline`, backface culling on. Start at 0.006 m thickness and keep it equal on all characters.
- Colour management: View Transform = Standard. Convert hex colours from sRGB to linear when setting them in Python.
- Light: one warm sun. Background: soft peach to orange sky.
- Test camera: 85 mm lens. Final video: 1080x1920, 24 fps (change only if I ask).

## 7. Character workflow (follow in order, stop after each step)

1. Write `sheets\Name.md`: name, age, personality, height, colours, clothes, one special item.
2. Wait for approval of the sheet.
3. Block out the body with simple shapes. Screenshot front, side, three-quarter.
4. Add face, hair and clothes. Screenshot.
5. Apply toon materials and outline. Screenshot.
6. Set origins at joints and parent to `CTRL_Name`. No complex armature unless I ask.
7. Add shape keys: `blink`, `smile`, `sad`, `angry`, `surprised`, `mouth_open`.
8. Test a wave and a short walk. Show frames.
9. Save as `characters\Name.blend` and report the path.

## 8. Making many characters

- One character per task and per file.
- Each must differ from all earlier ones in at least 3 of: height, body shape, face shape, hairstyle, main colour, special item.
- Read all files in `sheets\` before designing a new one.
- Keep the same outline, shading method, scale and naming for all.

## 9. Scenes and animation

- Append or link characters from `characters\`; never rebuild them inside a scene.
- One scene per file, starting at frame 1.
- Use ease in/out, anticipation and follow-through. Check foot sliding and objects passing through each other.
- Test with 3 still frames before rendering. Render PNG sequences to `render\scene_XX\`.

## 10. Checklist before reporting "done"

- [ ] Names and collections follow section 5.
- [ ] Style matches section 3.
- [ ] Feet on ground, scale applied, outline clean.
- [ ] Existing work is untouched.
- [ ] File is saved and the path is verified.
- [ ] Screenshots are shown.
