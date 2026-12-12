# Файлы

Запасная копия файлов для приложений и роутеров. Обновляется сама раз в час, вручную здесь ничего не правится.

## Приложения

- Android: [android-builds, последний выпуск](https://github.com/impVPN/android-builds/releases/latest). Почти всем телефонам подходит файл `impvpn-android-arm64-v8a.apk`. Если он не ставится, возьмите `armeabi-v7a`.
- Windows: [desktop-builds, последний выпуск](https://github.com/impVPN/desktop-builds/releases/latest).

Контрольные суммы лежат в `SHA256SUMS.txt` рядом с файлами выпуска.

## Профили маршрутизации для Happ, INCY и ResultV

Текущая версия списков: `202612111923`.

| Клиент | Российские сайты и банки напрямую, остальное через подключение | Почти всё через подключение |
|---|---|---|
| Happ | [DEFAULT](routing/202612111923/HAPP/DEFAULT.DEEPLINK) | [WHITELIST](routing/202612111923/HAPP/WHITELIST.DEEPLINK) |
| INCY | [DEFAULT](routing/202612111923/INCY/DEFAULT.DEEPLINK) | [WHITELIST](routing/202612111923/INCY/WHITELIST.DEEPLINK) |
| ResultV | [DEFAULT](routing/202612111923/RESULTV/DEFAULT.DEEPLINK) | [WHITELIST](routing/202612111923/RESULTV/WHITELIST.DEEPLINK) |

Как поставить: откройте файл, скопируйте строку целиком и вставьте её в адресную строку браузера на телефоне, где стоит клиент. Клиент откроется и предложит добавить профиль.

## Что ещё здесь лежит

- `routing/`: списки geoip и geosite, правила для sing-box, списки для podkop.
- `keenetic/`: каталог сервисов для настройки роутеров Keenetic.
- `entware/`: установщики Entware, те же, что на bin.entware.net.
- `entware-nju/`: те же установщики, только пакеты они берут с зеркала mirrors.nju.edu.cn (на случай сбоев bin.entware.net).
- `xkeen/`: архив [XKeen](https://github.com/jameszeroX/XKeen) закреплённой версии с лицензией автора.
- `cfg.bin`: служебный файл приложений.
