<p align="center"><img width="100%" src="assets/robotics-facility.png" alt="FINNDL Robotics Facility — Beni and MicroDuck under stage lights"></p>

<p align="center"><a href="README.ko.md">한국어</a> · <a href="#cue-editor">Cue editor</a> · <a href="#show-mode">Show mode</a> · <a href="#3d-audition">3D Audition</a></p>

**FINNDL Robotics Facility** is a desktop cue editor for live theatre and interactive media art. Beni rounds a corner, lifts its head and changes the colour of its eyes. MicroDuck answers with a call. Here’s how to build that exchange, from the first mark on the floor to the operator’s GO.

These eight films show editing and offline rehearsal in the development build. **Tap a moving preview to play the full film.**

## Cue editor

The **action list** sets the running order. Assign one robot to each action, then arrange that robot’s motions on the **timeline** below. The **stage plan** and **inspector** on the right show where the robot will be and the settings for the selected motion.

[![The main editor with five actions, a stage plan and five tracks for MicroDuck’s Night call. The audio clip is selected.](assets/cue-sheet.png)](assets/cue-sheet.png)

### 01　Shape the route and the pace

**Give Beni a wider entrance.** The first leg runs straight to a waypoint. Drag the handle at the far end of the curve and the path grows from **4.15 m to 4.41 m**. Both end marks stay put.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/entrance-arc.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/entrance-arc.png">
      <img width="100%" src="assets/entrance-arc.webp" alt="The operator bends Beni’s path, adjusts the acceleration graph and previews the entrance on the floor plan">
    </picture>
  </a>
</p>

**[▶ Edit the route · 18 s][entrance-arc]** · [Speed curve](assets/acceleration.png) · [Stage preview](assets/entrance-arc.png) · [MP4](assets/entrance-arc.mp4)

The entrance still takes eight seconds. At **0:04** the operator moves a point on the speed curve to change where Beni eases into the turn. At **0:09** the preview shows where each head movement and crouch falls along the route.

### 02　Layer motion, light and sound

**A second and a half into the entrance, Beni looks up and its eyes change colour.** Add a Tilt, raise the target from 8° to 16° and stretch the movement from one second to 2.5 seconds. Start an Eye LED Pattern on the same beat and cycle both eyes through the palette once every two seconds.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/beni-motion.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/color-cycle.png">
      <img width="100%" src="assets/beni-motion.webp" alt="The operator sets the angle and duration of a head tilt, then adds a colour cycle on a separate eye LED track">
    </picture>
  </a>
</p>

**[▶ Edit motions · 17 s][beni-motion]** · [Eye controls](assets/color-cycle.png) · [Finished tracks](assets/motion-complete.png) · [MP4](assets/beni-motion.mp4)

Each clip opens its own tools. Preview a sequence of colours, change the brightness or work on one eye at a time. For a sound, trim to the phrase on the waveform, set the playback speed, choose whether to preserve pitch and adjust the fades and volume.

<p align="center"><a href="assets/led-editor.png"><img width="46%" src="assets/led-editor.png" alt="LED editor with both eyes selected and six colours in sequence"></a> <a href="assets/audio-editor.png"><img width="49%" src="assets/audio-editor.png" alt="Night call audio editor with waveform trim handles, pitch lock, fades and volume"></a></p>

### 03　Find the beat on the timeline

**Finish the head turn on a particular chirp.** Action 02 has five tracks for sound, beak, tilt, pan and head roll. Use the peaks in the purple waveform to time the green motion clips.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/timeline.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/timeline-trim.png">
      <img width="100%" src="assets/timeline.webp" alt="Head roll snaps to the start of Pan, then the end of Pan snaps to the playhead before the operator scrubs and zooms in">
    </picture>
  </a>
</p>

**[▶ Edit the timeline · 17 s][timeline]** · [Trim at 4.27 s](assets/timeline-trim.png) · [MP4](assets/timeline.mp4)

- **Move** the whole Head roll clip from 2.50 s to **1.00 s**. It snaps to the start of Pan.
- **Trim** the right edge of Pan to the playhead at **4.27 s**. The head turn now lasts **3.27 s**.
- **Scrub and zoom** to check the new timing against the sound and beak tracks. Both keep their original positions.

## Show mode

**How far will one GO take the scene?** Switch from editing to the running order to see which actions are playing and which one needs the next GO. In this rehearsal Beni and MicroDuck share the stage for six seconds, each with its own action.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/call.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/call.png">
      <img width="100%" src="assets/call.webp" alt="The timing preview shows two progress bars running together for six seconds, then action 03 taking over. The next manual GO is 04">
    </picture>
  </a>
</p>

**[▶ Preview the sequence · 14 s][call]** · [Standby](assets/show.png) · [Two actions running](assets/call.png) · [MP4](assets/call.mp4)

| Cue | Scene time | Trigger |
| --- | --- | --- |
| 01 · Beni | 0–8 s | **Auto-Continue** starts 02 two seconds into the entrance. |
| 02 · MicroDuck | 2–10 s | **Auto-Follow** starts 03 as soon as the call and movements finish. |
| 03 · Beni | 10–12.5 s | A short response ends the chain. The operator holds for a **manual GO**. |
| 04 · MicroDuck | Next GO | The operator takes the cue from the actor. |

**Preview Action Sequence** shows when cues overlap and hand off. Open **3D Audition** to see what each robot is doing at that moment.

## 3D Audition

