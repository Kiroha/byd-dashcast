# Android Auto stays blank after "Stop projection" (BYD CLU EV, DiLink 3.0)

Status: fixed in this branch, verified on a real car. Date: 2026-12-08.

## Symptom

Car: BYD CLU EV (DiLink 3.0, Android 10, DashCast 1.9.0). Wireless Android Auto is running on the main screen.

1. Open DashCast and send Android Auto to the cluster. Projection works.
2. Press **Stop projection**. DashCast says "local preview unavailable, cluster display still active".
3. Open Android Auto on the car screen. Nothing happens: the screen is blank or frozen until Android Auto or the head unit is restarted.

## What was observed (no root, ADB only)

- Phone side: no crash or ANR. The Android Auto session is alive, but the phone's H.264 encoder reports zero input frames, so nothing is being rendered.
- Car side, `logcat`: no error from DashCast. `AAPVideoActivity` (package `com.byd.androidauto`) does get `onResume` every time the Android Auto tile is tapped, so the activity looks fine.
- Car side, `dumpsys display`: besides the built-in screen (Display 0) there is a virtual display
  `fission_bg_xdjaVirtualSurface` (Display 1, 1920x720, owner `com.xdja.containerservice`), still present after Stop.
- Car side, `dumpsys activity activities` **after Stop**:

  ```
  Display #0 ... (launcher, DashCast, ...)
  Display #1 (activities from top to bottom):
    Stack #7: type=standard mode=freeform
      TaskRecord{... #11 A=com.byd.androidauto ...}
      mResumedActivity: ...com.byd.androidauto/...AAPVideoActivity
  displayId=1 stacks=1 mSingleTaskInstance
  ```

## Root cause

When Android Auto is sent to the cluster, DashCast moves the Android Auto receiver task onto the cluster virtual display
(Display 1, flagged single-task). On **Stop projection** the move back to Display 0 does not take effect on this head unit
(DashCast's `moveTaskToDisplay` result is not verified), so the task stays resumed on Display 1. Android Auto then draws on a
display nobody can see, and tapping its tile on Display 0 only re-focuses the hidden task.

Two related problems were fixed on the way:

- Sending Android Auto to the cluster used `am force-stop` / `am start -S` on `com.byd.androidauto`, which kills the live
  wireless session (zombie session on the phone). Android Auto is now only moved, never force-stopped.
- The fission re-anchoring watchdog fought with the Stop path and shuffled the Android Auto task between displays. It is skipped
  for Android Auto.

## The fix

At the end of the eviction on Stop, for `com.byd.androidauto` only: probe where the task is. If it is not on Display 0, run
(through the daemon shell) the two commands that were proven by hand on the car:

```sh
am display move-stack <stack id of the AA task> 0
am task resize <task id of the AA task> 0 0 <display width> <display height>
```

The ids come from `dumpsys activity activities` (the line `TaskRecord{... #<task> A=com.byd.androidauto ... StackId=<stack>}`),
the size from `wm size`. If Android Auto is already on Display 0, nothing is done.

Manual workaround without this patch (ADB shell on the car), after the freeze:

```sh
dumpsys activity activities | grep 'A=com.byd.androidauto'   # note #<task> and StackId=<stack>
am display move-stack <stack> 0
am task resize <task> 0 0 1920 1080
```

## Test result

BYD CLU EV, DiLink 3.0, DashCast 1.9.0 + this patch: wireless Android Auto -> DashCast sends AA to the cluster -> Stop projection ->
tap the Android Auto tile -> Android Auto is back, full screen, no restart needed. Before the patch the same sequence reproduced the
freeze every time.

Not tested: DiLink 5, other models, wired Android Auto, other apps than Android Auto.

## Files

- `app/src/main/java/com/byd/dashcast/cluster/ClusterSessionTracker.kt` - restore step on Stop.
- `app/src/main/java/com/byd/dashcast/proxy/daemon/Phase4TaskVerbs.java` - no force-stop for Android Auto, no watchdog for it.
