# Lantern Hollow (Unity)
2D platformer. Unity 6 (6000.6), C#.

## Commands (through Unity MCP)
- Compile check: Unity_ReadConsole. 0 errors, 0 warnings.
- Test: Test Runner (EditMode)
- Play: a human presses Play

## Map
- Assets/Scripts/Tuning.cs        all game numbers (Unity units and seconds, Y points up)
- Assets/Scripts/                 game code (assembly LanternHollow)
- Assets/Tests/EditMode/          NUnit tests (assembly LanternHollow.Tests.EditMode)
- Assets/Scenes/Main.unity        the level

## Rules
- All game numbers live in Assets/Scripts/Tuning.cs.
- Never edit a test to make it pass.
- Keep changes small. Touch only files named
  in the task. Ask before adding a package.
- After every change: Unity_ReadConsole, then the EditMode tests.
- Never delete assets or scenes. Commit .meta files.

## Not now
No menus, no save system, no multiplayer.
