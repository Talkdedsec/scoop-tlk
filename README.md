# scoop-tlk

**English** · [Türkçe](README.tr.md)

A [Scoop](https://scoop.sh) bucket for the Talkdedsec tools. Windows, no installer, no
admin rights, and `scoop update` keeps them current.

```powershell
scoop bucket add tlk https://github.com/Talkdedsec/scoop-tlk
```

## What is in it

| App | What it does | Licence |
| --- | --- | --- |
| [`wymcmd`](https://github.com/Talkdedsec/tlk-wymcmd) | Explains why a console window opened — which scheduled task, service, registry key or click started it, reconstructed from what Windows already recorded. | Source-available, free to use |
| [`tlk-visual`](https://github.com/Talkdedsec/tlk-visual) | Real-time screen colour engine — brightness, contrast, gamma, temperature and night vision written straight to the display gamma ramp. No driver, no injection. | GPL-3.0-or-later |
| [`tlk-tune`](https://github.com/Talkdedsec/tlk-tune) | Terminal music player — album art, synced lyrics and a ten-band equaliser in the console, driven by mouse or keyboard. One executable, no ffmpeg. | MIT |
| [`wsmf`](https://github.com/Talkdedsec/tlk-wsmf) | Names the application that stole your keyboard focus and stops it doing it again. Tray program, no keyboard hook. | MIT |
| [`tlk-pdf`](https://github.com/Talkdedsec/tlk-pdf) | PDF editor that runs on your device — text, signatures, form filling, highlights, white-out, merge, split, reorder and rotate pages. Also in the browser. | MIT |
| [`tlk-see`](https://github.com/Talkdedsec/tlk-see) | TempleOS's oracle in your terminal — a word, a percentage spread and a date, drawn from the clock at the instant you press a key. Scripture, songs and sprites too. Also in the browser. | MIT |
| [`seesent`](https://github.com/Talkdedsec/seesent) | Shows which servers your apps talk to, how much they send and which files they open. Daily history, alerts and one-button blocking. Full view needs administrator rights. | MIT |

```powershell
scoop install tlk/wymcmd
scoop install tlk/tlk-visual
scoop install tlk/tlk-tune
scoop install tlk/wsmf
scoop install tlk/tlk-pdf
scoop install tlk/tlk-see
scoop install tlk/seesent
```

`wymcmd` here is v1, which stays at 0.4.4 and no longer gets updates; [v2](https://github.com/Talkdedsec/tlk-wymcmd) is a separate download. It ships x64 and arm64 builds and Scoop picks the right one. The rest are x64 only.
`tlk-tune` installs under two names, `tlk-tune` and `tune`. `tlk-pdf` adds a Start menu entry and a `tlk-pdf` command that opens a file: `tlk-pdf form.pdf`.

## Verifying what you installed

From the next release of each tool onwards, builds carry a GitHub attestation, so the binary
Scoop downloaded can be traced back to the workflow run that produced it:

```powershell
gh attestation verify (scoop prefix wymcmd | Join-Path -ChildPath wymcmd.exe) --owner Talkdedsec
```

That is stronger than the checksum Scoop already verified — a checksum proves the file was
not altered in transit, an attestation proves which commit and workflow built it.

## Keeping it current

`excavator` runs daily, notices a new release upstream, updates the manifest and commits it.
Nothing here is updated by hand unless the shape of a release changes.

## Reporting a problem

A bug in a tool belongs in that tool's repository — the links are in the table above. Open
an issue here only when the packaging is what is wrong: a manifest that installs the wrong
architecture, a shim that does not appear on `PATH`, a hash that no longer matches.

## Licence

The manifests here are MIT. They only describe how to install software published
elsewhere — each application carries its own licence, linked from its manifest and
from the table above.

<p align="center">
  <sub>Built by <a href="https://talkdedsec.com">Talkdedsec</a></sub>
</p>
