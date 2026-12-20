# SigmaOS site-crt

> SigmaOS component`SIGMAOS_FORK.md`.

A CRT boot experiment, live at [crt.sigmaos.org](https://crt.sigmaos.org).
An old green-phosphor monitor powers on, runs POST, laser-etches the SigmaOS
logo, and drops you into a terminal with the essentials from
[sigmaos.org](https://sigmaos.org). Press any key (or click) to boot.

Made by [Eric Carmichael](https://github.com/ckcollab)

## Running locally

The etching runs on WASM, which won't load from `file://`, so serve the folder:

```
python3 -m http.server 8765
```

Then open http://localhost:8765.

## Deploying

Pushes to `master` deploy to [crt.sigmaos.org](https://crt.sigmaos.org) via
GitHub Pages (see `.github/workflows/pages.yml`).
## Documentation

Wiki documentation is available in the SigmaOS Wiki Staging repository:

- [SigmaOS Wiki Staging](https://github.com/AaryanSinghChauhan09/sigmaos-wiki-staging#SigmaOS-site-crt) - Full Wiki documentation for all SigmaOS components

## See Also

Related SigmaOS **sigmaos** repositories:

- [SigmaOS-aether](https://github.com/AaryanSinghChauhan09/SigmaOS-aether) — SigmaOS-aether
- [SigmaOS-aether.nvim](https://github.com/AaryanSinghChauhan09/SigmaOS-aether.nvim) — SigmaOS-aether.nvim
- [SigmaOS-amiga-screensaver](https://github.com/AaryanSinghChauhan09/SigmaOS-amiga-screensaver) — SigmaOS-amiga-screensaver
- [SigmaOS-app-env](https://github.com/AaryanSinghChauhan09/SigmaOS-app-env) — SigmaOS-app-env
- [SigmaOS-archs](https://github.com/AaryanSinghChauhan09/SigmaOS-archs) — SigmaOS-archs
