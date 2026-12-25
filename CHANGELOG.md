# Monarch Core v0.3.0

Релизные Android-библиотеки ядра (`16 КБ` ELF alignment для `.so` и `arm64-v8a` AAR).

## Изменения
### Shared-библиотеки (`.so`, `arm64-v8a` / `armeabi-v7a`)
- Добавлено разрешение DNS по **DoT** (порт 853) и staggered **UDP/53** с защитой от приватных/заблокированных адресов.
- Обновлён встроенный **TGWS**: кастомный пул `relays`, валидация `ws_route`, обработка залипания на старте (`FIRST_RESPONSE_TIMEOUT`) и исправление `replay_buf` при частичной записи / `Pending`.
- Обновлена валидация `udp`/`tls` DNS-серверов и проброс настроек TGWS в фабрике outbound.

### Android AAR (`monarch-core-v0.3.0.aar`, `arm64-v8a`)
- Полноценное ядро с TUN (`smoltcp`), `protect(fd)`, DNS Hijack + FakeIP + DoH, sniffing, маршрутизацией, группами (`selector`/`urltest`/`block`), телеметрией и встроенным gRPC-сервером (`hcore.Core`).
- Поддержка VLESS (`xtls-rprx-vision`, REALITY `X25519MLKEM768`, XHTTP/SplitHTTP, TLS-фрагментация), Hysteria2 (Salamander), WireGuard / AmneziaWG (включая генерацию WARP) и MASQUE (RFC 9484).

## Проверка целостности
- `monarch-core-v0.3.0-arm64-v8a.so` (`4473488` байт): `6fa1712d6d702ece9a1837611785fb4fe6d17aec37aae3088653b9a0a09f8965`
- `monarch-core-v0.3.0-armeabi-v7a.so` (`2813668` байт): `3031bf5bd906946c5c97ee693fa9f5cd6bce25bd185a69c629b3abb78978de26`
- `monarch-core-v0.3.0.aar` (`3012240` байт): `064e0f1d96881f8db67c0da7e9dc25231e081c0fbe7e34d8cd1cb41a6a67f7b0`

---

# Monarch Core v0.2.0

Релизные Android shared-библиотеки ядра (16 КБ ELF alignment).

## Изменения
- Управление клиентами `mixed` (SOCKS5 + HTTP/CONNECT) через `JoinSet` и корректная изоляция поколений сессий MASQUE/WireGuard/Hysteria2.
- Строгий лимит TCP-буферов `smoltcp` (48 МиБ на процесс) и ограничение очередей пакетов.
- Дедупликация одновременных проверок и DNS-запросов (`singleflight`, лимит 16 активных проверок).
- Исправления XHTTP / REALITY (ML-KEM, `h2` ALPN fallback) и стабильный Unified Delay ping.

## Проверка целостности
- `monarch-core-v0.2.0-arm64-v8a.so` (`4416552` байт): `8466f8dfd2d2b709d62b1e41d8ce9f6a5c6186e7a7a4ca1dbbbac4ae5ec39705`
- `monarch-core-v0.2.0-armeabi-v7a.so` (`2774140` байт): `1e0d922e8f801c67a7956b7ace53e92f65616dafce8173665af377d32b818067`
