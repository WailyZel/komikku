<div align="center">

<img width="128" height="128" src="./.github/readme-images/app-icon.png" alt="Иконка Panelo"/>

# Panelo

**Читалка манги и комиксов с чистым дизайном и свежими главами без ручного обновления**

[![Скачать](https://img.shields.io/github/v/release/WailyZel/komikku?label=%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C&labelColor=151A2D&color=2F5BEA&style=for-the-badge)](https://github.com/WailyZel/komikku/releases/latest)
[![Сборка](https://img.shields.io/github/actions/workflow/status/WailyZel/komikku/build_apk.yml?label=%D0%A1%D0%B1%D0%BE%D1%80%D0%BA%D0%B0&labelColor=151A2D&style=for-the-badge)](https://github.com/WailyZel/komikku/actions/workflows/build_apk.yml)

*Android 8.0 или новее*

</div>

![Экраны Panelo: библиотека и страница тайтла в светлой и тёмной теме](./.github/readme-images/screens.png)

<p align="center"><sub>Библиотека и страница тайтла в светлой и тёмной теме (макет дизайна)</sub></p>

## Дизайн

- **Тема Panelo**: светлый фон, белые карточки и синий акцент. В тёмном режиме фон тёмно-синий, а акцент мягко-голубой.
- **Крупные скругления** у обложек, диалогов и шторок, жирные заголовки.
- **Плавающая нижняя панель** с подписями разделов.
- **Новая иконка**: три панели комикса на синем фоне. На Android 13+ есть одноцветный вариант под обои.
- Новая заставка при запуске и значок в уведомлениях.

Тема включается сама после обновления. Другие темы, в том числе «Чернила и сакура», можно выбрать в Настройках → Отображение.

## Функции

| | Что делает | Где настроить |
|---|---|---|
| 🔄 | **Проверка новых глав при запуске**, не чаще раза в час | Настройки → Библиотека |
| 📖 | **Тихое обновление глав** при открытии тайтла из библиотеки | Настройки → Библиотека |
| ⏱️ | **Частое автообновление**: интервалы «каждые 3 часа» и «каждые 6 часов» | Настройки → Библиотека → Автоматические обновления |
| ▶️ | **Карточка «Продолжить»** в библиотеке: последний тайтл, глава и прогресс | Библиотека → фильтр → Отображение |
| 🔢 | **Бейдж «+N»** у свёрнутых групп в ленте «Новое»: сколько непрочитанных глав внутри | — |
| 🧩 | **Расширения [Keiyoushi](https://keiyoushi.github.io/)** подключаются при первом запуске | Обзор → Расширения |

Остальное работает как в Komikku: источники через расширения, трекеры, категории, загрузки и резервные копии.

## Установка

1. Скачайте APK со страницы [релизов](https://github.com/WailyZel/komikku/releases/latest):
   - `Panelo-…-arm64-v8a.apk` подходит большинству современных телефонов и весит меньше;
   - `Panelo-…-universal.apk` подходит для любого устройства.
2. Откройте файл и разрешите установку из неизвестных источников.

Panelo ставится рядом с официальным Komikku как отдельное приложение и не трогает его данные. Чтобы перенести библиотеку, сделайте резервную копию в Komikku и восстановите её в Panelo. Новые версии ставятся поверх старых, данные сохраняются.

## Как собирается

Код основан на форке [komikku-app/komikku](https://github.com/komikku-app/komikku). Все изменения лежат патчем в папке [`custom/`](./custom), берётся самая новая `vN`. APK собирает GitHub Actions:

- **[Build APK](./.github/workflows/build_apk.yml)**: тестовая сборка при каждом новом патче.
- **[Release APK](./.github/workflows/release_apk.yml)**: выпуск релиза (Actions → Release APK → Run workflow).

## Благодарности

Основа приложения создана разработчиками [Komikku](https://github.com/komikku-app/komikku), [Mihon](https://github.com/mihonapp/mihon) и [TachiyomiSY](https://github.com/jobobby04/TachiyomiSY). Panelo официально с ними не связан, поэтому вопросы по нему не отправляйте в их трекеры.

### Отказ от ответственности

Приложение не размещает контент и не связано с источниками, доступными через расширения.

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
