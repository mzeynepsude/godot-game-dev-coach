# Game Industry Terms: How Games Are Made and How the Work Is Split

For the coach: explain a term when it comes up, in one plain sentence, with an
example from the user's own game. Never recite the list. Put the words that
belong to game development first (sections 1–3); the planning words in sections
4–6 come from software teams in general, and many game studios use them too.
Section 10 has the words for how a game looks.
Studios use all of these a little differently, so say "usually", and tell the
user to ask how their own team uses a term.

## 1. The stages of making a game

| Stage | Turkish | What happens |
| :--- | :--- | :--- |
| **Concept / pitch** | fikir, sunum | The idea on one page: what the player does and why it is fun |
| **Pre-production** | ön yapım | Prototypes, the design document, the look, the plan |
| **Production** | yapım | The team builds the levels, art, sound and systems |
| **Post-production** | son aşama | Fixing bugs, balancing, polishing |
| **Release and live** | çıkış ve sonrası | Shipping, then patches and new content |

Milestones inside these stages, in their usual order:

1. **Prototype:** a rough, throwaway version; is the idea fun?
2. **First playable:** the core loop can be played for the first time, often
   with placeholder art.
3. **Vertical slice:** one short part of the game at close to final quality.
   It often ends pre-production and is shown to publishers.
4. **Alpha:** the main features are in and the game can be played through;
   content and art may be unfinished.
5. **Beta:** the content is in; the work is mostly bugs, balance and polish.
6. **Release candidate / gold:** the build that can ship if no serious bug is
   found.

A **demo** is a part given to players. It can be made at any stage, so it is not
a fixed step in this list. Contracts and publishers may define alpha and beta
exactly; their definition wins.

## 2. Words that belong to game development

| Term | Turkish | What it means | Example (a simple platform game) |
| :--- | :--- | :--- | :--- |
| **Core loop** | ana döngü | What the player does again and again | Run → jump → collect coins → reach the exit |
| **Mechanic** | mekanik | A rule or action the player uses | Double jump |
| **GDD** | oyun tasarım belgesi | The document that says how the game works | The page on how jumping works |
| **Greybox / blockout** | gri kutu | A level built from simple shapes to test play before art | Platforms as grey boxes |
| **Asset** | varlık | Any model, picture, sound or animation in the game | The enemy model |
| **Placeholder** | geçici varlık | A stand-in until the real asset is ready | A coloured capsule instead of the hero |
| **Level design** | bölüm tasarımı | Where things are and how the player is led | Coins that lead to a hidden path |
| **Balancing / tuning** | denge ayarı | Changing numbers until it feels fair | An enemy that takes 3 hits instead of 5 |
| **Game feel / juice** | oyun hissi | Feedback that makes an action satisfying | Sparkle and sound on pickup |
| **Onboarding / tutorial** | oyunu öğretme | How the first minutes teach the player | A first gap that teaches jumping |
| **HUD** | oyun içi ekran bilgileri | Information on screen during play | Health bar, coin counter |
| **Cutscene** | ara sahne | A scene the player watches | The opening scene |
| **Playtest** | oyun testi | People play while the team watches and takes notes | Three friends try Level 1 |
| **QA** | kalite kontrol | Planned testing to find and report bugs | Try every level with keyboard and gamepad |
| **Polish** | cilalama | Small improvements to something that already works | Add dust when the hero lands |
| **Build** | derleme, sürüm | A version of the game that can be run | The browser version for testers |
| **Feature freeze** | yeni özellik kapanışı | From this day no new features, only fixes | Two weeks before the demo |
| **Certification (cert)** | platform onayı | The console maker's checks before release | Only needed for console versions |
| **Day-one patch** | ilk gün yaması | Fixes released together with the game | — |
| **Postmortem** | proje sonrası değerlendirme | After the project: what went well, what did not | — |
| **Crunch** | aşırı mesai | Long overtime before a deadline; a known problem, not a goal | — |

## 3. Who does which piece

| Role | Turkish | Their pieces of work |
| :--- | :--- | :--- |
| **Producer** | yapımcı | The plan, the schedule, removing blockers |
| **Game designer** | oyun tasarımcısı | Rules, mechanics, balance |
| **Level designer** | bölüm tasarımcısı | Greybox levels, placing objects and challenges |
| **Narrative designer / writer** | anlatı tasarımcısı, yazar | Story, dialogue, quest text |
| **Programmer** | programcı | Gameplay, interface, tools, engine |
| **Artist / animator** | sanatçı, animatör | Concept art, models, interface art, movement |
| **Technical artist** | teknik sanatçı | Shaders, effects, the link between art and code |
| **Sound designer / composer** | ses tasarımcısı, besteci | Sound effects, music |
| **QA tester** | test uzmanı | Finding bugs and reporting them clearly |

