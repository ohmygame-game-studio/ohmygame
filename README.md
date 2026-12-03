<div align="center">

<img src="docs/assets/banner.webp" alt="OhMyGame — the open-source studio for making games with AI" width="100%" />

<p><b>The open-source studio for making games with AI.</b></p>

<p><img src="docs/assets/screenshot.webp" alt="OhMyGame: chat with the agent on the left, the game it built running on the right" width="100%" /></p>

</div>

Describe a game, and the agent designs it, makes the art, writes the code,
plays it to check it works, and publishes it to a link anyone can open.
Design docs, images, video, 3D, and audio live on one canvas next to the code,
instead of across five different apps.

> [!NOTE]
> OhMyGame is in beta. Expect rough edges, and tell us what breaks.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [OhMyGame-Windows-x64.exe](../../releases) | Run installer → launch OhMyGame |
| **macOS Apple Silicon** | [OhMyGame-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

The Windows build isn't code-signed yet, so SmartScreen may warn on first install.
Intel Mac and Linux are on the roadmap.

OhMyGame ships without a model. On first launch, connect a provider or a
coding agent you already use.

## Features

- **Let the agent build the game.** The agent drafts the design doc, writes the
  code, runs the game in a live preview, then plays it and tries a fix when something breaks.
- **One canvas for every asset.** Generate images, video, 3D models, animation,
  voices, sound effects, and music with AI, and keep them organized on one
  canvas, ready to use in your game.
- **Publish to a link.** Anyone can play it in the browser, and it shows up in
  the Community. A multiplayer game's rooms,
  and its players' sign-in, saves, and leaderboards, come with it.
- **Extend it with plugins.** A plugin can teach the agent new skills, give it
  new tools, and add panels and project types to the app. Preinstalled plugins cover
  Godot, Unity, Unreal Engine, Blender, Aseprite, Tiled, and platforms like
  WeChat and Douyin Mini Games. Or
  make your own.
- **Add Skills of your own.** A Skill teaches the agent one kind of work, like a
  pixel style or hit feel. Add one from GitHub, a folder, or a ZIP, for every
  project or for one project, and see its pictures, video, and sound on its
  page in **Skills**.
- **Bring your own agent.** Run OhMyGame on Claude Code, Codex, or OpenCode, or
  on any of 40+ model providers with your own keys. No per-run credits. It
  works the other way too: use the canvas, media generation, and playtesting
  from your agent over MCP.

## What you can make

Three games our team made with OhMyGame:

<table>
  <tr>
    <td width="33%"><img src="docs/assets/showcase/interactive-film.webp" alt="An interactive film made with OhMyGame" width="100%" /></td>
    <td width="33%"><img src="docs/assets/showcase/island-builder.webp" alt="An island builder made with OhMyGame" width="100%" /></td>
    <td width="33%"><img src="docs/assets/showcase/deckbuilding-roguelike.webp" alt="A deckbuilding roguelike made with OhMyGame" width="100%" /></td>
  </tr>
  <tr>
    <td align="center">Interactive film</td>
    <td align="center">Island builder</td>
    <td align="center">Deckbuilding roguelike</td>
  </tr>
</table>

**Web games** (Phaser, Three.js, React Three Fiber) are the best place to
start. **General games** work with any engine or stack.
Web games can be **multiplayer**, from board and card games to realtime arenas,
played online with friends with no server of your own.

## Privacy

Your projects and API keys stay on your machine, and prompts go straight to the
providers you choose. You only need an account to publish. Release builds send
usage data and crash reports. Turn both off with **Send usage data and crash
reports** in **Settings → About**.

## License

Apache-2.0. The OhMyGame name and logo are not covered by the license.
