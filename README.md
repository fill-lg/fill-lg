# Hi, I'm Vyacheslav 👋

I build Python tools for exploring code and Unity games where movement and timing matter.

| If you're looking for… | Start here | What to look at |
| :--- | :--- | :--- |
| AI tools & Python | [AI GameDev Assistant](https://github.com/fill-lg/ai-gamedev-assistant) | A question about a Unity project, traced back to its source |
| Unity & C# | [CubeRift](https://github.com/fill-lg/CubeRift) | A boss fight you can watch, then inspect in C# |

## AI GameDev Assistant · Python / MCP

*How does air strafing work in Aim_Ego?* The [assistant](https://github.com/fill-lg/ai-gamedev-assistant) searches project documentation and reads C# files through a [read-only MCP server](https://github.com/fill-lg/ai-gamedev-assistant/blob/main/src/gamedev_assistant/mcp_server.py). You can inspect the lines it cites instead of trusting an explanation from memory.

- **Try it without an API key:** follow the [quick start](https://github.com/fill-lg/ai-gamedev-assistant#быстрый-запуск). The local mode retrieves excerpts with BM25; it doesn't call a language model.
- **Check the evidence:** the [Aim_Ego evaluation](https://github.com/fill-lg/ai-gamedev-assistant/blob/main/artifacts/eval-aim-ego.md) passed 11 of 11 local cases for source matches and expected keywords. That's a check on this project's question set, not a score for generated answers.

## CubeRift · Unity / C#

[CubeRift](https://github.com/fill-lg/CubeRift) is a third-person voxel roguelike. Pick a Warrior, Archer, or Mage and choose a route through seeded rooms. Watch the floor in this boss fight: the red arc warns of a sweep, the circle of a ground slam.

<p align="center">
  <a href="https://github.com/fill-lg/CubeRift">
    <img src="https://raw.githubusercontent.com/fill-lg/CubeRift/v0.15.0/Screenshots/boss.gif" alt="The Warrior fights the Rift Warden and opens the next portal" width="600">
  </a>
</p>

- **From clip to code:** [attack cues](https://github.com/fill-lg/CubeRift/blob/v0.15.0/Assets/Scripts/BossBrain.cs#L525-L535) and the [140 ms input buffer](https://github.com/fill-lg/CubeRift/blob/v0.15.0/Assets/Scripts/WarriorController.cs#L269-L309). You can queue the next swing before the current one ends; dodging clears the queue.
- **[v0.15.0 preview](https://github.com/fill-lg/CubeRift/releases/tag/v0.15.0):** [Windows x64 ZIP](https://github.com/fill-lg/CubeRift/releases/download/v0.15.0/CubeRift-Windows-v0.15.0.zip) (launch not yet verified for this version) · [Apple silicon ZIP](https://github.com/fill-lg/CubeRift/releases/download/v0.15.0/CubeRift-Checkpoint-macOS.zip) (not notarized).

## Other work

- **[Aim_Ego Demo](https://github.com/fill-lg/Aim_Ego_Demo)** · Unity controller with Source-style movement. Compare the [ground and air acceleration rules](https://github.com/fill-lg/Aim_Ego_Demo/blob/36eed0e1aaf2578db0f5ad7567292a500c84f6ca/Assets/Scripts/PlayerController.cs#L170-L197); weapon settings live in [ScriptableObjects](https://github.com/fill-lg/Aim_Ego_Demo/blob/main/Assets/Scripts/Weapons/WeaponConfig.cs).
- **[Lavka · Лавка](https://github.com/fill-lg/lavka)** · Python and SQLite shop simulator. Skip 30 days, restart, then [undo the whole month in one transaction](https://github.com/fill-lg/lavka/blob/34237c7ebd5f99b15dddee681a22376aa16409f1/game.py#L42-L60). The [development notes](https://github.com/fill-lg/lavka/blob/main/AI.md) document how Codex was used and why undo was added.
- **[Strategy Game](https://github.com/fill-lg/strategy-game2.0)** · Archived early Unity prototype for commanding vehicles and placing buildings.

[Email me](mailto:filladmirow@gmail.com)