In small teams one person has several roles. One feature usually passes through
many hands: for a double jump, a designer writes the rule, a programmer builds it,
an animator makes the movement, a sound designer adds the sound and QA tests it. Each of these becomes its own task.

## 4. Pieces of work, from large to small

| Term | Turkish | What it means | Example (a simple platform game) |
| :--- | :--- | :--- | :--- |
| **Epic** | büyük iş | A large goal made of many stories; takes weeks or more | Level 1, playable from start to end |
| **Feature** | özellik | One system or ability of the game, made of several stories | Collecting coins and spending them in a shop |
| **User story** (story) | kullanıcı hikâyesi | A small finished piece that the player would notice | "As a returning player, I can skip the tutorial" |
| **Task** | görev | One step of the work, from an hour to a day or two | Move the dialogue box higher on the screen |
| **Subtask** | alt görev | A part of a task, when the task is still too big | Change the font size of the box |

Two kinds of work sit beside these:

- **Bug** (hata): something that does not work as designed. The box covers the
  hero: bug. The box works but the user wants it higher: a change, so a task.
- **Spike** (araştırma işi): a short, time-limited experiment to answer a
  question, such as "can the browser build run this shader?". Its result is an
  answer, not finished game code.

The line between epic and feature changes most from team to team. In some tools
a feature contains epics.

**Check for a good story:** can someone play it and say whether it works? If
not, it is probably a task, or too big.

## 5. Time: when the work happens

| Term | Turkish | What it means |
| :--- | :--- | :--- |
| **Sprint** | sprint | A fixed period, usually 1–2 weeks, with one goal and a chosen set of work |
| **Iteration** | yineleme | One round of build, try, improve. A feature often needs several |
| **Milestone** | kilometre taşı | A major stage the game reaches, with a check that proves it |
| **Backlog** | bekleyen işler listesi | The ordered list of work that is not being done yet |

An epic, feature, story or task says **what** is done. A sprint or milestone says
**when**. A sprint is not a size of work: one epic can run over several sprints.

A coaching or AI chat **session** is not one of these units. In the industry
"session" usually means a playtest session, or one sitting of play.

## 6. Planning words heard in daily work

| Term | Turkish | What it means |
| :--- | :--- | :--- |
| **Scope** | kapsam | Everything the team has decided to make |
| **Scope creep** | kapsamın büyümesi | New ideas keep being added and the end moves away |
| **P0 / P1 / P2** | öncelik | Must be done first / goal of this sprint / if time allows |
| **Blocker** | engel | A problem that stops other work until it is solved |
| **Dependency** | bağımlılık | Work that must wait for other work |
| **Definition of Done** | bitti ölçütü | The agreed check before work counts as finished |
| **Stand-up** | kısa günlük toplantı | What I did, what is next, what is blocking me |
| **Retrospective** | sprint değerlendirmesi | After a sprint: what went well, what to change |

## 7. Documents: past, now and next

| Time | Document | Turkish | The question it answers |
| :--- | :--- | :--- | :--- |
| Past | **Development log (devlog)** | geliştirme günlüğü | What did we do on which day? |
| Past | **Decision log** | karar kaydı | What did we choose or drop, and why? |
| Past | **Changelog / patch notes** | sürüm notları | What changed for the player in this version? |
| Now | **GDD, story documents** | oyun tasarım belgesi, hikâye belgeleri | What are the rules of the game today? |
| Now | **Sprint, session note** | sprint, oturum notu | What are we doing now, and where did we stop? |
| Next | **Roadmap** | yol haritası | Which big stages are coming? |
| Next | **Backlog** | bekleyen işler listesi | Which ideas might we do later? |

