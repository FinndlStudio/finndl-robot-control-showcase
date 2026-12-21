[한국어](README.ko.md) · [Timing](#on-the-mark) · [Rehearsal](#in-rehearsal) · [All films](REHEARSAL.md)

# FINNDL Robotics Facility

FINNDL Robotics Facility is **show control software for robot performers**, in development at FINNDL ARTLAB. Build a scene one cue at a time, from Beni’s entrance and greeting to MicroDuck’s reply.

[![Play the English film. Follow Beni and MicroDuck from the cue editor to a 3D rehearsal.](assets/en/facility-wide-r04.jpg)](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@1af11cc2b696f0c3fc3389ced6228379a3adae76/assets/facility-wide-r04-en.mp4)

**[▶ Watch in English · 1:18](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@1af11cc2b696f0c3fc3389ced6228379a3adae76/assets/facility-wide-r04-en.mp4)**　[MP4 on GitHub](assets/facility-wide-r04-en.mp4)

At **0:52**, a click on GO starts the scene. When the playhead reaches the speech waveform, Beni says hello on the virtual stage.

## On the mark

*“Give Beni five more seconds to cross. Keep the nod on the beat and the light on the same mark.”*

Set the head tilt to start **2 seconds** into the action. Set the eye colour change **2.50 metres along the route**. Lengthen the move from 10 to 15 seconds. The editor shifts the light by 3.01 seconds. The tilt stays put.

[![Two timelines on the same 15-second scale. The green tilt stays at 2 seconds. The amber eye cue moves from 5.98 to 8.99 seconds.](assets/en/mark.png)](assets/en/mark.png)

Compare the original editor views at [10 s](assets/en/fixed-axis-10.png) and [15 s](assets/en/fixed-axis-15.png). Both use the same 4.15 m curve. These are planned times. On the floor, Beni’s progress is estimated from telemetry.

## Building the exchange

Beni crosses the stage looking towards a fixed point. MicroDuck turns at the sound of a call. **One action belongs to one robot.** Two actions can run together.

[![Cue 02 selected in the action list above five tracks. The floor plan and sound controls are on the right.](assets/en/cue-sheet.png)](assets/en/cue-sheet.png)

### Beni’s entrance
Pull the curve out to leave more room for a prop. In this variation the path grows from 4.15 to 4.41 m. Both ends stay fixed. Reshape the acceleration to fit the new path into eight seconds.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/entrance-arc.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/path.jpg">
      <img width="100%" src="assets/path.webp" alt="Beni’s route bends as the operator moves a control handle. The start and end marks stay still.">
    </picture>
  </a>
</p>

**[▶ Shape the route · 18 s](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/entrance-arc.mp4)**　[Speed curve](assets/en/acceleration-dialog.png)　[Set the gaze](assets/en/beni-gaze.png)

### A change of expression
Beni looks up 16° while both eyes cycle through the colours. The tilt takes 2.5 seconds. The light carries on for another 1.5 seconds. Adjust either clip without touching the route.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/beni-motion.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/lights.jpg">
      <img width="100%" src="assets/lights.webp" alt="Beni tilts its head and changes eye colour in 3D Audition. Play the clip to see the editing controls.">
    </picture>
  </a>
</p>

**[▶ Edit tilt and light · 17 s](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/beni-motion.mp4)**　[Eye palette](assets/en/color-cycle.png)　[Finished tracks](assets/motion-complete.png)

### MicroDuck’s reply
Slide the head roll to the start of the turn. Then drag the end of the pan clip. It snaps to the playhead at **4.27 s**, on a chirp. The purple waveform stays in place.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/timeline.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/trim.jpg">
      <img width="100%" src="assets/trim.webp" alt="The end of the selected pan clip snaps to the 4.27-second playhead below the waveform.">
    </picture>
  </a>
</p>

**[▶ Edit the timeline · 18 s](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/timeline.mp4)**　[Inspect the cut](assets/en/trim-pointer.png)　[Audio editor](assets/en/audio-editor.png)

### Thirteen chirps in eight seconds

Use the peaks of the recording to draft a beak curve. Keep the points you like, then adjust a single syllable by hand. The green line below is the opening of the beak.

[![Night Call. The peaks of the editable green curve follow the thirteen sounds in the purple waveform.](assets/en/wave.png)](assets/en/beak-auto.png)

**[▶ Generate a draft · 16 s](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/beak-auto.mp4)**　**[▶ Hear the hand-keyed take · 8 s](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/night-call.mp4)**

## In rehearsal

Open **3D Audition** and the main GO becomes AUDITION. Watch the same six seconds from Beni’s side, from MicroDuck’s side, then with both on stage. Fold the always-on-top window to reach the tracks while playback continues.

[![The two robots face one another in Stage view. Both cues appear in the running list.](assets/en/duo48.png)](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/first-light.mp4)

**[▶ First Light · 18 s](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/first-light.mp4)**　[Over the editor](assets/en/audition-studio.png)　[Folded](assets/en/audition-folded.png)　[Restored](assets/en/audition-restored.png)

### Where does the next GO fall?

In **Show mode**, preview the running order without sending movement commands. Here cue 02 joins 01 after two seconds. For six seconds both timers run. Cue 03 follows 02, then 04 waits for the next manual GO.

[![Show mode timing preview. Cues 01 and 02 are running together. Cue 04 is the next manual GO.](assets/en/overlap.png)](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/call.mp4)

**[▶ Follow the handoff · 14 s](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/call.mp4)**　[Operator’s cue sheet, Pilot and OSC](REHEARSAL.md#calling-the-show)

---

**[Explore all nine short films and the rehearsal notes →](REHEARSAL.md)**

FinndlStudio is developing the app in Python and PySide6. **Beni is in physical trials.** Travel, stopping and timing accuracy vary. **MicroDuck is shown in simulation.** This repository contains the showcase and media. The source and installers are private.

Beni uses [Open-Beni](CREDITS.md#beni). MicroDuck uses meshes © Pollen Robotics. Media featuring MicroDuck are [CC BY-NC-SA 4.0](CREDITS.md#microduck). [Credits and adaptations](CREDITS.md) · [한국어](README.ko.md)
