# Northstar  /  Dead Air
## Asset and tool record • 27 December 2026

The earlier [art and audio notices](ASSET-CREDITS.md) still apply. New materials and models have been built into the Windows player. The player needs no AI runtimes, accounts or internet connection for Dead Air.

### Dock, trains and workshop

[Poly Haven](https://polyhaven.com/license) supplies the following CC0 texture sets. Each set includes diffuse colour, an OpenGL normal map and a packed ambient occlusion, roughness and metalness map. The originals are under Assets/Resources/Northstar. The Unity importer treats the colour map as colour and reads the data maps separately.

| Material | Artist | Source |
|---|---|---|
| Metal Plate | Rob Tuytel | [metal_plate](https://polyhaven.com/a/metal_plate) |
| Metal Plate 02 | Rob Tuytel | [metal_plate_02](https://polyhaven.com/a/metal_plate_02) |
| Concrete Floor 02 | Rob Tuytel | [concrete_floor_02](https://polyhaven.com/a/concrete_floor_02) |
| Wood Planks | Amal Kumar | [wood_planks](https://polyhaven.com/a/wood_planks) |

**Canal Steel** is a new procedural graph made for Afterfall using the local Material Maker 1.8. The source is MaterialMaker/CanalSteel.ptex. Its tiled colour, normal and packed data maps give the dry dock, yard cover and pump surfaces a common corroded finish. Source images are 2,048 pixels square. The Unity profile limits the imported textures to 1,024 pixels. [Material Maker command line](https://rodzill4.github.io/material-maker/doc/command_line.html) and [MIT licence](https://github.com/RodZill4/material-maker/blob/master/LICENSE.md).

**Blender 5.3** produced the editable West Rail workshop, Keelbreaker and Conductor parts, and articulated Bellkeeper. The files, build scripts and source geometry are in Blender/Northstar. The FBX meshes are in Assets/Resources/Northstar. Runtime pose, damage and equipment logic lives in the mission scripts.

### Original artwork and reconstruction

The field bag and brass diving bell reference are original generated illustrations made from written briefs for this project. Their prompts are in Blender/Northstar. All eight weapon thumbnails come from the playable Unity weapons. The two hunt portraits come from their in-game models.

The diving helmet began with a local CPU reconstruction of the isolated concept using [TripoSR](https://github.com/VAST-AI-Research/TripoSR) by Tripo AI and Stability AI, under the [MIT licence](TripoSR-LICENSE.txt). The [model checkpoint](https://huggingface.co/stabilityai/TripoSR) was obtained through Hugging Face. The editable PLY is supplied. Blender reduced and fitted that shape to the larger original crane guardian. The model weights and TripoSR runtime are outside the distribution.

### Voices and mix

The 136 additional Dead Air takes were synthesized locally with the existing cast presets through kokoro-js and the [ONNX conversion](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX) of [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M). See the [Apache 2.0 notice](Kokoro-LICENSE.txt). These performances portray fictional characters.

| Character | Preset |
|---|---|
| Daniel | am_michael |
| Leila | af_aoede |
| Iris and the imitation | af_bella |
| Dr. Voss | bm_fable |
| Mira | af_jessica |
| Reyes | am_fenrir |

Editing included separate reads for pauses, phrasing and interruptions, level control, timed captions and movement tied to playback. The bank retains all 455 previous recordings and holds 591 entries. The cue sheet records the 136 new takes. The original campaign and film retain their existing performances. FFmpeg was used for listening copies, verification and the silent field guide. The guide uses frames from the Windows test player.

No ElevenLabs, Audacity, ComfyUI, Freesound or hosted Tripo Studio output is included. No paid subscription, trial, credit purchase or cloud API key is needed.
