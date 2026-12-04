[![Check](https://github.com/nao1215/succubus-live/actions/workflows/check.yml/badge.svg)](https://github.com/nao1215/succubus-live/actions/workflows/check.yml)
[![Pages](https://github.com/nao1215/succubus-live/actions/workflows/pages.yml/badge.svg)](https://github.com/nao1215/succubus-live/actions/workflows/pages.yml)
[![Gitleaks](https://github.com/nao1215/succubus-live/actions/workflows/gitleaks.yml/badge.svg)](https://github.com/nao1215/succubus-live/actions/workflows/gitleaks.yml)
[![Trivy](https://github.com/nao1215/succubus-live/actions/workflows/trivy.yml/badge.svg)](https://github.com/nao1215/succubus-live/actions/workflows/trivy.yml)
[![OSV-Scanner](https://github.com/nao1215/succubus-live/actions/workflows/osv-scan.yml/badge.svg)](https://github.com/nao1215/succubus-live/actions/workflows/osv-scan.yml)
[![reviewdog](https://github.com/nao1215/succubus-live/actions/workflows/reviewdog.yml/badge.svg)](https://github.com/nao1215/succubus-live/actions/workflows/reviewdog.yml)
[![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/nao1215/succubus-live/total)](https://github.com/nao1215/succubus-live/releases)
[![License](https://img.shields.io/github/license/nao1215/succubus-live)](./LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/nao1215/succubus-live/badge)](https://scorecard.dev/viewer/?uri=github.com/nao1215/succubus-live)
[![made with gozen](https://img.shields.io/badge/made%20with-gozen-ff5c8a)](https://github.com/nao1215/gozen)
[![GitHub Release](https://img.shields.io/github/v/release/nao1215/succubus-live)](https://github.com/nao1215/succubus-live/releases)

![Ella on her stream, with a tip pinned in the chat](./doc/img/stream.jpg)

Succubus Live is a chat-stream game for web browsers, Windows, macOS and Linux. Six succubus VTubers are always live, and you watch, comment and tip in Japanese or English. Why succubi? I had been making a strategy game with succubi, but it grew too big to finish, so I took its streamers out and finished them as a game of their own. It is a project for learning how to make a game with AI, made with [gozen](https://github.com/nao1215/gozen).

<p align="center"><a href="https://nao1215.github.io/succubus-live/">Watch in your browser</a> on a PC or a phone without downloading anything, or get a desktop zip from <a href="https://github.com/nao1215/succubus-live/releases">the releases</a>.</p>

On Windows, [Scoop](https://scoop.sh/) installs the `succubus-live` command and a Start menu shortcut:

```shell
scoop bucket add nao1215 https://github.com/nao1215/scoop-bucket
```

```shell
scoop install succubus-live
```

<p align="center"><img src="./doc/img/demo.gif" width="720" alt="opening a stream, typing a comment, sending a tip, full screen, and moving to another stream"></p>

| Lobby: every channel, live, the busiest first | Chat: she reads your comment and answers |
| :---: | :---: |
| ![the lobby](./doc/img/lobby.jpg) | ![Lise answering Alex's comment](./doc/img/chat.jpg) |
| Tip: your name stays pinned in the chat | Collab: two streamers in one room |
| ![Pim thanking Alex for a tip](./doc/img/tip.jpg) | ![Ella and Vespa streaming together](./doc/img/collab.jpg) |

## Streamers

| | Streamer | Talks about |
| :---: | --- | --- |
| <img src="./doc/img/faces/lise.png" width="160" alt="Lise"> | Lise | Games |
| <img src="./doc/img/faces/mora.png" width="160" alt="Mora"> | Mora | Single life |
| <img src="./doc/img/faces/pim.png" width="160" alt="Pim"> | Pim | Family life |
| <img src="./doc/img/faces/ella.png" width="160" alt="Ella"> | Ella | Music |
| <img src="./doc/img/faces/nox.png" width="160" alt="Nox"> | Nox | Programming |
| <img src="./doc/img/faces/vespa.png" width="160" alt="Vespa"> | Vespa | Pop culture |
| <img src="./doc/img/faces/gyal.png" width="160" alt="Gyaru"> | Gyaru (guest) | From [Rabbit Run](https://github.com/nao1215/rabbitrun) |

There are four collabs: Lise and Gyaru, Lise and Nox, Mora and Pim, Ella and Vespa. A pair starts to stream together after you have watched each of them for 30 minutes. The streams tease now and then but have nothing explicit.

## Controls

| Action | Keyboard | Touch / mouse |
| --- | --- | --- |
| Open a channel | ↑ ↓, Enter | Tap a card |
| Comment | Tab, type, Enter | Tap the comment field |
| Tip, voices, captions | ↑ ↓ to the button, Enter | Tap the button |
| Full screen | V | The button on the stream |
| Back to the lobby | Esc | ‹ Browse at the top left |

## Voices

The Japanese lines are voiced with Irodori-TTS and the English ones with Kokoro-82M, all rendered in advance; no recording of a real person was used. [NOTICE.md](./NOTICE.md) lists the models and their terms.

## Testing

| Technique | Bug class caught here |
|---|---|
| [Example comments](./tools/kwtest.py) | A reaction that misses the comments written for it, or answers ordinary chat |
| [Differential: regexes against the game's lexicon](./tools/compare-baseline.tsv) | A comment that kwtest's regexes judge one way and the game, after gozen folds the text, another |
| [gozen check](./Makefile) | Broken references, expressions, assets and text layout in `game/` |
| [Committed game/](./.github/workflows/verify.yml) | A `game/` that differs from what `src/` and `assets/` build |

`make check` runs the scripts' checks, writes `game/` and runs gozen check, and `make compare` runs the differential test (a few minutes). CI runs both on every pull request.

## Contributing

Bug reports, ideas and pull requests are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md).

## Contributors

Thanks to these people ([emoji key](https://allcontributors.org/docs/en/emoji-key)):

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://debimate.jp/"><img src="https://avatars.githubusercontent.com/u/22737008?v=4?s=64" width="64px;" alt="CHIKAMATSU Naohiro"/><br /><sub><b>CHIKAMATSU Naohiro</b></sub></a><br /><a href="https://github.com/nao1215/succubus-live/commits?author=nao1215" title="Code">💻</a> <a href="#design-nao1215" title="Design">🎨</a> <a href="#content-nao1215" title="Content">🖋</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind are welcome!

## Limitations

- The streamers answer from reactions written in advance, not from a language model, so a comment may go unanswered.
- The characters' faces sometimes look slightly different from one expression to another.

## License

[MIT License](./LICENSE), with the fonts, the gozen player and the speech models under their own terms: see [NOTICE.md](./NOTICE.md).

### Verifying release integrity

Each release has `checksums.txt`, its keyless cosign signature, a GitHub build attestation of every zip and SLSA provenance (`multiple.intoto.jsonl`).

```shell
cosign verify-blob \
  --bundle checksums.txt.sigstore.json \
  --certificate-identity "https://github.com/nao1215/succubus-live/.github/workflows/release.yml@refs/tags/vX.Y.Z" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  checksums.txt
sha256sum --ignore-missing -c checksums.txt
gh attestation verify succubus-live_linux-amd64.zip --repo nao1215/succubus-live
slsa-verifier verify-artifact --provenance-path multiple.intoto.jsonl --source-uri github.com/nao1215/succubus-live --source-tag vX.Y.Z succubus-live_linux-amd64.zip
```
