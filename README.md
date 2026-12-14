<div align="center">

<img width=160px height=160px src="./.github/readme-images/app-icon.png"/>

# Komikku Custom

**Неофициальная сборка [Komikku](https://github.com/komikku-app/komikku) с дополнительными функциями**

[![Последний релиз](https://img.shields.io/github/v/release/WailyZel/komikku?label=%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C&labelColor=27303D&color=0877d2&style=for-the-badge)](https://github.com/WailyZel/komikku/releases/latest)
[![Сборка](https://img.shields.io/github/actions/workflow/status/WailyZel/komikku/release_apk.yml?label=Release&labelColor=27303D&style=for-the-badge)](https://github.com/WailyZel/komikku/actions/workflows/release_apk.yml)

*Требуется Android 8.0 или новее.*

</div>

Komikku — бесплатная читалка манги с открытым исходным кодом на основе Mihon/Tachiyomi и TachiyomiSY. Эта сборка добавляет к ней функции для тех, кто хочет видеть новые главы сразу, без ручного обновления.

![Скриншоты приложения](./.github/readme-images/screens.png)

## Что добавлено

| Функция | Где настроить |
|---|---|
| 🔄 **Проверка новых глав при запуске** приложения (не чаще раза в час) | Настройки → Библиотека |
| 📖 **Тихое обновление глав** при открытии манги из библиотеки (не чаще раза в 15 минут на одну мангу) | Настройки → Библиотека |
| ⏱️ **Частое автообновление**: новые интервалы «каждые 3 часа» и «каждые 6 часов» | Настройки → Библиотека → Автоматические обновления |
| ▶️ **Кнопка «Продолжить чтение»** в библиотеке: название последней манги и номер главы, открывает следующую главу | Библиотека → значок фильтра → Отображение |
| 🔢 **Бейдж «+N»** у свёрнутых групп в ленте «Новое»: сколько непрочитанных глав внутри | — |
| 🧩 **Расширения [Keiyoushi](https://keiyoushi.github.io/) из коробки**: репозиторий подключается при первом запуске | Обзор → Расширения |

Всё остальное — как в оригинальном Komikku: источники через расширения, трекеры, категории, загрузки, бэкапы и т. д.

## Установка

1. Скачайте APK со страницы [релизов](https://github.com/WailyZel/komikku/releases/latest):
   - `arm64-v8a` — для большинства современных телефонов (меньше размер);
   - `universal` — подходит для любого устройства.
2. Установите, разрешив установку из неизвестных источников.

Сборка ставится **рядом** с официальным Komikku как отдельное приложение и не трогает его данные. Чтобы перенести библиотеку, сделайте бэкап в официальном приложении и восстановите его здесь. Новые версии устанавливаются поверх предыдущих.

## Как это устроено

Исходный код — форк [komikku-app/komikku](https://github.com/komikku-app/komikku). Изменения хранятся патчем в папке [`custom/`](./custom) (самая новая `vN`) и накладываются при сборке. APK собирает GitHub Actions:

- **[Build APK](./.github/workflows/build_apk.yml)** — тестовая сборка при каждом изменении патча;
- **[Release APK](./.github/workflows/release_apk.yml)** — публикация релиза (Actions → Release APK → Run workflow).

## Благодарности

Все основные возможности приложения — заслуга разработчиков [Komikku](https://github.com/komikku-app/komikku), [Mihon](https://github.com/mihonapp/mihon) и [TachiyomiSY](https://github.com/jobobby04/TachiyomiSY). Эта сборка не связана с ними официально — с вопросами по ней не обращайтесь в их трекеры.

### Отказ от ответственности

Разработчики приложения не связаны с поставщиками контента, доступного через расширения, и приложение само не размещает никакого контента.

## Лицензия

    Copyright 2015 Javier Tomás

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
