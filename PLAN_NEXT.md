# RORUN — plan

Status 2026-10-20: items 1-3 DONE (v11, deployed). Items 4a-4e DONE (v12, `rorun-shell-v12`, needs updated firestore.rules for line notes).
Gauge thresholds (2/5 mm) are in `GAUGE` in index.html; Islam will confirm with colleagues.

## 1. Photos: technology tag for Pre-run / Post-run
- Launcher and Receiver stay as they are (no tag).
- Every Pre-run / Post-run photo gets a technology tag (e.g. "GP", "RoGeo MD").
- When adding a Pre-run / Post-run photo, ask which technology; the list comes from the runs of that line.
- Gallery: subgroups such as "Pre-run · GP (3)" and "Pre-run · RoGeo MD (3)".
- Old photos without a tag go to a "No technology" group; tapping a photo lets him assign a technology.
- Email file names include the technology: `00ABCDEF_prerun_GP_1.jpg`; PDF report groups photos the same way.
- "Yes without photo" warning also checks the technology of the run.
- By technology only, NOT by run number (may be added later).

## 2. Photos: select mode (iPhone-gallery style)
- "Select" button in the line view; tick photos; bottom bar with "Email (N)" and "PDF (N)".
- Email and PDF are built from the selected photos only.
- Works together with item 1.

## 3. CLP/GP: gauge plate vs ILI Min ID
- New field in the Project block of the CLP/GP form: "ILI Min ID" (mm) = passable diameter of the ILI tool (example: 115 mm).
- Rename the existing "Min ID" (key `minid`) to "Post-run ID" (mm). Label only, no data migration.
  Excel header "Min ID (mm)" -> "Post-run ID (mm)".
- New calculated field in Summary: "Margin to ILI Min ID" = Post-run ID - ILI Min ID.
- Colours (thresholds in one place in the code, easy to change):
  - margin <= 2 mm: RED. If margin < 0 the text is "Below ILI Min ID - tool will not pass"; otherwise "Close to ILI limit".
  - margin > 2 and <= 5 mm: ORANGE ("Attention").
  - margin > 5 mm: GREEN.
- Same status on the run card in the list, in the Share text, in the PDF report, and as an Excel column.
- Runs without ILI Min ID: no calculation, no highlight.
- Example from Islam: ILI Min ID 115, plate 116 or 117 after the run -> red.

## 4. Further ideas approved by Islam (2026-10-19), after items 1-3
4a. Line readiness status: one card per line, chain "CLP/GP -> gauge plate -> ILI", overall colour
    (green = ILI can go, orange = check, red = tool probably will not pass). Uses the margin from item 3.
4b. "Needs attention" block on the Home screen: counters for incomplete runs, "Yes without photo",
    red gauge plates; tap opens the filtered list.
4c. Duplicate guard: warn when saving a run with the same Line ID + technology + run number that already exists.
4d. Photo stamp: burn Line ID, kind, date and time into a corner of the photo when it is saved.
4e. Line notes: built in v12, then REMOVED at Islam's request (run-level Notes field is enough).

## Decided NOT to do
- Change log / audit trail (edits are already limited to the run owner, admin can edit any run).
- Auto-fill client from project number (project numbers are random, he needs to enter them himself).

## Not now
- Statistics page (not urgent).
- Automatic COR report (separate skill: rorun-cor-report-automation).

## On hold (2026-11-18): several ILI tools per CLP/GP run
- Problem: after one gauge run several ILI tools (more than two) may follow, each with its own Passage ID.
  Passage ID is modified per job (client questionnaire), so a fixed tool catalog does NOT fit.
- Proposed (v25): in CLP/GP form replace single "ILI Min ID" by a list "ILI Tools for This Line":
  rows [Tool Name / ID (with history suggestions) | Passage ID (mm)], "+ Add ILI Tool".
  Margin and colour (red/orange/green) per tool = Post-Run ID - Passage ID; overall = worst tool.
  Shown on form, card, Share, PDF, Excel, line readiness, "Needs attention". Old single ILI Min ID keeps working.
