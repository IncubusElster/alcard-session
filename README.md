# Alcard graphical session

[Русский](README.ru.md)

This repository owns the Alcard Shell login session for Cardputer. Its Alpine package is `alcard-desktop-shell`. It starts labwc and the user-session services, publishes the Wayland environment to D-Bus and supplies the Alcard XDG FileChooser backend. The backend opens a keyboard-operated picker in Foot. The Shell, locker, polkit agent and shared libraries have their own repositories.

Clone with `git clone --recurse-submodules`. The sole Rust application uses the pinned `vendor/alcairn-libs` submodule for translations. On Alpine with Rust, Cargo and the locked dependencies available, run the following from the checkout.

```sh
cargo test --locked --manifest-path rust/Cargo.toml
cargo build --release --locked --manifest-path rust/Cargo.toml
python3 tools/test-session-client.py --shell /bin/ash
python3 tools/test-audio-session.py --shell /bin/ash
```

The two supervisor tests use disposable child processes and require util-linux setpriv and flock. Build the signed APK with the separate alcairn-aports recipe. It consumes Git archives for this repository and the shared libraries. The package also supplies the Cardputer labwc profile and VC4 HDMI audio configuration.

Original Alcard sources are licensed under GPL-3.0-or-later. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