"Devlog" has a second meaning: posts or videos that show players how the game is
being made. Here it means the team's own log. Where each file goes:
[project-documents.md](./project-documents.md). Printable page to offer the user:
[Turkish PDF](https://github.com/mzeynepsude/godot-game-dev-coach/blob/main/docs/egitim/2-planlama/Oyun-Gelistirmede-Belgeler-Rehberi-Gecmis-Simdi-Gelecek.pdf),
[English PDF](https://github.com/mzeynepsude/godot-game-dev-coach/blob/main/docs/egitim/2-planlama/Game-Dev-Documents-Guide-Past-Now-Next.pdf).

If the user mixes up devlog, changelog, patch notes and postmortem, offer the one-page
comparison: [Turkish PDF](https://github.com/mzeynepsude/godot-game-dev-coach/blob/main/docs/egitim/3-takip-ve-yayin/Oyun-Gelistirme-Terimleri-Devlog-Changelog-Patch-Notes-Postmortem.pdf),
[English PDF](https://github.com/mzeynepsude/godot-game-dev-coach/blob/main/docs/egitim/3-takip-ve-yayin/Game-Dev-Terms-Devlog-Changelog-Patch-Notes-Postmortem.pdf).

### Version numbers (to teach, not to enforce)

A common pattern is **big change . new feature . bug fix** (semantic versioning);
studios use it differently, and many games have their own scheme.

| Version | Turkish | What it says |
| :--- | :--- | :--- |
| `0.1.0` | ilk oynanabilir deneme | First playable try |
| `0.2.0` | yeni özellik | A new feature, such as an inventory |
| `0.2.1` | hata düzeltmesi | Only a bug was fixed |
| `1.0.0` | ilk tam sürüm | The first full release |
| `1.1.0` | çıkıştan sonra yeni içerik | A new level after release |

After `1.9.0` comes `1.10.0`; the parts are separate numbers, not decimals.

Explain this only when the user asks or is about to share a build for the first
time. Then suggest one number and move on. Never correct the user's number, hold
up work, or add a task because of it; a game nobody else plays yet needs none.

## 8. One example, all the way down

- **Milestone:** Demo
  - **Epic:** Level 1, playable from start to end
    - **Feature:** Opening and tutorial
      - **Story:** "As a returning player, I can skip the tutorial"
        - **Task:** Add a "Skip" button to the tutorial
        - **Task:** Start the first level when it is pressed
        - **Task:** Test both with `F5`

All three tasks can fit in one sprint. In a stand-up this sounds like: "I
finished the Skip button. Today I'm making it start the first level. Nothing is
blocking me."

## 9. How much of this to use

- **Solo or a first game:** milestone, sprint and tasks are enough.
- **Small team:** add stories and a backlog.
- **Larger team or Claude Code Game Studios:** epics and stories as well.

Use a term because it helps the work, not to look professional.

## 10. Visual terms: how the game looks

When a 3D game looks too plain, find the one or two missing steps below and do one
at a time, in this order. If the **Studio add-on** is installed, use its
`visual-upgrade.md` for the work itself; this table is for explaining.

| Term | Turkish | What it does | Needed when | In Godot |
| :--- | :--- | :--- | :--- | :--- |
| **Displacement** | yüzey kabartma | Really moves the surface | Water or ground is flat as paper | Vertex shader |
| **3D model** | 3B model | Replaces boxes with a real shape | The object cannot be recognised | `.glb` from Blender |
| **Instancing** | çoğaltma | Draws one object many times at low cost | The scene is empty | `MultiMeshInstance3D` |
| **Procedural texture** | formülle üretilen doku | Makes a pattern without an image file | A road or wall is one flat colour | `NoiseTexture2D` or a shader |
| **Normal map** | normal haritası | Fakes small bumps; the shape stays the same | Surfaces look like plastic | `StandardMaterial3D` |
| **PBR** | fiziksel tabanlı malzeme | Sets how matt or metallic a surface is | Stone, cloth and metal look alike | Roughness, Metallic |
| **Shadow map** | gölge | Casts a light's shadow | Objects seem to float | `DirectionalLight3D` → Shadow |
| **Ambient occlusion** | köşe gölgesi | Darkens corners and contact points | Corners are too bright | `WorldEnvironment` → SSAO (not in Mobile) |
| **HDRI** | 360° gökyüzü görüntüsü | Sky picture that also lights the scene | The sky is one flat colour | `WorldEnvironment` → Sky |
| **Emissive** | kendinden parlama | Makes windows, signs, crystals glow | Light sources look dull at night | `StandardMaterial3D` → Emission |
| **Reflection** | yansıma | Shows lights in water, wet roads, metal | A wet or shiny floor looks matt | `ReflectionProbe`, or SSR (Forward+ only) |
| **Atmospheric scattering** | uzaklık pusu | Blends far things into the sky | Far is as sharp as near | `WorldEnvironment` → Fog |
| **Volumetric fog** | hacimli sis | Fog in the air that shows light beams | Lamp light leaves no trace in the air | `WorldEnvironment` → Volumetric Fog (Forward+ only) |
| **Particle system** | parçacıklar | Dust, sparks, splashes | Movement leaves no trace | `GPUParticles3D` |
| **Bloom** | ışık taşması | Halo around bright lights | Lamps look dull | `WorldEnvironment` → Glow |
| **Color grading** | renk ayarı | Sets the colours of the whole picture | The colours do not match | `WorldEnvironment` → Adjustments |

Often mixed up: displacement changes the shape, a normal map only tricks the light;
a shadow has a direction, ambient occlusion has none; emissive makes the surface glow
but does not light what is around it, so add a light; haze fades far things,
volumetric fog shows beams.

To print or read: [training-guides.md](./training-guides.md) has the 2-page guide.
