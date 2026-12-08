<div align="center">

# Labthink-DSharnessStyle

**A theme plugin that brings the Labthink-DSharnessStyle look and interaction to DeepSeek Harness.**

> **Give DeepSeek Harness the Labthink-DSharnessStyle look.**

[![English](https://img.shields.io/badge/lang-English-blue.svg)](README.en.md)
[![简体中文](https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-red.svg)](README.md)
[![version](https://img.shields.io/npm/v/labthink-dsharnessstyle?style=flat&label=version&color=D97757)](https://www.npmjs.com/package/labthink-dsharnessstyle)
[![downloads](https://img.shields.io/npm/dm/labthink-dsharnessstyle?style=flat&label=downloads&color=D97757)](https://www.npmjs.com/package/labthink-dsharnessstyle)
[![GitHub stars](https://img.shields.io/github/stars/BensonWan958/Labthink-DSharnessStyle?style=flat&label=%E2%98%85&color=08C)](https://github.com/BensonWan958/Labthink-DSharnessStyle)

</div>

## Preview

Switch between Labthink-DSharnessStyle and DeepSeek styles under Theme style in plugin settings; light and dark modes follow the system. Appearance includes six built-in color presets — Labthink-DSharnessStyle, DeepSeek, Parchment, Forest, Dusk and Rose — and lets you edit presets or create, duplicate, rename and delete custom color schemes.

### Labthink-DSharnessStyle

<img src="docs/screenshots/1.jpg" alt="Labthink-DSharnessStyle preview" width="720" />

## Installation

Add the package name from the official Plugins page, or install from a terminal:

```
labthink-dsharnessstyle
```

```bash
dsh plugin --profile web add labthink-dsharnessstyle                    # npm package (recommended)
dsh plugin --profile web add BensonWan958/Labthink-DSharnessStyle#dist      # GitHub release branch
```

Also available from the [plugin market](https://github.com/dsh-market/dsh-market) or the Skin Center of dsh-web-all. Enable one theme at a time; dsh ≥ 0.2.2-rc.3 is required, and restart DeepSeek Harness after installing.

## Fonts

> Anthropic Sans, Anthropic Serif and Anthropic Mono have no public release; this repository only offers personal-study [copies](https://github.com/BensonWan958/Labthink-DSharnessStyle/tree/master/packages/assets/src/fonts/anthropic).

To enable them, install the `.ttf` files on your system, or copy them into `$DSH_HOME/labthink-dsharnessstyle/fonts/` and reload the page.

## Documentation

| Document | Contents |
| --- | --- |
| [Architecture](https://github.com/BensonWan958/Labthink-DSharnessStyle/blob/master/docs/ARCHITECTURE.md) | Repository layout, engine and half boundaries, cross-module invariants |
| [Design tokens](https://github.com/BensonWan958/Labthink-DSharnessStyle/blob/master/docs/STYLE.md) | Palette, typography, shape, motion and layer rules |
| [Architecture decisions](https://github.com/BensonWan958/Labthink-DSharnessStyle/blob/master/docs/adr/README.md) | One page per direction: background, decision, consequences, revisiting conditions |
| [Changelog](docs/CHANGELOG.md) | Version history |
| [Contributing](https://github.com/BensonWan958/Labthink-DSharnessStyle/blob/master/CONTRIBUTING.md) | Contribution flow and change-fragment format |

## License

Except where otherwise stated, this repository is licensed under MIT (see [LICENSE](LICENSE)).

The Sodium rendering engine is licensed under the [PolyForm Shield License 1.0.0](packages/client/src/features/sodium/LICENSE). Third-party code and asset notices are listed in [THIRD_PARTY_NOTICES.md](docs/THIRD_PARTY_NOTICES.md).

## Acknowledgements

- "Sodium" (钠) is named after Minecraft's [Sodium](https://github.com/CaffeineMC/sodium) rendering mod; this plugin is not affiliated with it.
- The message navigator follows SherUnlocked-4869's [dsh-plugin-msg-nav](https://github.com/SherUnlocked-4869/dsh-plugin-msg-nav) (MIT).
- The animation frames of Deepy the pixel whale are credited to [@BensonWan958](https://github.com/BensonWan958) and ship with the plugin; GIFs of all 20 animations are in [docs/gifs/](https://github.com/BensonWan958/Labthink-DSharnessStyle/tree/master/docs/gifs).
- The whale girl pixel emoji set came with issue #224.
- The enhanced animations in the conversation area are modified from [dsh-chat-ux](https://github.com/alm-allen/dsh-chat-ux) (MIT).
- Clawd is a character of Anthropic. Its frames are not covered by the MIT license (see [LICENSE](LICENSE)). This plugin is an unofficial fan work, not affiliated with or endorsed by Anthropic.

## Related projects

> Want to import another agent's session history into DSH and keep the conversation going? Try [Nwflower/dsh-chat-import](https://github.com/Nwflower/dsh-chat-import).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=BensonWan958/Labthink-DSharnessStyle&type=Date)](https://star-history.com/#BensonWan958/Labthink-DSharnessStyle&Date)
