# FINNDL Robot Control

**A cue editor and rehearsal workspace for robots in live theatre and interactive media art.**

Imagine an entrance. A performer leaves the stage. On the stage manager’s GO, Beni crosses into a pool of light. The tilt should start two seconds after GO, but the eye lights should change at a particular point on the floor. What happens if the director asks for a slower entrance?

FINNDL Robot Control lets the operator put those two instructions on different scales, one in seconds and one in metres along a planned route. The editor recalculates where the distance cue falls on the timeline when the timing changes.

[![Crossing Light in the application’s 3D rehearsal view, with the audience at the bottom of the stage](assets/rehearsal.gif)](assets/crossing-light.mp4)

**[Watch the 24-second screen recording](assets/crossing-light.mp4)** · [Studio](assets/studio.png) · [Eye lights](assets/eye-led.png) · [Route editor](assets/route-editor.png) · [3D stage](assets/stage-preview.png)

*Crossing Light* is a short example created in the development build. The title bar shows the application name, **FINNDL Robotics Facility**. The recording shows the actual desktop interface running an offline rehearsal. All movement in it is simulated.

## Inside one entrance

The first cue, *Entrance arc*, covers 4.89 m in 10 seconds on a 6 × 4 m stage. The recording follows this cue from the running order to the audience view.

| In the video | What to look for |
| --- | --- |
| 00:00 | The selected track shows a tilt of 15° starting at 2.00 s and lasting 3.00 s. |
| 00:03 | The eye pattern is attached to the 2.50 m mark. The current speed curve places it at 5.07 s. A 1.60 s cycle repeats twice in the 3.20 s clip. |
| 00:05 | The 2D editor shows a straight segment, a waypoint and a curved approach. The playhead advances alongside the position and heading readouts. |
| 00:12 | The same entrance plays in 3D. Watch the tilt and eye state in the left panel as the robot crosses the stage. |

![Studio with three cues, a floor plan and separate tracks for movement, tilt and eye lights](assets/studio.png)

### What changes when the entrance slows down?

Changing only the travel time in the editor produced the following result. The tilt stayed on its beat. The eye lights stayed on their mark along the curve.

| Captured setting | Tilt starts | Eye light mark | Calculated light start |
| --- | ---: | ---: | ---: |
| [Original entrance](assets/eye-led.png) · 10 s | 2.00 s | 2.50 m | 5.07 s |
| [Slower entrance](assets/slower-entrance.png) · 15 s | 2.00 s | 2.50 m | 7.61 s |

These are values from the route planner. Physical positioning accuracy requires a separate test.

## What the software does today

- **Cue authoring.** Build a running order, assign cues to robots, group actions, choose manual GO or automatic follow, and reuse motions from a library.
- **Blocking.** Draw straight and Bézier paths, edit waypoints, set forward or reverse travel and shape the speed curve. Changing the facing after arrival creates a separate body turn.
- **Rehearsal.** Scrub between the timeline, floor plan and 3D stage. Compare a plan with recorded position samples when available. The viewer distinguishes relative motion from positions referenced to the stage.
- **Operation.** Use a separate Pilot window for manual control. Local timing previews block live GO commands. The operator can review connection status and export a selected interval of diagnostic history.

![The 2D route editor shows a selected waypoint, arrival heading and speed curve](assets/route-editor.png)

The desktop application uses **Python and PySide6 (Qt Widgets)**. The cue editor and stage views share the same route and timing model. This keeps the operator’s edits visible in both views without a robot on the rehearsal floor.

### Evidence and limits

| Scope | Observed result |
| --- | --- |
| Desktop builds | Packaged applications launched on Windows x64 and Intel macOS. Automated checks exercised editing, dialogs, playback and simulated device sessions. |
| Earlier physical tests | An earlier Windows Pilot build displayed a live Beni camera feed and battery status. These observations are separate from the recorded rehearsal. |
| Timing | Some timed motion tests missed their endpoint in simulation. Physical accuracy and repeatability across performances remain open engineering questions. |

## Where this fits

**Live theatre.** The operator can rehearse an entrance against a fixed lighting cue, then leave the next GO to a stage manager listening for an actor’s final line. Direction, pace and facing can be revised during a blocking session.

**Interactive media art.** A planned installation would let a visitor’s movement trigger a prepared cue through an external media system. The artist could design the robot’s response in the same timeline used for a stage performance. The installation is a proposed use case.

## Next steps with the official Beni SDK

FinndlStudio has applied to the **Mondo Robotics Beni SDK beta program**. This independent project is in development. Official SDK access is pending.

If accepted, I plan to work through four engineering milestones.

1. Map the editor’s movement, pose and lighting controls to documented SDK capabilities. Show operators which functions their device supports.
2. Test short cues on a physical Beni and measure start latency, endpoint error and repeatability over multiple takes.
3. Verify interruption, stop, reconnection and command rejection behavior. Surface the reasons the SDK reports and distinguish them from a timeout.
4. Rehearse a complete entrance with a stage operator, then test externally triggered cues in a controlled installation.

This repository contains documentation and demonstration media only. The implementation remains private.
