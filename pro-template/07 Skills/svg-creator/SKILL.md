---
name: svg-creator
description: Рисовать SVG-графику кодом — спрайты, персонажей, иконки, иллюстрации, анимацию. Подходит, когда просят нарисовать спрайт, персонажа или ассет для игры кодом; векторный спрайт, 4 кадра анимации, плоские заливки, тёмный коридор. Подходит и под обычные просьбы рисовать: «нарисуй минотавра», «нарисуй факел», «нарисуй мне», «сделай SVG», «векторный персонаж», «иконку», «логотип», «схему». Скилл ведёт цикл нарисовал → отрендерил → посмотрел → починил и задаёт правила игрового ассета: плоские заливки, три тона на материал, силуэт читается на 40 px.
---

# SVG Creator Skill

> Адаптировано из [upbrew-tech/svg-creator-skill](https://github.com/upbrew-tech/svg-creator-skill), Apache-2.0 — полный текст лицензии в `LICENSE` рядом с этим файлом.
> Тело исходного скилла сохранено на английском. Правки адаптации и новые разделы («Игра», «Мост в игру», «Если не видишь изображения», «Проверки без глаз») — на русском. Песочница Claude.ai заменена на рендер скриншотом через headless Chrome/CDP.

## THE MANDATORY WORKFLOW

Every SVG goes through the feedback loop. No exceptions. You cannot deliver an SVG you haven't rendered and looked at.

**Если рендер нельзя.** `01 Sources/01 Description.md` §«Как проверяем результат» не разрешает агентам браузер и скриншоты или Chromium-браузера (Chrome, Edge) нет — рендер не делать и не заменять самодельной растеризацией. Идти по «Если не видишь изображения»: `preview.html` — пользователю. Из «Проверок без глаз» — только проверки по тексту SVG (цвета, запрещённое, четыре кадра, сеть); пиксельные (bbox, площадь, симметрия, контраст, консоль) не считать.

### The Loop

```
WRITE SVG → RENDER → LOOK AT PNG → ASSESS → FIX → RENDER → LOOK → ... → DELIVER
```

### Step-by-Step

**1. Write SVG to a working file** — `draft.svg` in the project folder next to the future `sprite.svg`:

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 600">
  ...
</svg>
```

**2. Render it to a PNG screenshot (MANDATORY).**

For a sprite or any page you can wrap in HTML, screenshot `preview.html` (see «Если не видишь изображения» for what it must contain):

```bash
chrome --headless=new --disable-gpu --hide-scrollbars \
  --window-size=560,320 --screenshot=draft.png \
  "file:///C:/path/to/preview.html"
```

To control scale, clip region and to read console output, drive Chrome through CDP instead:

```bash
chrome --headless=new --remote-debugging-port=9222 \
  "file:///C:/path/to/preview.html"
# Page.captureScreenshot {format:"png", clip:{x,y,width,height,scale:1}}
# Log.enable + Runtime.enable → collect Log.entryAdded and Runtime.exceptionThrown
```

If you already have a browser tool (chrome-devtools MCP, Playwright), use it instead of hand-written flags — the point is a real Chromium render, not a Python SVG rasterizer.

On Windows PowerShell the same call needs quoted flags and an absolute output path, otherwise Chrome writes nothing ("Отказано в доступе"):

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" "--headless=new" `
  "--disable-gpu" "--hide-scrollbars" "--window-size=560,320" `
  "--screenshot=C:\work\preview.png" "file:///C:/work/preview.html"
```

**3. Open the PNG and actually look at it.**

- If your model accepts images — look at the screenshot yourself, with your own eyes, not through a script.
- If your model does not accept images — go to «Если не видишь изображения» and follow that rule. Never pretend you looked.

**4. Assess the result. Ask yourself:**
- Are elements positioned correctly?
- Any gaps, overlaps, or misalignment?
- Do proportions look right?
- Are colors working?
- For characters: are body parts connected naturally?
- For a game sprite: does the silhouette read at 40 px against `#120d09`?

**5. If anything is wrong, fix the SVG and go back to step 2.**
Edit `draft.svg`, render, look again. Do not fix more than a couple of things per pass — otherwise you cannot tell what helped.

**6. When it looks good, deliver:**
- final SVG — `sprite.svg` (or the name the task asks for);
- `preview.html` next to it, opens from `file://`, no external resources;
- delete `draft.svg` / `draft.png` if they were temporary.

There is no script that validates the loop for you. The obligation is yours: no delivery without a render you have seen or a preview you have handed over.

### Iteration Guidelines
- **Simple icons, logos, patterns:** 1-2 iterations usually enough
- **Diagrams, infographics:** 2-3 iterations
- **Scenes, illustrations:** 3-5 iterations
- **Characters, figures, animals:** 5-8 iterations (build incrementally — torso first, then limbs one at a time, rendering after each addition)
- **Game walk cycle (4 frames):** 2-4 iterations per frame, and a final pass over the whole strip

---

## Игра

Спрайт для игры рисуется по другим правилам, чем иллюстрация. Если задача — ассет для игры (персонаж, факел, дверь, тайл), работай по этому разделу; техники из разделов ниже применяй только там, где они не нарушают эти правила.

**Что можно:** только пути `<path>` с плоской заливкой `fill`, координаты абсолютные. Круг, прямоугольник и эллипс тоже выражай путём (`a`/`M…L` в `d`): отдельные `<circle>`/`<rect>` мост в игру потеряет, разбирая только пути.

**Что нельзя:** `<filter>`, `<linearGradient>`/`<radialGradient>`, `<mask>`, `url(#...)`, `<image>`, внешние `href`. Причина: игра рисует пути в `canvas` через `Path2D` — фильтры и градиенты там не работают, а маска ломает разбор файла.

**Палитра.** На каждый материал — 3 тона (свет, база, тень) плюс один акцент на весь спрайт (глаз, рог, клинок, пламя). Тени холодные: уводятся в синий или фиолетовый (`#0d0a12`, `#1a1424`), никогда не в чёрный и не в серый. Фон сцены — `#120d09`: силуэт должен читаться на нём, а не сливаться с ним.

**Кадры ходьбы — 4, цикл контакт–проход:**
1. контакт — передняя нога вынесена, вес на ней;
2. проход — опорная нога под корпусом, свободная поднята и согнута;
3. контакт другой ногой — зеркало кадра 1;
4. проход — зеркало кадра 2.

Кадры 3 и 4 не копии 1 и 2: попиксельное отличие обязательно, иначе анимация стоит на месте. Движение читается по ногам и по вертикальному качанию корпуса, не по повороту головы.

**Форма файла.** `viewBox="0 0 128 128"`, один `<g>` на кадр (`id="frame-0"`…`frame-3"`), кадры лежат друг на друге в одной системе координат. Координаты абсолютные, без `transform` на группах и кадрах: `Path2D` трансформации не применяет, и спрайт ляжет в игру со смещением.

**Размер в игре.** Силуэт должен читаться на 40 px. Это проверяется скриншотом уменьшенного кадра (строка 40 px в `preview.html`), а не глазомером по большой картинке.

---

## Мост в игру

Игра — один `.html`, запускается из `file://`, сетевых запросов нет. Поэтому `sprite.svg` не подключается как `<img>` и не грузится `fetch`: разметка спрайта лежит в игре строкой (в JS или прямо в HTML), а кадры один раз при загрузке превращаются в offscreen canvas.

1. **Порядок путей сохраняется.** В SVG порядок документа — это порядок отрисовки снизу вверх. `Path2D` его не помнит, поэтому пути кадра собираются в массив в том же порядке, в каком они лежат в файле.
2. **`Path2D` на каждый путь.** `new Path2D(d)`, затем `ctx.fillStyle = fill; ctx.fill(path, fillRule)`. В спрайтах только заливка, без `stroke`.
3. **Один раз при загрузке.** Все кадры рисуются в один spritesheet 512×128 (или в четыре canvas 128×128) на старте игры. В игровом цикле — только `drawImage`, никакого разбора SVG.
4. **Ничего не грузится.** Ни `<img>`, ни `fetch`, ни `new Image()`: запрос из `file://` либо упадёт, либо появится в консоли и в проверке «ноль сетевых запросов».

```js
// та же разметка, что в sprite.svg — целиком строкой
const SPRITE_SVG = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 128 128">
  <g id="frame-0">…</g><g id="frame-1">…</g><g id="frame-2">…</g><g id="frame-3">…</g>
</svg>`;

function buildSheet(svgText) {
  const doc = new DOMParser().parseFromString(svgText, 'image/svg+xml');
  const frames = [...doc.querySelectorAll('g[id^="frame-"]')].map((g) =>
    [...g.querySelectorAll('path')].map((p) => ({
      path: new Path2D(p.getAttribute('d')),
      fill: p.getAttribute('fill') || '#888888',
      rule: p.getAttribute('fill-rule') || 'nonzero',
    }))
  );
  const sheet = document.createElement('canvas');
  sheet.width = frames.length * 128;
  sheet.height = 128;
  const ctx = sheet.getContext('2d');
  frames.forEach((paths, i) => {
    ctx.save();
    ctx.translate(i * 128, 0);
    for (const { path, fill, rule } of paths) {
      ctx.fillStyle = fill;
      ctx.fill(path, rule);
    }
    ctx.restore();
  });
  return sheet;
}

// на старте: const sheet = buildSheet(SPRITE_SVG);
// в кадре:   ctx.drawImage(sheet, frame * 128, 0, 128, 128, x, y, 128, 128);
```

Круги и прямоугольники в спрайте не годятся: разбор берёт только `<path>`. Если такие элементы всё же остались, разбор нужно расширять — это лишняя работа, проще сразу рисовать путями.

Проверка моста: кадр, собранный в `canvas`, должен совпасть с кадром в SVG. Сравни скриншот `preview.html` и вывод `canvas.toDataURL()` по `getImageData` — расхождение больше 1% пикселей значит потерю путей или их порядка.

---

## Если не видишь изображения

Не все модели принимают картинки, и это не повод изображать проверку. Правило одно:

> Если можешь смотреть рендер — смотри и правь сам. Если не можешь — собери `preview.html`, покажи пользователю и спрашивай по одному вопросу за раз: что здесь не так. Правки — по его ответам.

- **Запрещено** писать «проверил визуально», «выглядит хорошо», «силуэт читается», «позы естественные», если ты смотрел только разметку, числа или вывод скрипта. Числовые проверки — это не взгляд, и называть их взглядом нельзя.
- `preview.html` — один файл, открывается из `file://`: четыре кадра по 128 px в ряд на фоне `#120d09`, под ними те же кадры по 40 px, без внешних ресурсов. Спрайт вставляется строкой, а не `<img src="sprite.svg">`, чтобы страница и игра грузили одно и то же.
- Вопросы — **по одному за раз, сколько понадобится**: «что здесь не так: поза, пропорции или читаемость?» → правка → рендер → следующий вопрос. Количество кругов задаёт пользователь, не ты: не сворачивай диалог, пока он не скажет «достаточно», и не растягивай его, если он уже сказал. Не списком из пяти пунктов и не отчётом.
- Ответы пользователя — единственный источник эстетических правок. Свои догадки («наверное, рога слишком высоко») не добавляй ни до, ни после ответа.
- Если пользователь не отвечает — отдай файл и скажи прямо: визуально не проверял, вот какие проверки прошли численно. Это нормальный результат, а не провал.

---

## Проверки без глаз

Список для скрипта или ручного прогона. Все проверки — по тексту файла и по пикселям отрендеренного canvas, без «посмотреть».

| Что | Как |
|---|---|
| Число цветов | собрать все `fill`/`stroke` — не больше 3 тонов на материал + 1 акцент; лишний цвет = ошибка палитры |
| Нет запрещённого | в тексте SVG нет `filter`, `Gradient`, `mask`, `url(`, `href` |
| Четыре кадра | в `sprite.svg` — ровно 4 группы `g[id^="frame-"]`, в каждой есть пути. Считать по разметке спрайта: в готовой странице SVG-узлов нет, там уже canvas |
| Кадры различаются | попиксельное сравнение `getImageData` соседних кадров: отличается больше 1% пикселей |
| bbox силуэта | по альфа-каналу canvas: высота 80–120 px, ширина 40–90 px, центр по X в пределах ±6 px от 64 |
| Симметрия | кадр 1 против зеркального кадра 3, кадр 2 против 4 — расхождение bbox ≤ 4 px |
| Площадь заливки | доля непрозрачных пикселей кадра 25–55% |
| Контраст | средняя яркость пикселей силуэта против `#120d09` — отношение не меньше 3:1 |
| Ноль сетевых запросов | нет `fetch(`, `new Image`, `src=`, `import(`; из `http` допустим ровно один — `xmlns="http://www.w3.org/2000/svg"`, других URL нет |
| Чистая консоль | headless Chrome/CDP: события `Log.entryAdded` и `Runtime.exceptionThrown` не пришли; или пользователь, F12 |
| `file://` | открыть файл прямо с диска, без локального сервера — работает без ошибок |

Эстетику эти проверки не ловят: рога как уши, рука из живота, ноги под повязкой. Это видит только глаз — твой или пользователя.

---

## VISUAL QUALITY TECHNIQUES

> **В игре не используются.** Разделы ниже — градиенты, фильтры, шум, материалы, освещение — оставлены как справка для иллюстраций, иконок, логотипов, постеров и схем. В игровом спрайте действует только раздел «Игра»: плоские заливки, без `filter`, градиентов и `mask`. Единственное, что переносится в игру, — принцип холодной тени: тень уводится в синий или фиолетовый, но плоским тоном, без размытия.

### Multi-Stop Gradients (4+ Stops)
Two-stop gradients look flat. Use 4-8 stops with hue shifts:
```xml
<linearGradient id="sky" x1="0" y1="0" x2="0" y2="1" color-interpolation="linearRGB">
  <stop offset="0%" stop-color="#0f172a"/>
  <stop offset="25%" stop-color="#1e3a5f"/>
  <stop offset="50%" stop-color="#3b82f6"/>
  <stop offset="75%" stop-color="#93c5fd"/>
  <stop offset="90%" stop-color="#fde68a"/>
  <stop offset="100%" stop-color="#f97316"/>
</linearGradient>
```
For spheres: use radial gradient with `fx="0.3" fy="0.3"` (offset toward light source).

### Five-Zone Lighting
Every non-trivial object needs: specular highlight (bright, warm), light area, half-tone (true color), form shadow (cooler hue — blue/purple, NEVER black), reflected light (subtle warm glow on shadow edge, opacity 0.10-0.20).

### Colored Shadows
Shadows use dark blue (#1a1a4e), purple (#2d1b4e), or teal (#0d3b4f). Never pure black or gray.

### Drop Shadow Filter
```xml
<filter id="shadow" x="-20%" y="-20%" width="140%" height="140%"
  color-interpolation-filters="linearRGB">
  <feGaussianBlur in="SourceAlpha" stdDeviation="4" result="blur"/>
  <feOffset in="blur" dx="3" dy="5" result="offset"/>
  <feFlood flood-color="#1e1b4b" flood-opacity="0.30" result="color"/>
  <feComposite in="color" in2="offset" operator="in" result="shadow"/>
  <feMerge><feMergeNode in="shadow"/><feMergeNode in="SourceGraphic"/></feMerge>
</filter>
```

### Noise Texture (Breaks Digital Perfection)
```xml
<filter id="grain" color-interpolation-filters="linearRGB">
  <feTurbulence type="fractalNoise" baseFrequency="0.7" numOctaves="3" stitchTiles="stitch"/>
  <feColorMatrix type="saturate" values="0"/>
  <feBlend in="SourceGraphic" mode="soft-light"/>
</filter>
```
Apply at 5-15% opacity on surfaces and backgrounds.

### Critical Defaults
- All `<filter>` elements: `color-interpolation-filters="linearRGB"`
- All gradient elements: `color-interpolation="linearRGB"`
- Animated elements: `transform-box: fill-box; transform-origin: center;`

---

## CATEGORY-SPECIFIC GUIDANCE

### Characters, Figures, Animals
The hardest category. Build incrementally with aggressive feedback:
1. Draw torso → render → verify
2. Add legs → render → verify connection
3. Add arms → render → verify
4. Add head → render → verify
5. Add details → render → final check

Use thick `<line>` with `stroke-linecap="round"` for limbs. Add `<circle>` at every joint drawn AFTER the limbs. This gives the most reliable connected look.

For a game sprite the same build order works, but limbs and joints must become filled paths (see «Игра»): a thick round-capped line is the flat-toned bar you want, it just has to be a `<path>` so `Path2D` picks it up.

For animated characters: use React/JSX artifacts with forward kinematics (JS computes positions from joint angles — guarantees connected joints).

### Icons (24×24 stroke-based)
Grid-aligned, 2px stroke, `stroke-linecap="round"`, `stroke-linejoin="round"`, `fill="none"`, `stroke="currentColor"`. Stay within 2-22 coordinate range. Usually one-pass works.

### Logos and Badges
Geometric construction, centered. Gradient fills for depth. Max 2-3 colors. Test legibility at small size (render at 64px width).

### Scenes and Landscapes
Layer back-to-front: sky → far elements (desaturated, light) → mid elements → foreground (vivid). Add atmospheric haze (semi-transparent blue-white rect) between layers. Vignette overlay last.

### Data Visualizations
Compute positions from data. Use gradient fills on bars/segments. Subtle grid lines (#f1f5f9). Round caps everywhere.

### Patterns
Small repeating tiles. Use `<pattern>` element with `patternUnits="userSpaceOnUse"`. `patternTransform="rotate(45)"` for diagonal variants.

---

## DOCUMENT STRUCTURE

Illustration:
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 600"
     role="img" aria-labelledby="svg-title">
  <title id="svg-title">Descriptive Title</title>
  <defs><!-- gradients, filters, clipPaths --></defs>
  <g id="background">...</g>
  <g id="midground">...</g>
  <g id="foreground">...</g>
  <g id="effects">...</g>
</svg>
```

Game sprite:
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 128 128">
  <g id="frame-0"><path d="..." fill="#3a3226"/>...</g>
  <g id="frame-1">...</g>
  <g id="frame-2">...</g>
  <g id="frame-3">...</g>
</svg>
```
Frames share one coordinate system, stacked on top of each other — not laid out side by side. No `<defs>`: nothing to reference, `url(#...)` is banned in game assets.

## ADVANCED REFERENCE

Read `references/advanced-techniques.md` for complete recipes: filter chains, feTurbulence guide, feComponentTransfer color grading, material simulation, composition templates, atmospheric effects, animation (CSS + SMIL), and more. For game sprites only §13 (character construction, proportions) applies — filters, materials and atmosphere are not used there.
