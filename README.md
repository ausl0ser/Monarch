# Monarch

Компактное собственное сетевое ядро прокси на **Rust** (альтернатива тяжёлым Go-библиотекам) с минимальным размером бинарников и 16 КБ выравниванием ELF-страниц для Android.

> **Исходный код временно закрыт.** В этом репозитории публикуются только собранные библиотеки (`.so`) в разделе Releases и контрольные суммы.

## Поддерживаемые протоколы (`v0.4.0`)
- **VLESS**: TCP/UDP, `xtls-rprx-vision`, транспорты `tcp`, `ws`, `httpupgrade`, `grpc`, `h2`, `xhttp`/`splithttp` (XMUX, батчинг `packet-up`, `downloadSettings`, fallback HTTP/1.1), TLS и **REALITY** (`X25519MLKEM768`).
- **Hysteria2**: QUIC (`quinn` + BBR), HTTP/3 auth, **Salamander** обфускация, TCP и фрагментированный UDP relay, поддержка `detour`.
- **WireGuard / AmneziaWG**: `Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s`, anti-replay, keepalive, AmneziaWG параметры, поддержка `detour` (включая `warp_over_proxy` в AAR).
- **MASQUE** (`CONNECT-IP` / RFC 9484): HTTP/3 с fallback на HTTP/2 поверх userspace TCP/IP стека `smoltcp`, поддержка `detour`.
- **TGWS** (`.so` сборка): кастомный пул relay-узлов, DoT/staggered UDP DNS и восстановление при залипании на старте.

## Библиотеки в релизе
- `monarch-core-v0.4.0-arm64-v8a.so` (~4.4 MiB)
- `monarch-core-v0.4.0-armeabi-v7a.so` (~2.8 MiB)
- `monarch-core-v0.4.0.aar` (~3.0 MiB, Android AAR `arm64-v8a` с TUN/`smoltcp`, FakeIP/DoH и gRPC)

Скачать: [**Releases**](https://github.com/ausl0ser/Monarch/releases/latest).

## Ссылки
- Сайт: [rel1ght.ru](https://rel1ght.ru)
- Связь: [@ausl0ser](https://t.me/ausl0ser)
