# frtag-firmware-dev

HTTPS host for frtag2 and frtag3 OTA firmware images, served via GitHub Pages.

frtag3 images are served from here to every fr9: the fr9 picks the folder from
the version the primary reports in `AT+FWCHECK`, and a 3.x primary is served from
`frtag3-firmware/` by a field fr9, or from `frtag3-firmware-bench/` by an fr9
built with `SWITCH_FRTAGFOTA_INHOUSE_HOST` (see `fr9_application`,
`fr_app/inc/frtag_fota.h`). The bench folder is how a test image reaches a
primary that sits on an fr9 and cannot be flashed over SWD, without being
offered to field units.

For frtag2 this is the bench host. Field units fetch from `farmranger-firmware`; only fr9
units built with `SWITCH_FRTAGFOTA_INHOUSE_HOST` fetch from here (see
`fr9_application`, `fr_app/inc/frtag_fota.h`). It replaces
`frtag-firmware-inhouse`, which fr9 builds from before the switch still poll.

| Host repo | Pages base URL | Who fetches it |
|---|---|---|
| `farmranger-firmware` | `https://ruangdejager.github.io/farmranger-firmware/` | every deployed field unit |
| `frtag-firmware-dev` | `https://ruangdejager.github.io/frtag-firmware-dev/` | fr9 units built with `SWITCH_FRTAGFOTA_INHOUSE_HOST` |
| `frtag-firmware-inhouse` | `https://ruangdejager.github.io/frtag-firmware-inhouse/` | older in-house fr9 builds |

## URLs

```
https://ruangdejager.github.io/frtag-firmware-dev/frtag2-firmware/version.json
https://ruangdejager.github.io/frtag-firmware-dev/frtag2-firmware/frtag2_<M>_<m>_<p>.bin
https://ruangdejager.github.io/frtag-firmware-dev/frtag3-firmware/version.json
https://ruangdejager.github.io/frtag-firmware-dev/frtag3-firmware/frtag3_<M>_<m>_<p>.bin
https://ruangdejager.github.io/frtag-firmware-dev/frtag3-firmware-bench/version.json
https://ruangdejager.github.io/frtag-firmware-dev/frtag3-firmware-bench/frtag3_<M>_<m>_<p>.bin
```

The OTA flow always starts with `version.json`, then downloads the file its
`"file"` field names - there is no `latest.bin` fallback.

## Layout

```
frtag-firmware-dev/
├── frtag2-firmware/
│   ├── version.json                Manifest - version / file / size / crc32 / xor
│   └── frtag2_<M>_<m>_<p>.bin      App image, raw binary (what the modem downloads)
├── frtag3-firmware/
│   ├── version.json                Manifest - version / file / size / crc32 / xor
│   └── frtag3_<M>_<m>_<p>.bin      App image, raw binary (what the modem downloads)
├── frtag3-firmware-bench/          Same layout; in-house fr9s only
├── .nojekyll                       Serve files verbatim, no Jekyll processing
└── README.md
```

Older versioned `.bin` files stay alongside so a rollback can be pinned by
editing `version.json` back to one of them. For frtag3 that only helps a unit
that has not installed the newer image yet: its bootloader installs only a
strictly newer version.

## Publishing

The frtag2 post-build script (`C:\Code\frtag2\build_scripts\create_release_hex_files.ps1`)
writes the `.bin` and `version.json` into every host repo on every build.
The frtag3 one (`C:\Code\frtag3\build_scripts\create_release_hex_files.ps1`)
writes them into `frtag3-firmware/` here only (`frtag3-firmware-bench/` with
`-Bench`), and skips an image built with `FR9_LINK_ON_DEBUG_UART`. A bench image
needs a version above the primary's, since the bootloader installs only a
strictly newer one, and that version must not be reused for different bytes in
`frtag3-firmware/` (the script refuses to). Neither commits or pushes. After a build:

1. Check the product folder's `version.json` names the `.bin` that sits next to it.
2. `git add . && git commit -m "release v<M>.<m>.<p>" && git push`
3. GitHub Pages redeploys automatically - usually under a minute.

## GitHub Pages configuration

- Source: **Deploy from a branch**
- Branch: `master`
- Folder: `/` (root)
