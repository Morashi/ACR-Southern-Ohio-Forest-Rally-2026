# Security Policy

## Supported Versions

Only the latest published release of **2026 Southern Ohio Forest Rally** on [GitHub Releases](https://github.com/Morashi/ACR-Southern-Ohio-Forest-Rally-2026/releases) is actively supported:

| Version | Supported |
|---|---|
| `1.0.x` | :white_check_mark: Yes |
| `< 1.0.0` | :x: No |

---

## Release Integrity & Safe Mod Boundaries

- **No Executables or Scripts in Release Packages:** Prebuilt release archives (`Southern_Ohio_Forest_Rally_2026_Part1_of_4.zip` through `Part4_of_4.zip`) contain **only** Unreal Engine 5.6 IoStore asset containers (`.pak`, `.ucas`, `.utoc`) and plain-text Markdown documentation (`README.md`, `*.CREDITS.md`). Never run any `.exe`, `.bat`, `.ps1`, or `.dll` claiming to be bundled with this stage mod.
- **No Base Game File Modifications:** All mod files install strictly under `...\Assetto Corsa Rally\acr\Content\Paks\~mods\Southern Ohio Forest Rally\`. Base game files are never modified.
- **SHA-256 Verification:** Before installing downloaded archives, verify their SHA-256 digests against `Southern_Ohio_Forest_Rally_2026_v1.0.0.SHA256.txt` attached to the official GitHub Release:
  ```powershell
  Get-FileHash .\Southern_Ohio_Forest_Rally_2026_Part*_of_4.zip -Algorithm SHA256
  ```

---

## Reporting a Security Issue

If you discover a security issue (for example, corrupted/tampered release mirrors, asset parsing crashes with security impact, or accidental sensitive data exposure):

1. **Do not open a public GitHub issue.**
2. Report it privately through **GitHub Private Vulnerability Reporting**:
   - <https://github.com/Morashi/ACR-Southern-Ohio-Forest-Rally-2026/security/advisories/new>
3. Include steps to reproduce, affected file names or commit SHAs, and any relevant logs or SHA-256 hashes.
