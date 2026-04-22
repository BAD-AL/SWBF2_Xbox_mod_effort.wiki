*analysis by Claude*

# Battlefront Sound .lvl File Format

Technical reference for the sound file format used in
*Star Wars Battlefront* (2004) and *Star Wars Battlefront II* (2005),
Referenced `SoundFLMunge.exe`, the [VB ripper source](https://github.com/phantom567459/SoundFMVextractor),
and binary analysis of sould .lvl files (ie `sound\hot.lvl`).

---

## 1. Tool: SoundFLMunge.exe

| Property | Value |
|----------|-------|
| File | `tools/SoundFLMunge.exe` |
| Size | 176 KB |
| Compiled | Wed Jul 13 17:29:59 2005 |
| Architecture | x86 PE32, Windows CUI (console) |
| PDB path | `e:\Battlefront2\main\ToolsFL\SoundFLMunge\Release\SoundFLMunge.pdb` |
| Source tree | `e:\Battlefront2\main\ToolsFL\SoundFLMunge\` |

`SoundFLMunge.exe` ("Sound FL Munge") is the build-time tool that packages
individual WAV files into the binary `.bnk` (sample bank) and `.str` (stream)
files. Those files are then further wrapped into `.lvl` files by the level
packer. Its help text and disassembly reveal the complete internal format.

### 1.1 Supported Audio Formats

| Flag | Description | Platform |
|------|-------------|----------|
| `pcm8` | 8-bit PCM | PC |
| `pcm16` | 16-bit PCM | PC |
| `imaadpcm` | IMA ADPCM (WAV format 0x0011) | PC |
| `xadpcm` | Xbox ADPCM (WAV format 0x0069) | Xbox |
| `vag` | PS2 VAG ADPCM | PS2 |

### 1.2 Output File Types

| Extension | Contents |
|-----------|----------|
| `.bnk` | Sample bank — short, one-shot sounds |
| `.str` | Stream — long audio segments played sequentially (music, ambience) |

Both are wrapped in UCF binary chunks and stored inside `.lvl` files.


### 1.3 Bank Format and Encoding Reference

The `format` tag (`0xb99d8552`) in the bank "info" chunk identifies the encoding. On Xbox, this is the primary way to distinguish between ADPCM and high-fidelity PCM samples.

| Platform | Bank Type | Format ID | Audio Encoding | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Xbox** | Stream | 4 or 5 | Xbox ADPCM | Used for music and background ambience. |
| **Xbox** | Sample | 4 | Xbox ADPCM | Standard one-shot effects  |
| **Xbox** | Sample | 2 | PCM16 | High-fidelity one-shots. |
| **PC** | Stream | 4 | Xbox ADPCM | Identical encoding to Xbox streams. |
| **PC** | Sample | 4 | PCM16 | Used in `common.bnk`; PC never uses ADPCM for samples. |
| **PS2** | Stream | 6 | VAG ADPCM | Interleaved stereo blocks. |
| **PS2** | Sample | 6 | VAG ADPCM | Raw VAG blocks, identical to PSP samples. |
| **PSP** | Stream | 6 | ATRAC3plus | Wrapped in complete RIFF/WAV files. |
| **PSP** | Sample | 6 | VAG ADPCM | Always mono; often lower sample rates. |

#### Industry Standard Mapping

| Tool Name | Industry Standard Term | WAV Code | FFmpeg Codec |
| :--- | :--- | :--- | :--- |
| **PCM16** | **LPCM** (Linear Pulse Code Modulation) | `0x0001` | `pcm_s16le` |
| **Xbox ADPCM** | **IMA ADPCM (Xbox Variant)** | `0x0069` | `adpcm_ima_wav` |
| **IMA ADPCM** | **DVI ADPCM** or **Intel ADPCM** | `0x0011` | `adpcm_ima_wav` |
| **VAG ADPCM** | **Sony ADPCM** or **PSX ADPCM** | n/a (Raw) | `adpcm_psx` |
| **ATRAC3plus** | **ATRAC3+** (Adaptive Transform Acoustic Coding) | `0xFFFE` | `atrac3p` |

---

## 2. UCF Binary Container Format

All game data files use the **UCF Binary** format (the engine references it
as "UCF" — likely *Universal Container File*). It is structurally identical
to RIFF but with different semantics.

### 2.1 Chunk Structure

Every chunk has an 8-byte header:

```
Offset  Size  Field
0       4     ID        — four bytes (often ASCII, sometimes FNV-1a hash)
4       4     Size      — uint32 LE, byte count of the chunk body
8       Size  Body      — chunk data
```

Children in a **parent chunk** are read sequentially. Each child starts at
the next 4-byte-aligned offset after its predecessor:

```
next_child_offset = align4(current_child_offset + 8 + current_child.size)
```

**Data chunks** hold raw bytes interpreted by their ID and context.

### 2.2 Root Structure of a Sound `.lvl` File

```
ucfb           (root)
  └── 0x5bb97f21   (wrapper; purpose not fully determined)
      └── "stream" (sound module; one per .lvl sound file)
          ├── "info"  (bank metadata, bank 1)
          ├── "data"  (bank audio data, bank 1)
          ├── "info"  (bank metadata, bank 2)  ← if multi-bank
          └── "data"  (bank audio data, bank 2)
```

Chunk IDs are stored as **little-endian uint32** FNV-1a hashes of their field
names — the same scheme used for all tagged fields throughout the format.

| Chunk ID | Field name | Role |
|----------|-----------|------|
| `0x62666375` | `ucfb` (ASCII) | Root container |
| `0x5f6f6d65` | `"stream"` | Sound module container |
| `0x0fb40705` | `"info"` | Bank metadata chunk |
| `0xd872e2a5` | `"data"` | Bank audio data chunk |
| `0x809608b6` | `"padding"` | Block-alignment padding chunk |

> **Note on `0x5f6f6d65`:** The bytes `65 6d 6f 5f` happen to spell `emo_` as
> ASCII, which led early tools (including the VB ripper) to treat it as a
> literal ASCII tag. It is in fact `fnvHash("stream")` stored little-endian —
> the same hashing scheme as every other identifier in the format.

---

## 3. Bank Metadata Chunk (`"info"`, ID `0x0fb40705`)

The metadata chunk (`"info"`) precedes its paired audio data chunk within the `"stream"` chunk (`0x5f6f6d65`).
Its body is a flat sequence of **tagged field pairs** — each field is 8 bytes:

```
[tag : uint32 LE][value : uint32 LE]
```

where `tag` is the FNV-1a hash of the field name (same hash used for sound
name lookup), and `value` is the field data.

### 3.1 Bank Header Fields

The metadata chunk opens with a bank-level header (40 bytes = 5 pairs):

| Offset | Tag (LE) | Field name | Meaning | Example (hot.lvl bank 1) |
|--------|----------|-----------|---------|--------------------------|
| +0 | `0x8d39bde6` | `"name"` | (dynamic — possibly file offset or sequence number) | varies |
| +8 | `0xb99d8552` | `"format"` | Bank format identifier — value consistently `4` | `4` |
| +16 | `0x7816084b` | `"NumChannels"` | **Channel count** (1=mono, 2=stereo) | `2` |
| +24 | `0x182fd58d` | (unknown) | Value consistently `4`; purpose unknown | `4` |
| +32 | `0x40fbdebd` | `"NumSegments"` | **Sample/segment count** in this bank | `3` |

### 3.2 Bank Data Descriptor Fields

Immediately after the bank header (starting at byte 40 of the chunk body):

| Offset | Tag (LE) | Field name | Meaning | Example |
|--------|----------|-----------|---------|---------|
| +40 | `0x23a0d95c` | `"size"` | **Total audio data size** (bytes in paired data chunk) | `0x02AE4000` |
| +48 | `0x7aaf1a1c` | `"NumSubStreams"` | **Substream count** (1 = normal; 2 = 4-ch ambient interleaved as 2×stereo) | `2` |
| +56 | `0x740fdb0c` | `"SubStreamInterleave"` | **Substream interleave size** (bytes per interleave block, e.g. 32768) | `0x9000` |
| +64 | `0xb969be96` | (unknown) | Trailing header field, purpose unknown | varies |

> **Ambient sound encoding note:** When substream count is 2, the audio data
> chunk contains two interleaved stereo streams representing front and back
> channel pairs of a 4-channel ambient sound. The deinterlacer must split
> these into separate stereo files. See §6.

### 3.3 Per-Sound Entry Records

After the bank header (72 bytes), the metadata chunk contains one 48-byte
record per sound, packed sequentially (6 tag+value pairs each):

```
Offset   Tag (LE)     Field name            Meaning
  +0     0x37386ae0   "id"                  Name hash (FNV-1a of sound filename, see §5)
  +8     0x2fb31c01   "Frequency"           Sample rate (exact Hz, e.g. 44100, 22050)
 +16     0x23a0d95c   "size"                Audio data size (bytes of raw audio for this entry)
 +24     0x1d48feff   (unknown)             Unknown; possibly stream format flags
 +32     0x809608b6   "padding"             Post-data padding (bytes from end of raw audio to next
                                            substream-interleave boundary; 0 for sample banks)
 +40     see §3.4     "alias" or normal     Skip / alias field (platform-dependent, see §3.4)
```

### 3.4 Skip / Alias Field (offset +40, 8 bytes)

The last field pair in each entry encodes whether the entry's audio lives in
this file, and — on console platforms — which entry it aliases.

**PC:**

| Offset | Bytes | Value | Meaning |
|--------|-------|-------|---------|
| +40 | 4 | `0x2e789fb4` | Tag (always present on PC) |
| +44 | 4 | non-zero | Normal entry — audio is here |
| +44 | 4 | `0x00000000` | **Skip** — audio is in `common.bnk` |

On PC, every world `.lvl` file contains only streams; all short one-shot
samples live in `common.bnk`. The skip flag simply means "look in the shared
bank". No alias target is stored — the same name resolves in `common.bnk`.

**Xbox / PS2 (consoles):**

| Offset | Bytes | Value | Meaning |
|--------|-------|-------|---------|
| +40 | 4 | `0x2e789fb4` | Normal entry — audio is here, no alias |
| +40 | 4 | `0x7D268157` | **Alias tag** — `fnvHash("alias") == 0x7D268157` |
| +44 | 4 | FNV-1a hash | Alias target — name hash of the entry whose audio to use |

On consoles, when the tag at offset +40 is `0x7D268157` (= `fnvHash("alias")`),
this entry is an alias. The value field (offset +44) holds the FNV-1a name hash
of the target entry whose audio should be played. The whole metadata format is
self-describing in this way — every tag is the FNV-1a hash of a human-readable
field name, and `"alias"` is no exception.
The aliased entry is always in the same bank and will have `skip = false`.

This is the compiled form of the `.sfx` / `.stm` directive:
```
sound.wav   sound_name   -alias ps2 other_sound_name
```

Aliases are used heavily on PS2, PSP and Xbox to conserve memory, several sound
names (e.g. five variations of a footstep) are mapped to a single stored audio
buffer. No `-alias pc` directives were observed in the BF2 source tree; PC
always uses the `common.bnk` mechanism for the base game.

---

## 4. Bank Audio Data Chunk (`"data"`, ID `0xd872e2a5`)

The audio data chunk (`"data"`) immediately follows the metadata chunk within the `"stream"` chunk (`0x5f6f6d65`).
Its body contains the raw encoded audio for all sounds in the bank,
stored sequentially with **block alignment**.

### 4.1 Block Alignment

**Two distinct alignment concepts exist** and must not be confused:

| Concept | Purpose | Block size |
|---------|---------|-----------|
| **WAV output size** (audioReadSize) | Rounds raw data size up so the output WAV is 2048-aligned | 2048 bytes |
| **Entry stride** (offset to next entry) | Determined by the per-entry `block_padding` field — aligns to the substream interleave boundary | substream interleave size (e.g. 36864 bytes for Xbox streams) |

For **sample banks** (substream count = 1), `block_padding` is 0 and both
concepts collapse to the same 2048-byte alignment.

For **stream banks with substream count > 1**, the entry stride must use
`block_padding`, not the 2048-aligned WAV size:

```
entry_offset[0] = data_chunk.body_offset
entry_offset[n] = entry_offset[n-1] + raw_size[n-1] + block_padding[n-1]
```

The `"padding"` value (tag `0x809608b6`, per-entry record offset +32) is the exact number of bytes between the end of raw audio
and the next substream-interleave boundary. For hot.lvl Xbox bank 1 with
substream interleave = 36864 (0x9000):

| Entry | raw_size | block_padding | stride |
|-------|----------|---------------|--------|
| hot_amb_wind | 18,931,104 | 16,992 | 18,948,096 (= 512 × 36,864) |
| hot_amb_icecave | 9,425,520 | 11,664 | 9,437,184 (= 256 × 36,864) |
| hot_amb_hangar | 16,552,944 | 35,856 | 16,588,800 (= 450 × 36,864) |

The 2048-aligned WAV output sizes (18,931,712 / 9,426,944 / 16,553,984) are
**only** used as the byte count to read and write into the output WAV file.
They do NOT determine where the next entry starts.

### 4.2 Audio Data Layout (multi-bank example, hot.lvl Xbox)

Bank 1 is a stream bank: substream count = 2, interleave = 36864 bytes.
The entire data chunk is 1,220 consecutive 36864-byte interleave blocks
(all containing valid ADPCM data). Entry offsets are interleave-aligned:

```
File offset 0x000800 — Data bank 1 starts (3 stereo Xbox ADPCM streams)
  hot_amb_wind:    offset 0x000800  raw 18,931,104 B  readSize 18,931,712 B
  hot_amb_icecave: offset 0x1212800 raw  9,425,520 B  readSize  9,426,944 B
  hot_amb_hangar:  offset 0x1B12800 raw 16,552,944 B  readSize 16,553,984 B

File offset 0x2AE4800 — Metadata bank 2 starts
File offset 0x2AEB000 — Data bank 2 starts (512 mono sample entries, no padding)
```

audioReadSize (2048-aligned) is written into the WAV `data` chunk size field.
The file offset of each entry is determined by the interleave-aligned stride.

---

## 5. Sound Name Hashing (FNV-1a)

Sound file names are stored as FNV-1a hashes. The algorithm is:

```dart
int hashString(String input) {
  const int FNV_prime  = 16777619;
  const int offset     = 2166136261;  // FNV offset basis
  int hash = offset;
  for (int i = 0; i < input.length; i++) {
    int c = input.codeUnitAt(i) | 0x20;  // force lowercase
    hash ^= c;
    hash = (hash * FNV_prime) & 0xFFFFFFFF;  // 32-bit overflow
  }
  return hash;
}
```

A dictionary of 33,000+ known sound names ships with the ripper tools.
When a hash cannot be resolved, fall back to the hex string (e.g. `0x7a849cde`).

---

## 6. Ambient (4-Channel) Sound Files

Ambient sound files (names containing `_amb_`) often encode **four audio channels**
as two interleaved stereo streams:

- **Substream 0**: front-left / front-right channels
- **Substream 1**: back-left  / back-right  channels

The munge tool writes them with `-substream 2 <interleave_size>`. The bank
metadata reflects this: substream count = 2.

In the data chunk the streams are interleaved in blocks of `substream_interleave_size` bytes:

```
[substream0 block 0 (N bytes)]
[substream1 block 0 (N bytes)]
[substream0 block 1 (N bytes)]
[substream1 block 1 (N bytes)]
...
```

where N = substream interleave size from the metadata (tag `"SubStreamInterleave"`, `0x740fdb0c`).

The zig deinterlacer uses `interlace_sample_count = 33280` as the interleave block size in samples.

To extract correctly: read the full audio blob, then split into two stereo files by deinterleaving 
at the block boundary.

---

## 7. WAV Output Headers

### 7.1 Xbox ADPCM (`xadpcm`, WAV format 0x0069)

```
"RIFF"  [file_size - 8 : u32]
"WAVE"
"fmt "  [chunk_size=20 : u32]
  format_tag      = 0x0069  (105)
  channels        = 1 or 2
  sample_rate     = [from metadata : u32]
  byte_rate       = sample_rate / 2
  block_align     = 36 (mono) or 72 (stereo)
  bits_per_sample = 4
  extra_size      = 2
  extra_data      = 0x0040
"data"  [data_size : u32]
[raw audio bytes]
```

### 7.2 PC IMA ADPCM (`imaadpcm`, WAV format 0x0011)

Identical to Xbox ADPCM header except:
- `format_tag = 0x0011` (17)

### 7.3 PC/Xbox PCM16 (`pcm16`, WAV format 0x0001)

```
"RIFF"  [file_size - 8 : u32]
"WAVE"
"fmt "  [chunk_size=16 : u32]
  format_tag      = 0x0001
  channels        = 1 or 2
  sample_rate     = [from metadata : u32]
  byte_rate       = sample_rate * 2
  block_align     = 2
  bits_per_sample = 16
"data"  [data_size : u32]
[raw audio bytes]
```

### 7.4 PS2 VAG (`vag`, magic `VAGp`)

VAG is the native PS2 ADPCM format. Header is 48 bytes:

```
Offset  Size  Field
 0       4    Magic = "VAGp"  (0x56414770)
 4       4    Version = 0x00000002  (big-endian)
 8       4    Reserved = 0
12       4    Data size  (big-endian)
16       4    Sample rate  (big-endian)
20       4    Reserved (volume / pitch / ADSR fields)
28       4    Reserved
32      16    Track name (ASCII, zero-padded)
```

---

## 8. Platform-Specific Notes

| Platform | Stream encoding | Sample bank encoding | Block size | Bank ext |
|----------|----------------|---------------------|-----------|----------|
| Xbox | Xbox ADPCM (`0x0069`) | Xbox ADPCM (`0x0069`) | 2048 | `.bnk` / `.str` |
| PC | Xbox ADPCM (`0x0069`) | PCM16 (`0x0001`) | 2048 | `.bnk` / `.str` |
| PS2 | VAG ADPCM | VAG ADPCM | 16384 | `.bnk` / `.str` |
| PSP | ATRAC3plus (`WAVE_FORMAT_EXTENSIBLE`, GUID `{E923AABF-...}`) | VAG ADPCM | n/a | `.lvl` |

**PC stream format note:** PC stream banks (`.lvl` / `.str`) use the same
Xbox ADPCM encoding (WAV format `0x0069`, `adpcm_ima_wav`) as the Xbox
version — identical encoding, identical file sizes for the same sound.
Only PC *sample* banks (`.bnk`, e.g. `common.bnk`) use raw PCM16.

**PC file layout:** PC `.lvl` files contain *only* stream banks. All short
one-shot sounds are stored in a shared `common.bnk` file (1567+ entries on
BF2). The per-level `.lvl` files only hold the level-specific ambient streams.
Entries that reference `common.bnk` have the `"alias"` tag (`0x7D268157`) with a zero value (see §3.4).

**PSP audio encoding:** PSP uses two distinct formats depending on bank type:

- **Stream banks** (long audio — music, ambience, VO): **ATRAC3plus** wrapped in
  complete `WAVE_FORMAT_EXTENSIBLE` RIFF/WAV containers. Each entry's audio data
  *is* a self-contained `.wav` file — no header construction needed for extraction.
  SubFormat GUID: `{E923AABF-CB58-4471-A119-FFFA01E4CE62}`. Block align = 744
  (ATRAC3plus ~132 kbps frames). Confirmed decodable by ffmpeg (`codec_name=atrac3p`).

- **Sample banks** (short one-shots): Raw **VAG ADPCM** 16-byte blocks, identical
  to PS2. Always mono. The bank header channel count field reads garbage for PSP
  sample banks (field absent or at a different offset); channel is assumed to be 1.

**PSP sample rate downsampling:** Pandemic aggressively reduced sample rates for
the PSP version to fit within UMD/RAM constraints. The sample rate stored in the
per-entry metadata is the actual playback rate — parsing is correct even when the
value looks unusual. Observed rates across PSP BF2 sample banks:

| Rate (Hz) | Typical use |
|-----------|-------------|
| 3016 | Extreme cases (e.g. looping background engine sounds) |
| 8000–8025 | Command post tones, UI, droid chatter |
| 11025–11057 | Most weapon and creature effects |
| 11808 | Some sounds |
| 12012 | Occasional outliers |
| 22050 | Stream banks (standard) |
| 44100 | Stream banks (high quality) |

For comparison, the same sounds on PS2 are typically 22050 Hz. PSP sample rates
are often half (11025) or much lower (3016–8025) than their PS2 equivalents,
trading audio fidelity for space. Audio decoded at these rates will sound lo-fi
but is correct — it reflects how the game shipped.

---

## 9. BF1 vs BF2 Format Differences

The UCF container, tagged-field bank header, and audio encoding are identical
between *Battlefront* (BF1, 2004) and *Battlefront II* (BF2, 2005). The same
parser handles both without modification. One structural difference was found
during analysis of BF1 files across all three platforms:

### 9.1 Substream Interleave Field — Absent in Some BF1 Banks

The substream interleave tag (`0x740fdb0c`, bank data descriptor offset +56)
is **not always present** in BF1 bank headers. In BF2, this field is present
in every stream bank. In BF1, only some banks include it.

**Observable symptom:** Reading offset `bankI + 20` (the value position of the
`"SubStreamInterleave"` tag, relative to the first `"size"` tag) returns `0x4`
instead of the expected `0x9000` (Xbox) or `0x4000` (PS2). The value `0x4` is
not a real interleave size — it is the byte count of the preceding field's
value (i.e., the parser is reading the wrong field).

**Affected banks (probe of BF1 Xbox test files):**

| File | Banks with `0x4` | Banks with `0x9000` |
|------|-----------------|---------------------|
| `bes.lvl` | 1–4 (stream banks) | 5–6 |
| `cw.lvl` | 1–2 (stream banks) | — |
| `gcw.lvl` | 1–2 (stream banks) | — |
| `shell.lvl` | 1–2 (stream banks) | — |
| `end.lvl` (PC) | 1 (stream bank) | 2–3 |
| `hot.lvl` (PC) | 1 (stream bank) | 2 |

BF1 PS2 files are unaffected: KAM.LVL has the correct `0x4000` interleave, and
CW.LVL / GCW.LVL are mono streams where the interleave value is irrelevant.

**Why extraction still works:** The `substreamInterleave` field is only used by
the PS2 VAG stereo decoder to deinterleave L/R channel blocks. Xbox and PC
stream extraction (Xbox ADPCM) does not use this field at all — audio is read
sequentially using `audioOffset` and `audioReadSize`. All BF1 files pass ffmpeg
validation regardless.

**Root cause hypothesis:** The substream interleave tagged pair was added to the
bank header format during BF2 development. BF1 banks written with an older
version of SoundFLMunge omit it, leaving the field position occupied by
whatever follows in the header (the value `4` from an adjacent field). BF2
standardised on always writing this field, explaining why some BF1 files
(`bes.lvl` banks 5–6, `end.lvl` banks 2–3) already include it — those banks
were likely built with a newer toolchain version.

**Parser note:** The current parser reads `bankI + 20` unconditionally. A
defensive implementation would verify the tag at `bankI + 16` equals
`"SubStreamInterleave"` (`0x740fdb0c`) before trusting the value at `bankI + 20`,
and default to `0` (or the platform default) if the tag is absent.

---

## 10. Sound Record — Binary Layout

A **sound record** is the 48-byte entry written by SoundFLMunge into the `"info"` chunk for each sound. It is 6 consecutive tag+value pairs (8 bytes each). All values are uint32 little-endian.

```
Byte offset   Size  Tag (LE)     Field name    Meaning
  +0           4    0x37386ae0   "id"          FNV-1a name hash of the sound (see §5)
  +4           4    —            (value)       Name hash value
  +8           4    0x2fb31c01   "Frequency"   Sample rate tag
  +12          4    —            (value)       Sample rate in Hz (e.g. 44100, 22050, 11025)
  +16          4    0x23a0d95c   "size"        Audio data size tag
  +20          4    —            (value)       Byte count of raw audio for this entry
  +24          4    0x1d48feff   (unknown)     Unknown tag — possibly stream format flags
  +28          4    —            (value)       Unknown value
  +32          4    0x809608b6   "padding"     Post-audio padding tag
  +36          4    —            (value)       Bytes from end of audio to next SubStreamInterleave
                                               boundary; 0 for sample banks
  +40          4    see §3.4     "alias"/other Final field tag — platform-dependent (see §3.4)
  +44          4    —            (value)       Alias target hash (console) or skip indicator (PC)
```

**Sample rate notes:** SoundFLMunge writes the exact target Hz specified by `-resample` in the `.sfx` file. PSP values are often aggressively downsampled (as low as 3016 Hz) to fit memory constraints.

**Alias / skip field (offset +40–+47):** See §3.4 for full platform-specific detail. Summary:

| Platform | Tag at +40 | Value at +44 | Meaning |
|----------|-----------|-------------|---------|
| Any | `0x2e789fb4` | non-zero | Normal entry — audio present in this file |
| PC | `0x2e789fb4` | `0x00000000` | Skip — audio is in `common.bnk` under same name |
| Console | `0x7D268157` (`"alias"`) | FNV-1a hash | Alias — use the audio of the named entry instead |

### 10.1 Tags not yet fully decoded

| Byte offset in record | Tag (LE) | Notes |
|-----------------------|---------|-------|
| +24 | `0x1d48feff` | Unknown. Consistently present; value not yet analysed across platforms. Possibly stream format flags or encoding variant |
| — | `0x182fd58d` | Bank header offset +24. Value consistently `4`; purpose unknown |
| — | `0xb969be96` | Bank data descriptor offset +64 (trailing field). Purpose unknown |
| — | `0x2e789fb4` | Normal-entry tag at record offset +40. Field name not yet cracked |

---

## 11. Bank List File Format (Input to SoundFLMunge)

The `.sfx` and `.stm` source files consumed by the tool follow this format:

```
# Comment
path\to\sound.wav   [optional_sample_id]   [-resample xbox 22050]   [-alias ps2 other_id]

#ifplatform xbox
path\to\xbox_only.wav   ...
#endifplatform xbox
```

Key directives:
- `-resample <platform> <hz>` — target sample rate for the platform
- `-alias <platform> <id>` — use a different sample ID on that platform
- `-substream 2 32768` — encode as 2-substream interleaved (4-channel ambient)

---

## 12. SoundFLMunge Command-Line Reference

```
soundflmunge.exe
  -banklistinput <file.txt> [file2.txt ...]   Input bank list file(s)
  -bankoutput    <out.bnk|out.str>            Output file path
  -platform      pc|xbox|ps2                  Target platform
  -stream                                     Output as .str stream
  -substream     <count> <interleave_bytes>   Multi-substream interleaving
  -resample      audioframe|substream         Resample to frame-align
  -sampleformat  pcm8|pcm16|vag|xadpcm|imaadpcm  Override output format
  -compact                                    Deduplicate samples
  -template                                   Write header-only stub bank
  -stub          <file.wav>                   Replace all samples with stub
  -relativepath                               Prefix bank list paths
  -nowarning                                  Suppress duplicate warnings
  -checkid [noabort]                          Check for duplicate IDs
  -verbose                                    Detailed output with hashed IDs
  -leavetempfiles                             Keep intermediate converted files
```

---

## 13. Key Magic Values Reference

All chunk IDs and field tags are FNV-1a hashes of their field names (same
algorithm used for sound name lookup, see §5). `ucfb` is the one exception —
it is a literal ASCII identifier.

| Value (LE) | Field name | Role |
|------------|-----------|------|
| `0x62666375` | `ucfb` (ASCII) | Root UCF chunk |
| `0x5f6f6d65` | `"stream"` | Sound module chunk (bytes spell `emo_` in ASCII — coincidence) |
| `0x0fb40705` | `"info"` | Bank metadata chunk |
| `0xd872e2a5` | `"data"` | Bank audio data chunk |
| `0x809608b6` | `"padding"` | Block-alignment padding chunk; also tag for per-entry post-audio padding |
| `0x8d39bde6` | `"name"` | Bank header: name/identifier field |
| `0xb99d8552` | `"format"` | Bank header: format version (value always `4`) |
| `0x7816084b` | `"NumChannels"` | Bank header: channel count |
| `0x40fbdebd` | `"NumSegments"` | Bank header: sample/segment count |
| `0x23a0d95c` | `"size"` | Bank data descriptor + per-entry: audio data size (VB called this "SearchStart") |
| `0x7aaf1a1c` | `"NumSubStreams"` | Bank data descriptor: substream count |
| `0x740fdb0c` | `"SubStreamInterleave"` | Bank data descriptor: substream interleave size |
| `0x37386ae0` | `"id"` | Per-entry: sound name hash |
| `0x2fb31c01` | `"Frequency"` | Per-entry: sample rate |
| `0x7D268157` | `"alias"` | Per-entry: alias tag — value field holds target name hash (console only) |
| `0x5bb97f21` | (unknown) | Wrapper chunk inside `ucfb` (purpose TBD) |
