# combo desktop — releases

Этот репозиторий используется для распространения подписанных релизов
combo desktop. Исходный код приложения здесь намеренно не публикуется.

## Установка

Скачать последний `combo_<version>_x64-setup.exe` с
[Releases](https://github.com/nnenoix/update/releases/latest).

После установки combo сам будет проверять обновления.

## Что внутри

- `Releases/` — подписанные `.exe` (NSIS installer), `.msi` и
  `.sig`-подписи для проверки подлинности на стороне клиента.
- `latest.json` (asset последнего релиза) — manifest для tauri-updater'а
  с версией и URL артефактов.

## Проверка подписи

Каждый installer подписан minisign-ключом combo. Public key зашит в
сам `combo-desktop.exe`, поэтому updater автоматически отвергнет любую
подмену артефакта без валидной подписи.
