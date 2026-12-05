<h1>
  <img src="client/data/icons/hicolor/scalable/apps/com.canonical.Myna.Config.svg" width="70" align="absmiddle" alt="Myna Logo">
  Myna 
</h1>

> [!WARNING]
> Myna and several of its features are in heavy development. We are actively
> refining our core concepts, protocols, and specifications, and will likely
> introduce major breaking changes prior to a stable release. Early testing
> and feedback is highly appreciated!

Offline speech-to-text for Ubuntu Desktop. Press a key, speak, and the
transcript is injected into the focused application. Nothing leaves the
machine: inference runs in strictly confined local models deployed as snaps.

The project is named for the [Myna](https://en.wikipedia.org/wiki/Myna), a
bird that listens to and reproduces human speech with striking clarity.

---

## Fork binaries & how to use (added by the turjaun985123 fork)

This fork — <https://github.com/turjaun985123/myna>, a true fork of
[canonical/myna](https://github.com/canonical/myna) — publishes ready-built
Linux x86_64 binaries on its
[Releases page](https://github.com/turjaun985123/myna/releases), built by
GitHub Actions on `ubuntu-24.04` (`.github/workflows/release-binaries.yml`).
Everything below in this section is grounded in the source in this repo;
the original upstream README follows unchanged after it.

### What you get

| File in the tarball | What it is | What you do with it |
|---|---|---|
| `bin/myna-config` | Myna Settings — the GTK4/libadwaita GUI (`client/myna-config`). `--help` / `--version` are its only flags. | Run it to set Myna up: it installs the models and desktop pieces Myna needs and binds the dictation key. |
| `bin/myna-desktop` | The dictation daemon (`client/myna-desktop`): custom-shortcut hotkey → microphone capture → IBus text injection into the focused app. | Leave it running, tap your shortcut, speak, tap again — the transcript is typed into the focused app. |
| `bin/myna-testbed` | Developer testbed (`client/myna-cli`): drives a running `myna-server` from WAV clips, a corpus, or the live microphone and prints transcripts to the terminal. It does **not** inject text into apps. | Use it to try a backend/model without the full desktop setup. |
| `bin/myna-hud` *(only if it built — see note)* | The dictation HUD pill renderer (`client/myna-hud`): `myna-hud --host x11`, `myna-hud --host layer-shell`. | Normally started for you (Xfce/Plasma hosts); you rarely run it directly. |
| `server/myna-*.whl` | The Python inference server, `myna-server` (`server/`, entry point `myna.server.cli:main`). | Install it (below) and run it; the Rust clients talk to it over a Unix socket. |
| `share/glib-2.0/schemas/com.canonical.Myna.Dictation.gschema.xml` | The GSettings schema the clients read settings from. | Install it (below) so unpackaged binaries can read/write settings. |

> **Note on `myna-hud`:** it links the `gtk4-layer-shell` C library (≥ 1.0),
> which the Ubuntu 24.04 archive does not carry (see
> `client/myna-hud/Cargo.toml`). The release workflow tries to build it and
> includes it only if that build succeeded; check the tarball listing.
> On GNOME the pill is the GNOME Shell extension in `extensions/myna-shell/`
> instead, which Settings enables.

> **Version note:** everything built from this tree carries one version,
> derived by `dev/version.sh` from the last `vX.Y.Z` tag (the Cargo and
> pyproject versions are `0.0.0` placeholders and are never bumped). The
> fork release `v0.3.3-fork.1` is upstream `v0.3.3` plus the commits on
> `main` since it (a `0.3.3+git<N>` version string, per `dev/version.sh`).

### Install from this fork's Releases

Tested target: Ubuntu Desktop 24.04+, x86_64, one of the supported
desktops in the table further down.

```sh
# 1. Download and verify (replace the version with the latest fork release)
VERSION=0.3.3-fork.1
curl -LO "https://github.com/turjaun985123/myna/releases/download/v${VERSION}/myna-${VERSION}-linux-x86_64.tar.gz"
curl -LO "https://github.com/turjaun985123/myna/releases/download/v${VERSION}/SHA256SUMS"
sha256sum -c SHA256SUMS

# 2. Extract and put the binaries on your PATH
tar xzf "myna-${VERSION}-linux-x86_64.tar.gz"
cd "myna-${VERSION}-linux-x86_64"
mkdir -p ~/.local/bin
install -m755 bin/myna-config bin/myna-desktop bin/myna-testbed ~/.local/bin/
# (and bin/myna-hud too, if it is in the tarball)

# 3. Runtime libraries + IBus (the binaries link GTK4/libadwaita/PipeWire;
#    Myna types through IBus only)
sudo apt install libgtk-4-1 libadwaita-1-0 libpipewire-0.3-0 ibus pipewire

# 4. Install the GSettings schema (unpackaged builds need it on the host;
#    the repo's Makefile `install-schema` target does the same thing)
sudo install -Dm644 share/glib-2.0/schemas/com.canonical.Myna.Dictation.gschema.xml \
  /usr/share/glib-2.0/schemas/com.canonical.Myna.Dictation.gschema.xml
sudo glib-compile-schemas /usr/share/glib-2.0/schemas

# 5. Install the Python server from the bundled wheel, with the adapter
#    extra you want (Python >= 3.12). uv is the repo's tool; pipx works too.
uv tool install "./server/myna-0.0.0-py3-none-any.whl[whisper]"
```

Adapter extras (from `server/pyproject.toml`): `whisper` (faster-whisper),
`parakeet` / `nemotron` / `indicconformer` (ONNX Runtime), `funasr`
(funasr-onnx, Python < 3.13 only). Model weights are **not** in the
tarball: e.g. whisper size names (`tiny`, `base`, `small`, …) are fetched
from Hugging Face on first use (see `server/src/myna/testbed/whisper.py`).

### Use it — three ways

#### (a) Full desktop dictation (the normal way)

```sh
# 1. Start a backend (leave running). --socket is required; the whisper
#    adapter's default model in the server CLI is `tiny` — `base` is the
#    size the upstream dev loop uses.
myna-server --adapter whisper --model base --socket /tmp/myna.sock &

# 2. Once, on GNOME: bind a custom shortcut that pokes the daemon
myna-desktop --install-shortcut '<Super>t'

# 3. Start the dictation daemon (leave running)
myna-desktop --socket /tmp/myna.sock --language en
```

Then: focus any text field, **tap the shortcut to start, speak, tap again
to stop** — the transcript is injected into the focused application via
IBus. Useful daemon flags (from `myna-desktop --help`): `--toggle` (poke
the running daemon — this is what the shortcut runs), `--status` (print
what the daemon resolved / is doing), `--control-socket <path>`,
`--target <node>` (PipeWire node to capture from), `--stdin` (terminal
debug mode; injects back into the terminal).

Alternatively, skip the manual server/daemon steps and just run
**`myna-config`** (Myna Settings): it installs the models and the desktop
pieces Myna needs, makes IBus the input method where the desktop requires
it, and binds the dictation key.

#### (b) `myna-config` GUI alone

```sh
myna-config              # opens Myna Settings
myna-config --version
```

Settings are stored in GSettings schema `com.canonical.Myna.Dictation`.
For an unpackaged run using a keyfile store instead of the system schema,
the client README documents:
`GSETTINGS_BACKEND=keyfile myna-desktop --status`, with the store at
`~/.config/glib-2.0/settings/keyfile`.

#### (c) Developer / testbed loop (no text injection)

```sh
# start a backend — the `fake` adapter needs no model at all and is handy
# for checking the wire/contract plumbing
(cd server && uv run myna-server --adapter whisper --model base --socket /tmp/myna.sock) &

# dictate a WAV clip (any rate/channels; converted to 16 kHz mono),
# or use the live microphone, or list input devices
myna-testbed --socket /tmp/myna.sock --language en --clip path/to/clip.wav
myna-testbed --socket /tmp/myna.sock --language en --mic
myna-testbed --list-devices
```

In the testbed, press Enter to start an utterance and Enter again to stop
(or let the clip play out); the transcript prints in the terminal and
Ctrl-D quits. `--dialect ie115` selects the OpenAI-Realtime-shaped wire;
see `myna-testbed --help` for the full flag list.

`myna-server` flags (from `server/src/myna/server/cli.py`): `--socket`
(required), `--adapter` ∈ `whisper|parakeet|nemotron|indicconformer|funasr|fake`
(default `whisper`), `--model` (default per adapter; whisper: `tiny`),
`--device cpu|cuda`, `--compute-type` (whisper/CTranslate2), `--preload`
(load the model at startup instead of lazily on the first session),
`--streaming`, `--socket-mode` (default `0666`),
`--sleep-idle-seconds` / `--idle-action unload|exit`.

### Models

Only what the repo itself documents — anything not listed is the
adapter's upstream default:

| Adapter (`--adapter`) | Runtime (pyproject extra) | Model notes from the repo |
|---|---|---|
| `whisper` | faster-whisper | `--model` is a bare size name (`tiny`, `base`, `small`, `large-v3`, `large-v3-turbo`, …) fetched from Hugging Face on first use; server-CLI default `tiny`, upstream dev loop uses `base`. CPU by default; `--device cuda` available. |
| `parakeet` | ONNX Runtime (int8 ONNX bundle) | Parakeet TDT int8 via ONNX Runtime, no torch; chunked-commit streaming loop. `--model` default is adapter-defined. |
| `funasr` | funasr-onnx (Python < 3.13) | SenseVoice batch adapter; `--model` is an ONNX model dir, default = staged cache snapshot. `--funasr-language auto|zh|en|yue|ja|ko`, `--funasr-textnorm withitn|woitn`. |
| `nemotron` | ONNX Runtime | Cache-aware streaming via ONNX Runtime; `--model` is an exported model dir (default `$MODEL_DIR`). |
| `indicconformer` | ONNX Runtime | AI4Bharat IndicConformer; `--indicconformer-decoder ctc|rnnt` (default `ctc`); `--model` default `$MODEL_DIR`. |
| `fake` | — (no extra) | Scripted, no model — for wire/contract testing. |

### Troubleshooting

- **Nothing is typed into the focused app** — Myna types through IBus
  only. Make sure `ibus` is installed and is your input method (on Xfce,
  Settings makes IBus the input method effective at next login; on KDE
  Plasma 6, IBus must be KWin's input method; fcitx5 on Plasma is not
  supported yet).
- **Socket errors / testbed can't connect** — the server isn't running or
  the paths differ: start `myna-server … --socket /tmp/myna.sock` first
  and pass the *same* `--socket` path to `myna-desktop`/`myna-testbed`.
- **No microphone / wrong microphone** — run `myna-testbed
  --list-devices`, then pass `--target <node.name>` to `myna-testbed` or
  `myna-desktop`. Capture is via PipeWire, so check the device exists
  there (`wpctl status`).
- **`missing dependency … install myna with the '<adapter>' extra`** —
  the server wheel was installed without that adapter's extra; reinstall
  with e.g. `".[whisper]"` as in the install steps.
- **Settings don't take effect** — the GSettings schema isn't installed:
  redo install step 4, or use the keyfile backend shown in (b).

### Build from source

```sh
# Rust client (toolchain pinned by client/rust-toolchain.toml; system deps
# are the ones in .workshop/pipewire + .workshop/desktop SDK hooks:
# libpipewire-0.3-dev, libclang-dev, libgtk-4-dev, libadwaita-1-dev,
# libglib2.0-dev, blueprint-compiler, pkg-config, gettext)
cd client && cargo build --release --locked
./target/release/myna-config

# Python server, from source
cd server && uv run myna-server --adapter whisper --model base --socket /tmp/myna.sock

# The .deb for Myna Settings (sbuild chroot per Ubuntu series — this is
# why the fork release ships a tarball, not a .deb)
make build-deb && sudo apt install ./target/deb/*/myna-config_*.deb
```

Upstream development happens in Canonical's Workshop environment
(`workshop exec myna -- …`); see `AGENTS.md` and `.workshop/myna.yaml`.

---

## Install (upstream)

There's a GUI installer intended for end-users. It's available in a PPA,

```
# TODO: publish to the Ubuntu archive when stable
sudo add-apt-repository ppa:canonical-desktop-team/myna
sudo apt install myna-config
```

Then open Myna Settings: it installs the models and the desktop pieces Myna
needs, and binds the dictation key.

To build the latest **package** locally, run `make build-deb` followed by `sudo apt install ./target/deb/*/myna-config_*.deb`.

To build the latest **binary** locally,

```
# edit ...
workshop exec myna -- bash -lc 'cd /project/client && cargo build --release --locked'
./client/target/release/myna-config
```

## Desktops

| Desktop | Releases | Notes |
|---|---|---|
| Ubuntu (GNOME, Wayland) | 24.04 and later | The pill is a GNOME Shell extension Settings enables. |
| Xubuntu (Xfce, X11) | 24.04 | Settings makes IBus (which myna-config recommends) the input method, effective at next login. |
| Kubuntu (KDE Plasma 6, Wayland) | 26.04 and later | Settings makes IBus (which myna-config recommends) KWin's input method, effective at once. |

Myna types through IBus only. On Plasma, fcitx5 as the input method is not
supported yet: Settings says so and leaves it in place. Plasma on X11 is best
effort; Plasma 5 (Kubuntu 24.04) is not supported.

## Develop

This repository is written to be explored with a coding agent. Point one at
the tree and ask. [`AGENTS.md`](AGENTS.md) is the entry point: it lays out the
architecture and indexes the `.kb/` knowledge documents, and every subsystem
carries its own `AGENTS.md`.

The manual development loop is,

```
# make changes ...
# start a backend
(cd server && uv run myna-server --adapter whisper --model base --socket /tmp/myna.sock) &
# start a client
cd client && cargo run --bin myna-testbed -- --socket /tmp/myna.sock --mic
# repeat ...
```

For text injected into the focused app, run the `myna-desktop` daemon instead; see [`client/README.md`](client/README.md).


## Acknowledgements

- Antonio Zugaldia of [SpeedOfSound](https://www.speedofsound.io/), for early
  design discussions and advice.
- Kieirra, author of [Murmure](https://github.com/Kieirra/murmure), for their
  advice on GitHub Discussions and for the ideas and code Myna ported: the
  Parakeet backend's chunked-commit loop and adaptive VAD follow Murmure's, and
  the parakeet snap ships Murmure's int8 ONNX bundle.

## License

AGPL-3.0-or-later. See [`LICENSE`](LICENSE).
