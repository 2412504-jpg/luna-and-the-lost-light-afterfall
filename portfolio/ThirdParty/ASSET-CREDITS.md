# Third-party art

See [Northstar, December 27](NORTHSTAR.md) for new models, textures and dialogue.

## Dead Air in Northstar, 21 December 2026

The new Moon uses the [NASA CGI Moon Kit](https://science.nasa.gov/svs/cgi-moon-kit/) by Ernie Wright at NASA Scientific Visualization Studio. LROC colour data come from NASA, GSFC and Arizona State University. Local surface slopes derive from the LOLA elevation grid by NASA, GSFC and MIT. The fictional fractures and lighting were created for Afterfall. The agencies do not endorse the game.

Dead Air uses original articulated models for Leila, Iris and Orin Voss. Earlier character assets remain in other routes. The new 66 English voice clips were synthesized locally with Kokoro-82M.

- Haven Earth viewport: NASA, Blue Marble VIIRS, PIA18033, https://science.nasa.gov/photojournal/earth/.
- Leila (Female_Adult_06) and Iris (Female_Child_01): adapted from the Microsoft Rocketbox avatar library, MIT, https://github.com/microsoft/Microsoft-Rocketbox. In-place animation clips and fictional characterization authored for Afterfall.
- Mara (Female_Adult_04) and Noah (Male_Child_01): adapted from the Microsoft Rocketbox avatar library under the same included MIT license, with original in-place idle, conversation and walking animation clips for Night Manifest.
- Day 0 Meridian broadcast and rupture scream: original fictional performances synthesized offline with Kokoro-82M (af_heart and af_bella). The rupture and mix are generated in Blender/score_quay_rupture.py.
- Afterfall original dialogue: synthesized offline with Kokoro-82M (af_heart, af_sky, am_onyx, af_nicole). No real person's voice is represented as a recording.

- NASA / GSFC / Arizona State University: South Pole Illumination Map (PIA13720), https://science.nasa.gov/photojournal/south-pole-illumination-map/.
- Poly Haven, CC0: Wood Table 001, Concrete Floor 02, Kloppenheim 06 (Pure Sky). https://polyhaven.com/license
- Microsoft Rocketbox avatar library, MIT. https://github.com/microsoft/Microsoft-Rocketbox. The original license is included.
- Mira: Female_Adult_07; Reyes: Male_Adult_04. Textured GLB conversions from https://github.com/927tanmay/react-ai-voice-avatar, with their asset notice included.
- Ellis: Marcus model from https://github.com/memoriesrohit/avatar-studio, derived from Rocketbox. MIT license included. The in-game import uses one outfit and bakes the selected pose.
- Station / unidentified carrier narration and crew dialogue: generated with Kokoro-82M (af_nicole for the carrier; am_michael, af_bella, am_adam for Ellis, Mira and Reyes), using the ONNX community conversion, Apache 2.0. https://huggingface.co/hexgrad/Kokoro-82M and https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX. The bundled audio is synthesized for the fictional game; it is not a recording of a real crew member. Model weights and runtime are not distributed with the game.

The characters and mission are fictional. NASA's illumination observations provide the scientific setting.

- Lunar surface albedo in The Broken Moon. NASA Scientific Visualization Studio CGI Moon Kit, NASA / GSFC / Arizona State University. https://svs.gsfc.nasa.gov/4720/

### Undertow variants

The Drowned reuse the credited Reyes and Mara adult rigs and textures (Microsoft Rocketbox Male_Adult_04 and Female_Adult_04, MIT). Afterfall adds procedural skin and fabric treatments, salvage accessories, movement and synthesized voices. The existing license and conversion notices apply.
