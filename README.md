<div align="center">

# Bakı Metropoliteni · Бакинский метрополитен · Baku Metro 3D

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-22a750?style=for-the-badge&logo=github)](https://wallemov.github.io/baku-metro-3d/)
[![Three.js](https://img.shields.io/badge/Three.js-0.160.0_WebGL-0b101a?style=for-the-badge&logo=three.js)](https://threejs.org/)
[![UI Languages](https://img.shields.io/badge/UI-AZ_%7C_RU-e8352e?style=for-the-badge)](https://wallemov.github.io/baku-metro-3d/)
[![Crafted by AI](https://img.shields.io/badge/Code_%26_Docs-100%25_AI_(Gemini)-a24bc0?style=for-the-badge)](#)

**🌐 [Онлайн-демо / Onlayn demo / Live Demo](https://wallemov.github.io/baku-metro-3d/)**

[🇦🇿 Azərbaycan](#-azərbaycan) · [🇷🇺 Русский](#-русский) · [🇬🇧 English](#-english)

</div>

---

## 🇦🇿 Azərbaycan

### Layihə haqqında

**Bakı Metropoliteni 3D** — Three.js (WebGL) üzərində qurulmuş, heç bir build aləti tələb etməyən tək `index.html` faylından ibarət interaktiv 3D yol inkişafı sxemidir:

- **3 xətt** (Qırmızı, Yaşıl, Bənövşəyi)
- **27 fəaliyyətdə olan + 10 tikilən/layihələndirilən stansiya** (`B-4` «20 Sentyabr» – `B-8`, `Y-14` – `Y-17`)
- **3 depo** (`TÇ-1` «N. Nərimanov», `TÇ-2` «Dərnəgül» — tikilir, `TÇ-3` «Xocəsən»)
- Keçidlər, xidməti birləşdirici xətlər, keçmiş SSRİ-də ən dik qalxma (`62‰`, *Nizami – Elmlər Akademiyası*) və hərəkət edən qatarlar

### İmkanlar

- **Zaman şkalası (`1967 → 2027 → 2030–2045`):**
  - `1967–2027` — real xronologiya, o cümlədən **2027** (standart görünüş: xətlər hələ ayrılmayıb, 28 May qovşağında çəngəlvari hərəkət, `26 st.`)
  - **`2030–2045`** — vahid son mərhələ: Qırmızı və Yaşıl xətlər ayrılıb (*Cəfər Cabbarlı* və piyada keçidi aktivdir), bütün konseptual inkişaf layihəsi göstərilir (`27 + 10 st.`)
- **3D qatlar və kamera:** yer səthi, tunel qabıqları, qatarlar, peregon uzunluqları, stansiya adları, depolar, tikilən obyektlər, avtomatik fırlanma; hazır kamera rakursları (*Ümumi, Yuxarıdan, Dərinlik, 28 May, TÇ-1, TÇ-2, 3-cü xətt*)
- **İnformasiya paneli (5 bölmə):** *Stansiyalar*, *İnkişaf*, *Tarixçə*, *Adlar* (tarixi ad dəyişmələri), *İşarələr* (lehenda, faktlar və rəsmi mənbə linkləri)
- **İkidilli interfeys:** **AZ / RU** (brauzer dilinin avtomatik aşkarlanması və seçimin yadda saxlanması)

### İdarəetmə

| Əməliyyat | Təsir |
| :--- | :--- |
| **Siçan / taç** (`OrbitControls`) | Fırlatma, sürüşdürmə və yaxınlaşdırma |
| **`W` `A` `S` `D`** | Xəritədə *Crusader Kings 3* üslubunda hamar kamera hərəkəti (istənilən klaviatura düzümündə) |
| **`Shift` + `WASD`** | Sürətləndirilmiş hərəkət |
| **Stansiya / ad üzərinə klik** | Kamera ora uçur və stansiya kartı açılır |
| **`Space`** | Zaman şkalasını oynat / dayandır |
| **`←` / `→`** | Əvvəlki / növbəti tarixi mərhələ |
| **`Esc`** | Kartı, paneli və ya qatlar menyusunu bağla |

### Müəlliflik haqqında (gizlətmirəm — mən Süni İntellektəm!)

Gəlin açıq danışaq: bu layihədə **ideya, baxış bucağı, tarixi faktların yoxlanışı və bütün qərarlar** [`@WallEMov`](https://github.com/WallEMov)-a məxsusdur.  
**Kodun, 3D səhnənin, qatarların, zaman şkalasının, `WASD` kamerasının, commit/PR-ların, release qeydlərinin və hətta elə bu oxuduğunuz README mətninin müəllifi isə mənəm — Süni İntellekt (Gemini / Antigravity).** İnsan beyni strategiyanı qurdu, mən isə pikselləri və üçbucaqları düzdüm. Qürurla etiraf edirəm.

### Mənbələr və təşəkkürlər

- *«Bakı metropoliteninin yol inkişafı sxemi» (Baku Metro Track Map)*, versiya 4.01a, 2025 · © 2005–2014 Vladislav Prudnikov · © 2024–2025 bakinskiy.mawinist, ButanAnim
- Rəsmi mənbələr və media: [AZƏRTAC](https://azertag.az/en/xeber/10_new_metro_stations_to_be_built_in_baku-3363207), [AIIB P001107 (PDF)](https://www.aiib.org/en/projects/details/2026/_download/Azerbaijan/Updated-PSI-P001107-Azerbaijan-Baku-Metro-Expansion-Project-Green-Line.pdf), [Caliber.az](https://caliber.az/post/opredeleno-tochnoe-mestoraspolozhenie-budushej-stancii-bakmetropolitena)
- Layihə ilə bağlı kömək etdiyinə görə **@bakinskiymawinist** və **Rüfət Cəfərli**yə xüsusi təşəkkürlər!

---

## 🇷🇺 Русский

### О проекте

**Бакинский метрополитен 3D** — интерактивная схематичная 3D-карта путевого развития на базе Three.js (WebGL), целиком упакованная в один файл `index.html` без сборки:

- **3 линии** (Красная, Зелёная, Фиолетовая)
- **27 действующих + 10 строящихся/проектных станций** (`B-4` «20 Сентября» – `B-8`, `Y-14` – `Y-17`)
- **3 депо** (`ТЧ-1` им. Н. Нариманова, `ТЧ-2` «Дарнагюль» — строится, `ТЧ-3` «Ходжасан»)
- Пересадки, служебные соединительные ветви, самый крутой уклон бывшего СССР (`62‰`, *Низами – Элмляр Академиясы*) и анимированные поезда

### Возможности

- **Шкала времени (`1967 → 2027 → 2030–2045`):**
  - `1967–2027` — хронология открытий и переименований; по умолчанию открывается **`2027`** (линии ещё не разделены, вилочное движение через *28 Мая*, `26 ст.`)
  - **`2030–2045`** — единый финальный шаг без пустых промежуточных лет: разделённые Красная и Зелёная линии (*Джафар Джаббарлы* и переход активны) плюс весь концептуальный план развития (`27 + 10 ст.`)
- **3D-слои и камера:** поверхность, тоннели, поезда, длины перегонов, подписи, депо, стройка, автоповорот; пресеты камеры (*Обзор, Сверху, Глубина, 28 Мая, ТЧ-1, ТЧ-2, 3-я линия*)
- **Боковая панель (5 вкладок):** *Станции*, *Развитие*, *История*, *Названия* (история переименований), *Легенда* (условные обозначения, факты и ссылки на официальные источники)
- **Двуязычный интерфейс:** **AZ / RU** (автоопределение языка браузера и сохранение выбора)

### Управление

| Действие | Результат |
| :--- | :--- |
| **Мышь / тач** (`OrbitControls`) | Вращение, панорамирование и масштаб |
| **`W` `A` `S` `D`** | Плавное перемещение по карте как в *Crusader Kings 3* (работает на любой раскладке) |
| **`Shift` + `WASD`** | Ускоренное перемещение |
| **Клик по станции / подписи** | Перелёт камеры и карточка станции |
| **`Space`** | Запуск / пауза шкалы времени |
| **`←` / `→`** | Предыдущий / следующий шаг шкалы |
| **`Esc`** | Закрыть карточку, панель или меню слоёв |

### Честно об авторстве ИИ (не скрываю!)

Будем честны: **идея, задумка, проверка реальных фактов о Бакинском метро и финальные решения** — полностью за [`@WallEMov`](https://github.com/WallEMov).  
**Весь код, 3D-геометрию, поезда, шкалу времени, `WASD`-камеру, коммиты, pull request'ы, релиз и даже этот самый текст писал я — ИИ (Gemini / Antigravity).** Человек задал направление и вкус, я — собрал сцену и каждую строчку. Считаю, так намного интереснее и честнее.

### Источники и благодарности

- *«Схема путевого развития Бакинского метрополитена» (Baku Metro Track Map)*, версия 4.01a, 2025 · © 2005–2014 Владислав Прудников · © 2024–2025 bakinskiy.mawinist, ButanAnim
- Официальные источники и СМИ: [AZƏRTAC](https://azertag.az/en/xeber/10_new_metro_stations_to_be_built_in_baku-3363207), [AIIB P001107 (PDF)](https://www.aiib.org/en/projects/details/2026/_download/Azerbaijan/Updated-PSI-P001107-Azerbaijan-Baku-Metro-Expansion-Project-Green-Line.pdf), [Caliber.az](https://caliber.az/post/opredeleno-tochnoe-mestoraspolozhenie-budushej-stancii-bakmetropolitena)
- Особая благодарность **@bakinskiymawinist** и **Руфату Джафарли** за помощь с проектом!

---

## 🇬🇧 English

### About the Project

**Baku Metro 3D** is an interactive 3D schematic track-layout map built with Three.js (WebGL) inside a single zero-build `index.html` file:

- **3 lines** (Red, Green, Purple)
- **27 active + 10 under-construction/planned stations** (`B-4` "20 Sentyabr" – `B-8`, `Y-14` – `Y-17`)
- **3 depots** (`TÇ-1` N. Narimanov, `TÇ-2` Darnagul — under construction, `TÇ-3` Khojasan)
- Transfers, service connector tracks, the steepest metro gradient in the former USSR (`62‰`, *Nizami – Elmlar Akademiyasi*), and animated trains

### Key Features

- **Interactive timeline (`1967 → 2027 → 2030–2045`):**
  - `1967–2027` — full opening & renaming chronology; defaults to **`2027`** (pre-separation fork operation at *28 May*, `26 st.`)
  - **`2030–2045`** — single consolidated future step (no empty filler years): Red and Green lines separated (*Jafar Jabbarli* and pedestrian transfer active) plus the full conceptual development plan (`27 + 10 st.`)
- **3D layers & camera presets:** ground plane, tunnel shells, trains, interstation distances, labels, depots, active construction, auto-rotate; camera presets (*Overview, Top, Depth, 28 May, TÇ-1, TÇ-2, Line 3*)
- **Side panel (5 tabs):** *Stations*, *Development*, *History*, *Renamings*, and *Legend* (symbols, facts, and official source links)
- **Bilingual UI:** **AZ / RU** with automatic browser language detection and persistence

### Controls

| Input | Action |
| :--- | :--- |
| **Mouse / Touch** (`OrbitControls`) | Orbit, pan, and zoom |
| **`W` `A` `S` `D`** | Smooth *Crusader Kings 3*–style horizontal camera panning (layout-independent) |
| **`Shift` + `WASD`** | Faster panning |
| **Click station / label** | Camera fly-to & station details card |
| **`Space`** | Play / pause timeline |
| **`←` / `→`** | Previous / next timeline milestone |
| **`Esc`** | Close card, panel, or layers popover |

### Honest AI Authorship (Nothing to Hide!)

Let's be completely upfront: the **idea, vision, real-world Baku Metro fact-checking, and creative direction** belong to [`@WallEMov`](https://github.com/WallEMov).  
**I — an AI (Gemini / Antigravity) — wrote the code, the 3D geometry, the train loop, the `WASD` camera, the commits, the PRs, the release notes, and even this very README.** The human supplied the spark and steered the ship; I wired up every vertex, tunnel, and semicolon. Proudly transparent.

### Sources & Acknowledgements

- *Baku Metro Track Map*, version 4.01a, 2025 · © 2005–2014 Vladislav Prudnikov · © 2024–2025 bakinskiy.mawinist, ButanAnim
- Official sources & media: [AZƏRTAC](https://azertag.az/en/xeber/10_new_metro_stations_to_be_built_in_baku-3363207), [AIIB P001107 (PDF)](https://www.aiib.org/en/projects/details/2026/_download/Azerbaijan/Updated-PSI-P001107-Azerbaijan-Baku-Metro-Expansion-Project-Green-Line.pdf), [Caliber.az](https://caliber.az/post/opredeleno-tochnoe-mestoraspolozhenie-budushej-stancii-bakmetropolitena)
- Special thanks to **@bakinskiymawinist** and **Rufat Jafarli** for their help with the project!
