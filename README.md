# Beat Banger — Nintendo Switch (homebrew)

![Platform](https://img.shields.io/badge/platform-Nintendo%20Switch-e60012)
![Engine](https://img.shields.io/badge/engine-Godot%204.7.2-478cbf)
![Mode](https://img.shields.io/badge/mode-Atmosph%C3%A8re%20(title)-blueviolet)
![License](https://img.shields.io/badge/license-MIT-green)

Неофициальный homebrew-порт **Beat Banger** на Nintendo Switch (`.nro`).
Движок — Godot 4.7.2 (OpenGL / GL Compatibility), собранный из форка
[`calosguilherme/godot-switch-nro`](https://github.com/calosguilherme/godot-switch-nro).

> [!IMPORTANT]
> **В репозитории только часть.** Здесь только документация и вспомогательные скрипты.
> Beat Banger и её ресурсы принадлежат **bun fun**.
> Папка `data/` **не распространяется, её надо достать из официальной версии игры**.
> Для запуска на консоли **ничего собирать не нужно** — достаточно скачать готовый релиз (`beat-banger.nro` + `beat-banger.pck`) и скопировать `data/` из вашей легальной копии игры. Проект не связан с bun fun.

---

## Что это

Порт запускается на **Mariko** (Switch V2 / Lite / OLED; на Switch V1 / Erista не тестировался) под **Atmosphère**
в титульном режиме и доводит игру до играбельного состояния:

- **сохранения** — надёжная запись на FAT/exFAT + резервные копии `game.sav.bak1..3`;
- **моды** — браузер модов bbmods, скачивание и установка прямо на консоли;
- **онлайн** — список модов, обложки, скачивание и новости по HTTPS;
- **видео** — Theora (`.ogv`) включена; `.webm` из модов конвертируется на ПК;
- **экранная клавиатура** — нативная клавиатура Switch (`Swkbd`) для ввода текста и поиска модов;
- **HOME/сон** — игра ставится на паузу при потере фокуса.



## Требования

**Консоль**
- Mariko: Switch V2, Lite или OLED (Erista не тестировался);
- Atmosphère + hbmenu;
- microSD **FAT32** (рекомендуется для Switch; все файлы порта меньше 4 ГБ, exFAT тоже поддерживается);
- ~1.3 ГБ свободного места (`data/` + `.pck` + `.nro`).

## Быстрый старт

1. Скачайте официальную версию **Beat Banger** (из неё понадобится папка `data/`).
2. Скопируйте папку `data/` на карту памяти по пути `SD:\switch\beat-banger\data\`.
3. Поместите `beat-banger.nro` и `beat-banger.pck` в `SD:\switch\beat-banger\`.

## Сохранения, моды, онлайн

- **Сохранения:** `dados/game.sav` + `game.sav.bak1..3`. Запись напрямую,
  бэкапы копированием, восстановление при повреждении.
- **Моды:** `dados/mods`. Видео модов `.webm` конвертируется в `.ogv`:
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\scripts\converter-videos-mods.ps1 `
      -Pasta "E:\switch\beat-banger\dados\mods"
  ```
- **Онлайн:** HTTPS работает через CA-бандл внутри PCK
  (`network/tls/certificate_bundle_override`). Нужны интернет и **верные часы**
  на консоли.

## Производительность (видео и меню)

Theora декодируется на CPU в главном потоке, поэтому 1080p60 видео «съедало»
кадры и меню дёргалось. Перед экспортом PCK прогоните видео через:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\otimizar-videos-switch.ps1
```

Скрипт делает `assets/video` и `data` 720p / максимум 30 fps (оригиналы
бэкапятся в `backups\videos-1080p\`, уже подходящие файлы пропускаются).

В порте также: разрешение на Switch всегда 1280×720, vsync включён,
`Engine.max_fps = 60`, убран `filter_linear_mipmap` из шейдера хроматической
аберрации, attract-ролики грузятся по одному (`load()` вместо четырёх
`preload`). Подробный разбор и цифры — [`docs/PORTING-NOTES.md`](docs/PORTING-NOTES.md), раздел 19.

## Диагностика

Рядом с `.nro`:
- `beat-banger.log` — обычный лог;
- `dados/depuracao.log` — пошаговая трассировка (пульс раз в 2 с включается
  только если в `dados/` есть файл `pulso`);
- `dados/mesa_cache/` — кэш шейдеров (можно удалять).

Вылеты: `sdmc:/atmosphere/crash_reports/`.
Как читать логи и A/B-флаги — [`docs/TESTING.md`](docs/TESTING.md).

## Ограничения

- разрешение фиксировано 1280×720 (система растягивает в доке);
- Steam, Discord, Workshop, облако — заглушки;
- игрушки / Intiface (WebSocket) не работают — движок без WebSocket;
- `OS.shell_open` не работает (кнопки «открыть папку/сайт» молчат);

## Благодарности

- [Godot Engine](https://godotengine.org/) — MIT;
- [`calosguilherme/godot-switch-nro`](https://github.com/calosguilherme/godot-switch-nro) — база порта;
- [devkitPro](https://devkitpro.org/) (devkitA64, libnx, switch-mesa);
- **Antigravity** — помощь с разработкой и обновлением порта;
- **bun fun** — за саму игру Beat Banger.

## Лицензия

Код репозитория (скрипты и документация) — [MIT](LICENSE).

---

# English (short)

An unofficial **Beat Banger** homebrew port for Nintendo Switch, built with
Godot 4.7.2 (OpenGL) from
[`calosguilherme/godot-switch-nro`](https://github.com/calosguilherme/godot-switch-nro).

> [!WARNING]
> **No game content is included.** Beat Banger and its assets are © bun fun.
> This repository contains only original tooling and documentation. You must
> own a legal copy of the game. Not affiliated with or endorsed by bun fun.

**Features:** working saves (`game.sav` + `.bak1..3`), mod browser/downloads,
HTTPS online features, Theora video, HOME/sleep pause.

**Requirements:** Mariko console (V2/Lite/OLED; V1/Erista untested), Atmosphère, hbmenu, FAT32 (recommended) or exFAT SD.
No building is required to play — download the ready release and copy `data/` from your legal copy of Beat Banger. (Optional: `ffmpeg` to convert `.webm` mod videos.)

**Docs:** [install](docs/INSTALL.md) · [updating](docs/UPDATING.md) ·
[testing](docs/TESTING.md) · [build](docs/BUILD.md) ·
[porting notes](docs/PORTING-NOTES.md).

**Disclaimer:** for personal use only. Do not distribute the game or `data/`
from the official release. Beat Banger is © bun fun. Repository code is MIT.

> [!NOTE]
> Проект [`Bizzerowasnotavailable/beatbanger-nx`](https://github.com/Bizzerowasnotavailable/beatbanger-nx)
> к этому репозиторию никак не относится: наш порт работает на движке **Godot 4.7.2**,
> а указанный проект написан с нуля на C/Rust.
