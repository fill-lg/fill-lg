# Hi, I'm Vyacheslav 👋

I build Unity games and Python tools for finding answers in game code.

**Unity / C# → [CubeRift](https://github.com/fill-lg/CubeRift)** · **AI / Python → [AI GameDev Assistant](https://github.com/fill-lg/ai-gamedev-assistant)**

## CubeRift · Unity / C#

In this voxel roguelike, players need to read a boss attack before it lands. A floor arc warns of a sweep; a circle warns of a slam. A [140 ms input buffer][buffer] lets you queue your next swing, but a dodge cancels it.

[Watch a 37-second run][run] · [See the boss fight (GIF)][boss-gif] · [See the boss cues in C#][boss] · [Download v0.15.0][release] ([Windows][win]: launch unverified for this version; [Apple silicon][mac]: not notarized).

## AI GameDev Assistant · Python / MCP

How does movement speed reach a Unity animation? The assistant searches Markdown with BM25, finds the symbol in C#, then reads the matching lines. The demo shows the tool calls and cited answer; local mode uses no API key or language model.

[Watch the terminal demo][assistant-demo] · [Run it locally][start] · [Read the citation checks][citations]. Local regression results: [8/8 sample][sample], [11/11 Aim_Ego][aim-eval], [9/10 challenge][challenge]. The one diagnostic miss was a paraphrase about blending walk and run animations. These scores describe those question sets, not general answer accuracy.

## Aim_Ego Demo · Unity / C#

How can the player gain speed in mid-air without accelerating forever in one direction? The [controller][movement] adds speed only while velocity along the input direction is below a cap; it does not cap total horizontal speed. The HUD shows the result. [12/12 PlayMode tests passed on macOS][movement-qa], including [air-cap and ground direction checks][movement-tests].

[Watch the 18-second movement demo][movement-demo] · [Open the playable scene](https://github.com/fill-lg/Aim_Ego_Demo#run-the-scene).

## Lavka · AI Retail Automation (Python / SQLite)

Lavka ranks products from CSV and JSON price lists and drafts listings for a demo storefront. A [supplier’s price list][lavka-source] gives a hat’s color but leaves out the material. Add “made of wool” to the draft and [Lavka blocks publication][lavka-qa]. Each listing also needs an editor’s approval and supplier permission for that SKU.

An optional local Qwen model chooses from descriptions based on supplier data. [On all 30 demo products][lavka-eval], it picked the same wording as the built-in template. [61 tests passed on both Python 3.9 and 3.13][lavka-ci].

[Watch the 20-second demo][lavka-demo] · [Run locally without an API key][lavka-start] · [Original shop simulation][shop-demo] · [Development notes][process].

Earlier work: [archived Unity strategy prototype](https://github.com/fill-lg/strategy-game2.0) · [Email me](mailto:filladmirow@gmail.com)

[buffer]: https://github.com/fill-lg/CubeRift/blob/v0.15.0/Assets/Scripts/WarriorController.cs#L62
[boss]: https://github.com/fill-lg/CubeRift/blob/v0.15.0/Assets/Scripts/BossBrain.cs#L525-L535
[run]: https://github.com/fill-lg/CubeRift/blob/main/Screenshots/run.mp4
[boss-gif]: https://raw.githubusercontent.com/fill-lg/CubeRift/v0.15.0/Screenshots/boss.gif
[release]: https://github.com/fill-lg/CubeRift/releases/tag/v0.15.0
[win]: https://github.com/fill-lg/CubeRift/releases/download/v0.15.0/CubeRift-Windows-v0.15.0.zip
[mac]: https://github.com/fill-lg/CubeRift/releases/download/v0.15.0/CubeRift-Checkpoint-macOS.zip
[assistant-demo]: https://github.com/fill-lg/ai-gamedev-assistant/blob/main/docs/demo.gif
[start]: https://github.com/fill-lg/ai-gamedev-assistant#запуск-без-ключей
[citations]: https://github.com/fill-lg/ai-gamedev-assistant/blob/main/src/gamedev_assistant/evidence.py
[sample]: https://github.com/fill-lg/ai-gamedev-assistant/blob/main/artifacts/checked/sample.md
[aim-eval]: https://github.com/fill-lg/ai-gamedev-assistant/blob/main/artifacts/checked/aim-ego.md
[challenge]: https://github.com/fill-lg/ai-gamedev-assistant/blob/main/artifacts/checked/challenge.md
[movement]: https://github.com/fill-lg/Aim_Ego_Demo/blob/36eed0e1aaf2578db0f5ad7567292a500c84f6ca/Assets/Scripts/PlayerController.cs#L170-L197
[movement-qa]: https://github.com/fill-lg/Aim_Ego_Demo/blob/main/Docs/verification.md
[movement-tests]: https://github.com/fill-lg/Aim_Ego_Demo/blob/main/Assets/Tests/SampleSceneTests.cs
[movement-demo]: https://github.com/fill-lg/Aim_Ego_Demo/blob/main/Docs/movement-demo.gif
[lavka-source]: https://github.com/fill-lg/lavka/blob/2a46c2ce2487e4ef8f57e8bc8c53cdcb8a2e7954/fixtures/0.csv
[lavka-qa]: https://github.com/fill-lg/lavka/blob/2a46c2ce2487e4ef8f57e8bc8c53cdcb8a2e7954/retail/quality.py#L35-L46
[lavka-eval]: https://github.com/fill-lg/lavka/blob/main/docs/evaluation.md
[lavka-ci]: https://github.com/fill-lg/lavka/actions/runs/51600934745
[lavka-demo]: https://github.com/fill-lg/lavka/blob/main/screenshots/retail.gif
[lavka-start]: https://github.com/fill-lg/lavka#запуск
[process]: https://github.com/fill-lg/lavka/blob/main/AI.md
[shop-demo]: https://github.com/fill-lg/lavka/blob/main/screenshots/workflow.gif