- Waiting for Islam to discuss with a senior colleague and confirm.

## Done 2026-11-18 (v24)
- Mobilization / Demobilization photos by Project Number (Photos tab -> Projects), free caption per photo.

## Done 2026-11-21
- v25: lines linked to projects (project view lists its lines; line view has a project button; search by project).
- v26: Passage ID field in ILI form; CLP/GP form auto-lists the ILI tools of the same Line ID and computes margin per tool
  (worst = overall colour). Manual "ILI Min ID (Manual)" kept as fallback. Excel: "Passage ID (mm)", "Gauge Plate Details".
  ROLLBACK: previous version saved in rorun-site/_versions/v25/ (index.html, sw.js, manifest.json). Data is additive
  (new field `passid` only), so going back to v25 loses nothing. Islam tests on Monday; may drop the manual ILI Min ID later.


---
# HANDOFF для новой сессии (v34, 2026-11-30)

Владелец: Islam Safarov, говорит по-русски; интерфейс приложения, презентации и формы — на английском.
Просьбы формулирует коротко: "не самовольничай" — делать ровно то, что просит, ничего не скрывать и не добавлять от себя.

## Проект
- RORUN — PWA в одном файле `index.html` (vanilla JS/CSS), плюс `sw.js`, `manifest.json`, `firestore.rules`, `storage.rules`, иконки.
- Публикация: GitHub Pages https://islamsafarov-crypto.github.io/rorun/ (репозиторий islamsafarov-crypto/rorun).
- Каждый релиз: поднять `APP_VERSION="vNN"` в index.html и `CACHE="rorun-shell-vNN"` в sw.js.
- Firebase (проект rorun-32349): Auth, Firestore (`runs`, `clpRuns`, `tpRuns`, `photos`), Storage. Правила Firestore публикуются вручную в консоли Firebase (вкладка Rules).
- Откат: копии в `_versions/v25`, `_versions/v29`.

## Что сделано в этой серии
- v27–v29: перенос фото при смене Line ID, кнопки фото в формах, фильтр фото по проекту, защита от дубликатов, копируемый текст в PDF.
- v30: тип записи Tool Prep (`tpRuns`, схема `TP_G`, форма по ROSEN "Tool Preparation Report - Site").
- v31–v32: отдельный PDF Tool Prep (`buildTpPdf`) один в один по структуре оригинала (2 страницы, все пункты всегда); ничего не скрывается по режиму "battery only".
- v33: кнопка "Fill from Tool Prep" в новом ILI/CLP прогоне (подтягивает project, client, line, equip, toolid, operator; фото связаны по line+project).
- v34: главный экран компактнее — плитки ниже (158→92 px, иконка 58→42, подпись 21→19, зазор 14→10), отступ над логотипом ROSEN 34→18 px; всё (плитки, Needs attention, логотип, версия) помещается на один экран iPhone.

## Правила работы
- Схемы `ILI_G`/`CLP_G`/`TP_G`; поля кнопок через `BTN_OPTS`; PDF по линии — `buildLineReport`, PDF Tool Prep — `buildTpPdf`.
- Проверка: `python3 -m http.server 8777` в папке сайта, Playwright (Chromium), блокировать gstatic/cdnjs/googleapis; синтаксис — `new Function` по inline-скриптам. Тестовый сервер падает между вызовами — запускать в той же команде.
- Формат Project `0-0000-00000`, Line ID `00ABCDEF` (2 цифры + 6 букв/цифр), Run `R1`.
- Перед заливкой в main говорить, что именно меняется и какая версия.

## Открытое
- Жалоба на слайды 4–8 в презентации ROSEN (в его просмотрщике): неизвестно какое приложение, нет скриншота.
- Tool Prep нет в презентации и в бумажном бланке (сделать, если решит оставить функцию).
- Пороги gauge 2/5 мм не подтверждены.
- Идеи: push-уведомления, кнопка COR.
