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
