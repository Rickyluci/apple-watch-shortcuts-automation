# Apple Watch Shortcuts Automation

A personal automation project exploring how Apple Watch gestures can trigger useful actions through Apple Shortcuts. The aim was to reduce the number of taps needed to control music or record a workout.

## Workflows

| Workflow | Behaviour |
| --- | --- |
| Music controls | Map watch gestures to playback actions such as next and previous track. |
| Workout toggle | Start a strength workout at a configured gym location or an outdoor walk elsewhere. If a workout is already running, the next trigger should end and save it. |

The gesture assignments are configurable. The music and workout workflows can be tried separately if they use the same gesture.

## My contribution

I defined the actions I wanted to trigger and how the workout workflow should behave in different contexts. One issue was that the workout trigger started a session but did not end it on a second use. I clarified that the workflow needed to check for an active session first, then either end that session or select a workout based on location.

To isolate whether the watch was receiving shortcuts at all, I used a minimal “Watch Test” shortcut that displayed an alert. That provided a way to check synchronization before investigating the full workflow.

## Browser demo

[Download `demo.html`](./demo.html) from GitHub and open it in a browser. No install or watch is required.

1. Select **At the gym** and click **Trigger shortcut**. The simulated watch starts a strength workout.
2. Switch to **Away from the gym** and trigger it again. The running session ends and saves; a location change does not start a second workout.
3. Trigger it once more. The simulated watch starts an outdoor walk.

This is an illustrative browser simulation of the intended workflow, prepared with AI assistance. It does not run Apple Shortcuts or record workouts. Checks cover starting both workout types, stopping the current workout after a location change and counting completed sessions.

## What to verify on a watch

| Scenario | Expected result |
| --- | --- |
| Run the minimal test shortcut | An alert appears on the watch. |
| Trigger the workout workflow at the configured location with no workout active | A strength workout starts. |
| Trigger it away from that location with no workout active | An outdoor walk starts. |
| Trigger it again with a workout active | The workout ends and saves. |
| Run next-track and previous-track shortcuts while music is playing | Playback moves in the expected direction. |

The table describes expected behaviour, not a record of passed tests. The workflow should be demonstrated with a generic example location; personal locations and activity data are kept out of the repository.

## Project scope

This is a low-code automation case study using Apple Shortcuts and watch gestures. The workflow design and its verification are the focus. An exported Shortcut or a short demo video can be added once the version being shared has been checked on the watch.
