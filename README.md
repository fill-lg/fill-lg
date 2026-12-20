<h1 align="center">Hi, I'm Vyacheslav 👋</h1>

<p align="center">
  <strong>Gameplay developer · Unity &amp; C#</strong><br>
  I work on character movement, combat, and animation.<br>
  <a href="mailto:filladmirow@gmail.com">filladmirow@gmail.com</a>
</p>

## [CubeRift](https://github.com/fill-lg/CubeRift)

I'm building a third-person voxel action roguelike. Pick a **Warrior**, **Archer**, or **Mage** and choose your route through seeded rooms. With a boss ahead, do you risk an elite fight for extra XP or take the path to a sanctuary?

<p align="center">
  <a href="https://github.com/fill-lg/CubeRift">
    <img src="https://raw.githubusercontent.com/fill-lg/CubeRift/v0.15.0/Screenshots/boss.gif" alt="The Warrior defeats the Rift Warden in phase three and opens the next portal" width="696">
  </a>
</p>

<p align="center">
  <a href="https://github.com/fill-lg/CubeRift/releases/tag/v0.15.0"><strong>CubeRift v0.15.0 preview</strong></a>
  &nbsp;·&nbsp; <a href="https://github.com/fill-lg/CubeRift/releases/download/v0.15.0/CubeRift-Windows-v0.15.0.zip">Windows x64 (ZIP)</a>
  &nbsp;·&nbsp; <a href="https://github.com/fill-lg/CubeRift/releases/download/v0.15.0/CubeRift-Checkpoint-macOS.zip">Mac with Apple silicon (ZIP)</a>
</p>

- **Reading the boss.** Watch the floor in the clip. The [Rift Warden’s attack cues](https://github.com/fill-lg/CubeRift/blob/v0.15.0/Assets/Scripts/BossBrain.cs#L525-L535) show a red arc before a sword sweep and a circle before a ground slam.
- **Chaining attacks.** I added a [140 ms input buffer](https://github.com/fill-lg/CubeRift/blob/v0.15.0/Assets/Scripts/WarriorController.cs#L269-L309) so you can queue the next swing before the first one ends. Dodging clears the queue.

## More projects

**[Aim_Ego Demo](https://github.com/fill-lg/Aim_Ego_Demo)** · `Unity` `C#`

A first-person controller with Source-style movement. Separate [ground and air acceleration rules](https://github.com/fill-lg/Aim_Ego_Demo/blob/36eed0e1aaf2578db0f5ad7567292a500c84f6ca/Assets/Scripts/PlayerController.cs#L170-L197) let you counter-strafe to a stop or gain speed by turning mid-jump. Blend trees drive locomotion, and [ScriptableObjects](https://github.com/fill-lg/Aim_Ego_Demo/blob/main/Assets/Scripts/Weapons/WeaponConfig.cs) hold weapon settings.

**[AI GameDev Assistant](https://github.com/fill-lg/ai-gamedev-assistant)** · `Python` `MCP` `BM25`

*How does air strafing work in Aim_Ego?* To answer questions like this, my assistant uses a [read-only MCP server](https://github.com/fill-lg/ai-gamedev-assistant/blob/main/src/gamedev_assistant/mcp_server.py) to search Unity docs and C# code. It cites the relevant lines and passed [all 11 local evaluation cases](https://github.com/fill-lg/ai-gamedev-assistant/blob/main/artifacts/eval-aim-ego.md).

**[Lavka · Лавка](https://github.com/fill-lg/lavka)** · `Python` `SQLite` `JavaScript`

A browser game about growing a kiosk into a chain of stores. Automate restocking, simulate 30 days, then [undo the entire month](https://github.com/fill-lg/lavka/blob/34237c7ebd5f99b15dddee681a22376aa16409f1/game.py#L42-L60) in one SQLite transaction, even after restarting the game.

**[Strategy Game](https://github.com/fill-lg/strategy-game2.0)** · `Unity` `C#` · Archived

An early real-time strategy prototype where you command vehicles, place buildings, and fight AI units.

---

<p align="center">
  <kbd>Unity</kbd> <kbd>C#</kbd> <kbd>Python</kbd> <kbd>JavaScript</kbd> <kbd>SQLite</kbd> <kbd>Git</kbd> <kbd>Linux</kbd>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=fill-lg&amp;label=Profile+Views&amp;color=blueviolet&amp;style=flat" alt="Profile views">
</p>
