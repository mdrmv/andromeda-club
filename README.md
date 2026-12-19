# Сайт компьютерного клуба Andromeda

Jekyll-сайт для GitHub Pages, три языка: русский (`/`), казахский (`/kk/`), английский (`/en/`).

## Что заполнить
Все заглушки в `[квадратных скобках]`:

| Файл | Что там |
|---|---|
| `_data/club.yml` | телефон, WhatsApp, Instagram, Telegram, ссылка на карту – общие для всех языков |
| `_data/ru.yml` | тексты на русском: цены, железо, игры, адрес, часы |
| `_data/kk.yml` | то же на казахском (перевод стоит показать носителю языка) |
| `_data/en.yml` | то же на английском |

## Фото и лента
Ничего прописывать не нужно – сайт сам подхватывает картинки из папок:

| Папка | Раздел | Порядок |
|---|---|---|
| `assets/img/feed/` | «Новости и акции» – горизонтальная лента постеров | новые сверху: называй файлы с датой, `2026-12-prices.jpg` |
| `assets/img/gallery/` | «Фото клуба» – сетка фотографий | по имени файла: `01.jpg`, `02.jpg`… |

Форматы: jpg, png, webp. Фото лучше уменьшать до ~1600 px по длинной стороне, чтобы сайт грузился быстро. Пока в галерее нет фото, показываются заглушки.

Вёрстка – `_layouts/default.html`, стили – `assets/css/andromeda.css`.

## Публикация
1. Репозиторий на GitHub, например `andromeda-club`.
2. Settings → Pages → Source: *Deploy from a branch*, ветка `main`, папка `/ (root)`.
3. Сайт: `https://<логин>.github.io/andromeda-club/`.

Если имя репозитория другое – поменяй `baseurl` в `_config.yml` на `"/<имя-репозитория>"`.

## Свой домен (andromeda-club.site)
1. У регистратора: CNAME-запись `www` → `<логин>.github.io`, для корня – A-записи GitHub Pages (см. документацию GitHub Pages).
2. Settings → Pages → Custom domain: `andromeda-club.site`, включить *Enforce HTTPS*.
3. В `_config.yml` поставить `baseurl: ""`.

## Локальный просмотр
```
bundle install
bundle exec jekyll serve
```
Открыть http://127.0.0.1:4000/andromeda-club/
