# GitHub portfolio publication checklist

This is a release plan, not a record of changes to GitHub. Pins, repository descriptions and topics are GitHub settings; a README commit does not change them.

## 1. Publish projects before the profile

After the owner approves publication, land the reviewed changes on each project's default branch. The profile intentionally links to future `main` for newly recorded demos and scorecards so the links also work after a squash merge. Existing historical code links use the relevant tag or commit.

- **CubeRift:** open `Screenshots/run.mp4` from the default branch. Keep the v0.15.0 Windows runtime qualification until that exact build has been tested on Windows.
- **AI GameDev Assistant:** open `docs/demo.gif`, the three reports in `artifacts/checked/` and the “Запуск без ключей” section. Keep local regression results separate from hosted-model performance.
- **Aim_Ego Demo:** open `Docs/movement-demo.gif`, the “Run the scene” section and the scene tests from the default branch.
- **Lavka:** open `screenshots/workflow.gif`, the undo regression test and `AI.md`.

Then land the profile README on the default branch of `fill-lg/fill-lg`. Open the signed-out profile, follow both role links, open all four demos and play/scrub the videos (download if the GitHub preview can't play a codec). File existence or HTTP 200 alone does not verify playback or heading fragments.

## 2. Set public pins

On the GitHub profile, use **Customize your pins**. Select and order:

1. CubeRift
2. ai-gamedev-assistant
3. Aim_Ego_Demo
4. lavka

Leave the archived strategy prototype in history. Do not unarchive it. Recheck the order on the profile; it is independent of the order of the README headings.

## 3. Set About descriptions and topics

Apply these to the four featured repositories via their About settings. Do not change visibility, archive status, or settings on the profile README repository.

| Repository | Suggested About text | Suggested topics |
| --- | --- | --- |
| CubeRift | Unity voxel roguelike with seeded rooms, three hero classes and telegraphed boss attacks. Gameplay clip and versioned test builds. | unity, csharp, gamedev, action-roguelike, procedural-generation, voxel |
| ai-gamedev-assistant | Read-only MCP tools for Unity docs and C# code. Local BM25 retrieval, line citations and reproducible evaluation reports. | python, mcp, bm25, retrieval-augmented-generation, unity, evaluation |
| Aim_Ego_Demo | Unity first-person movement prototype with ground and air acceleration, a speed HUD and PlayMode tests. | unity, csharp, fps, air-strafing, character-controller, animation |
| lavka | Two-shop simulation in Python and SQLite with automatic restocking, a transaction ledger and undo across restarts. | python, sqlite, javascript, simulation, inventory-management |

For job applications, link directly to [CubeRift](https://github.com/fill-lg/CubeRift) for Unity/C# or [AI GameDev Assistant](https://github.com/fill-lg/ai-gamedev-assistant) for AI/Python. The profile offers the broader portfolio; it is not a substitute for the role-specific link.
