# velocity-engine

`velocity-engine.elf` is the PS5 payload for Velocity. Send that file to the console, then open the manager from a computer on the same network.

This repository holds public release files. Source is open at [InertiaUX/velocity-engine-src](https://github.com/InertiaUX/velocity-engine-src).

## About

Velocity Engine is a payload for PS5s that manages and processes PlayStation saves. After it is running, a computer on the same network opens the dashboard. You browse saves on the console or USB, drop a save image, and run jobs from that page. Engine does the work on the PS5.

The jobs it can take are:

- **Inspect** reads a save and reports what it is, including hashes and SFO details.
- **Validate** checks that the save is intact.
- **Decrypt** produces a decrypted copy of a mounted save image.
- **Encrypt** rebuilds an encrypted image from a decrypted tree.
- **Resign** rewrites the account identity on a decrypted save.
- **Reregion** updates region fields when the new values fit.

Jobs run on copies. The original save stays as it was. Velocity has no accounts. Saves stay on the console, USB, or a folder you already control.

Velocity is not affiliated with PlayStation or SIE.

## What you need

- A PS5 with [elfldr](https://github.com/ps5-payload-dev/elfldr) already running. elfldr accepts payloads on port `9021`.
- `velocity-engine.elf` from [the latest release](https://github.com/InertiaUX/velocity-engine/releases/latest).
- A computer on the same local network as the PS5.
- `nc` on that computer. macOS includes it. On Linux, install netcat if `nc` is missing.

## Download

1. Open [Releases](https://github.com/InertiaUX/velocity-engine/releases/latest).
2. Download `velocity-engine.elf`.
3. If you want to check the file, also download `SHA256SUMS` and run:

```sh
shasum -a 256 -c SHA256SUMS
```

On Linux, `sha256sum -c SHA256SUMS` works the same way.

## Send it to the PS5

1. Leave elfldr running on the console.
2. Find the PS5 address in the console network settings. The steps below use `192.168.1.50` as a stand-in. Replace it with your console address.
3. From the folder that contains `velocity-engine.elf`, send the file:

```sh
nc -w 8 192.168.1.50 9021 < velocity-engine.elf
```

4. After it loads, open this URL from a computer browser on the same network:

```text
http://<ps5-ip>:8888
```

The first send adds Velocity to the home screen if that title is not already installed. Later sends leave the existing title in place.

## After it is running

Use the dashboard at `http://<ps5-ip>:8888`. Velocity has no accounts. Saves and jobs stay on the console.

A published ELF is a build artifact. Console load is not hardware-verified until a real console run is recorded.

## License

The distributed `velocity-engine.elf` binaries are linked against [`ps5-payload-dev/sdk`](https://github.com/ps5-payload-dev/sdk) (GPL-3.0-or-later) and are therefore distributed under **GPL-3.0-or-later**. See [LICENSE](LICENSE).

Corresponding source code for Velocity is available at [`InertiaUX/velocity-engine-src`](https://github.com/InertiaUX/velocity-engine-src) (MIT, GPLv3-compatible), and the SDK source is available at [`ps5-payload-dev/sdk`](https://github.com/ps5-payload-dev/sdk).
