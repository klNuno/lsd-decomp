# Licensing

This repository holds material under different terms. Only the files listed under "MIT" below are licensed by this project. Everything else is either a third-party file under its own licence or material this project does not license.

## MIT

The project's own tools and build scripts are released under the MIT licence printed at the end of this page. The files are covered by this list; they carry no marking of their own.

| Path | What it is |
| --- | --- |
| `Makefile` | Build rules and compiler flags per unit |
| `tools/setup.sh` | Toolchain setup |
| `tools/fmatch.py`, `tools/integrate.py`, `tools/unit_check.sh`, `tools/castcount.sh` | Per-function matching, integration and unit checks |
| `tools/rename.py`, `tools/local_rename.py`, `tools/field_rename.py`, `tools/name_levels.py` | Renaming helpers and name audit |
| `tools/postsplit.py`, `tools/sjis.py`, `tools/rawscan.py` | Build-time helpers and the shiftable build check |
| `tools/split_units.py`, `tools/split_units_cites.py`, `tools/split_units_headers.py` | Replay of the split into source files |
| `tools/progress.py`, `tools/progress_map.py`, `tools/fn_index.py`, `tools/charts.py`, `tools/linkcheck.py` | Progress, charts and doc checks |
| `tools/psyq/match.py` | Finds SDK library objects in the executable |
| `tools/research/*.py` | Read the reader's own build or disc to print the tables the findings cite |
| `tools/emu/run.sh`, `tools/emu/probe.lua`, `tools/emu/raw2png.py` | Headless emulator runs and screenshot conversion |
| `tools/hooks/pre-commit`, `tools/hooks/pre-push` | Repository hooks |

## Third-party files

`include/include_asm.h`, `include/macro.inc`, `include/labels.inc` (splat) and `include/gte_macros.inc` (splat, from rabbitizer) are under their authors' MIT licences: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The toolchain that `tools/setup.sh` fetches keeps its own licences and is not part of this repository.

## Not covered

No licence is granted for the following. They are published for study and interoperability, and their rights stay with their holders.

- `src/` and the headers of `include/` other than the four files above (`common.h`, `types.h`, `game/`, `psyq/`): C reconstructed from the retail game, LSD: Dream Emulator (Asmik Ace, 1998), and the declarations it uses.
- `include/gte.h`: instruction macros modelled on the shape of the PlayStation SDK's inline GTE macros.
- `config/`: the split configuration, layout, symbol lists and the hash of the retail executable.
- `tools/split_units.fixups.patch`: hand edits to reconstructed C, replayed by `tools/split_units.py`.
- `tools/psyq/hits.tsv`, `tools/psyq/libs.tsv`: the SDK objects found in the executable.
- `docs/`: the write-ups, charts, the progress map and the emulator screenshots of `docs/img/game/` (game imagery).
- `tools/versions.env`, `tools/requirements.in`, `tools/requirements.lock`, `tools/toolchain.sha256`: version pins and hashes of third-party tools.

No game file is in this repository. Building needs your own copy of the disc: see [disks/README.md](disks/README.md).

## MIT licence text

```
MIT License

Copyright (c) 2026 the lsd-decomp authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
