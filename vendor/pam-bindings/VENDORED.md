# pam-bindings 0.4.0

Source: <https://crates.io/crates/pam-bindings/0.4.0>.
Repository: <https://github.com/lvkv/pam-rs>.
Source commit: `5eacead8270816857ebd38e15ff4f89744d6d32a`.
Crate checksum: `a3ce3dcb02544725c63eb27f7e3f256983d25f464aa3720241ce9fd530874eef`.
License: MIT. See LICENSE.

The copy includes the library sources, license, README, and Cargo manifest.
The manifest omits upstream example and integration targets that are not included.

The patch selects macOS result codes, flags, message styles, and item identifiers.
Linux definitions remain unchanged.
Exported hooks accept signed C flags. Rust hook methods retain PamFlag.
Argument checks and panic containment remain in place.

Source gate: Xcode DocumentationSearch did not return OpenPAM declarations.
The installed SDK headers supply the ABI definitions:
`MacOSX27.0.sdk/usr/include/security/pam_constants.h`, `pam_modules.h`, and `pam_appl.h`.
Toolchain: Xcode 27.0 (27A266a), macOS SDK 27.0, arm64-apple-darwin.

Upstream 0.4 seals the Item trait and updates hook dispatch. Those upstream changes are retained; the macOS ABI patch remains local to this fork.
