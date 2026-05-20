# Groovit

**Making accurate and groovy sound/noise.**

Groovit is an all-in-a-box beat-box for Linux. It runs in any ANSI terminal and its main parts are:

- **Drum matrix** — step-sequencer for sample-based drum voices
- **Analog synth voices** — oscillator-based synthesis with envelopes
- **Dynamic filter** — resonant filter with envelope control
- **Mixer** — per-voice volume and pan

Songs are stored as `.grov` files. Samples are read from WAV and AIFF files.

## Building on modern Linux

### Dependencies

```sh
sudo apt install build-essential libncurses-dev oss-compat alsa-oss
```

### Compile

```sh
make config    # interactive configuration
make           # compile
```

For a non-interactive build:

```sh
make fastconfig && make
```

> **GCC 10+ note:** GCC 10 changed the default to `-fno-common`, which breaks this codebase.
> The Makefile includes `-fcommon` to restore the previous behaviour.

### Run

OSS audio (`/dev/dsp`) is required. On modern ALSA-only systems, load the OSS
compatibility module first, then use `aoss`:

```sh
sudo modprobe snd-pcm-oss
aoss ./groovit myfile.grov
```

To avoid running `modprobe` on every boot, add it to your modules:

```sh
echo snd-pcm-oss | sudo tee /etc/modules-load.d/oss.conf
```

## Usage

```sh
groovit [options] [start-file.grov ...]
```

Key options:

| Option | Description |
|--------|-------------|
| `-noX` | Force terminal mode even if `DISPLAY` is set |
| `-fakedsp` | Run without audio (silent mode) |
| `-jack[=name]` | Use JACK audio instead of OSS |
| `-rc rcfile` | Use an alternate config file |
| `-raw file.wav` | Record output to a WAV file |
| `-err filename` | Redirect error messages to a file |

When `DISPLAY` is set, groovit forks into a new xterm automatically. Use `-noX` to stay in the current terminal.

## Install

```sh
sudo make install
```

Installs the binary, man pages and shared samples under `/usr/local` by default.

## File format

`.grov` files are groovit's native song format. See `man 5 grov` after installation.

## License

GNU General Public License v2 — see [GPL.txt](GPL.txt).

Copyright (C) 1998, 1999 Jean-Daniel PAUGET
