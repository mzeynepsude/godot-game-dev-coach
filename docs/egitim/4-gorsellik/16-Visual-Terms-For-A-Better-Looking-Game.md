# 16 Visual Terms for a Better-Looking Game

For when you say “my game looks too plain” and want to find what is missing

**Why learn the terms?** “Make it realistic” does not say what is missing. Each term solves one problem. If you know its name, you can ask for exactly what you want.

**Do you need all of them?** No. Look at your game, pick what is missing, and add one at a time.

## 1. Shape: what is in the scene?

| Term | What does it do? | When do you need it? | In Godot |
| --- | --- | --- | --- |
| **1. Displacement** | Really moves the surface: water gets waves, ground gets bumps | Water or ground is flat as paper | Vertex shader |
| **2. 3D model** (Blender) | Replaces boxes with a real shape | You cannot tell from far away what the object is | `.glb` file |
| **3. Instancing** | Draws the same tree or rock many times at low cost | The scene is empty | `MultiMeshInstance3D` |

## 2. Material: what is it made of?

| Term | What does it do? | When do you need it? | In Godot |
| --- | --- | --- | --- |
| **4. Procedural texture** | Makes stains, veins and rough patterns without an image file | A road, wall or floor is one flat colour | `NoiseTexture2D` or a shader |
| **5. Normal map** | Fakes cracks, scales or cloth without changing the model | Surfaces are smooth like plastic | `StandardMaterial3D` → Normal Map |
| **6. PBR** (physically based rendering) | Sets how light behaves on a surface: roughness is how matt it is, metallic is whether it is metal | Stone, cloth and metal look the same | `StandardMaterial3D` → Roughness, Metallic |

## 3. Light: how is it lit?

| Term | What does it do? | When do you need it? | In Godot |
| --- | --- | --- | --- |
| **7. Shadow map** | Casts the shadow of a light, so objects stand on the ground | Objects seem to float | `DirectionalLight3D` → Shadow |
| **8. Ambient occlusion** | Slightly darkens corners and places where objects touch | Corners are too bright | `WorldEnvironment` → SSAO |
| **9. HDRI** (360° sky picture) | Is the sky and lights the scene too | The sky is one flat colour, the light looks fake | `WorldEnvironment` → Sky |
| **10. Emissive** | Makes windows, signs or crystals glow in the dark | Light sources look dull in a night scene | `StandardMaterial3D` → Emission |
| **11. Reflection** | Shows lights and objects in water, wet roads and metal | A wet or shiny floor looks matt | `ReflectionProbe` or `WorldEnvironment` → SSR |

## 4. Air and final touches

| Term | What does it do? | When do you need it? | In Godot |
| --- | --- | --- | --- |
| **12. Atmospheric scattering** (distance haze) | Blends far things into the sky colour and adds depth | A far mountain is as sharp as a near rock | `WorldEnvironment` → Fog |
| **13. Volumetric fog** | Fills the air with fog, so light shows as a beam | Light from a lamp or window leaves no trace in the air | `WorldEnvironment` → Volumetric Fog |
| **14. Particle system** | Makes dust, sparks and splashes | Movement leaves no trace | `GPUParticles3D` |
| **15. Bloom** | Adds a halo around bright lights | Lamps and the sun look dull | `WorldEnvironment` → Glow |
| **16. Color grading** | Sets the colour and contrast of the whole picture together | All is in place but the colours do not match | `WorldEnvironment` → Adjustments |

## 5. Easy to mix up

- **Displacement or normal map?** Displacement really changes the shape. A normal map only tricks the light; from the side the surface is still flat.
- **Shadow or ambient occlusion?** A shadow falls from a light and has a direction. Ambient occlusion is the soft darkening in corners and has none.
- **Emissive or bloom?** Emissive makes the surface itself glow. Bloom adds a halo around it. Emissive alone does not light the wall next to it: add a light there.
- **Distance haze or volumetric fog?** Haze fades far things. Volumetric fog shows beams of light.
- **Bloom or color grading?** Bloom affects only bright places. Color grading affects the whole picture.

## 6. Rules that keep the order

- **Fun first.** If the game is not fun with grey boxes, nice graphics will not save it.
- **Shape first, colour last.** Bloom and color grading do not hide an empty scene or a weak model.
- **One step at a time.** Take a picture from the same camera before and after, and compare.
- **Measure the speed.** If the game got slower, make that step lighter.
- **Choose your style.** A low-poly or cartoon game often needs no normal maps.

## 7. Does it work everywhere?

Godot draws the picture in one of three ways (renderers). Web games always use Compatibility.

| Feature | Forward+ | Mobile | Compatibility |
| --- | --- | --- | --- |
| **Ambient occlusion (SSAO)** | Yes | No | Yes, simplified |
| **Volumetric Fog, SSR** | Yes | No | No |
| **ReflectionProbe** | Yes | Yes, up to 8 per mesh | Yes, up to 2 per mesh |
| **Fog, Adjustments** | Yes | Yes | Yes |
| **Glow (bloom)** | Yes | Yes, looks different | Yes, fewer settings |

## Godot Game Dev Coach: how to use it

Say **“My game looks too plain”** and the coach helps you find the missing step.

Ask **“What is a normal map?”** and it explains the term with an example from your own game.

*Checked with the Godot 4.8 documentation. The terms and their order are inspired by Instagram videos by [@cizirt](https://www.instagram.com/cizirt/) and [@dablabs.ai](https://www.instagram.com/dablabs.ai/).*
