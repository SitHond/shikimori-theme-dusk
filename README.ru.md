<!-- SITHOND PROJECT README -->

<div align="center">

<sub>SITHOND / PROJECTS</sub>

<br>

<img src="assets/logo.svg" width="96" alt="Логотип shiki dusk">

# shiki dusk

**Тёмная тема для ShikiRIP и Shiki: фиолетовые сумерки и тёплый свет лампы под курсором.**

[![Release](https://img.shields.io/github/v/release/SitHond/shikimori-theme-dusk?style=flat-square&color=A39AF5&label=release)](https://github.com/SitHond/shikimori-theme-dusk/releases)
[![Stars](https://img.shields.io/github/stars/SitHond/shikimori-theme-dusk?style=flat-square&color=A39AF5)](https://github.com/SitHond/shikimori-theme-dusk/stargazers)
![Status](https://img.shields.io/badge/status-active-6FAE83?style=flat-square)

<br>

[![Website](https://img.shields.io/badge/Website-sithond.com-14151B?style=for-the-badge&logo=firefoxbrowser&logoColor=white)](https://sithond.com)
[![Discord](https://img.shields.io/badge/Join_Community-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/GdQ68QhWaB)
[![Download](https://img.shields.io/badge/Download-Releases-14151B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SitHond/shikimori-theme-dusk/releases/latest)

<br>

[Обзор](#обзор) ·
[Возможности](#возможности) ·
[Установка](#установка) ·
[Палитра](#палитра) ·
[Если что-то пошло не так](#если-что-то-пошло-не-так) ·
[Сообщество](#сообщество)

[English](README.md) · [Русский](README.ru.md)

</div>

---

## Обзор

Тёмная тема для [ShikiRIP](https://shiki.rip) и [Shiki](https://shikimori.io): фиолетовые сумерки, тёплый свет лампы под курсором и холодные голубые акценты. Работает на компьютере и на телефоне, ставится одним стилем в «Внешний вид сайта». Текущая версия — **v0.4.2**.

<table>
  <tr>
    <td valign="top"><img src="docs/img/anime.jpg" alt="Страница аниме на компьютере"></td>
    <td valign="top" width="300"><img src="docs/img/phone.jpg" width="290" alt="Страница аниме и главная на телефоне"></td>
  </tr>
</table>

| Главная | Каталог с фильтрами |
| --- | --- |
| ![Главная](docs/img/home.jpg) | ![Каталог](docs/img/catalog.jpg) |

![Профиль](docs/img/profile.jpg)

## Возможности

- **Сумеречный фон.** Мягкие пятна лунного, голубого и тёплого света, виньетка по краям. Можно поставить свои обои.
- **Тёплое наведение.** Ссылки, кнопки и теги под курсором загораются цветом лампы. На телефоне отклик появляется при нажатии.
- **Без светлых пятен.** Перекрашены меню, поиск, окна, подсказки, редактор, плеер, фильтры каталога, списки, профиль и главная, в том числе блоки, которые есть только на ShikiRIP.
- **Телефон.** Все цвета работают на любой ширине экрана, не только на широком.
- **Одна палитра.** Около двадцати цветов, остальные оттенки тема считает сама. Поменяйте `--accent`, и перекрасится всё фиолетовое.

## Установка

### Требования

- Аккаунт на [ShikiRIP](https://shiki.rip) или [Shiki](https://shikimori.io).

### Загрузка

1. Откройте профиль → «Настройки» → «Внешний вид сайта».
2. Откройте файл [site.css](https://github.com/SitHond/shikimori-theme-dusk/blob/v0.4.2/site.css), скопируйте его **целиком** (кнопка копирования справа над кодом) и вставьте в поле стиля вместо того, что там было.
3. Нажмите «Сохранить» и обновите страницу (Ctrl+Shift+R; на телефоне — обновление без кеша, если оно есть).

Главное в site.css — две строки подключения и блок «Палитра»:

```css
@import url("https://css-club.web.app/css/CodeMirror_dark.css");
@import url("https://raw.githubusercontent.com/SitHond/shikimori-theme-dusk/v0.4.2/css/part_01.css");
```

### Обновление

Когда выйдет новая версия, замените в строке `@import` номер `v0.4.2` на новый со страницы [Releases](https://github.com/SitHond/shikimori-theme-dusk/releases). Свою палитру, если вы её меняли, трогать не нужно.

### Сборка из исходников

```bash
git clone https://github.com/SitHond/shikimori-theme-dusk.git
cd shikimori-theme-dusk
python3 tools/build.py        # склеивает модули src/ в css/part_NN.css
python3 tools/quick_check.py  # проверяет результат на фильтре сайта
```

## Палитра

![Палитра темы](docs/img/palette.svg)

Цвета меняются в блоке «Палитра» в конце вашего стиля (он пришёл вместе с site.css). Каждый цвет — три числа R, G, B через запятую, например `128, 100, 210`. Подобрать цвет и узнать его числа можно в любом color picker.

Первые две строки блока (`@media` и `html:root`) не удаляйте: без них сайт применит цвета только на широких экранах, и телефон останется без них.

| Строка | Что меняет |
| --- | --- |
| `--accent` | главный фиолетовый: кнопки, подсветка строк, выделение |
| `--accent-2` | светлый фиолетовый: значки, ники, названия аниме и новостей |
| `--link` | ссылки |
| `--lilac` | заголовки |
| `--warm` / `--warm-2` | ссылки и кнопки под курсором — «свет лампы» |
| `--lamp` | тёплая полоска слева у заголовков блоков |
| `--cyan` | фокус полей, отметки, вторая шкала |
| `--bg` / `--page` | фон под страницей / колонка страницы |
| `--panel` / `--surface` | выпадающие списки и поиск / окна и подсказки |
| `--bg-image` | свои обои: `url("https://…/картинка.jpg");` или `none` |
| `--bg-dim` | затемнение обоев: `0` — яркие, `1` — совсем тёмные |
| `--text` / `--text-2` / `--text-3` | основной, второстепенный и приглушённый текст |

### Пример: морская ночь

Вставьте этот блок в самый конец стиля (или замените им значения в «Палитре»). Слева — тема как есть, справа — с этим примером.

```css
@media screen and (min-width: 1px) {
  html:root {
    --accent: 46, 150, 140;
    --accent-2: 96, 210, 190;
    --link: 120, 214, 200;
    --lilac: 200, 240, 232;
    --warm: 255, 196, 120;
    --lamp: 190, 130, 60;

    --bg: 6, 14, 16;
    --page: 9, 19, 22;
    --panel: 12, 24, 28;
    --panel-2: 15, 30, 35;
    --surface: 14, 27, 31;
    --field: 8, 18, 21;
    --deep: 6, 13, 15;
    --line-tint: 140, 220, 205;

    --text: 220, 238, 234;
    --text-2: 170, 196, 190;
    --text-3: 120, 146, 140;
  }
}
```

![Сравнение: тема по умолчанию и «морская ночь»](docs/img/compare.jpg)

### Свои обои

```css
@media screen and (min-width: 1px) {
  html:root {
    --bg-image: url("https://example.com/wallpaper.jpg");
    --bg-dim: .6;
  }
}
```

В ссылке на картинку не должно быть символа `@`, иначе сайт её вырежет. Если текст плохо читается, увеличьте `--bg-dim`.

### Свои постеры

Можно заменить постер персонажа, аниме или манги на карточках, в избранном, коллекциях и всплывающих подсказках. Дополнительный `@import` не нужен. Вставьте в самый конец стиля, по одному блоку на постер:

```css
@media screen and (min-width: 1px) {
  [href*="characters/184947-"] {
    --show-default: 0;
    --custom-image: url("https://example.com/poster.jpg");
  }
}
```

- Нажмите на карточку правой кнопкой, скопируйте адрес ссылки и возьмите из него путь с ID: `/characters/184947-frieren` → `characters/184947-`. Дефис в конце обязателен, иначе `characters/1` совпадёт и с `characters/11`, и с `characters/186`.
- С тайтлами так же (`animes/…-`, `mangas/…-`), но в ссылке карточки перед ID бывает буква, которой нет в адресе страницы: `animes/z121-`. Копируйте как есть.
- `--show-default: 0` прячет исходный постер, `--custom-image` задаёт новый. Нужны обе строки.
- Необязательно: `--custom-settings` (положение / размер, по умолчанию `center top / cover`), `--custom-image-ratio`, `--custom-images-radius`.
- Большой постер на самой странице персонажа или тайтла не заменяется.

## Если что-то пошло не так

**Тема не загрузилась или осталась старая.** Обновите страницу с очисткой кеша (Ctrl+Shift+R). Если сайт пишет «Не удалось импортировать», откройте [сброс кеша стилей](https://shiki.rip/tests/reset_styles_cache), вставьте туда ссылку из сообщения, сохраните стиль ещё раз и обновите страницу.

**На телефоне цвета не изменились, а на компьютере всё в порядке.** Проверьте, что вокруг ваших настроек остались строки `@media screen and (min-width: 1px)` и `html:root`, как в примерах.

**Где-то осталось светлое пятно.** Создайте [issue](https://github.com/SitHond/shikimori-theme-dusk/issues) со скриншотом и ссылкой на страницу — поправим в следующей версии.

## Документация

| Ресурс | Описание |
| :--- | :--- |
| [AGENTS.md](AGENTS.md) | Устройство модулей, сборка, выпуск релиза, правила фильтра сайта |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Архитектура темы и история версий |

## Технологии

![CSS](https://img.shields.io/badge/CSS-14151B?style=flat-square&logo=css&logoColor=A39AF5)
![Python](https://img.shields.io/badge/Python-14151B?style=flat-square&logo=python&logoColor=A39AF5)
![Playwright](https://img.shields.io/badge/Playwright-14151B?style=flat-square&logo=playwright&logoColor=A39AF5)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-14151B?style=flat-square&logo=githubactions&logoColor=A39AF5)

## Сообщество

<div align="center">

### SitHond Community

**All projects. One community.**

Единое сообщество всех проектов SitHond:
экспериментов, программ и игр.

Обсуждайте разработку, предлагайте идеи,
получайте помощь, делитесь отзывами и следите за релизами.

[![Join Discord](https://img.shields.io/badge/Join_the_Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/GdQ68QhWaB)

[Сайт](https://sithond.com) ·
[GitHub](https://github.com/SitHond) ·
[Discord](https://discord.gg/GdQ68QhWaB)

</div>

## Участие в разработке

Предложения, отчёты об ошибках и pull request'ы приветствуются.

- Сообщайте об ошибках через [GitHub Issues](https://github.com/SitHond/shikimori-theme-dusk/issues).
- Обсуждайте идеи в Discord-сообществе.
- Перед правками прочитайте [AGENTS.md](AGENTS.md): тема собирается из модулей `src/`, а сайт пропускает CSS через строгий фильтр.

## Благодарности

Устройство репозитория — модули, сборка частями и эмуляция фильтра сайта — повторяет тему [shiki glass](https://github.com/Hikisey/shikimori-theme) от [Hikisey](https://github.com/Hikisey).

Свои постеры используют переменные SHIKIMORI: Custom Posters от grin3671 (MIT). Спасибо Hikkanadze за сообщение о проблеме.

---

<div align="center">

<sub>PART OF THE SITHOND ECOSYSTEM</sub>

### sithond.

**Simple by design. Built with curiosity.**

[Сайт](https://sithond.com) ·
[GitHub](https://github.com/SitHond) ·
[Discord](https://discord.gg/GdQ68QhWaB)

<sub>Made with curiosity by SitHond.</sub>

</div>
