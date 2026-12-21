[← Showcase](README.md) · [한국어](REHEARSAL.ko.md) · [Nine shorts](#nine-short-films) · [Calling the show](#calling-the-show)

# Rehearsal notes

## From the editor to the stage

[![Play the English film. Follow Beni and MicroDuck from the cue editor to a 3D rehearsal.](assets/en/facility-wide-r04.jpg)](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@1af11cc2b696f0c3fc3389ced6228379a3adae76/assets/facility-wide-r04-en.mp4)

**[▶ Watch in English · 1:18](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@1af11cc2b696f0c3fc3389ced6228379a3adae76/assets/facility-wide-r04-en.mp4)**　[MP4 on GitHub](assets/facility-wide-r04-en.mp4)

- **0:06** Draw Beni’s path. At **0:12**, set the travel time and adjust the acceleration curve.
- **0:22** Drag the head turn to overlap the move. At **0:27**, set both eyes to orange.
- **0:32** Type “Hi, I’m Beni.” in the speech editor and generate the voice clip. At **0:39**, edit MicroDuck’s beak curve against the waveform.
- **0:47** Check the standby cue. At **0:52**, GO starts *Approach* and *Reply* together. Watch the timeline alongside the simulated stage.
- **1:02** The next pair of cues takes over. Beni jumps once, then both performers bow.

## Nine short films

| Play | Watch for | File |
| --- | --- | --- |
| [The Arrival](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/the-arrival.mp4) | Beni rolls 34 cm and gets a reply | [0:06](assets/the-arrival.mp4) |
| [Entrance Arc](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/entrance-arc.mp4) | Shape the path and the pace | [0:18](assets/entrance-arc.mp4) |
| [A Look Up](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/beni-motion.mp4) | Tilt, eye colours and cycle time | [0:17](assets/beni-motion.mp4) |
| [On the Beat](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/timeline.mp4) | Move, snap, trim and scrub | [0:18](assets/timeline.mp4) |
| [From Sound](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/beak-auto.mp4) | Turn sound into beak motion | [0:16](assets/beak-auto.mp4) |
| [Night Call](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/night-call.mp4) | The same sound, timed by hand | [0:08](assets/night-call.mp4) |
| [First Light](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/first-light.mp4) | One passage, three views | [0:18](assets/first-light.mp4) |
| [In the Round](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/in-the-round.mp4) | Beni from all sides | [0:12](assets/in-the-round.mp4) |
| [The Handoff](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/call.mp4) | Two cues and the next GO | [0:14](assets/call.mp4) |

*From Sound* and *Night Call* include the original synthesized calls. The other shorts are silent. Click a film title to play it or use the file link to open the MP4 on GitHub.

## The route and the gaze

**Where does the robot start?** Place Beni on the plan and set its heading. By default, Beni’s next action starts from its previous destination. If the crew carries Beni to another entrance, dragging the linked start registers a new mark. The operator must also reposition the real robot.

[![The route editor shows a straight first leg, a curved second leg and the projected pose at 4.20 seconds.](assets/en/entrance-arc.png)](assets/en/entrance-arc.png)

**How should Beni get there?** Add a waypoint. Keep the approach straight and bend the second leg with the handle. The red line is the plan. Choose the travel direction and set the body turn independently. In [Entrance Arc](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/entrance-arc.mp4), the speed editor opens at 0:04. Move an interior point to change the acceleration, then watch the stage plan from 0:09.

[![The edited speed envelope eases into a plateau and returns to zero.](assets/en/acceleration-dialog.png)](assets/en/acceleration-dialog.png)

**What holds Beni’s attention?** For a look towards the audience, hold a stage heading. To follow a stationary prop as Beni passes, pick a point on the plan. As Beni travels the original 4.15 m path, it looks towards X 0.65 m, Y 1.90 m. Both options use the head pan track and require independent steering and a known stage heading. Looking at a point also needs a position estimate. Head travel and sensor accuracy limit the result.

[![The inspector sets Look at point for the pan track. The blue move clip remains separate.](assets/en/beni-gaze.png)](assets/en/beni-gaze.png)

## A gesture in three layers

1. **Weight.** Lower the body into a turn. In the [crouch inspector](assets/en/beni-height.png), the first dip begins at 1.20 s and lasts 1.50 s. A second clip can carry a different depth.
2. **Attention.** In [A Look Up](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/beni-motion.mp4), add a tilt at 1.50 s, change 8° to 16° and give the motion 2.50 s. The light starts with the tilt in this exercise. For a location-based change, compare the [10-second](assets/en/fixed-axis-10.png) and [15-second](assets/en/fixed-axis-15.png) versions instead.
3. **Light.** Pick one eye or both. Set a colour sequence, brightness and cycle time. Two passes through a two-second cycle fill the four-second clip.

[![Eye editor showing a rainbow sequence on both eyes, individual colours and cycle time.](assets/en/color-cycle.png)](assets/en/color-cycle.png)

## Giving MicroDuck a voice

Select the sound clip to trim the phrase, change playback speed, choose pitch preservation, set the level and fade the edges. In [On the Beat](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/timeline.mp4), the roll moves from 2.50 to 1.00 s. Dragging the end of the pan from 6.80 to 4.27 s shortens the turn to 3.27 s. Scrub to check the pose against the waveform.

[![Audio editor showing the waveform, trim points, playback controls and fades for Night Call.](assets/en/audio-editor.png)](assets/en/audio-editor.png)

**Character comes from the interval between gestures.** A slight tilt before the call reads differently from one after it. Set keyframes for head pan, tilt, roll and neck, or change body pitch, roll and height. The beak has its own editor. The 13 built-in performances are a separate starting point for previewing expressions.

[![MicroDuck’s tilt curve and a live pose beside it. The time is 4.27 seconds.](assets/en/head-pitch.png)](assets/en/head-pitch.png)

**Two readings of one sound**

- [From Sound · automatic](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/beak-auto.mp4) creates an editable first pass. The [accepted draft](assets/en/beak-auto.png) has 401 points including the endpoints. Protect manual points when regenerating.
- [Night Call · hand-keyed](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/night-call.mp4) uses a sparse curve. In [this take](assets/hand-keyed.png) the beak is 96% open at 4.27 s. Listen for the final pair of calls.

The times on screen follow the sound. For custom beak curves without a prop hold, the command path reads 0.10 s ahead, following the manufacturer’s convention. That offset has yet to be measured on a physical MicroDuck by this project.

## Rehearsing in 3D

[The Arrival](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/the-arrival.mp4) shows the approach. [First Light](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/first-light.mp4) isolates a second exchange. Watch [Beni](assets/en/beni27.png) at 0:00, [MicroDuck](assets/en/duck48.png) at 0:06 and [both](assets/en/duo48.png) at 0:12. In the [orbit film](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/in-the-round.mp4) the camera orbits Beni to reveal the shoulder linkage and wheel clearance.

[![3D Audition above the live editor with two rehearsal cues running.](assets/en/audition-studio.png)](assets/en/audition-studio.png)

The floating window identifies the selection and running actions. Pin it over the editor. Fold it down to the title bar, then reopen it without losing the rehearsal position. [Folded at 3.10 s](assets/en/audition-folded.png) · [Restored at 4.32 s](assets/en/audition-restored.png) · [Beni in profile](assets/en/orbit66.png)

![Compact title bar of 3D Audition with pin, expand, minimize and close controls.](assets/en/folded.png)

## Calling the show

[![Operator’s standby screen with Beni ready on cue 01 and the next manual cue indicated.](assets/en/show.png)](assets/en/show.png)

**[▶ The Handoff · 14 s](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/call.mp4)** uses the sequence timing preview. The times below start with cue 01. They describe the planned sequence.

| Cue | Time | Next |
| --- | --- | --- |
| 01 | 0–8 s | Beni · Auto-Continue starts 02 two seconds after 01 begins. |
| 02 | 2–10 s | MicroDuck · Auto-Follow waits for 02 to finish before 03. |
| 03 | 10–12.5 s | Beni · Manual GO leaves 04 on standby. |
| 04 | Standby | MicroDuck · The operator decides when to continue. |

[Inspect both running timers](assets/en/call.png). **Sequence preview** checks timing. **3D Audition** sends the main GO to the rehearsal window. Emergency stop and OSC `/stop` still operate during audition. Close the window and check the GO state before a live cue.

**Manual positioning.** Choose how to connect to Beni in [Pilot setup](assets/en/pilot-setup.png). The [Pilot panel](assets/en/pilot.png) is shown offline in a UI test, with no incoming readings. With a connected Beni, check steering and automatic turn slowdown at rest. Manual driving of that robot is locked out during its cue.

**Show control.** A QLab Network cue can send an OSC message once, without arguments. `/go` calls the standby cue. `/cue/01/start` targets the exact cue number, including the zero. `/stop` calls show stop. Repeating a GO message calls GO again. A receiver such as TouchDesigner can read observed poses on `/beni/pose` and estimates on `/beni/pose/estimate`. Check `/beni/frame` for the coordinate system. A zero on `/beni/pose/valid` means the pose is estimated or unavailable. Rehearsal playback does not confirm physical arrival.

---

**Scope**　We rehearsed the sample cues offline. The film pairs desktop captures with a 3D stage composite. Beni is in physical testing. MicroDuck’s motion and sound timing have only been rehearsed in software here. The app and installers are private.

[Back to the showcase](README.md) · [Model sources and media terms](CREDITS.md) · [한국어](REHEARSAL.ko.md)
