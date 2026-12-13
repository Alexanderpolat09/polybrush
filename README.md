<h1 align="center">Polybrush - In-Editor 3D Sculpting and Texture Blending Addon on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-4c9a2a?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Polybrush - 3D sculpting, texture blending, vertex color painting, mesh editing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Polybrush on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://alexanderpolat09.github.io/polybrush/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Polybrush

Polybrush is a 3D modeling and sculpting extension for the Unity Editor, developed by Unity Technologies. It lets developers shape meshes, blend textures, paint vertex colors, and scatter props directly in the scene view without leaving the editor.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz |
| RAM | 4 GB | 16 GB |
| GPU | DirectX 11 compatible, 1 GB VRAM | DirectX 12 compatible, 4 GB VRAM |
| Storage | 500 MB free | 2 GB free |
| Unity Editor | Unity 2022.3 LTS | Unity 6 LTS |

## Recipes

### Recipe 1: Sculpt a terrain-like surface on a subdivided plane

Start from a flat mesh and push it into rolling shapes.
​
1. Create a Plane and scale it up, then add a ProBuilder or Unity mesh with enough subdivisions.
2. Select the plane and open the Polybrush window from Tools > Polybrush > Polybrush Window.
3. Switch the brush mode to Sculpt and choose Push/Pull from the brush type dropdown.
4. Set a low brush strength, then drag across the plane to raise and lower areas.
5. Hold Ctrl while dragging to invert the brush direction and carve dips.

**Gotcha:** Sculpt mode needs vertices to move, so a plane with only four vertices will not deform no matter how hard you brush.

### Recipe 2: Blend two terrain textures with the Texture Paint brush

Replace tiling repetition by painting a second material over the mesh.

1. Assign a material with two terrain layers or a shader that supports blending to the mesh.
2. Open the Polybrush window and choose the Texture Paint mode.
3. Click the material slot in the brush settings and pick the target texture layer.
4. Set the brush falloff and strength, then paint over the surface to blend the texture in.
5. Use the Reset command in the brush settings to clear the paint data if the result goes wrong.

**Gotcha:** Texture painting writes to vertex data or a texture mask depending on the material, so materials without the right shader will show no visible change.

### Recipe 3: Paint vertex colors for cheap ambient shading

Add color variation to a mesh without extra textures.

1. Select the target mesh and switch the Polybrush window to Vertex Paint mode.
2. Click the color swatch and pick a tint from the color picker.
3. Lower the brush strength so the color builds up gradually.
4. Paint across the mesh, then switch colors and paint a second area.
5. Verify the result by assigning a material that reads vertex color in its shader.
​
**Gotcha:** Most default materials ignore vertex colors, so the paint will look invisible until a vertex-color shader is applied.

### Recipe 4: Scatter props across a surface with the Scatter brush

Place prefabs in a natural-looking distribution over uneven geometry.
​
1. Enter Scatter mode in the Polybrush window and drag a prefab from the Project panel into the prefab slot.
2. Adjust the brush radius, density, and scale range in the brush settings.
3. Set the surface offset so props sit slightly above the mesh and avoid clipping.
4. Paint across the surface to place instances, then review placement in the scene view.
5. Use the Erase modifier in the scatter settings to remove unwanted instances.

**Gotcha:** Scattered prefabs are stored in the scene, so painting heavily across an entire level can inflate scene size quickly.

### Recipe 5: Smooth out faceted geometry after sculpting

Clean up rough patches left behind by sculpt strokes.
​
1. Switch to Sculpt mode and select the Smooth brush type.
2. Set a low strength value, roughly ten to twenty percent.
3. Brush repeatedly over the faceted area with short strokes.
4. Alternate between Smooth and Push/Pull to keep the silhouette intact.

**Gotcha:** Over-smoothing flattens intentional detail, so work in short passes and check the wireframe view between strokes.

### Recipe 6: Save and reuse a custom brush setting

Keep a tuned brush preset so it can be applied to other meshes.

1. Configure the brush radius, falloff, strength, and mode in the Polybrush window.
2. Click the brush settings dropdown arrow to open the preset options.
3. Choose Save Brush Settings and name the preset.
4. Reload it later from the same dropdown on any selected mesh.

**Gotcha:** Brush presets are stored per project, so copying them to another project requires moving the saved asset manually.

## FAQ

### Does Polybrush work on meshes created outside ProBuilder?

Yes. Polybrush operates on standard Unity meshes, including imported models, as long as the mesh is not read-only and has sufficient vertex density.

### Where does Polybrush store painted data?

Depending on the mode, data is written into mesh vertex channels, additional UV sets, or scene objects. Texture blending may use a texture mask stored alongside the material.

### Can Polybrush edits be undone?

Yes, sculpt, paint, and scatter operations register with Unity's undo system, so Ctrl+Z reverts individual strokes during the same session.

### Does Polybrush require ProBuilder to be installed?

No. Polybrush installs and runs independently, though ProBuilder meshes are a common starting point for sculpting work.

## Notes

Polybrush and Unity are trademarks of Unity Technologies. Sculpting, painting, and scatter behavior depends on the shader and mesh setup in each project, so results vary by asset and Unity version.

<!-- m:ebcfa6245b -->