**First Light** / Beni dips, looks up and changes the colour of its eyes. MicroDuck tilts its head and answers with a flick of its beak.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/first-light.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/3d-audition.png">
      <img width="100%" src="assets/first-light.webp" alt="Two cues run together in the 3D Audition window, with Beni on the left and MicroDuck on the right">
    </picture>
  </a>
</p>

**[▶ Play · 18 s][first-light]** · [Stage still](assets/3d-audition.png) · [MicroDuck in profile](assets/microduck-side.png) · [MP4](assets/first-light.mp4)

<p align="center"><a href="assets/beni.png"><img width="49%" src="assets/beni.png" alt="Cue 01, First Light — Beni turning its head with violet eye lights"></a> <a href="assets/microduck.png"><img width="49%" src="assets/microduck.png" alt="Cue 02, The Answer — MicroDuck tilting its head with its beak open"></a></p>

The film plays the same six seconds three ways. At **0:00** follow Beni, at **0:06** watch MicroDuck, and at **0:12** see both cues together. Opening 3D Audition changes **GO** to **AUDITION**, so the operator can rehearse the next cue without sending it to a robot.

## MicroDuck

**Night Call** / Thirteen chirps in eight seconds. How wide should the beak open on the quietest one?

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/night-call.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/beak.png">
      <img width="100%" src="assets/night-call.gif" alt="MicroDuck’s beak opens as the playhead crosses the purple waveform and green motion curve">
    </picture>
  </a>
</p>

**[▶ Play with sound · 8 s][night-call]** · [Beak Editor](assets/beak.png) · [MP4](assets/night-call.mp4)

The purple waveform is the sound. The green line controls the beak. In this take, the operator placed the points by hand. At **4.27 s** the beak opens to **96%**. The editor can also generate a first pass from the waveform and protect hand-placed points.

<p align="center"><a href="assets/microduck-timeline.png"><img width="49%" src="assets/microduck-timeline.png" alt="Night Call in the cue list with five tracks for audio, beak, tilt, pan and head roll"></a> <a href="assets/head-pitch.png"><img width="49%" src="assets/head-pitch.png" alt="MicroDuck head pitch keyframes in the motion editor"></a></p>

[Five-track timeline](assets/microduck-timeline.png) · [Head pitch editor](assets/head-pitch.png)

A small nod can follow the last chirp. Give the tilt its own timing while the audio, beak, pan and head roll keep theirs.

## Beni

**In the Round** / The camera circles Beni as it lowers its body and rises again. Watch the shoulder fold above the wheel, then follow the slim link down to the hub.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/in-the-round.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/beni-front.png">
      <img width="100%" src="assets/in-the-round.webp" alt="A full orbit in Beni’s 3D Audition view, showing the articulated legs, wheels and rear battery">
    </picture>
  </a>
</p>

**[▶ Play · 12 s][in-the-round]** · [Front](assets/beni-front.png) · [Side](assets/beni-side.png) · [Rear](assets/beni-rear.png) · [MP4](assets/in-the-round.mp4)

### Where should Beni look?

In the original entrance, before the wider turn, Beni travels **4.15 m in 8 s**. The operator picks a point on the floor plan for Beni to watch while it rounds the bend. The route and the gaze are separate edits.

<p align="center"><a href="assets/beni-blocking.png"><img width="49%" src="assets/beni-blocking.png" alt="Beni’s curved entrance with a waypoint, control handles and a speed graph"></a> <a href="assets/beni-gaze.png"><img width="49%" src="assets/beni-gaze.png" alt="Look at point selected on Beni’s pan track, separate from travel and crouch"></a></p>

[Route and speed curve](assets/beni-blocking.png) · [Look at point](assets/beni-gaze.png)

## Crossing Light

**What if the director asks for a slower entrance?** In this earlier rehearsal, Beni crosses a 6 × 4 m stage along a 4.89 m path. The tilt should start two seconds after GO. The eyes should change colour at a particular spot on the floor.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/crossing-light.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/stage-preview.png">
      <img width="100%" src="assets/rehearsal.gif" alt="Earlier Crossing Light rehearsal with Beni following a route across the stage">
    </picture>
  </a>
</p>

**[▶ Play · 24 s][crossing-light]** · [Studio](assets/studio.png) · [Route](assets/route-editor.png) · [Stage](assets/stage-preview.png) · [MP4](assets/crossing-light.mp4)

| Travel | Tilt | LED mark | LED time |
| --- | ---: | ---: | ---: |
| [10 s](assets/eye-led.png) | 2.00 s | 2.50 m | 5.07 s |
| [15 s](assets/slower-entrance.png) | 2.00 s | 2.50 m | 7.61 s |

The tilt keeps its beat. The editor shifts the light change by **2.54 seconds** to keep it on the same mark.

---

**Project status**　FinndlStudio is developing this independent application in Python and PySide6. The films show planned motion. Physical tests with Beni are ongoing, and timing and stopping accuracy vary. MicroDuck’s performance here is simulated. This public repository contains documentation and media. The implementation is private.

**Model credits**　Beni is adapted from [Open-Beni](CREDITS.md#beni). MicroDuck uses simplified original meshes © [Pollen Robotics](https://github.com/pollen-robotics/microduck_rl). Media showing MicroDuck are shared under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). [Credits and changes](CREDITS.md)

[first-light]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/first-light.mp4
[night-call]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/night-call.mp4
[in-the-round]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/in-the-round.mp4
[crossing-light]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/crossing-light.mp4
[entrance-arc]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/entrance-arc.mp4
[beni-motion]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/beni-motion.mp4
[timeline]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/timeline.mp4
[call]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/call.mp4
