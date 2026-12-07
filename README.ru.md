# Графический сеанс Alcard

[English](README.md)

Этот репозиторий отвечает за графический сеанс Alcard Shell для Cardputer. Имя пакета Alpine — `alcard-desktop-shell`. Он запускает labwc и службы пользователя, передаёт окружение Wayland в D-Bus и устанавливает обработчик Alcard для XDG FileChooser. Обработчик открывает диалог в Foot с управлением с клавиатуры. Shell, locker, агент polkit и общие библиотеки имеют собственные репозитории.

Клонируйте с `git clone --recurse-submodules`. Программа на Rust использует переводы из закреплённого подмодуля `vendor/alcairn-libs`. В Alpine с Rust, Cargo и доступными зависимостями из lockfile выполните из корня репозитория следующие команды.

```sh
cargo test --locked --manifest-path rust/Cargo.toml
cargo build --release --locked --manifest-path rust/Cargo.toml
python3 tools/test-session-client.py --shell /bin/ash
python3 tools/test-audio-session.py --shell /bin/ash
```

Две проверки управления сеансом запускают временные дочерние процессы. Для них нужны setpriv из util-linux и flock. Подписанный APK собирается отдельным рецептом alcairn-aports из Git-архивов этого проекта и общих библиотек. В пакет также входят профиль labwc для Cardputer и конфигурация звука VC4 HDMI.

Оригинальные исходники Alcard распространяются под GPL-3.0-or-later. См. [LICENSE](LICENSE) и [NOTICE](NOTICE).
