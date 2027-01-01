<p align="center"><img src=".github/project-header.svg" width="100%" alt="Magna Carta — Tears of Blood  /  Undub Patch"></p>

<div align="center">

[![Latest version](https://img.shields.io/github/v/release/soyjxck/magna-carta-tears-of-blood-undub?include_prereleases&sort=date&label=version&color=3875bf&labelColor=282C34)](https://github.com/soyjxck/magna-carta-tears-of-blood-undub/releases)
[![Total release asset downloads](https://img.shields.io/github/downloads/soyjxck/magna-carta-tears-of-blood-undub/total?label=downloads&color=2278c4&labelColor=282C34)](https://github.com/soyjxck/magna-carta-tears-of-blood-undub/releases)
[![GitHub stars](https://img.shields.io/github/stars/soyjxck/magna-carta-tears-of-blood-undub?style=flat&label=stars&color=e7ac3b&labelColor=282C34)](https://github.com/soyjxck/magna-carta-tears-of-blood-undub/stargazers)
[![Open issues](https://img.shields.io/github/issues/soyjxck/magna-carta-tears-of-blood-undub?label=issues&color=8658bb&labelColor=282C34)](https://github.com/soyjxck/magna-carta-tears-of-blood-undub/issues)
[![Source license MIT](https://img.shields.io/badge/source%20license-MIT-298168?labelColor=282C34)](LICENSE)
![PS2 USA](https://img.shields.io/badge/PS2-USA-245497?labelColor=282C34)

</div>

Restores the original Korean **or** Japanese voice acting in the USA PS2 release of *Magna Carta: Tears of Blood* (SLUS-21221). Two separate xdelta patches — pick whichever VO you prefer. Cutscenes use the source region's audio; in-game dialog runs from the source region's audio archive while the UI / item / dialog text stays English. Both patches have English subtitles (by GXZ95) burned into the cutscenes — the Japanese subtitles mirror the Korean translation line-for-line across every dialogue cutscene.

<p align="center">
  <a href="https://github.com/soyjxck/magna-carta-tears-of-blood-undub/releases/latest"><img src=".github/buttons/download.svg" height="42" alt="Download patches"></a>
  &nbsp;
  <a href="https://ko-fi.com/soyjack"><img src=".github/buttons/kofi.svg" height="42" alt="Support on Ko-fi"></a>
  &nbsp;
  <a href="https://buymeacoffee.com/soyjack"><img src=".github/buttons/coffee.svg" height="42" alt="Buy Me a Coffee"></a>
</p>

## How to Patch

### Option 1 — xdelta (recommended)

Pre-built patch. No build tools needed.

**Requirements**: USA ISO + [DeltaPatcher](https://github.com/marco-calautti/DeltaPatcher/releases)

1. Download whichever you want from [Releases](https://github.com/soyjxck/magna-carta-tears-of-blood-undub/releases/latest):
   - `magna-carta-tears-of-blood-undub-kr.xdelta` (Korean voice)
   - `magna-carta-tears-of-blood-undub-jp.xdelta` (Japanese voice)
2. Open DeltaPatcher
3. **Original file**: `Magna Carta - Tears of Blood (USA).iso`
4. **Patch file**: the `.xdelta` you downloaded
5. Click **Apply patch**

```bash
# Or via command line:
xdelta3 -d -s "Magna Carta - Tears of Blood (USA).iso" magna-carta-tears-of-blood-undub-kr.xdelta out.iso
```

### Option 2 — Full pipeline (rebuild from sources)

Build from both ISOs. Auto-compiles ffmpeg with subtitle support on first run.

**Requirements**: Python 3.11+, USA ISO, source-region ISO, `7z`, `xdelta3`

```bash
git clone https://github.com/soyjxck/magna-carta-tears-of-blood-undub.git
cd magna-carta-tears-of-blood-undub
mkdir -p roms
# place ISOs in roms/:
#   roms/Magna Carta - Tears of Blood (USA).iso         (always required)
#   roms/Magna Carta - Jinhongui Seongheun (Korea).iso  (--source kr)
#   roms/Magna Carta (Japan).iso                        (--source jp)
pip install -r requirements.txt

# Build the Korean undub:
python3 patch.py --source kr full

# Build the Japanese undub:
python3 patch.py --source jp full
```

Or run each phase explicitly:

```bash
python3 patch.py --source kr setup       # extract ISOs, auto-build ffmpeg+libass
python3 patch.py --source kr cutscenes   # demux/re-encode/mux SFDs with EN subs burned in
python3 patch.py --source kr build-iso   # apply Phase 1 + Phase 3 -> build/...-kr.iso
python3 patch.py --source kr xdelta      # build/magna-carta-tears-of-blood-undub-kr.xdelta
# (replace --source kr with --source jp for the Japanese variant)
```

The `subs/korean/` and `subs/japanese/` directories ship the complete sets of English `.ass` subtitle files burned into the KR and JP cutscenes. They're committed to the repo; rebuilding from scratch doesn't re-run any transcription.

### Option 3 — Re-translate with custom English  *(experimental)*

> ⚠️ **Experimental.** This pipeline lets you replace ATLUS USA's English with your own translation, but the catalog format and rebuild semantics aren't frozen yet. Round-trip is byte-identical for unedited catalogs (verified on 995 files), and edits work end-to-end on the formats covered, but format-specific edge cases will keep surfacing as people use it. Don't expect catalog files written today to be readable by future builds without migration. Test in-game before committing time to bulk re-translation work.

Per-file JSON catalogs let you replace the official ATLUS USA English with your own translation. Edits land in the next `build-iso --translations` rebuild.

```bash
python3 patch.py translate-extract               # bootstrap catalogs from your ISOs
# ...edit translations/<ext>/<basename>.json's `en` fields...
python3 patch.py translate-validate              # check for cap/encoding errors
python3 patch.py translate-status                # see how much is done
python3 patch.py --source kr build-iso --translations
```

See [`TRANSLATING.md`](TRANSLATING.md) for the translator-facing guide — what fields to edit, length caps per format, common errors and fixes.

Catalogs cover every text-bearing file in SHIP.AFS — 995 files across `.fpb` (dialog), `.cht` (phone conversations), `.pod` (Talisman tutorials), `.tui` (UI labels), `.itm` (item names + descriptions), `.cha` (character bios), `.abi` (abilities), `.sgi` (combat styles), `.cdg`/`.mdg` (talisman effects + monster bestiary), and 10 others. Each catalog includes the USA English plus KR/JP reference text so you can see how the original phrased it. The `translations/` directory is gitignored — catalogs are derived from the user's own ISO and stay local.

Cutscene subtitles work directly: edit the `.ass` files in `subs/{korean,japanese}/` and re-run `cutscenes`.

### Bonus — dump cutscenes as MKV

Preview cutscenes outside the game — either each region's raw originals, or the patched undub cutscenes (exactly what ships in the ISO, with English subs and the English credit roll baked in).

```bash
python3 patch.py dump-mkv --regions usa,kr,jp           # raw region originals
python3 patch.py dump-mkv --patched --regions kr,jp     # the patched undub cutscenes
```

Raw dumps land at `build/cutscene-dumps/<region>/`; patched dumps at `build/cutscene-dumps/<region>-patched/`. The patched dump is remuxed straight from the built cutscene SFDs, so it always matches the ISO.

## Known issues / to do

- A few cutscene lines that exist only in the Japanese cut (not in the Korean script) currently play without an English subtitle; translating those is on the to-do list.

## How It Works (TL;DR)

The game is built on Unreal Engine 2 with CRI's AFS archive format and SofDec MPEG-PS cutscenes. Korean voice IDs and USA voice IDs occupy completely disjoint ID ranges (no 1:1 ID mapping), and the engine's `MrtsGame.u` bytecode is tightly coupled to whichever region's data files it ships with. So a USA-base voice swap doesn't work — we instead use **source-region LINEAR.AFS + MUSIC.AFS + scene scripts in SHIP.AFS** (so source scripts call source voice IDs that exist in source audio), then **overlay USA bytes** for the text-bearing files in SHIP (`.cht`, `.fpb`, `.tui`, `.itm`, `.odd`, `.pod`, etc.) and the UI texture packs in LINEAR (`.lin` files holding `Texture` and `StaticMesh` UE2 packages, plus the title-screen Map at `00000624.lin`).

The keystone discovery: SHIP.AFS slot 0 is a plaintext `(filename, decimal-size)` manifest the engine reads at boot to populate its file-size cache. When we swap USA bytes in but leave the manifest pointing at source-region sizes, the engine reads short and the parser overruns its buffer. Rebuilding the manifest with the hybrid's actual sizes is the fix that unlocks full English coverage on the world dialog (`.fpb`) and every other text format. The same trick applies to LINEAR.AFS for the texture overlay.

Cutscenes use [`sfd-muxer`](https://github.com/soyjxck/sfd-muxer) — we demux source SFDs, re-encode video at 5500 kbps CBR with English subtitles (pre-shipped in `subs/`) burned in via libass, then mux back to a fresh SFD. The ending-credits cutscene (`189992`) keeps the USA English credit-roll video on **both** patches and swaps in the source-region ending song. Both carry GXZ95's English song credits + lyrics burned over masked-out baked text; on the JP patch the English roll is time-stretched to fit the longer Japanese ending song. See [TECHNICAL.md](TECHNICAL.md#cutscene-sfds) for details.

Full reverse-engineering record in [TECHNICAL.md](TECHNICAL.md).

## Repo Layout

```
patch.py                  # CLI — setup / cutscenes / build-iso / xdelta / full
                          #       translate-extract / dump-mkv
lib/
  iso.py                  # ISO9660 patcher (in-place + relocation)
  ship.py                 # canonical hybrid SHIP.AFS builder
  linear.py               # canonical hybrid LINEAR.AFS builder
  cutscenes.py            # demux + re-encode + mux pipeline for SFDs + MKV dump
  ffmpeg.py               # ffmpeg+libass auto-build
  translate/              # retranslation pipeline (per-format parsers)
    fpb.py                #   .fpb per-record dialog tables
    slot.py               #   fixed-stride slot files (.cht, .odd, .gft, ...)
    region.py             #   region-overlay files (.pod, .tui, .itm, ...)
    celfid.py             #   celfid.lix startup-bundle names + items
    catalog.py            #   extract_all orchestrator
                          # (CRI AFS read/write: cri-afs PyPI package)
roms/                     # place both ISOs here (gitignored)
work/                     # extracted ISO trees (gitignored)
build/                    # output ISO + xdelta + cutscenes + MKV dumps (gitignored)
subs/
  korean/                 # English .ass subs burned in when --source kr
  japanese/               # English .ass subs burned in when --source jp
translations/             # per-file translation catalogs (gitignored)
```

## Credit

Inspired by [@soyjxck](https://github.com/soyjxck)'s prior PS2 undub patches:

- [fma-broken-angel-undub](https://github.com/soyjxck/fma-broken-angel-undub)
- [fma-crimson-elixir-undub](https://github.com/soyjxck/fma-crimson-elixir-undub)

SofDec MPEG-PS muxing/demuxing via [`sfd-muxer`](https://github.com/soyjxck/sfd-muxer), ported from [nebulas-star/SFD_Muxer](https://github.com/nebulas-star/SFD_Muxer).

## License

The original patching tools in [patch.py](patch.py) and [lib/](lib/) are available under the [MIT License](LICENSE).

This licence excludes the subtitles in [subs/](subs/) contributed by GXZ95, the original game and its assets, and third-party materials. Their respective rights holders retain their rights.
