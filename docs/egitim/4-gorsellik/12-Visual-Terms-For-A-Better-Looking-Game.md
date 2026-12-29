# 12 Visual Terms for a Better-Looking Game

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
| **4. Normal map** | Fakes cracks, scales or cloth without changing the model | Surfaces are smooth like plastic | `StandardMaterial3D` → Normal Map |
| **5. PBR** (physically based rendering) | Sets how light behaves on a surface: roughness is how matt it is, metallic is whether it is metal | Stone, cloth and metal look the same | `StandardMaterial3D` → Roughness, Metallic |

## 3. Light: how is it lit?

| Term | What does it do? | When do you need it? | In Godot |
| --- | --- | --- | --- |
| **6. Shadow map** | Casts the shadow of a light, so objects stand on the ground | Objects seem to float | `DirectionalLight3D` → Shadow |
| **7. Ambient occlusion** | Slightly darkens corners and places where objects touch | Corners are too bright | `WorldEnvironment` → SSAO |
| **8. HDRI** (360° sky picture) | Is the sky and lights the scene too | The sky is one flat colour, the light looks fake | `WorldEnvironment` → Sky |

## 4. Air and final touches

| Term | What does it do? | When do you need it? | In Godot |
| --- | --- | --- | --- |
| **9. Atmospheric scattering** (distance haze) | Blends far things into the sky colour and adds depth | A far mountain is as sharp as a near rock | `WorldEnvironment` → Fog |
| **10. Particle system** | Makes dust, sparks and splashes | Movement leaves no trace | `GPUParticles3D` |
| **11. Bloom** | Adds a halo around bright lights | Lamps and the sun look dull | `WorldEnvironment` → Glow |
| **12. Color grading** | Sets the colour and contrast of the whole picture together | All is in place but the colours do not match | `WorldEnvironment` → Adjustments |

## 5. Easy to mix up

- **Displacement or normal map?** Displacement really changes the shape. A normal map only tricks the light; from the side the surface is still flat.
- **Shadow or ambient occlusion?** A shadow falls from a light and has a direction. Ambient occlusion is the soft darkening in corners and has none.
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
| **Fog, Adjustments** | Yes | Yes | Yes |
| **Glow (bloom)** | Yes | Yes, looks different | Yes, fewer settings |

## Godot Game Dev Coach: how to use it

Say **“My game looks too plain”** and the coach helps you find the missing step.

Ask **“What is a normal map?”** and it explains the term with an example from your own game.

*Checked with the Godot 4.8 documentation. The order of the 12 terms is inspired by an Instagram video by [@cizirt](https://www.instagram.com/cizirt/).*
