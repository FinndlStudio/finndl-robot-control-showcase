<p align="center"><img width="100%" src="assets/robotics-facility.png" alt="FINNDL Robotics Facility — Beni and MicroDuck under stage lights"></p>

<p align="center"><a href="README.ko.md">한국어</a> · <a href="#3d-audition">3D Audition</a> · <a href="#microduck">MicroDuck</a> · <a href="#beni">Beni</a></p>

**FINNDL Robotics Facility** is a desktop cue editor for live theatre and interactive media art. Draw an entrance, give a robot a line, then run the scene from the audience’s point of view.

The films below show offline rehearsals in the development build. Each action belongs to one robot. Linked actions let two robots share the stage.

## 3D Audition

**First Light** / Beni dips, looks up and changes the colour of its eyes. MicroDuck tilts its head and answers with a flick of its beak.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/first-light.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/3d-audition.png">
      <img width="100%" src="assets/first-light.webp" alt="Two cues run together in the 3D Audition window, with Beni on the left and MicroDuck on the right">
    </picture>
  </a>
</p>

**[▶ Play · 18 s][first-light]** · [Stage still](assets/3d-audition.png) · [MP4](assets/first-light.mp4)

<p align="center"><a href="assets/beni.png"><img width="49%" src="assets/beni.png" alt="Cue 01, First Light — Beni turning its head with violet eye lights"></a> <a href="assets/microduck.png"><img width="49%" src="assets/microduck.png" alt="Cue 02, The Answer — MicroDuck tilting its head with its beak open"></a></p>

The film plays the same six seconds three ways. At **0:00** follow Beni, at **0:06** watch MicroDuck, and at **0:12** see both cues together. Opening 3D Audition changes **GO** to **AUDITION**, so the operator can rehearse the next cue without sending it to a robot.

## MicroDuck

**Night Call** / Thirteen chirps in eight seconds. How wide should the beak open on the quietest one?

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/night-call.mp4">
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
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/in-the-round.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/beni-front.png">
      <img width="100%" src="assets/in-the-round.webp" alt="A full orbit in Beni’s 3D Audition view, showing the articulated legs, wheels and rear battery">
    </picture>
  </a>
</p>

**[▶ Play · 12 s][in-the-round]** · [Front](assets/beni-front.png) · [Side](assets/beni-side.png) · [Rear](assets/beni-rear.png) · [MP4](assets/in-the-round.mp4)

### Where should Beni look?

In this entrance, Beni travels **4.15 m in 8 s**. The operator picks a point on the floor plan for Beni to watch while it rounds the bend. The route and the gaze are separate edits.

<p align="center"><a href="assets/beni-blocking.png"><img width="49%" src="assets/beni-blocking.png" alt="Beni’s curved entrance with a waypoint, control handles and a speed graph"></a> <a href="assets/beni-gaze.png"><img width="49%" src="assets/beni-gaze.png" alt="Look at point selected on Beni’s pan track, separate from travel and crouch"></a></p>

[Route and speed curve](assets/beni-blocking.png) · [Look at point](assets/beni-gaze.png)

## Crossing Light

**What if the director asks for a slower entrance?** In this earlier rehearsal, Beni crosses a 6 × 4 m stage along a 4.89 m path. The tilt should start two seconds after GO. The eyes should change colour at a particular spot on the floor.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/crossing-light.mp4">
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

**Model credits**　Beni is adapted from [Open-Beni](CREDITS.md#beni). MicroDuck uses modified models © [Pollen Robotics](https://github.com/pollen-robotics/microduck_rl). Media showing MicroDuck are shared under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). [Credits and changes](CREDITS.md)

[first-light]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/first-light.mp4
[night-call]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/night-call.mp4
[in-the-round]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/in-the-round.mp4
[crossing-light]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/crossing-light.mp4
