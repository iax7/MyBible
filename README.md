<h1 align="center">
  <a href="https://github.com/iax7/MyBible"><img src="favicon.png" alt="mybible" width="72" valign="middle" /></a> mybible
</h1>

<p align="center">
  <a href="https://github.com/iax7/MyBible"><img src="https://img.shields.io/github/stars/iax7/MyBible?style=flat&amp;label=%E2%98%85&amp;color=08C" alt="GitHub stars" /></a>
  <img src="https://img.shields.io/badge/license-MIT-08C?style=flat" alt="License: MIT" />
  <img src="https://img.shields.io/badge/go-1.27-00ADD8?style=flat&amp;logo=go&amp;logoColor=white" alt="Go 1.27" />
  <img src="https://img.shields.io/badge/platform-linux-FCC624?style=flat&amp;logo=linux&amp;logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/modules-in%20place-96DC5A?style=flat" alt="Modules in place" />
  <img src="https://img.shields.io/badge/interface-terminal-5A0FC8?style=flat" alt="Terminal interface" />
</p>

<h2 align="center">Your modules. Your terminal. No import.</h2>

<p align="center">
  A TUI Bible reader for Linux that opens the <code>.SQLite3</code> modules the
  <a href="https://mybible.zone">MyBible</a> app already downloaded — read-only,
  in place, with subheadings, footnotes, commentary and cross-references.
</p>

<h3 align="center"><a href="#install"><ins>Install</ins></a> &nbsp;·&nbsp; <a href="#keys"><ins>Keys</ins></a> &nbsp;·&nbsp; <a href="docs/modules.md"><ins>Modules →</ins></a></h3>

<p align="center">
  <img src="docs/img/1-reading.png" alt="Reading Génesis 1 in the terminal: a subheading, verse numbers, footnote markers, cross-reference markers and commentary labels" width="960" />
</p>

## Features

<table>
<tr>
<td width="50%" valign="middle">

### Cross-references, without leaving the verse

`[⇅N]` marks every verse your active sets speak to. `x` opens each reference with the passage it points to.

[How study links work →](docs/adr/0006-draw-study-links-from-the-modules.md)

</td>
<td width="50%">
  <a href="docs/img/3-references.png"><img src="docs/img/3-references.png" alt="References popup for Salmo 23:1 showing Salmo 79:13, Salmo 80:1 and Isaías 40:11 with their text" width="100%" /></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### Commentary from every module you have

Any module that declares itself a commentary is offered under `m`; `Enter` opens it, `Tab` switches, `n` opens the footnotes.

[How modules are read →](docs/adr/0002-read-modules-in-place.md)

</td>
<td width="50%">
  <a href="docs/img/2-commentary.png"><img src="docs/img/2-commentary.png" alt="Commentary modal for Salmo 23:1 with a tab per commentary module" width="100%" /></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### Find it, then jump

`/` searches the active translation, ignoring case and accents. `v` completes references, and `H` keeps the places you have been.

[Keys →](#keys)

</td>
<td width="50%">
  <a href="docs/img/4-search.png"><img src="docs/img/4-search.png" alt="Search results for «vida eterna» across Daniel, Mateo, Marcos, Lucas and Juan" width="100%" /></a>
</td>
</tr>
</table>

**Also in the box:** dark and light themes with per-color overrides · History kept in `history.jsonl` · one binary, no runtime or services.

## Install

**Status: 0.3.0, pre-release.** Expect breaking changes before 1.0.

```sh
mise use -g github:iax7/MyBible
```

Releases are built for linux/amd64 and linux/arm64 on a `v<version>` tag.

## Build

Go 1.27.2 or newer. [mise](https://mise.jdx.dev) installs it from `mise.toml`:

```sh
mise install
mise exec -- go build ./cmd/mybible
./mybible
```

With a system Go 1.27.2+, `go build ./cmd/mybible`. `mybible --version` prints the version. CI runs `go build ./...`, `go test ./...` and `golangci-lint run`.

## Keys

| Keys | Action |
| --- | --- |
| `b` `c` `v` `t` | Book · Chapter · Go To · Translation |
| `m` `Enter` `Tab` `n` | Commentary · open · switch module · Footnotes |
| `X` `x` | Cross-reference sets · References |
| `/` `H` `?` `L` `q` | Search · History · Help · Log · Quit |
| `j` `k` `Ctrl-D` `Ctrl-U` | Verse down/up · page down/up |
| `[` `]` `g` `G` | Previous/next Chapter · top/bottom |
| `Esc` `Ctrl-B` | Close modal · toggle top bar |

## Modules

Modules live in `~/.local/share/mybible`; drop your `.SQLite3` files there, or point `module_directory` somewhere else in the config. They are opened read-only — never imported, modified or copied. `mybible copy-modules` pulls them from a phone connected over MTP.

[Modules, companions and abbreviations →](docs/modules.md)

## Docs

- [Modules](docs/modules.md): where files live, `copy-modules`, book names, abbreviations, subheadings.
- [Architecture decisions](docs/adr/) and [glossary](GLOSSARY.md).
- [Agent docs](docs/agents/).

## License

MIT. See `LICENSE`.

---

<p align="center">
  <sub>mybible is open source under the <a href="LICENSE">MIT License</a>. Built for one reader and a phone full of modules.</sub>
</p>
