# Monarch Core v0.4.0

Релизные Android-библиотеки ядра (`16 КБ` ELF alignment для `.so` и `arm64-v8a` AAR).

## Изменения
### XHTTP (общие для `.so` и `.aar`)
- Добавлен пул переиспользования HTTP/2-соединений (**XMUX**) с keep-alive PING, контролем `maxConnections` при холодном старте, отслеживанием поколения при сбросе, вытеснением простаивающих соединений и одной повторной попыткой на переиспользованном соединении.
- Переработан `packet-up`: буферизация и объединение мелких записей, учёт `scMinPostsIntervalMs`, честное ожидание завершения отправок при `flush`/`shutdown` и проброс ошибок uplink/GET и HTTP-статусов `!= 200` в поток.
- Добавлена поддержка раздельной загрузки **`downloadSettings`**, fallback `packet-up`/`stream-up` поверх HTTP/1.1 (`Content-Length` keep-alive) и строгий разбор `Transfer-Encoding`/`Content-Length`/trailers с проверкой CRLF/NUL.
- В AAR добавлены недостающие маркеры обфускации (`{key}-Length`, `{key}-Upstream: 1`, `{key}_upstream=1`) для совместимости с Xray/sing-box.
- В `.so` исправлена обработка `tls.reality` без `tls.enabled` и отключён `flow`/Vision на не-TCP транспортах (включая XHTTP).
- Унифицированы окна HTTP/2 (512 КиБ / 1 МиБ) и устранены возможные зависания записи при `poll_capacity == 0`.

### Каскадные ноды (`detour`)
- Добавлена поддержка `detour` для **WireGuard / AmneziaWG** и **Hysteria2** (включая Salamander) поверх UDP-туннеля.
- В **MASQUE** улучшен выбор H3/H2 при работе через `detour` и исправлен fallback H3 → H2 в `.so`.
- Нижний предел MTU в `IpStack` снижен до `576`, а для вложенных туннелей MTU автоматически ограничивается `1200`.
- Разделены сброс одного узла и сброс всей цепочки (`reset()` / `reset_chain()`), чтобы переключение узла не обрывало общий хоп.
- В AAR: добавлен рабочий режим `warp_over_proxy`, `awg` исключён из автоматической обёртки `proxy_over_warp`, TLS-фрагментация применяется только на внешнем хопе, DNS внутри `IpStack` переведён на параллельный запрос (общий таймаут 2.5 с), добавлена защита от циклов через `selector`/`urltest` и увеличен таймаут `urltest` для каскадов (6 с).
- В парсерах добавлено чтение `dialerProxy` для `vless`, `hysteria2`, `wireguard`/`awg`, сохранение `xmux`/`downloadSettings` и корректное переписывание ссылок `detour` при дедупликации тегов (в AAR также перенос `obfs`, `up_mbps`/`down_mbps` и `alpn` для Xray `hysteria2`).

## Проверка целостности
- `monarch-core-v0.4.0-arm64-v8a.so` (`4657256` байт): `f6fc4a69f5b1099dcd4cd51cf7919ca49890c6e2874b67022292305ab8eb125a`
- `monarch-core-v0.4.0-armeabi-v7a.so` (`2936892` байт): `f92f3eb6df82ffd45f96c2df0f3c733eff6d9a1177a6f0082304d051f3d10f0e`
- `monarch-core-v0.4.0.aar` (`3153702` байт): `bb920f4ff2a027d8e127fa41de756db55e925c9833accf448e5f8f00b0031d0f`

---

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
