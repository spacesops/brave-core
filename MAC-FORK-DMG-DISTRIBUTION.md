# macOS fork DMG: setup, build, sign, and notarize

Checklist for producing a **notarized Developer ID `.dmg`** from this Brave fork for **limited,
personal distribution** (not App Store / TestFlight). Installers are signed with the **LCFX Apple
team** and use **`com.lcfx.*` bundle IDs** so the app does not replace official Brave.

| Item | Value |
|------|--------|
| Apple Team ID | `YDF9P54VLB` |
| Developer ID certificate ID (portal) | `69a6de6e-55aa-47e3-e053-5b8c7c11a4d1` |
| Bundle ID prefix | `com.lcfx.*` |

Keep **notary passwords**, **app-specific passwords**, and **private keys** out of git. Use a local
env file or the login keychain only on the Mac that builds installers.

---

## Phase 0 — Machine prerequisites

- [ ] Apple Silicon Mac (build and sign/notarize on macOS; packaging is not supported from Linux
      alone — see `build/mac/cross_compile/README.md`).
- [ ] Xcode + command-line tools installed.
- [ ] Brave build environment per
      [macOS development environment](https://github.com/brave/brave-browser/wiki/macOS-Development-Environment)
      and [build configuration](https://github.com/brave/brave-browser/wiki/Build-configuration).
- [ ] Enough disk space and Spotlight privacy for the build tree (see `NOTES.md`).
- [ ] Checkout synced from **`brave-browser` repo root** (`pnpm run sync`).

---

## Phase 1 — Apple Developer (one-time / per bundle ID)

### Certificates

- [ ] Enrolled in the Apple Developer Program under team **`YDF9P54VLB`**.
- [ ] **Developer ID Application** certificate created/downloaded (portal cert
      `69a6de6e-55aa-47e3-e053-5b8c7c11a4d1` is this **Application** cert — confirm type in
      [Certificates](https://developer.apple.com/account/resources/certificates/list)).
- [ ] **Developer ID Installer** certificate created/downloaded (separate cert; required to sign
      `.dmg` / `.pkg`).
- [ ] Both identities installed in the keychain used for builds (often `login` or a dedicated
      signing keychain).

Resolve the exact strings used by `codesign` / the build:

```bash
security find-identity -v -p codesigning
```

Note the full names, for example:

- `Developer ID Application: … (YDF9P54VLB)`
- `Developer ID Installer: … (YDF9P54VLB)`

The build passes these via `--mac_signing_identifier` and `--mac_installer_signing_identifier`
(or env vars below).

### App ID and provisioning

- [ ] Register an App ID, e.g. **`com.lcfx.Browser.dev`** (must match `MAC_BUNDLE_ID` in branding).
- [ ] Enable any capabilities your fork actually needs (start minimal).
- [ ] Create a **Developer ID** provisioning profile for that App ID.
- [ ] Save it as **`src/brave/build/mac/dev.provisionprofile`** when using the **`dev`** channel
      (filename must match `brave_channel`; see `build/mac/BUILD.gn` `copy_provisionprofile`).

Repeat for helper IDs if you ship VPN/updater helpers (`$chrome_mac_bundle_id.vpn.*`).

### Notarization credentials

- [ ] Apple ID email used for notary (`notary_user`).
- [ ] **App-specific password** for notary API (or store in keychain via `xcrun notarytool store-credentials`).
- [ ] Team ID **`YDF9P54VLB`** must match branding `MAC_TEAM_ID` and the signing certificates.

---

## Phase 2 — Fork branding and GN (one-time per product)

### Branding file

Channel-specific branding is copied during sync from `app/theme/brave/BRANDING.<channel>` (see
`build/commands/lib/branding.js`). For a personal fork, **`dev`** channel is a good default.

- [ ] Edit **`app/theme/brave/BRANDING.dev`** (local fork only; do not upstream unless intended):

```text
COMPANY_FULLNAME=…
COMPANY_SHORTNAME=…
PRODUCT_FULLNAME=…          # e.g. LCFX Browser Dev — distinct from “Brave Browser”
PRODUCT_SHORTNAME=…
PRODUCT_INSTALLER_FULLNAME=…
PRODUCT_INSTALLER_SHORTNAME=…
COPYRIGHT=…
MAC_BUNDLE_ID=com.lcfx.Browser.dev
MAC_CREATOR_CODE=Cr24       # pick an unused creator code if you change it
MAC_TEAM_ID=YDF9P54VLB
```

- [ ] Optionally adjust icons under `app/theme/brave/mac/dev/` (if missing, copy from another
      channel’s `mac/<channel>/app.icns` layout expected by `branding.js`).
- [ ] Run **`pnpm run sync`** from `brave-browser` root so branding is applied into `src/chrome`.

### GN args (out directory)

Use a **Release** static build on **arm64** (example out dir: `out/Release_arm64`).

- [ ] `is_component_build = false` (Release / Static signing expects a non-component build).
- [ ] `target_cpu = "arm64"` (or build with `--target_arch=arm64`).
- [ ] **`include_branded_entitlements = false`** so entitlements match **your** Developer ID, not
      Brave’s production cert (see `chrome/installer/mac/signing/README.md`).

Do **not** enable **`--build_omaha`** for personal DMGs (Windows-only in this tree; macOS updates
should stay manual for limited distribution).

---

## Phase 3 — Local signing secrets (each build machine)

Brave loads these from **`src/brave/.env`** (see `build/commands/lib/envConfig.ts`). Use a
gitignored include file so secrets are not committed:

1. Copy `mac-signing.env.example` → **`.env.mac-signing.local`**
2. Set **`notary_user`** and **`notary_password`** (app-specific password)
3. Ensure **`src/brave/.env`** contains: `include_env=.env.mac-signing.local`

| Variable | Purpose |
|----------|---------|
| `mac_signing_identifier` | Full **Developer ID Application** name from `security find-identity` |
| `mac_installer_signing_identifier` | Full **Developer ID Installer** name |
| `mac_signing_keychain` | Keychain name without `.keychain-db` (default `login`) |
| `KEYCHAIN_PASSWORD` | Export in the shell if the keychain is locked (not read from `.env`) |
| `notary_user` | Apple ID for notarization |
| `notary_password` | App-specific password (or use notarytool keychain profile) |

Equivalent shell exports work if you prefer not to use `.env`.

---

## Phase 4 — Compile

From **`src/brave`** (where `package.json` lives):

- [ ] `pnpm run init` / `pnpm run sync` (if not already current).
- [ ] **Release** official builds require non-empty service keys in **`src/brave/.env`**
      (local fork placeholders are fine; they are not Brave production keys):

```text
brave_services_key=lcfx-local-dev
service_key_aichat=lcfx-local-dev
service_key_search=lcfx-local-dev
service_key_stt=lcfx-local-dev
```

- [ ] Full compile (arm64, **dev** channel example):

```bash
cd src/brave
pnpm run build Release --target_arch=arm64 --channel dev
```

Adjust `Release` vs `Static` to match your usual out directory name. The packaged app must exist at
`out/<Config>_arm64/Brave Browser Dev.app` (name follows `PRODUCT_FULLNAME` in branding).

Optional: if the app is already built and you only need installers:

```bash
pnpm run build Release --target_arch=arm64 --channel dev \
  --target=brave/build/mac:create_dist_mac
```

---

## Phase 5 — Sign, package, and notarize

Signing runs the Chromium **`sign_chrome.py`** pipeline via GN target **`brave/build/mac:package`**
(DMG, PKG, and ZIP). Enable notarization with **`--notarize`** (sets GN `notarize=true` and passes
notary Apple ID / password / **team ID** from branding).

From **`brave-browser` root** (same out dir and channel as compile):

```bash
pnpm run build Release --target_arch=arm64 --channel dev \
  --mac_signing_identifier="$mac_signing_identifier" \
  --mac_installer_signing_identifier="$mac_installer_signing_identifier" \
  --notarize \
  --target=brave/build/mac:create_dist_mac
```

If env vars are already exported, omit the `--mac_*` flags.

**Outputs** (typical):

```text
src/out/Release_arm64/packaged/<ProductName>-<version>.dmg
src/out/Release_arm64/packaged/<ProductName>-<version>.zip
src/out/Release_arm64/packaged/<ProductName>-<version>.pkg
```

(`<ProductName>` is derived from `chrome_product_full_name` without spaces.)

Brave’s signing hook copies the **notarized `.app`** back under the expected output tree after
notarization (`patches/chrome-installer-mac-signing-pipeline.py.patch`).

---

## Phase 6 — Verify before sharing

On the build Mac:

```bash
DMG="src/out/Release_arm64/packaged/….dmg"

spctl -a -vv -t install "$DMG"
xcrun stapler validate "$DMG"
```

- [ ] `spctl` reports **accepted** and **source=Notarized Developer ID**.
- [ ] Mount DMG on a clean machine (or another dev Mac): drag app to Applications, launch.
- [ ] Confirm **side-by-side** with stock Brave (different bundle ID under
      `com.lcfx.Browser.dev`).

If Gatekeeper still complains after a browser download, the file may have quarantine attributes —
see `NOTES.md` (`xattr -dr com.apple.quarantine …`). Prefer HTTPS hosting that preserves notarized
stapling; quarantine is a download attribute, not a substitute for notarization.

---

## Phase 7 — Limited distribution

- [ ] Upload **`.dmg`** or **`.zip`** to private storage (S3, GCS, private GitHub Release, etc.).
- [ ] Publish **SHA-256**, **version**, and **git commit** next to the link.
- [ ] Short install notes: quit conflicting old builds, install from DMG, first launch.
- [ ] Do **not** distribute signing credentials or provision profiles.
- [ ] Plan on rebuilds before TestFlight-style expiry (~90 days is not applicable to Developer ID
      the same way, but devs appreciate fresh builds).

---

## Troubleshooting

| Symptom | Things to check |
|---------|------------------|
| `Unknown channel name` in GN | Use `dev`, `beta`, `nightly`, or release (`""`); arbitrary channel names need code changes in `build/config.gni`. |
| Missing `dev.provisionprofile` | Download Developer ID profile for `com.lcfx.Browser.dev` into `build/mac/dev.provisionprofile`. |
| Notary failure | `MAC_TEAM_ID`, cert Team ID, and `notary_user` account must align; use `notarytool log` with submission ID. |
| App won’t launch locally | Try `include_branded_entitlements=false`; confirm identity is **Developer ID Application**, not Apple Development. |
| “Damaged” DMG | Usually unsigned, unstapled, or quarantined download — re-run notarize + staple; verify with `spctl`. |
| Detached signature / already signed | See `chrome/installer/mac/signing/README.md` (Application Firewall / `DetachedSignatures`). |

---

## Related docs in this tree

- `NOTES.md` — local build shortcuts and quarantine note.
- `build/mac/config.gni` — signing / notarize GN defaults.
- `build/mac/cross_compile/README.md` — DMG on Linux vs signing on Mac.
- `chrome/installer/mac/signing/README.md` — installer cert vs application cert.
