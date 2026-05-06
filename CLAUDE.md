# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

FastAPI microservice that encodes audio to ATRAC3 for [Web MiniDisc Pro](https://github.com/asivery/webminidisc). The original upstream wrapped Sony's `psp_at3tool.exe` under Wine; this fork uses native [atracdenc](https://github.com/dcherednik/atracdenc) because Wine's `sock_check_pollhup` fails on Linux kernel 6.x — wineserver dies with `socket: Function not implemented`.

Trade-offs of the switch:

- Only **LP2** and **LP4** are supported. ATRAC3+ (`PLUS*`) and `LP105` are gone — atracdenc doesn't implement them.
- `/decode` only handles ATRAC1 (SP) input; ATRAC3 inputs (our own LP2/LP4 output) cannot be round-tripped. Endpoint returns 415 in that case.

## Architecture

- **main.py** — FastAPI app, three endpoints (`/encode`, `/transcode`, `/decode`). Uploads land in `NamedTemporaryFile` and get `.flush()`'d before subprocess calls (the original code raced — file deleted before encoder read it). Cleanup via `BackgroundTasks` after the response.
- **utils.py** — `do_encode` / `do_decode` shell out to `/usr/bin/atracdenc`. Both copy input to a temp file with the right extension (atracdenc dispatches on extension), use `stdin=DEVNULL` and `timeout=300` so a hung encoder can't block the request.
- **Output format rewrap** — atracdenc emits Sony OMA (96-byte `EA3\x01...` header). Web MiniDisc Pro expects RIFF/WAVE with `wFormatTag=0x0270`. `do_encode` strips the OMA header and rebuilds a 60-byte RIFF/WAVE wrapper via `wrap_atrac3_as_riff()`. Validated against WMD Pro's `getATRACWAVEncoding()` parser in `src/utils.ts` of the webminidisc repo.
- **Dockerfile** — three stages: ffmpeg from source (custom filter set: `loudnorm`, `replaygain`, `volume`, `aresample`), atracdenc from source (needs `libsndfile1-dev` + `--recurse-submodules` for libgha), slim runtime that copies both binaries (and runtime `libsndfile1`).

## Running

### Production deploy (host: falcon)

The container joins external `proxy-network` and is exposed via reverse proxy. The network must exist first:

```bash
docker network ls | grep proxy-network || docker network create proxy-network
docker compose down
docker build -t mdencoder:latest .
docker compose up -d
docker compose logs -f atrac-api
```

First build ~10-15 min (ffmpeg compile dominates). Subsequent builds are fast thanks to layer caching.

### Local testing

`docker-compose.test.yml` is a local-only override: port `5050:5000`, no `proxy-network`, no host bind mount. Use it to verify changes without touching production config:

```bash
docker build -t mdencoder:latest .
docker compose -f docker-compose.test.yml up -d
# smoke test
curl -X POST "http://localhost:5050/encode?type=LP2" -F "file=@test.wav" -o out.at3
docker compose -f docker-compose.test.yml down
```

## Important context

- **`psp_at3tool.exe` is committed but unused.** Kept as a byte-level reference: if WMD Pro stops accepting our output, run the exe on a Windows/old-Wine box and `cmp -l` against ours. Don't reintroduce Wine.
- **atracdenc's `--bitrate` flag is quantized.** It does NOT take real kbps — values are clamped to an internal table. LP2 = no flag (defaults to 132 kbps); LP4 = `--bitrate 64` (which actually produces 66 kbps output). The mapping is in `encoder_args` in utils.py and was determined empirically.
- **The transcode pipeline strips video streams** (`-vn -map 0:a`). MP3s with embedded cover art used to confuse the downstream encoder.
- **ffmpeg loudness uses `-af`, not `-filter_complex`.** ffmpeg 8.0 rejects bare `loudnorm=...` after `-filter_complex` because it expects labeled pads.
- **No automated tests.** Manual smoke flow: encode WAV with `/encode`, transcode MP3 with `/transcode`, verify the response file's RIFF magic and `wFormatTag` (`0x0270` at offset 20) match.

## Common tasks

### Adding a new ATRAC3 type

1. Add to `atracTypes` enum in utils.py.
2. Add to `encoder_args` — find the right `--bitrate` value experimentally by running atracdenc inside the container; the *output* bitrate it reports is what matters, not the flag value. `(codec, None)` skips the flag.
3. Add to `type_params` — `(real_kbps, bytes_per_frame)`. ATRAC3 frame sizes: 192=132kbps, 152=105kbps, 96=66kbps. WMD Pro maps `bytes_per_frame` back to bitrate, so this must match what atracdenc actually produced.

### Modifying the FFmpeg build
Filters/codecs are gated by `FFMPEG_CONFIGURE_FLAGS` in the `ffmpeg-builder` stage of the Dockerfile. Anything not listed there is stripped from the binary.

### Debugging a failed encode
Logs include the full atracdenc command + stdout + stderr. Reproduce manually:
```bash
docker exec -it atrac-api atracdenc -e atrac3 -i /tmp/probe.wav -o /tmp/probe.aea
xxd /tmp/probe.aea | head -3   # should start with EA3
```

### Debugging a WMD Pro rejection

Web MiniDisc Pro's parser is `getATRACWAVEncoding()` in [webminidisc/src/utils.ts](https://github.com/asivery/webminidisc/blob/master/src/utils.ts). It checks: `RIFF` magic, `WAVEfmt` magic at offset 8, `wFormatTag == 0x0270 || 0xFFFE`, channels == 2, sampleRate == 44100, then reads `nBlockAlign` at offset 32 and divides by 2 to get bytes-per-frame, mapping `192→132 / 152→105 / 96→66 kbps`. If any check fails, WMD Pro silently rejects the response. Validate ours matches with `xxd output.at3 | head -4`.
