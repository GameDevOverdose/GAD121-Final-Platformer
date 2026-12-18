# Shape-Zoom Level Transition — setup

Already created for you:
- `Content/Assets/Materials/UI/M_UI_LevelTransition` — UI material. A shape grows from the screen centre and spins as it grows.
  - `Progress` 0 = nothing on screen, 1 = screen fully covered
  - `Points` 5 = star (try 3, 4, 6…), 0 = circle
  - `Color` = shape colour, `Spin` = how far it rotates while growing (0 = no spin)
  - `Aspect` = screen width / height (set at runtime below)
- `Content/Blueprints/UI/WBP_LevelTransition` — empty widget

How it works: in the old level the shape grows (Progress 0 → 1) and covers the screen, then Open Level runs.
The new level's GameMode starts with the shape covering the screen and shrinks it (1 → 0).

---------------------------------------------------------------------
## 1. WBP_LevelTransition (Designer)
1. Drag a **Canvas Panel** from the Palette into the hierarchy so it becomes the root.
2. Drag an **Image** into the Canvas Panel and rename it **Shape**.
   - Anchors: pick the bottom-right "stretch to fill" preset. Set Offset Left/Top/Right/Bottom to 0.
   - Brush > Image: **M_UI_LevelTransition**
   - Visibility: **Not Hit-Testable (Self & All Children)**
   - Tick **Is Variable** at the top of the Details panel.
3. Compile and save.

---------------------------------------------------------------------
## 2. BP_GameModeBase
### Variables
| Name | Type |
|---|---|
| TransitionWidget | WBP Level Transition (Object Reference) |
| TransitionMID | Material Instance Dynamic (Object Reference) |
| PendingLevel | Name |
| bLoading | Boolean |

### Timeline
Add a Timeline named **ShapeTimeline**. Set its Length to **0.6**.
Add a Float Track named **Alpha** with keys (0, 0) and (0.6, 1).
Select both keys, then right-click > **Auto** to get ease-in/out.

### Event BeginPlay (reveal / zoom out)
Event BeginPlay
 → **Create Widget** (Class = WBP_LevelTransition, Owning Player = Get Player Controller [0])
 → **SET TransitionWidget**
 → **Add to Viewport** (Target = TransitionWidget, ZOrder = 100)
 → **Get Dynamic Material** (Target = TransitionWidget → Shape)
 → **SET TransitionMID** (= Return Value)
 → **Set Scalar Parameter Value** (Target TransitionMID, Name `Progress`, Value 1.0)
 → **Delay** 0.1
 → **Set Scalar Parameter Value** (Target TransitionMID, Name `Aspect`, Value = **Get Viewport Size** X ÷ Y)
 → **ShapeTimeline : Reverse from End**

If BeginPlay already has logic, run it first and chain this after it (or put a Sequence node in front).

### Timeline outputs
- **Update** → Set Scalar Parameter Value (Target TransitionMID, Name `Progress`, Value = **Alpha**)
- **Finished** → **Branch** (Condition = bLoading)
  - True → **Open Level (by Name)** (Level Name = PendingLevel)
  - False → nothing. At Progress 0 the widget is invisible, and it ignores clicks.

### Custom Event: TransitionToLevel (input: LevelName, type Name)
TransitionToLevel
 → **Branch** (bLoading). Use the **False** pin so the trigger can't fire twice.
 → **SET bLoading** = true
 → **SET PendingLevel** = LevelName
 → **ShapeTimeline : Play from Start**   (zoom in / cover)

Compile and save.

---------------------------------------------------------------------
## 3. BP_Finish
Where it currently calls **Open Level (by Name)** with the `LevelName` variable, swap that node for:
 → **Get Game Mode** → **Cast To BP_GameModeBase** → **TransitionToLevel** (LevelName = your existing LevelName variable)

Keep the existing overlap → Cast To BP_PlayerBase check in front of it.

---------------------------------------------------------------------
## Notes
- Every level's start, including Level-01 and restarts after BP_KillVolume reloads the level, now opens with the zoom-out.
  If you also want the zoom-in on death, do the same swap in BP_KillVolume and pass it `Get Current Level Name`.
- Optional: to freeze the player while the shape covers the screen, add **Disable Input** (Get Player Pawn / Get Player Controller 0) right after SET bLoading.
- Speed: change the Timeline length and the last key time together (e.g. 0.8 for a slower wipe).
