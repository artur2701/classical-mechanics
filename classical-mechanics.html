<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Класична Механіка — Підготовка до Іспиту</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.10/dist/katex.min.css">
  <script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.10/dist/katex.min.js"></script>
  <script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.10/dist/contrib/auto-render.min.js"></script>
  <style>
    :root {
      --bg-deep:    #0d1117;
      --bg-panel:   #161b22;
      --bg-card:    #1c2230;
      --bg-hover:   #21293a;
      --accent:     #58a6ff;
      --accent-dim: #1f3a5f;
      --gold:       #e8c96b;
      --gold-dim:   #3a2f10;
      --green:      #3fb950;
      --green-dim:  #0d3320;
      --purple:     #bc8cff;
      --purple-dim: #2d1f4a;
      --text-main:  #e6edf3;
      --text-muted: #7d8590;
      --text-dim:   #484f58;
      --border:     #30363d;
      --border-accent: #58a6ff44;
    }

    * { box-sizing: border-box; }
    html { font-size: 15px; }

    body {
      background: var(--bg-deep);
      color: var(--text-main);
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      margin: 0; height: 100vh; overflow: hidden;
      display: flex; flex-direction: column;
    }

    /* ─── HEADER ─────────────────────────────────── */
    header {
      background: var(--bg-panel);
      border-bottom: 1px solid var(--border);
      padding: 0 1.5rem;
      height: 54px;
      display: flex; align-items: center; justify-content: space-between;
      flex-shrink: 0; z-index: 10;
    }
    .header-title {
      font-size: 0.95rem; font-weight: 600;
      letter-spacing: 0.04em; color: var(--text-main);
      display: flex; align-items: center; gap: 0.6rem;
    }
    .header-title span.badge {
      background: var(--accent-dim); color: var(--accent);
      font-size: 0.7rem; padding: 1px 8px; border-radius: 20px;
      border: 1px solid var(--border-accent); font-weight: 500;
    }
    .header-search {
      display: flex; align-items: center; gap: 0.5rem;
      background: var(--bg-card); border: 1px solid var(--border);
      border-radius: 8px; padding: 0.3rem 0.75rem;
      width: 260px;
    }
    .header-search input {
      background: none; border: none; outline: none;
      color: var(--text-main); font-size: 0.85rem; width: 100%;
    }
    .header-search input::placeholder { color: var(--text-dim); }

    /* ─── LAYOUT ─────────────────────────────────── */
    .layout {
      display: flex; flex: 1; overflow: hidden;
    }

    /* ─── SIDEBAR ────────────────────────────────── */
    aside {
      width: 300px; min-width: 260px;
      background: var(--bg-panel);
      border-right: 1px solid var(--border);
      display: flex; flex-direction: column;
      overflow: hidden; flex-shrink: 0;
    }
    .sidebar-header {
      padding: 1rem 1.25rem 0.5rem;
      font-size: 0.7rem; font-weight: 700;
      letter-spacing: 0.12em; color: var(--text-dim);
      text-transform: uppercase; border-bottom: 1px solid var(--border);
      flex-shrink: 0;
    }
    .sidebar-scroll { overflow-y: auto; flex: 1; padding: 0.5rem 0; }
    .sidebar-scroll::-webkit-scrollbar { width: 4px; }
    .sidebar-scroll::-webkit-scrollbar-track { background: transparent; }
    .sidebar-scroll::-webkit-scrollbar-thumb { background: var(--border); border-radius: 2px; }

    .section-label {
      padding: 0.75rem 1.25rem 0.25rem;
      font-size: 0.65rem; font-weight: 700;
      letter-spacing: 0.1em; text-transform: uppercase;
      color: var(--text-dim);
    }
    .nav-item {
      display: flex; align-items: flex-start; gap: 0.6rem;
      padding: 0.45rem 1.25rem;
      cursor: pointer; transition: background 0.15s;
      border-left: 3px solid transparent;
      font-size: 0.8rem; color: var(--text-muted);
      line-height: 1.4;
    }
    .nav-item:hover { background: var(--bg-hover); color: var(--text-main); }
    .nav-item.active {
      background: var(--accent-dim);
      border-left-color: var(--accent);
      color: var(--accent);
    }
    .nav-item .num {
      flex-shrink: 0; width: 22px; text-align: right;
      color: var(--text-dim); font-size: 0.75rem;
      font-variant-numeric: tabular-nums; margin-top: 1px;
    }
    .nav-item.active .num { color: var(--accent); }
    .nav-item.italic-q { font-style: italic; }
    .nav-item .dot-optional {
      flex-shrink: 0; width: 6px; height: 6px;
      border-radius: 50%; background: var(--text-dim);
      margin-top: 6px; opacity: 0.5;
    }
    .nav-item.active .dot-optional { background: var(--accent); opacity: 1; }

    /* ─── MAIN CONTENT ───────────────────────────── */
    main {
      flex: 1; overflow-y: auto; padding: 2rem 2.5rem;
    }
    main::-webkit-scrollbar { width: 6px; }
    main::-webkit-scrollbar-track { background: transparent; }
    main::-webkit-scrollbar-thumb { background: var(--border); border-radius: 3px; }

    .topic-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 12px; margin-bottom: 1.25rem;
      overflow: hidden; transition: border-color 0.2s;
    }
    .topic-card:target, .topic-card.highlighted {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px var(--accent-dim);
    }

    .topic-trigger {
      display: flex; align-items: center; gap: 1rem;
      padding: 1rem 1.25rem; cursor: pointer;
      transition: background 0.15s; user-select: none;
    }
    .topic-trigger:hover { background: var(--bg-hover); }

    .topic-num {
      font-size: 0.75rem; font-weight: 700;
      font-variant-numeric: tabular-nums;
      color: var(--text-dim); flex-shrink: 0;
      width: 2.2rem; text-align: right;
    }
    .topic-title {
      flex: 1; font-size: 0.9rem; font-weight: 500;
      line-height: 1.45; color: var(--text-main);
    }
    .topic-title.italic-q { font-style: italic; }
    .topic-arrow {
      flex-shrink: 0; color: var(--text-dim);
      transition: transform 0.25s; font-size: 0.8rem;
    }
    .topic-card.open .topic-arrow { transform: rotate(90deg); }

    .topic-body {
      display: none; padding: 0 1.25rem 1.25rem;
    }
    .topic-card.open .topic-body { display: block; }

    .section-divider {
      height: 1px; background: var(--border);
      margin: 0 1.25rem 1.25rem;
    }

    /* ─── CONTENT BLOCKS ─────────────────────────── */
    .block {
      border-radius: 8px; padding: 1rem 1.25rem;
      margin-bottom: 0.9rem; border: 1px solid;
    }
    .block-label {
      font-size: 0.65rem; font-weight: 700;
      letter-spacing: 0.1em; text-transform: uppercase;
      margin-bottom: 0.6rem;
    }
    .block-essence {
      background: var(--green-dim); border-color: #3fb95040;
    }
    .block-essence .block-label { color: var(--green); }
    .block-math {
      background: var(--accent-dim); border-color: var(--border-accent);
    }
    .block-math .block-label { color: var(--accent); }
    .block-figure {
      background: var(--purple-dim); border-color: #bc8cff40;
    }
    .block-figure .block-label { color: var(--purple); }
    .block-stub {
      background: var(--bg-panel); border-color: var(--border);
      border-style: dashed;
    }
    .block-stub .block-label { color: var(--text-dim); }

    .stub-text {
      color: var(--text-dim); font-size: 0.82rem;
      font-style: italic; padding: 0.25rem 0;
    }

    .block p { margin: 0 0 0.5rem; line-height: 1.65; font-size: 0.88rem; }
    .block p:last-child { margin-bottom: 0; }
    .block ul { margin: 0.3rem 0 0 1.2rem; padding: 0; }
    .block ul li { font-size: 0.88rem; line-height: 1.6; margin-bottom: 0.2rem; }

    /* KaTeX display block override */
    .katex-display { margin: 0.6rem 0; overflow-x: auto; }
    .katex { font-size: 1em; }

    .figure-placeholder {
      border: 2px dashed var(--purple);
      border-radius: 8px; padding: 2rem 1rem;
      text-align: center; color: var(--purple);
      opacity: 0.5; font-size: 0.8rem;
      margin-top: 0.3rem;
    }

    /* ─── BADGE TAGS ─────────────────────────────── */
    .tag {
      display: inline-block; font-size: 0.65rem; font-weight: 600;
      padding: 2px 7px; border-radius: 4px; margin-left: 0.4rem;
      vertical-align: middle;
    }
    .tag-optional {
      background: var(--gold-dim); color: var(--gold);
      border: 1px solid #e8c96b40;
    }

    /* ─── EMPTY STATE ────────────────────────────── */
    .empty-state {
      display: flex; flex-direction: column;
      align-items: center; justify-content: center;
      height: 100%; color: var(--text-dim); text-align: center;
    }
    .empty-icon { font-size: 3rem; margin-bottom: 1rem; opacity: 0.3; }

    /* ─── PROGRESS BAR ───────────────────────────── */
    .progress-bar {
      padding: 0.75rem 1.25rem;
      border-top: 1px solid var(--border);
      background: var(--bg-panel);
      flex-shrink: 0;
    }
    .progress-label {
      font-size: 0.7rem; color: var(--text-dim);
      display: flex; justify-content: space-between;
      margin-bottom: 0.3rem;
    }
    .progress-track {
      height: 3px; background: var(--border); border-radius: 2px;
    }
    .progress-fill {
      height: 100%; background: var(--accent);
      border-radius: 2px; transition: width 0.4s;
    }
  </style>
</head>
<body>

<!-- HEADER -->
<header>
  <div class="header-title">
    ⚛ Класична Механіка
    <span class="badge">50 питань · 2026</span>
  </div>
  <div class="header-search">
    <svg width="14" height="14" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24" style="color:var(--text-dim);flex-shrink:0"><circle cx="11" cy="11" r="8"/><path d="M21 21l-4.35-4.35"/></svg>
    <input type="text" id="searchInput" placeholder="Пошук питань…">
  </div>
</header>

<div class="layout">
  <!-- SIDEBAR -->
  <aside>
    <div class="sidebar-header">Теоретичні питання</div>
    <div class="sidebar-scroll" id="navList">
      <!-- generated by JS -->
    </div>
    <div class="progress-bar">
      <div class="progress-label">
        <span>Відкрито тем</span>
        <span id="progressCount">0 / 50</span>
      </div>
      <div class="progress-track">
        <div class="progress-fill" id="progressFill" style="width:0%"></div>
      </div>
    </div>
  </aside>

  <!-- MAIN -->
  <main id="mainContent">
    <!-- topics injected by JS -->
  </main>
</div>

<script>
// ────────────────────────────────────────────────
// DATA
// ────────────────────────────────────────────────
const SECTIONS = [
  { label: "Механіка Ньютона", range: [1,7] },
  { label: "Механіка Ейлера (ATT)", range: [8,14] },
  { label: "Рівняння Лагранжа II роду", range: [15,23] },
  { label: "Коливальний рух", range: [24,29] },
  { label: "Аналітична механіка", range: [30,38] },
  { label: "Суцільне середовище", range: [39,42] },
  { label: "Теорія пружності", range: [43,45] },
  { label: "Гідродинаміка", range: [46,50] },
];

const TOPICS = [
  // ─── Механіка Ньютона ─────────────────────────
  { n:1,  text:"Повна система операціональних величин. Перший закон Ньютона.", optional:false },
  { n:2,  text:"Другий і третій закони Ньютона. Принципи суперпозиції взаємодії та відносності Галілея. Рівняння класичної механіки.", optional:false },
  { n:3,  text:"Закони збереження імпульсу, координати центру мас та моменту імпульсу.", optional:false },
  { n:4,  text:"Закон збереження енергії. Класифікація сил взаємодії. Потенціальна енергія і робота.", optional:false },
  { n:5,  text:"Задача двох тіл. Квадратури.", optional:false },
  { n:6,  text:"Траєкторії руху у потенціалі Кулона. Їх аналіз.", optional:false },
  { n:7,  text:"Переріз розсіювання частинок. Формула Резерфорда.", optional:false },
  // ─── Механіка Ейлера ──────────────────────────
  { n:8,  text:"Полюс та орієнтаційні координати АТТ. Кути Ейлера та матриця поворотів.", optional:false },
  { n:9,  text:"Кутова швидкість АТТ і її властивості. Формула Пуансо.", optional:false },
  { n:10, text:"Кінематичні рівняння Ейлера.", optional:false },
  { n:11, text:"Імпульс, момент імпульсу та кінетична енергія АТТ.", optional:false },
  { n:12, text:"Тензор моменту інерції АТТ та його властивості. Приклади.", optional:false },
  { n:13, text:"Динамічні рівняння Ейлера та їх властивості.", optional:false },
  { n:14, text:"Вільне обертання АТТ. Кутова швидкість.", optional:false },
  // ─── Лагранжа II роду ─────────────────────────
  { n:15, text:"Рух зі зв'язками. Рівняння Лагранжа першого роду.", optional:false },
  { n:16, text:"Рівняння Лагранжа другого роду. Функція Лагранжа.", optional:false },
  { n:17, text:"Калібрувальна інваріантність рівнянь Лагранжа другого роду.", optional:false },
  { n:18, text:"Функції Лагранжа для зарядів в електромагнітному полі.", optional:false },
  { n:19, text:"Функція Лагранжа для АТТ. Умови кочення.", optional:false },
  { n:20, text:"Кінетична енергія як функція узагальнених швидкостей.", optional:false },
  { n:21, text:"Метод циклічної змінної. Інтеграл енергії.", optional:false },
  { n:22, text:"Математичний маятник. Залежність періоду від амплітуди.", optional:false },
  { n:23, text:"Рух дзиґи із нерухомою точкою опори. Квадратури.", optional:false },
  // ─── Коливальний рух ──────────────────────────
  { n:24, text:"Гармонічні коливання з одним та двома ступенями вільності.", optional:false },
  { n:25, text:"Нормальні координати гармонічних коливань у системі з багатьма ступенями вільності.", optional:false },
  { n:26, text:"Гармонічні коливання в лінійних ланцюжках з однією та двома частинками у комірці.", optional:false },
  { n:27, text:"Комбінаційні частоти ангармонічних одновимірних коливань.", optional:false },
  { n:28, text:"Залежність частоти ангармонічних одновимірних коливань від амплітуди.", optional:false },
  { n:29, text:"Параметричний резонанс.", optional:true },
  // ─── Аналітична механіка ──────────────────────
  { n:30, text:"Варіаційний принцип у конфігураційному просторі.", optional:false },
  { n:31, text:"Симетрія простору-часу та закони збереження. Теорема Ньотер.", optional:false },
  { n:32, text:"Перетворення Лежандра. Канонічні рівняння Гамільтона.", optional:false },
  { n:33, text:"Варіаційний принцип у фазовому просторі.", optional:false },
  { n:34, text:"Канонічні перетворення і твірні функції. Приклади.", optional:false },
  { n:35, text:"Інтеграли руху та дужки Пуассона.", optional:true },
  { n:36, text:"Рівняння Гамільтона–Якобі для твірної функції.", optional:false },
  { n:37, text:"Метод відокремлення змінних у рівнянні Гамільтона–Якобі в ССК.", optional:true },
  { n:38, text:"Теорема віріала. Теорема та рівняння Ліувілля.", optional:false },
  // ─── Суцільне середовище ──────────────────────
  { n:39, text:"ФНМ-частинка і її кінематика: координати, деформація, тензори деформацій та швидкості деформацій.", optional:false },
  { n:40, text:"Закони збереження маси, імпульсу та моменту імпульсу суцільного середовища.", optional:false },
  { n:41, text:"Закон збереження енергії суцільного середовища.", optional:false },
  { n:42, text:"Повна система рівнянь руху. Моделі суцільного середовища.", optional:false },
  // ─── Теорія пружності ─────────────────────────
  { n:43, text:"Закон Гука. Рівняння Ламе для ізотропного пружного середовища.", optional:false },
  { n:44, text:"Стаціонарні задачі теорії пружності.", optional:false },
  { n:45, text:"Звук у пружному середовищі. Поздовжні та поперечні хвилі.", optional:false },
  // ─── Гідродинаміка ────────────────────────────
  { n:46, text:"Закон Нав'є. Рівняння Нав'є–Стокса. Повна система рівнянь руху гідродинаміки.", optional:false },
  { n:47, text:"Рівняння руху ідеальної рідини. Закони Бернулі, Паскаля і теорема Томсона.", optional:false },
  { n:48, text:"Рівняння руху в'язкої рідини. Ламінарна течія у круглій трубі. Формула Пуазейля.", optional:false },
  { n:49, text:"Рівняння руху в'язкої рідини. Ламінарне обтікання кулі. Формула Стокса.", optional:false },
  { n:50, text:"Звук у рідинах та газах.", optional:false },
];

// ────────────────────────────────────────────────
// FULL CONTENT for first 3 topics
// ────────────────────────────────────────────────
const FULL_CONTENT = {

1: {
  essence: `
    <p><strong>Класична механіка Ньютона</strong> описує рух макроскопічних тіл за умов малих швидкостей ($v \\ll c$) відносно швидкості світла та для великих мас порівняно з квантовими об'єктами. В основі побудови цієї теорії лежить <strong>повна система операціональних величин</strong> — фундаментальних понять, для яких чітко визначено фізичний спосіб їхнього експериментального вимірювання (кількісного порівняння з обраним еталоном):</p>
    <ul>
      <li><strong>Простір (Радіус-вектор $\\mathbf{r}$):</strong> тривимірний евклідів простір $\\mathbb{R}^3$, який має властивості <em>однорідності</em> (усі точки простору є абсолютно рівноправними) та <em>ізотропності</em> (усі напрямки у просторі є рівноправними).</li>
      <li><strong>Час ($t$):</strong> абсолютна, однорідна та рівномірно текуча величина, яка пливе абсолютно однаково в усіх існуючих системах відліку, незалежно від наявності матеріальних об'єктів ($t' = t$).</li>
      <li><strong>Маса ($m$):</strong> інваріантна скалярна величина, яка є незмінною мірою інертності матеріального тіла при поступальному русі.</li>
      <li><strong>Імпульс ($\\mathbf{p}$):</strong> векторна динамічна характеристика, що визначається як кількість механічного руху.</li>
      <li><strong>Сила ($\\mathbf{F}$):</strong> векторна міра інтенсивності зовнішнього механічного або польового впливу на тіло з боку інших матеріальних об'єктів, що є безпосередньою причиною зміни його імпульсу.</li>
    </ul>
    <p><strong>Перший закон Ньютона (Закон інерції):</strong> Існують такі спеціальні системи відліку, які називаються <em>інерціальними (ІСВ)</em>, в яких матеріальна точка за повної відсутності зовнішніх сил (або коли всі діючі сили повністю компенсують одна одну) зберігає свій початковий стан спокою або рівномірного прямолінійного руху.</p>
    <p><strong>Фізичний зміст закону:</strong> Цей закон не є простим наслідком другого закону при $\\mathbf{F}=0$. Він відіграє роль <strong>постулату існування ІСВ</strong>. Він стверджує, що стан рівномірного прямолінійного руху є природним внутрішнім станом матерії, який не потребує підтримання зовнішніми силами.</p>
  `,
  math: `
    <p><strong>Математичний критерій руху за інерцією:</strong> Якщо результуюча сума всіх сил $\\mathbf{F} = 0$, то з урахуванням визначення сили маємо:</p>
    $$\\frac{d\\mathbf{p}}{dt} = 0 \\quad \\Rightarrow \\quad \\mathbf{p} = m\\mathbf{v} = \\mathbf{const}$$
    <p>Оскільки в нерелятивістській механіці маса $m = \\mathbf{const}$, вектор швидкості залишається незмінним за модулем і напрямком. Інтегрування швидкості дає кінематичне рівняння прямої лінії:</p>
    $$\\mathbf{v} = \\frac{d\\mathbf{r}}{dt} = \\mathbf{const} \\quad \\Rightarrow \\quad \\mathbf{r}(t) = \\mathbf{r}_0 + \\mathbf{v}t$$
    <p><strong>Перетворення Галілея та іваріантність прискорення:</strong> Припустимо, що система $K$ є інерціальною. Розглянемо систему $K'$, яка рухається відносно $K$ рівномірно і прямолінійно зі сталою швидкістю $\\mathbf{V} = \\mathbf{const}$. Зв'язок між координатами та часом у цих системах задається класичними перетвореннями Галілея:</p>
    $$\\mathbf{r}' = \\mathbf{r} - \\mathbf{V}t, \\quad t' = t$$
    <p>Знайдемо першу та другу похідні від радіус-вектора за часом для визначення швидкості та прискорення в рухомій системі:</p>
    $$\\mathbf{v}' = \\frac{d\\mathbf{r}'}{dt} = \\frac{d\\mathbf{r}}{dt} - \\mathbf{V} = \\mathbf{v} - \\mathbf{V}$$
    $$\\mathbf{a}' = \\frac{d\\mathbf{v}'}{dt} = \\frac{d\\mathbf{v}}{dt} - 0 = \\mathbf{a}$$
    <p><strong>Висновок:</strong> Прискорення тіла $\\mathbf{a}$ є абсолютно <em>інваріантним</em> відносно перетворень Галілея. Оскільки прискорення однакове в усіх ІСВ, основні динамічні рівняння зберігають свій математичний вигляд. Це твердження становить основу <strong>Принципу відносності Галілея</strong>.</p>
  `,
  figure: `
    Рух вільної матеріальної точки в ІСВ. Зелене тіло рухається вздовж лінії вектора швидкості $\\vec{v} = \\mathbf{const}$. 
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="160" viewBox="0 0 400 160" class="bg-gray-950 rounded border border-gray-800">
        <path d="M 30 130 L 370 130" stroke="#484f58" stroke-width="1.5" marker-end="url(#arrow)" />
        <path d="M 30 130 L 30 20" stroke="#484f58" stroke-width="1.5" marker-end="url(#arrow)" />
        <text x="365" y="145" fill="#7d8590" font-size="12">X</text>
        <text x="15" y="25" fill="#7d8590" font-size="12">Y</text>
        <text x="15" y="145" fill="#7d8590" font-size="12">0</text>
        
        <line x1="50" y1="110" x2="350" y2="50" stroke="#30363d" stroke-dasharray="4,4" stroke-width="1" />
        
        <circle r="7" fill="#3fb950">
          <animateMotion dur="4s" repeatCount="indefinite" path="M 50 110 L 350 50" />
        </circle>
        
        <g stroke="#e8c96b" stroke-width="2">
          <line x1="0" y1="0" x2="40" y2="-8" id="v-vector">
            <animateMotion dur="4s" repeatCount="indefinite" path="M 50 110 L 350 50" />
          </line>
        </g>
        
        <text fill="#e8c96b" font-size="11" font-weight="bold">
          v = const (F = 0)
          <animateMotion dur="4s" repeatCount="indefinite" path="M 50 90 L 350 30" />
        </text>
      </svg>
    </div>
  `
},

2: {
  essence: `
    <p><strong>Другий закон Ньютона (Основний закон динаміки)</strong> встановлює фундаментальний зв'язок між кінематичними та динамічними характеристиками руху матеріальної точки. Він стверджує, що швидкість зміни імпульсу тіла з часом прямо пропорційна результуючій силі, яка на нього діє, і відбувається в напрямку цієї сили.</p>
    <p><strong>Третій закон Ньютона (Закон дії та протидії)</strong> відображає взаємний характер фізичних сил. Матеріальні точки взаємодіють між собою виключно парами, причому сили взаємодії завжди рівні за модулем, протилежні за напрямком і спрямовані вздовж однієї прямої, що з'єднує ці точки. Важливо: оскільки ці сили прикладені до <em>різних тіл</em>, вони ні за яких умов не можуть компенсувати одна одну.</p>
    <p><strong>Принцип суперпозиції взаємодії:</strong> якщо на матеріальну точку діє одночасно декілька зовнішніх об'єктів, то результуюча сила є строго векторною сумою сил, викликаних кожним впливом окремо. Взаємодія між двома конкретними тілами ніяк не змінюється від того, що поруч з'являються інші матеріальні об'єкти.</p>
    <p><strong>Принцип відносності Галілея:</strong> в усіх інерціальних системах відліку (ІСВ) всі механічні процеси та явища протікають абсолютно однаково за однакових початкових умов. Жодними механічними дослідами всередині замкненої системи неможливо встановити, перебуває вона у стані спокою чи рухається рівномірно і прямолінійно.</p>
  `,
  math: `
    <p><strong>1. Другий закон Ньютона в узагальненому вигляді через імпульс:</strong></p>
    $$\\mathbf{F} = \\frac{d\\mathbf{p}}{dt} = \\frac{d(m\\mathbf{v})}{dt}$$
    <p>Оскільки в класичній нерелятивістській механіці маса тіла вважається незмінною константою ($m = \\mathbf{const}$), диференціювання за часом дає канонічне рівняння динаміки поступального руху:</p>
    $$\\mathbf{F} = m\\frac{d\\mathbf{v}}{dt} = m\\mathbf{a} = m\\ddot{\\mathbf{r}}$$
    <p>За принципом суперпозиції для системи прикладених сил маємо:</p>
    $$\\mathbf{F}_{\\text{res}} = \\sum_{k} \\mathbf{F}_k = m\\ddot{\\mathbf{r}}$$
    <p><strong>2. Математичне формулювання третього закону Ньютона:</strong> для двох точок $a$ та $b$:</p>
    $$\\mathbf{F}_{ab} = -\\mathbf{F}_{ba} \\quad \\Rightarrow \\quad \\mathbf{F}_{ab} + \\mathbf{F}_{ba} = 0$$
    <p><strong>3. Повна система рівнянь руху для $N$ матеріальних точок:</strong> розділимо сили на внутрішні взаємодії $\\mathbf{F}_{ab}$ (дія на точку $a$ з боку точки $b$) та зовнішні поля $\\mathbf{F}_a^{(\\text{ext})}$:</p>
    $$m_a \\ddot{\\mathbf{r}}_a = \\mathbf{F}_a^{(\\text{ext})} + \\sum_{b \\neq a} \\mathbf{F}_{ab}, \\quad a, b = 1, 2, \\ldots, N$$
    <p>Це система $3N$ звичайних диференціальних рівнянь другого порядку. Для знаходження однозначного і єдиного фізичного розв'язку (згідно з математичною теоремою Коші) необхідно задати $6N$ початкових параметрів: початкові просторові координати $\\mathbf{r}_a(0)$ та початкові вектори швидкостей $\\mathbf{v}_a(0)$ для кожної точки системи.</p>
  `,
  figure: `
    Взаємодія двох тіл різної маси за Третім законом Ньютона. 
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="130" viewBox="0 0 400 130" class="bg-gray-950 rounded border border-gray-800">
        <line x1="120" y1="65" x2="280" y2="65" stroke="#30363d" stroke-width="1" stroke-dasharray="4,4" />
        
        <circle cx="120" cy="65" r="14" fill="#58a6ff" />
        <text x="114" y="69" fill="#0d1117" font-size="11" font-weight="bold">m₁</text>
        
        <circle cx="280" cy="65" r="9" fill="#bc8cff" />
        <text x="275" y="69" fill="#0d1117" font-size="11" font-weight="bold">m₂</text>
        
        <g stroke="#e6edf3" stroke-width="2">
          <line x1="120" y1="65" x2="165" y2="65">
            <animate attributeName="x2" values="140;175;140" dur="3s" repeatCount="indefinite" />
          </line>
          <line x1="280" y1="65" x2="235" y2="65">
            <animate attributeName="x2" values="260;225;260" dur="3s" repeatCount="indefinite" />
          </line>
        </g>
        
        <polygon points="165,61 172,65 165,69" fill="#e6edf3">
          <animate attributeName="points" values="140,61 147,65 140,69; 175,61 182,65 175,69; 140,61 147,65 140,69" dur="3s" repeatCount="indefinite" />
        </polygon>
        <polygon points="235,61 228,65 235,69" fill="#e6edf3">
          <animate attributeName="points" values="260,61 253,65 260,69; 225,61 218,65 225,69; 260,61 253,65 260,69" dur="3s" repeatCount="indefinite" />
        </polygon>
        
        <text x="135" y="48" fill="#e6edf3" font-size="11" font-family="monospace">F₁₂</text>
        <text x="215" y="48" fill="#e6edf3" font-size="11" font-family="monospace">F₂₁ = -F₁₂</text>
      </svg>
    </div>
  `
},

3: {
  essence: `
    <p><strong>Закони збереження</strong> у теоретичній механіці є першими інтегралами диференціальних рівнянь руху. Вони дозволяють аналізувати поведінку складних систем без знаходження повних траєкторій усіх частинок. Згідно з фундаментальною <em>теоремою Нетер</em>, кожен закон збереження є безпосереднім наслідком певної симетрії простору або часу:</p>
    <ul>
      <li><strong>Закон збереження імпульсу</strong> є фундаментальним наслідком <strong>однорідності простору</strong>. Це означає, що паралельне перенесення всієї механічної системи як цілого у просторі на будь-який малий вектор $\\delta \\mathbf{r}$ не змінює її лагранжіан (або закони руху).</li>
      <li><strong>Закон збереження моменту імпульсу</strong> є наслідком <strong>ізотропності простору</strong>. Це означає інваріантність фізичних властивостей і законів руху системи відносно повороту простору як цілого на довільний малий кут $\\delta \\vec{\\varphi}$ навколо будь-якої осі.</li>
      <li><strong>Центр мас (ЦМ) системи:</strong> геометрична точка, яка характеризує розподіл мас у системі. Рух ЦМ повністю визначається лише зовнішніми силами; внутрішні сили взаємодії між частинками змінити рух центру мас не спроможні.</li>
    </ul>
    <p>Система називається <strong>замкненою (або ізольованою)</strong>, якщо сума всіх зовнішніх сил та сума їхніх моментів, що діють на систему з боку тіл, які не входять до її складу, тотожно дорівнюють нулю.</p>
  `,
  math: `
    <p>Розглянемо систему з $N$ матеріальних точок. Рівняння руху для кожної $a$-ї точки має вигляд: $m_a \\ddot{\\mathbf{r}}_a = \\mathbf{F}_a^{(\\text{ext})} + \\sum_{b \\neq a} \\mathbf{F}_{ab}$.</p>
    
    <p><strong>1. Вивід закону збереження імпульсу та руху ЦМ:</strong> Просумуємо ці рівняння за всіма $N$ точками системи:</p>
    $$\\sum_{a=1}^N m_a \\ddot{\\mathbf{r}}_a = \\sum_{a=1}^N \\mathbf{F}_a^{(\\text{ext})} + \\sum_{a=1}^N \\sum_{b \\neq a} \\mathbf{F}_{ab}$$
    <p>За Третім законом Ньютона внутрішні сили діють парами: $\\mathbf{F}_{ab} = -\\mathbf{F}_{ba}$, тому подвійна сума внутрішніх сил тотожно зануляється. Визначимо повний імпульс системи як $\\mathbf{P} = \\sum m_a \\mathbf{v}_a$. Отримуємо:</p>
    $$\\frac{d\\mathbf{P}}{dt} = \\mathbf{F}^{(\\text{ext})}, \\quad \\text{де } \\mathbf{F}^{(\\text{ext})} = \\sum_{a=1}^N \\mathbf{F}_a^{(\\text{ext})}$$
    <p>Введемо радіус-вектор центру мас: $\\mathbf{R}_{\\text{cm}} = \\frac{1}{M}\\sum m_a \\mathbf{r}_a$, де $M = \\sum m_a$. Тоді $\\mathbf{P} = M\\dot{\\mathbf{R}}_{\\text{cm}}$, і закон руху ЦМ набуває вигляду: $M\\ddot{\\mathbf{R}}_{\\text{cm}} = \\mathbf{F}^{(\\text{ext})}$. 
    <br><strong>Наслідок:</strong> Якщо система замкнена ($\\mathbf{F}^{(\\text{ext})} = 0$), то $\\mathbf{P} = \\mathbf{const}$, а ЦМ рухається рівномірно і прямолінійно: $\\mathbf{R}_{\\text{cm}}(t) = \\mathbf{R}_0 + \\mathbf{V}_{\\text{cm}}t$.</p>
    
    <p><strong>2. Вивід закону збереження моменту імпульсу:</strong> Повний момент імпульсу системи відносно нерухомого початку координат визначається як $\\mathbf{L} = \\sum_{a=1}^N (\\mathbf{r}_a \\times \\mathbf{p}_a)$. Знайдемо його похідну за часом:</p>
    $$\\frac{d\\mathbf{L}}{dt} = \\sum_{a=1}^N (\\dot{\\mathbf{r}}_a \\times \\mathbf{p}_a) + \\sum_{a=1}^N (\\mathbf{r}_a \\times \\dot{\\mathbf{p}}_a)$$
    <p>Оскільки $\\dot{\\mathbf{r}}_a \\times \\mathbf{p}_a = \\mathbf{v}_a \\times m_a\\mathbf{v}_a = 0$ (векторний добуток колінеарних векторів), перший доданок зникає. Підставимо сили у другий доданок:</p>
    $$\\frac{d\\mathbf{L}}{dt} = \\sum_{a=1}^N \\mathbf{r}_a \\times \\mathbf{F}_a^{(\\text{ext})} + \\sum_{a=1}^N \\sum_{b \\neq a} (\\mathbf{r}_a \\times \\mathbf{F}_{ab})$$
    <p>Згрупуємо внутрішні сили попарно: $\\mathbf{r}_a \\times \\mathbf{F}_{ab} + \\mathbf{r}_b \\times \\mathbf{F}_{ba} = (\\mathbf{r}_a - \\mathbf{r}_b) \\times \\mathbf{F}_{ab}$. Оскільки внутрішні сили направлені вздовж прямої, що з'єднує точки $a$ та $b$, вектор $(\\mathbf{r}_a - \\mathbf{r}_b)$ колінеарний силі $\\mathbf{F}_{ab}$, і їхній векторний добуток дорівнює нулю. Отже:</p>
    $$\\frac{d\\mathbf{L}}{dt} = \\mathbf{N}^{(\\text{ext})}, \\quad \\text{де } \\mathbf{N}^{(\\text{ext})} = \\sum_{a=1}^N (\\mathbf{r}_a \\times \\mathbf{F}_a^{(\\text{ext})}) \\text{ — сумарний момент зовнішніх сил.}$$
    <p><strong>Наслідок:</strong> Якщо сумарний момент зовнішніх сил $\\mathbf{N}^{(\\text{ext})} = 0$ (наприклад, у замкненій системі або в центральному полі), то повний момент імпульсу зберігається: $\\mathbf{L} = \\mathbf{const}$.</p>
  `,
  figure: `
    Динаміка системи та стаціонарність Центру Мас (ЦМ). 
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <circle cx="200" cy="75" r="5" fill="#ff7b72" />
        <circle cx="200" cy="75" r="9" stroke="#ff7b72" stroke-width="1" stroke-dasharray="2,2" fill="none" />
        <text x="192" y="60" fill="#ff7b72" font-size="11" font-weight="bold">ЦМ (R=const)</text>
        
        <g>
          <circle cx="200" cy="75" r="60" stroke="#30363d" stroke-width="0.5" stroke-dasharray="4,4" fill="none" />
          <circle cx="140" cy="75" r="10" fill="#58a6ff">
            <animateTransform attributeName="transform" type="rotate" from="0 200 75" to="360 200 75" dur="6s" repeatCount="indefinite" />
          </circle>
          <line x1="200" y1="75" x2="200" y2="25" stroke="#e8c96b" stroke-width="2" marker-end="url(#arrow)" />
          <text x="210" y="35" fill="#e8c96b" font-size="11" font-family="monospace" font-weight="bold">L = const</text>
        </g>
        
        <g>
          <circle cx="260" cy="75" r="10" fill="#bc8cff">
            <animateTransform attributeName="transform" type="rotate" from="180 200 75" to="540 200 75" dur="6s" repeatCount="indefinite" />
          </circle>
        </g>
        
        <defs>
          <marker id="arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
            <path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" />
          </marker>
        </defs>
      </svg>
    </div>
  `
},

4: {
  essence: `
    <p><strong>Закон збереження енергії</strong> у класичній механіці є першим інтегралом руху системи і, згідно з <em>теоремою Нетер</em>, є фундаментальним наслідком <strong>однорідності часу</strong>. Це означає інваріантність законів природи відносно вибору моменту початку відліку часової осі (фізичні властивості системи не змінюються з часом, якщо зовнішні умови є сталими).</p>
    <p><strong>Класифікація сил за їхнім впливом на повну механічну енергію:</strong></p>
    <ul>
      <li><strong>Консервативні (потенціальні) сили:</strong> сили, робота яких залежить виключно від початкового та кінцевого положення матеріальної точки у просторі й абсолютно не залежить від форми чи довжини траєкторії руху. Робота таких сил по будь-якому замкненому контуру тотожно дорівнює нулю. <em>Приклади:</em> гравітаційні сили, кулонівські електростатичні сили, сили пружності (закон Гука).</li>
      <li><strong>Дисипативні сили:</strong> сили, робота яких завжди є від'ємною і залежить від повного шляху, що призводить до незворотного зменшення (дисипації) повної механічної енергії системи та її перетворення в інші неелементарні форми (тепло, внутрішню енергію). <em>Приклади:</em> сила сухого тертя, сила в'язкого опору рідини чи газу.</li>
      <li><strong>Гіроскопічні сили:</strong> сили, які лінійно залежать від швидкості руху тіла і спрямовані строго перпендикулярно до цього вектора швидкості ($\\mathbf{F}_{\\text{gyr}} \\perp \\mathbf{v}$). Оскільки вектор сили в будь-який момент часу ортогональний вектору елементарного переміщення, <strong>робота гіроскопічних сил завжди дорівнює нулю</strong>. Вони не здатні змінювати кінетичну енергію тіла, а лише змінюють напрямок його руху. <em>Приклади:</em> сила Лоренца в магнітному полі, сила Коріоліса в обертовій системі відліку.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Зв'язок роботи та кінетичної енергії ($T$):</strong> Розглянемо елементарну роботу сили $dA$, яка діє на точку масою $m$ на елементарному переміщенні $d\\mathbf{r} = \\mathbf{v}dt$:</p>
    $$dA = \\mathbf{F} \\cdot d\\mathbf{r} = \\mathbf{F} \\cdot \\mathbf{v}dt = m\\frac{d\\mathbf{v}}{dt} \\cdot \\mathbf{v}dt = m\\mathbf{v} \\cdot d\\mathbf{v} = d\\left(\\frac{m\\mathbf{v}^2}{2}\\right) = dT$$
    <p>Інтегруючи цей вираз вздовж траєкторії від точки 1 до точки 2, отримуємо загальнофізичну <em>теорему про кінетичну енергію</em>: $A_{12} = T_2 - T_1 = \\Delta T$.</p>
    
    <p><strong>2. Потенціальна енергія ($U$) та математичний критерій консервативності:</strong> Оскільки для консервативних сил робота не залежить від шляху, елементарна робота $dA$ є повним диференціалом деякої функції координат, яку називають потенціальною енергією $U(\\mathbf{r})$, взятим із знаком мінус (робота виконується за рахунок убутку потенціальної енергії):</p>
    $$dA = -dU(\\mathbf{r}) \\quad \\Rightarrow \\quad A_{12} = \\int_1^2 \\mathbf{F} \\cdot d\\mathbf{r} = U_1 - U_2 = -\\Delta U$$
    <p>Звідси випливає фундаментальний диференціальний зв'язок між силою та потенціалом через оператор градієнта (набла $\\nabla$):</p>
    $$\\mathbf{F} = -\\mathbf{grad}\\,U = -\\nabla U = -\\left( \\frac{\\partial U}{\\partial x}\\mathbf{i} + \\frac{\\partial U}{\\partial y}\\mathbf{j} + \\frac{\\partial U}{\\partial z}\\mathbf{k} \\right)$$
    <p>Математичною умовою того, щоб векторне поле сили $\\mathbf{F}(\\mathbf{r})$ було потенціальним (консервативним), є рівність нулю його ротора (вихру):</p>
    $$\\mathbf{rot}\\,\\mathbf{F} = \\nabla \\times \\mathbf{F} = \\mathbf{rot}\\,(-\\nabla U) \\equiv 0 \\quad \\Rightarrow \\quad \\left( \\frac{\\partial F_z}{\\partial y} = \\frac{\\partial F_y}{\\partial z}, \\, \\frac{\\partial F_x}{\\partial z} = \\frac{\\partial F_z}{\\partial x}, \\, \\frac{\\partial F_y}{\\partial x} = \\frac{\\partial F_x}{\\partial y} \\right)$$
    
    <p><strong>3. Закон збереження повної механічної енергії:</strong> Об'єднаємо отримані вирази для роботи через зміни кінетичної та потенціальної енергій ($A_{12} = T_2 - T_1$ та $A_{12} = U_1 - U_2$):</p>
    $$T_2 - T_1 = U_1 - U_2 \\quad \\Rightarrow \\quad T_1 + U_1 = T_2 + U_2$$
    <p>Визначимо повну механічну енергію системи як $E = T + U$. Тоді для консервативної системи:</p>
    $$E = T + U = \\mathbf{const} \\quad \\Rightarrow \\quad \\frac{dE}{dt} = 0$$
  `,
  figure: `
    Коливання тіла в одновимірній потенціальній ямі $U(x)$. 
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <path d="M 60 30 Q 200 150 340 30" stroke="#484f58" stroke-width="2" fill="none" />
        
        <line x1="50" y1="50" x2="350" y2="50" stroke="#e8c96b" stroke-width="1.5" stroke-dasharray="4,4" />
        <text x="355" y="54" fill="#e8c96b" font-size="11" font-weight="bold">E = const</text>
        
        <circle cx="82" cy="50" r="3" fill="#ff7b72" />
        <circle cx="318" cy="50" r="3" fill="#ff7b72" />
        <text x="65" y="45" fill="#ff7b72" font-size="10">x_min</text>
        <text x="310" y="45" fill="#ff7b72" font-size="10">x_max</text>
        
        <circle r="7" fill="#3fb950">
          <animateMotion dur="4s" repeatCount="indefinite" path="M 82 50 Q 200 135 318 50 Q 200 135 82 50" keyTimes="0;0.5;1" calcMode="spline" keySplines="0.42 0 0.58 1; 0.42 0 0.58 1" />
        </circle>
        
        <g transform="translate(20, 20)">
          <rect x="0" y="0" width="8" height="40" fill="#3fb950" opacity="0.3" />
          <rect x="0" y="0" width="8" height="20" fill="#3fb950">
            <animate attributeName="height" values="0;35;0" dur="2s" repeatCount="indefinite" calcMode="spline" keySplines="0.42 0 0.58 1; 0.42 0 0.58 1" />
          </rect>
          <text x="-2" y="52" fill="#3fb950" font-size="10" font-weight="bold">T</text>

          <rect x="15" y="0" width="8" height="40" fill="#58a6ff" opacity="0.3" />
          <rect x="15" y="0" width="8" height="20" fill="#58a6ff">
            <animate attributeName="height" values="40;5;40" dur="2s" repeatCount="indefinite" calcMode="spline" keySplines="0.42 0 0.58 1; 0.42 0 0.58 1" />
          </rect>
          <text x="14" y="52" fill="#58a6ff" font-size="10" font-weight="bold">U</text>
        </g>
      </svg>
    </div>
  `
},

5: {
  essence: `
    <p><strong>Задача двох тіл</strong> полягає у визначенні характеру руху двох матеріальних точок із масами $m_1$ та $m_2$, які взаємодіють лише між собою із силами, що залежать виключно від відстані між ними та спрямовані вздовж прямої, яка їх з'єднує (центральні сили взаємодії).</p>
    <p><strong>Суть аналітичного методу:</strong> На університетському рівні розв'язання цієї задачі базується на переході до системи відліку, пов'язаної з <em>Центром мас (ЦМ)</em> системи. Оскільки зовнішні сили відсутні, ЦМ рухається рівномірно і прямолінійно, і його рух є тривіальним. Опис відносного руху двох тіл математично зводиться до еквівалентної задачі руху <strong>однієї</strong> фіктивної матеріальної точки із <strong>зведеною масою $\\mu$</strong> у зовнішньому центральному полі потенціалу $U(r)$.</p>
    <p> оскільки повний момент імпульсу системи зберігається ($\\mathbf{L}=\\mathbf{const}$), відносний рух тіл завжди є строго <strong>плоским</strong> — він протікає в одній незмінній площині, яка перпендикулярна до вектора $\\mathbf{L}$. Це дозволяє повністю описати систему за допомогою двовимірних полярних координат $(r, \\varphi)$.</p>
    <p><strong>Поняття квадратури:</strong> Розв'язати задачу у квадратурах означає отримати її кінцевий математичний розв'язок у вигляді явних інтегралів від відомих функцій, незалежно від того, чи виражаються ці інтеграли через елементарні функції, чи ні.</p>
  `,
  math: `
    <p><strong>1. Зведення до одночастинкової задачі:</strong> Нехай $\\mathbf{r}_1$ та $\\mathbf{r}_2$ — радіус-вектори тіл. Запишемо рівняння руху: $m_1 \\ddot{\\mathbf{r}}_1 = \\mathbf{F}_{12}$, $m_2 \\ddot{\\mathbf{r}}_2 = \\mathbf{F}_{21} = -\\mathbf{F}_{12}$.</p>
    <p>Введемо відносний радіус-вектор $\\mathbf{r} = \\mathbf{r}_1 - \\mathbf{r}_2$. Поділимо кожне рівняння на відповідну масу та віднімемо одне від одного:</p>
    $$\\ddot{\\mathbf{r}} = \\ddot{\\mathbf{r}}_1 - \\ddot{\\mathbf{r}}_2 = \\frac{\\mathbf{F}_{12}}{m_1} - \\frac{-\\mathbf{F}_{12}}{m_2} = \\mathbf{F}_{12} \\left( \\frac{1}{m_1} + \\frac{1}{m_2} \\right)$$
    <p>Введемо поняття <strong>зведеної маси (reduced mass) $\\mu$</strong>: $\\frac{1}{\\mu} = \\frac{1}{m_1} + \\frac{1}{m_2} \\Rightarrow \\mu = \\frac{m_1 m_2}{m_1 + m_2}$. Тоді рівняння відносного руху набуває вигляду Ньютонівського рівняння для одного тіла: $\\mu \\ddot{\\mathbf{r}} = \\mathbf{F}_{12}(\\mathbf{r})$.</p>
    
    <p><strong>2. Інтеграли руху та перші квадратури:</strong> У полярних координатах $(r, \\varphi)$ лагранжіан відносного руху має вигляд: $L = \\frac{\\mu}{2}(\\dot{r}^2 + r^2 \\dot{\\varphi}^2) - U(r)$. Оскільки координата $\\varphi$ є циклічною, зберігається секторна швидкість (момент імпульсу):</p>
    $$L_z = \\mu r^2 \\dot{\\varphi} = M_0 = \\mathbf{const} \\quad \\Rightarrow \\quad \\dot{\\varphi} = \\frac{M_0}{\\mu r^2} \\quad \\text{--- (І квадратура за кутом)}$$
    <p>Закон збереження повної енергії $E$ з урахуванням виразу для $\\dot{\\varphi}$ дає:</p>
    $$E = \\frac{\\mu \\dot{r}^2}{2} + \\frac{\\mu r^2 \\dot{\\varphi}^2}{2} + U(r) = \\frac{\\mu \\dot{r}^2}{2} + \\frac{M_0^2}{2\\mu r^2} + U(r) = \\frac{\\mu \\dot{r}^2}{2} + U_{\\text{eff}}(r)$$
    <p>де $U_{\\text{eff}}(r) = U(r) + \\frac{M_0^2}{2\\mu r^2}$ — <strong>ефективний потенціал</strong>, що містить відцентровий бар'єр.</p>
    
    <p><strong>3. Кінцеві квадратури задачі двох тіл:</strong> Виражаємо $\\dot{r} = \\frac{dr}{dt}$ із закону збереження енергії та розділяємо змінні для знаходження часової залежності $t(r)$:</p>
    $$\\dot{r} = \\sqrt{\\frac{2}{\\mu}\\left(E - U_{\\text{eff}}(r)\\right)} \\quad \\Rightarrow \\quad t(r) = \\int \\frac{dr}{\\sqrt{\\frac{2}{\\mu}\\left(E - U(r) - \\frac{M_0^2}{2\\mu r^2}\\right)}} + C_1 \\quad \\text{--- (часова квадратура)}$$
    <p>Для знаходження геометричної траєкторії руху $r(\\varphi)$ використаємо співвідношення $\\frac{d\\varphi}{dr} = \\frac{\\dot{\\varphi}}{\\dot{r}}$. Підставляючи кутову та радіальну швидкості, отримуємо траєкторну квадратуру:</p>
    $$\\varphi(r) = \\int \\frac{M_0 \\, dr}{r^2 \\sqrt{2\\mu \\left(E - U(r) - \\frac{M_0^2}{2\\mu r^2}\\right)}} + C_2 \\quad \\text{--- (траєкторна квадратура)}$$
  `,
  figure: `
    Еквівалентне зведення задачі двох тіл до однієї точки.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g transform="translate(0, 0)">
          <circle cx="90" cy="75" r="3" fill="#ff7b72" />
          <text x="80" y="65" fill="#ff7b72" font-size="10">ЦМ</text>
          
          <ellipse cx="90" cy="75" rx="40" ry="25" stroke="#30363d" stroke-dasharray="3,3" fill="none" />
          <ellipse cx="90" cy="75" rx="20" ry="12.5" stroke="#30363d" stroke-dasharray="3,3" fill="none" />
          
          <g>
            <circle cx="70" cy="75" r="10" fill="#58a6ff">
              <animateTransform attributeName="transform" type="rotate" from="0 90 75" to="360 90 75" dur="5s" repeatCount="indefinite" />
            </circle>
            <text x="65" y="70" fill="#0d1117" font-size="9" font-weight="bold">m₁</text>
          </g>
          
          <g>
            <circle cx="130" cy="75" r="6" fill="#bc8cff">
              <animateTransform attributeName="transform" type="rotate" from="180 90 75" to="540 90 75" dur="5s" repeatCount="indefinite" />
            </circle>
            <text x="126" y="70" fill="#0d1117" font-size="9" font-weight="bold">m₂</text>
          </g>
          <text x="25" y="140" fill="#7d8590" font-size="11">Реальна система</text>
        </g>
        
        <g stroke="#e8c96b" stroke-width="1.5" fill="none">
          <line x1="175" y1="75" x2="205" y2="75" marker-end="url(#arrow-sep)" />
          <text x="173" y="65" fill="#e8c96b" font-size="9" font-family="monospace">Зведення</text>
        </g>
        
        <g transform="translate(130, 0)">
          <circle cx="150" cy="75" r="4" fill="#7d8590" />
          <ellipse cx="150" cy="75" rx="55" ry="35" stroke="#30363d" fill="none" />
          
          <g>
            <circle cx="95" cy="75" r="8" fill="#3fb950">
              <animateTransform attributeName="transform" type="rotate" from="0 150 75" to="360 150 75" dur="5s" repeatCount="indefinite" />
            </circle>
            <text x="91" y="79" fill="#0d1117" font-size="10" font-weight="bold">μ</text>
          </g>
          
          <text x="120" y="140" fill="#7d8590" font-size="11">Еквівалентна задача</text>
        </g>
        
        <defs>
          <marker id="arrow-sep" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse">
            <path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" />
          </marker>
        </defs>
      </svg>
    </div>
  `
},

6: {
  essence: `
    <p><strong>Траєкторії руху у потенціалі Кулона (Задача Кеплера):</strong> досліджує геометричну форму та фізичні характеристики орбіт, що виникають при відносному русі двох частинок, які взаємодіють за законом обернених квадратів. Потенціальна енергія такої взаємодії має вигляд $U(r) = -\\frac{\\alpha}{r}$.</p>
    <p>Залежно від знаку константи $\\alpha$, розрізняють два фізичні випадки:</p>
    <ul>
      <li><strong>$\\alpha > 0$ (Ньютонівське притягання або Кулонівське притягання різнойменних зарядів):</strong> потенціал створює глибоку потенціальну яму. Рух частинки може бути як обмеженим у просторі (фінітним), так і необмеженим (інфінітним).</li>
      <li><strong>$\\alpha < 0$ (Кулонівське відштовхування однойменних зарядів):</strong> потенціал створює бар'єр, і рух за будь-якої енергії є виключно інфінітним (частинка завжди відлітає на нескінченність).</li>
    </ul>
    <p><strong>Суть аналізу траєкторій:</strong> Реальний тривимірний рух за допомогою законів збереження енергії $E$ та моменту імпульсу $L$ зводиться до еквівалентного одновимірного радіального руху в <em>ефективному потенціалі</em> $U_{\\text{eff}}(r) = U(r) + \\frac{L^2}{2\\mu r^2}$. Доданок $\\frac{L^2}{2\\mu r^2}$ називається <strong>відцентровим бар'єром</strong>; він стрімко зростає при $r \\to 0$ і не дозволяє частинці з ненульовим моментом імпульсу впасти на силовий центр.</p>
  `,
  math: `
    <p><strong>1. Рівняння траєкторії (Вивід з квадратури):</strong> Підставимо кулонівський потенціал притягання $U(r) = -\\frac{\\alpha}{r}$ (при $\\alpha > 0$) у траєкторну квадратуру для кута $\\varphi(r)$:</p>
    $$\\varphi = \\int \\frac{L \\, dr}{r^2 \\sqrt{2\\mu \\left(E + \\frac{\\alpha}{r} - \\frac{L^2}{2\\mu r^2}\\right)}} + C$$
    <p>Введенням нової змінної $u = \\frac{1}{r}$ цей інтеграл зводиться до табличного тригонометричного вигляду. Результатом інтегрування є канонічне рівняння конічного перерізу в полярних坐标координатах з фокусом у центрі сил:</p>
    $$r(\\varphi) = \\frac{p}{1 + \\varepsilon \\cos(\\varphi - \\varphi_0)}$$
    <p>де геометричні параметри орбіти жорстко пов'язані з інтегралами руху (енергією $E$ та моментом $L$):</p>
    $$p = \\frac{L^2}{\\mu \\alpha} \\quad \\text{--- фокальний параметр (задає лінійний масштаб орбіти)}$$
    $$\\varepsilon = \\sqrt{1 + \\frac{2EL^2}{\\mu \\alpha^2}} \\quad \\text{--- ексцентриситет (визначає геометричну форму орбіти)}$$
    
    <p><strong>2. Аналіз типів орбіт за енергетичним спектром ($E$):</strong></p>
    <ul>
      <li><strong>$E = E_{\\text{min}} = -\\frac{\\mu \\alpha^2}{2L^2} \\quad \\Rightarrow \\quad \\varepsilon = 0$ : Коло.</strong> Радіальна швидкість $\\dot{r} = 0$. Частинка перебуває на самому дні ефективної потенціальної ями, де сила притягання точно зрівноважена відцентровою силою.</li>
      <li><strong>$E_{\\text{min}} < E < 0 \\quad \\Rightarrow \\quad 0 < \\varepsilon < 1$ : Еліпс.</strong> Рух фінітний, обмежений двома коренями рівняння $E = U_{\\text{eff}}(r)$, які визначають радіус перицентру $r_{\\text{min}}$ та апоцентру $r_{\\text{max}}$ (точки повороту):
      $$r_{\\text{min}} = \\frac{p}{1 + \\varepsilon}, \\quad r_{\\text{max}} = \\frac{p}{1 - \\varepsilon}$$</li>
      <li><strong>$E = 0 \\quad \\Rightarrow \\quad \\varepsilon = 1$ : Парабола.</strong> Граничний випадок інфінітного руху. Швидкість частинки на нескінченності дорівнює нулю ($v_\\infty = 0$).</li>
      <li><strong>$E > 0 \\quad \\Rightarrow \\quad \\varepsilon > 1$ : Гіпербола.</strong> Рух інфінітний. Частинка має надлишок енергії, огинає центр на мінімальній відстані $r_{\\text{min}} = \\frac{p}{1 + \\varepsilon}$ і йде на нескінченність із ненульовою швидкістю $v_\\infty = \\sqrt{\\frac{2E}{\\mu}}$.</li>
    </ul>
  `,
  figure: `
    Класифікація Кеплерівських траєкторій у полі притягання.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="160" viewBox="0 0 400 160" class="bg-gray-950 rounded border border-gray-800">
        <circle cx="150" cy="80" r="6" fill="#e8c96b" />
        <text x="142" y="65" fill="#e8c96b" font-size="10" font-weight="bold">Центр</text>
        
        <ellipse cx="180" cy="80" rx="50" ry="38" stroke="#58a6ff" stroke-width="1.5" fill="none" />
        <text x="210" y="60" fill="#58a6ff" font-size="10">Еліпс (E &lt; 0)</text>
        <circle r="5" fill="#58a6ff">
          <animateMotion dur="5s" repeatCount="indefinite" path="M 130 80 A 50 38 0 1 1 230 80 A 50 38 0 1 1 130 80" />
        </circle>
        
        <path d="M 300 10 Q 100 80 300 150" stroke="#ff7b72" stroke-width="1.5" fill="none" />
        <text x="260" y="25" fill="#ff7b72" font-size="10">Гіпербола (E &gt; 0)</text>
        <circle r="5" fill="#ff7b72">
          <animateMotion dur="3s" repeatCount="indefinite" path="M 300 10 Q 100 80 300 150" />
        </circle>
      </svg>
    </div>
  `
},

7: {
  essence: `
    <p><strong>Переріз розсіювання частинок. Формула Резерфорда:</strong> описує кількісні закономірності процесу класичного розсіяння пучка незалежних налітаючих частинок у центральному кулонівському полі нерухомого силового центру (атомного ядра).</p>
    <ul>
      <li><strong>Прицільний параметр ($b$):</strong> мінімальна відстань від силового центру до початкової прямолінійної траєкторії налітаючої частинки на нескінченності (де взаємодія ще відсутня).</li>
      <li><strong>Кут розсіяння ($\\theta$):</strong> кут між векторами початкової швидкості частинки $\\mathbf{v}_\\infty$ та її кінцевої швидкості $\\mathbf{v}'_\\infty$ після проходження через силове поле.</li>
      <li><strong>Ефективний диференціальний переріз ($d\\sigma$):</strong> визначає ймовірність розсіяння частинки у заданий елемент тілесного кута $d\\Omega$. Геометрично це площа кільцевого перерізу налітаючого пучка, потрапляння в яку призводить до відхилення частинки на кути в діапазоні від $\\theta$ до $\\theta + d\\theta$.</li>
    </ul>
    <p>Ця тема стала основою ядерної фізики, дозволивши Еммі Резерфорду експериментально довести існування щільного позитивно зарядженого атомного ядра.</p>
  `,
  math: `
    <p><strong>1. Зв'язок прицільного параметра $b$ з кутом розсіяння $\\theta$:</strong> Для гіперболічної траєкторії у кулонівському полі $U(r) = \\frac{\\alpha}{r}$ (де $\\alpha = q_1 q_2$), асимптотичний кут відхилення зв'язаний із геометричними параметрами через закони збереження енергії $E$ та моменту $L = \\mu v_\\infty b$:</p>
    $$\\cot\\left(\\frac{\\theta}{2}\\right) = \\frac{2Eb}{|\\alpha|} \\quad \\Rightarrow \\quad b(\\theta) = \\frac{|\\alpha|}{2E} \\cot\\left(\\frac{\\theta}{2}\\right)$$
    
    <p><strong>2. Вивід диференціального перерізу розсіяння:</strong> Кількість частинок, що пролітають через кільце площею $d\\sigma = 2\\pi b \\, db$, розсіюється в елементарний тілесний кут $d\\Omega = 2\\pi \\sin\\theta \\, d\\theta$. Візьмемо модуль похідної від прицільного параметра за кутом: $\\left| \\frac{db}{d\\theta} \\right| = \\frac{|\\alpha|}{4E} \\frac{1}{\\sin^2(\\theta/2)}$. Тоді за визначенням перерізу:</p>
    $$d\\sigma = \\frac{b(\\theta)}{\\sin\\theta} \\left| \\frac{db}{d\\theta} \\right| d\\Omega = \\left[ \\frac{|\\alpha|}{2E} \\cot\\left(\\frac{\\theta}{2}\\right) \\right] \\frac{1}{\\sin\\theta} \\left[ \\frac{|\\alpha|}{4E} \\frac{1}{\\sin^2(\\theta/2)} \\right] d\\Omega$$
    <p>Використовуючи тригонометричну тотожність $\\sin\\theta = 2 \\sin(\\theta/2)\\cos(\\theta/2)$, після повного алгебраїчного скорочення отримуємо знаменну <strong>Класичну формулу Резерфорда</strong>:</p>
    $$\\frac{d\\sigma}{d\\Omega} = \\left( \\frac{\\alpha}{4E} \\right)^2 \\frac{1}{\\sin^4\\left(\\frac{\\theta}{2}\\right)}$$
    
    <p><strong>3. Важливі аналітичні висновки:</strong></p>
    <ul>
      <li>Переріз розсіяння обернено пропорційний квадрату енергії ($1/E^2$) — швидкі частинки важче відхилити силовим полем ядра.</li>
      <li>При $\\theta \\to 0$ переріз прямує до нескінченності ($\\frac{d\\sigma}{d\\Omega} \\to \\infty$). Це зумовлено далекодійним характером Кулонівського потенціалу — силове поле ядра відчувається частинкою навіть при дуже великих прицільних параметрах $b$.</li>
    </ul>
  `,
  figure: `
    Геометрія кулонівського розсіяння Резерфорда.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <circle cx="200" cy="90" r="6" fill="#ff7b72" />
        <text x="193" y="112" fill="#ff7b72" font-size="10" font-weight="bold">Z·e</text>
        
        <line x1="30" y1="90" x2="370" y2="90" stroke="#30363d" stroke-width="1" stroke-dasharray="3,3" />
        
        <line x1="50" y1="40" x2="200" y2="40" stroke="#e8c96b" stroke-width="1" stroke-dasharray="2,2" />
        <line x1="200" y1="40" x2="200" y2="90" stroke="#e8c96b" stroke-width="1" />
        <text x="205" y="65" fill="#e8c96b" font-size="10">b</text>
        
        <path d="M 40 40 Q 200 40 340 140" stroke="#bc8cff" stroke-width="2" fill="none" />
        
        <circle r="5" fill="#bc8cff">
          <animateMotion dur="3s" repeatCount="indefinite" path="M 40 40 Q 200 40 340 140" />
        </circle>
        
        <line x1="200" y1="40" x2="350" y2="147" stroke="#7d8590" stroke-width="0.75" stroke-dasharray="4,4" />
        <path d="M 280 90 A 30 30 0 0 1 250 115" stroke="#e8c96b" stroke-width="1" fill="none" />
        <text x="265" y="105" fill="#e8c96b" font-size="11">θ</text>
      </svg>
    </div>
  `
},

8: {
  essence: `
    <p><strong>Полюс та орієнтаційні координати абсолютно твердого тіла (АТТ):</strong> Абсолютно тверде тіло — це механічна система з нескінченною кількістю матеріальних точок, відстані між якими є строго фіксованими ($\\mathbf{r}_{ab} = \\mathbf{const}$). Така система має <strong>6 ступенів вільності</strong>.</p>
    <p>Положення АТТ у просторі однозначно задається двома наборами координат:</p>
    <ul>
      <li><strong>Координати полюса (3 ступені вільності):</strong> фіксується одна довільна точка тіла (полюс $O'$), і її положення задається радіус-вектором $\\mathbf{r}_0$ у нерухомій лабораторній системі координат $XYZ$. Зазвичай як полюс обирають центр мас тіла.</li>
      <li><strong>Орієнтаційні координати (3 ступені вільності):</strong> задають орієнтацію зв'язаної з тілом рухомої системи координат $xyz$ відносно лабораторної $XYZ$. Для цього використовуються <strong>кути Ейлера</strong> ($\\psi, \\theta, \\varphi$).</li>
    </ul>
    <p><strong>Кути Ейлера та послідовність поворотів:</strong> Перехід від нерухомого базису до зв'язаного здійснюється через три послідовні повороти навколо проміжних осей. Пряма перетину площин $XY$ та $xy$ називається <strong>лінією вузлів $ON$</strong>.</p>
    <ol>
      <li><strong>Поворот на кут прецесії $\\psi$</strong> навколо початкової осі $Z$. Вісь $X$ переходить у лінію вузлів $ON$. ($0 \\le \\psi < 2\\pi$).</li>
      <li><strong>Поворот на кут нутації $\\theta$</strong> навколо лінії вузлів $ON$. Вісь $Z$ відхиляється від зв'язаної осі $z$. ($0 \\le \\theta \\le \\pi$).</li>
      <li><strong>Поворот на кут власного обертання $\\varphi$</strong> навколо нової власної осі тіла $z$. Лінія вузлів $ON$ переходить в вісь $x$. ($0 \\le \\varphi < 2\\pi$).</li>
    </ol>
  `,
  math: `
    <p><strong>1. Ортогональна матриця поворотів (Матриця переходу $A$):</strong> Зв'язок між координатами будь-якої точки тіла у лабораторній ($X_j$) та зв'язаній ($x_i$) системах відліку визначається лінійним перетворенням: $x_i = A_{ij} X_j$ (або в матричному вигляді $\\mathbf{x} = A \\mathbf{X}$).</p>
    <p>Повний оператор переходу $A$ є добутком трьох послідовних матриць обертання: $A = A_\\varphi A_\\theta A_\\psi$. Запишемо кожну матрицю повороту окремо:</p>
    $$A_\\psi = \\begin{pmatrix} \\cos\\psi & \\sin\\psi & 0 \\\\ -\\sin\\psi & \\cos\\psi & 0 \\\\ 0 & 0 & 1 \\end{pmatrix}, \\quad A_\\theta = \\begin{pmatrix} 1 & 0 & 0 \\\\ 0 & \\cos\\theta & \\sin\\theta \\\\ 0 & -\\sin\\theta & \\cos\\theta \\end{pmatrix}, \\quad A_\\varphi = \\begin{pmatrix} \\cos\\varphi & \\sin\\varphi & 0 \\\\ -\\sin\\varphi & \\cos\\varphi & 0 \\\\ 0 & 0 & 1 \\end{pmatrix}$$
    
    <p><strong>2. Властивості матриці $A$:</strong> Оскільки перетворення описує чистий поворот евклідового простору без деформацій (довжини векторів та кути між ними зберігаються), матриця $A$ задовольняє умові <strong>ортогональності</strong>:</p>
    $$A^T A = I \\quad \\Rightarrow \\quad A^{-1} = A^T \\quad \\text{та} \\quad \\det(A) = +1$$
    <p>Транспонована матриця $A^T$ здійснює зворотний перехід від зв'язаної системи до лабораторної: $X_i = A_{ji} x_j$.</p>
  `,
  figure: `
    Геометричне визначення трьох кутів Ейлера.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="160" viewBox="0 0 400 160" class="bg-gray-950 rounded border border-gray-800">
        <g stroke="#484f58" stroke-width="1" fill="none">
          <line x1="200" y1="130" x2="200" y2="20" stroke-width="1.5" /> <text x="190" y="25" fill="#7d8590" font-size="10">Z</text>
          <line x1="200" y1="130" x2="320" y2="130" /> <text x="325" y="135" fill="#7d8590" font-size="10">X</text>
          <line x1="200" y1="130" x2="110" y2="100" /> <text x="95" y="105" fill="#7d8590" font-size="10">Y</text>
        </g>
        
        <line x1="200" y1="130" x2="290" y2="90" stroke="#3fb950" stroke-width="1.5" />
        <text x="295" y="85" fill="#3fb950" font-size="10" font-weight="bold">Лінія вузлів (N)</text>
        
        <g>
          <line x1="200" y1="130" x2="150" y2="35" stroke="#58a6ff" stroke-width="1.5" />
          <text x="135" y="30" fill="#58a6ff" font-size="10" font-weight="bold">z (вісь тіла)</text>
          
          <g transform="translate(150, 35)">
            <ellipse cx="0" cy="0" rx="20" ry="8" stroke="#bc8cff" stroke-width="1" fill="none" transform="rotate(-60)">
              <animateTransform attributeName="transform" type="rotate" from="0" to="360" dur="4s" repeatCount="indefinite" />
            </ellipse>
          </g>
        </g>
        
        <text x="240" y="120" fill="#e8c96b" font-size="11">ψ</text>
        <text x="175" y="55" fill="#e8c96b" font-size="11">θ</text>
        <text x="145" y="75" fill="#e8c96b" font-size="11">φ</text>
      </svg>
    </div>
  `
},

9: {
  essence: `
    <p><strong>Кутова швидкість АТТ і її властивості:</strong> Вектор кутової швидкості $\\vec{\\omega}$ є фундаментальною кінематичною характеристикою обертального руху, що визначає швидкість та напрямок зміни орієнтації тіла у просторі за одиницю часу. На відміну від лінійної швидкості, $\\vec{\\omega}$ є <em>аксіальним вектором (псевдовектором)</em> і є однаковим для всіх точок абсолютно твердого тіла в даний момент часу.</p>
    <p><strong>Формула Пуансо (Кінематичний закон розподілу швидкостей в АТТ):</strong> встановлює зв'язок між лінійними швидкостями двох довільних точок твердого тіла. Вона стверджує, що швидкість $\\mathbf{v}$ будь-якої точки $A$ дорівнює векторній сумі швидкості $\\mathbf{v}_0$ обраного полюса $O'$ та швидкості обертання точки $A$ навколо цього полюса.</p>
    <p>З формули Пуансо випливає, що найзагальніший рух АТТ у кожен момент часу можна представити як сукупність поступального руху разом із полюсом та миттєвого обертального руху навколо <strong>миттєвої осі обертання</strong>, що проходить через цей полюс паралельно вектору $\\vec{\\omega}$.</p>
  `,
  math: `
    <p><strong>1. Математичний вивід формули Пуансо:</strong> Нехай радіус-вектор точки АТТ у лабораторній системі дорівнює $\\mathbf{r}$, а координата полюса — $\\mathbf{r}_0$. Тоді положення точки відносно полюса задається вектором $\\mathbf{r}'$: $\\mathbf{r} = \\mathbf{r}_0 + \\mathbf{r}'$.</p>
    <p>У зв'язаній системі координат компоненти вектора $\\mathbf{r}'_{\\text{body}}$ є постійними за визначенням АТТ. Переведемо їх у лабораторну систему через матрицю переходу: $r'_i = A_{ji} r'_{\\text{body}, j}$. Продиференціюємо за часом:</p>
    $$v_i = v_{0,i} + \\dot{r}'_i = v_{0,i} + \\dot{A}_{ji} r'_{\\text{body}, j} = v_{0,i} + \\dot{A}_{ji} (A_{jk} r'_k) = v_{0,i} + (\\dot{A} A^T)_{ik} r'_k$$
    <p>Введемо антисиметричний тензор кутової швидкості: $\\Omega_{ik} = (\\dot{A} A^T)_{ik}$. Оскільки $\\Omega_{ik} = -\\Omega_{ki}$, його три незалежні компоненти можна виразити через дуальний вектор кутової швидкості за допомогою символу Леві-Чивіта: $\\Omega_{ik} r'_k = (\\vec{\\omega} \\times \\mathbf{r}')_i$. Отримуємо кінцевий вигляд <strong>формули Пуансо</strong>:</p>
    $$\\mathbf{v} = \\mathbf{v}_0 + \\vec{\\omega} \\times \\mathbf{r}' = \\mathbf{v}_0 + \\vec{\\omega} \\times (\\mathbf{r} - \\mathbf{r}_0)$$
    
    <p><strong>2. Інваріантність вектора кутової швидкості:</strong> Доведемо, що вектор $\\vec{\\omega}$ не залежить від вибору полюса. Нехай ми обрали інший полюс $O''$ із швидкістю $\\mathbf{v}_0'$. Тоді за формулою Пуансо $\\mathbf{v}_0' = \\mathbf{v}_0 + \\vec{\\omega} \\times (\\mathbf{r}_{0'} - \\mathbf{r}_0)$. 
    <br>Швидкість точки $A$ через новий полюс: $\\mathbf{v} = \\mathbf{v}_0' + \\vec{\\omega}' \\times (\\mathbf{r} - \\mathbf{r}_{0'})$. Підставимо сюди вираз для $\\mathbf{v}_0'$:</p>
    $$\\mathbf{v} = \\mathbf{v}_0 + \\vec{\\omega} \\times (\\mathbf{r}_{0'} - \\mathbf{r}_0) + \\vec{\\omega}' \\times (\\mathbf{r} - \\mathbf{r}_{0'})$$
    <p>З іншого боку, напряму через перший полюс: $\\mathbf{v} = \\mathbf{v}_0 + \\vec{\\omega} \\times (\\mathbf{r} - \\mathbf{r}_0) = \\mathbf{v}_0 + \\vec{\\omega} \\times (\\mathbf{r} - \\mathbf{r}_{0'} + \\mathbf{r}_{0'} - \\mathbf{r}_0)$. Прирівнюючи вирази, маємо:</p>
    $$\\vec{\\omega}' \\times (\\mathbf{r} - \\mathbf{r}_{0'}) = \\vec{\\omega} \\times (\\mathbf{r} - \\mathbf{r}_{0'}) \\quad \\Rightarrow \\quad \\vec{\\omega}' \\equiv \\vec{\\omega}$$
    <p>Вектор кутової швидкості є однаковим для всієї системи і є кінематичним інваріантом АТТ.</p>
  `,
  figure: `
    Розподіл швидкостей в АТТ за формулою Пуансо.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <path d="M 80 40 Q 200 10 320 50 Q 360 100 260 130 Q 120 140 70 90 Z" fill="#1c2230" stroke="#30363d" stroke-width="1.5" />
        
        <circle cx="160" cy="80" r="4" fill="#58a6ff" />
        <text x="150" y="95" fill="#58a6ff" font-size="10" font-weight="bold">Полюс O'</text>
        <line x1="160" y1="80" x2="210" y2="60" stroke="#58a6ff" stroke-width="2" marker-end="url(#arrow-blue)" />
        <text x="200" y="52" fill="#58a6ff" font-size="10">v_0</text>
        
        <line x1="160" y1="80" x2="160" y2="30" stroke="#e8c96b" stroke-width="2" marker-end="url(#arrow-gold)" />
        <text x="168" y="40" fill="#e8c96b" font-size="10" font-weight="bold">ω</text>
        
        <circle cx="260" cy="90" r="4" fill="#bc8cff" />
        <text x="265" y="105" fill="#bc8cff" font-size="10" font-weight="bold">Точка А</text>
        <line x1="160" y1="80" x2="260" y2="90" stroke="#484f58" stroke-width="1" stroke-dasharray="3,3" />
        <text x="210" y="93" fill="#7d8590" font-size="9">r'</text>
        
        <line x1="260" y1="90" x2="310" y2="70" stroke="#58a6ff" stroke-width="1.2" stroke-dasharray="2,2" /> <line x1="260" y1="90" x2="275" y2="135" stroke="#3fb950" stroke-width="1.5" marker-end="url(#arrow-green)" /> <text x="280" y="130" fill="#3fb950" font-size="9">ω × r'</text>
        
        <line x1="260" y1="90" x2="325" y2="115" stroke="#bc8cff" stroke-width="2" marker-end="url(#arrow-purple)" /> <text x="320" y="130" fill="#bc8cff" font-size="11" font-weight="bold">v_A</text>
        
        <defs>
          <marker id="arrow-blue" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#58a6ff" /></marker>
          <marker id="arrow-gold" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
          <marker id="arrow-green" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#3fb950" /></marker>
          <marker id="arrow-purple" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#bc8cff" /></marker>
        </defs>
      </svg>
    </div>
  `
},

10: {
  essence: `
    <p><strong>Кінематичні рівняння Ейлера:</strong> встановлюють прямий диференціальний зв'язок між компонентами вектора миттєвої кутової швидкості $\\vec{\\omega}$ (проектованими на рухомі, пов'язані з тілом осі координат $x, y, z$) та похідними за часом від кутів Ейлера ($\\dot{\\psi}, \\dot{\\theta}, \\dot{\\varphi}$), які називаються швидкостями прецесії, нутації та власного обертання відповідно.</p>
    <p><strong>Фізична суть:</strong> Оскільки довільний поворот АТТ розкладається на три послідовні обертання навколо різних осей, повний вектор кутової швидкості системи $\\vec{\\omega}$ можна геометрично представити у вигляді векторної суми трьох складових кутових швидкостей:</p>
    $$\\vec{\\omega} = \\vec{\\omega}_\\psi + \\vec{\\omega}_\\theta + \\vec{\\omega}_\\varphi$$
    <p>Труднощі полягають у тому, що ці три вектори-доданки природно спрямовані вздовж осей, які належать різним (проміжним) системам відліку. Для отримання рівнянь Ейлера необхідно спроектувати кожен із цих трьох векторів на єдиний **рухомий базис $xyz$**, жорстко зв'язаний із самим твердим тілом.</p>
  `,
  math: `
    <p><strong>1. Проектування компонент швидкості на зв'язані осі:</strong> Розглянемо напрямки ортових векторів для кожного з трьох поворотів:</p>
    <ul>
      <li>Вектор $\\vec{\\omega}_\\psi$ спрямований вздовж нерухомої лабораторної осі $Z$, його модуль дорівнює $\\dot{\\psi}$.</li>
      <li>Вектор \\\\(\\vec{\\omega}_\\theta\\\\) спрямований вздовж рухомої лінії вузлів $ON$, його модуль дорівнює $\\dot{\\theta}$.</li>
      <li>Вектор $\\vec{\\omega}_\\varphi$ спрямований вздовж власної, фінальної осі обертання тіла $z$, його модуль дорівнює $\\dot{\\varphi}$.</li>
    </ul>
    <p>Використовуючи геометричні перетворення та матриці поворотів для послідовного переходу до осей $x, y, z$, отримаємо проекції кожного з доданків:</p>
    $$\\omega_x = \\dot{\\psi}\\sin\\theta\\sin\\varphi + \\dot{\\theta}\\cos\\varphi$$
    $$\\omega_y = \\dot{\\psi}\\sin\\theta\\cos\\varphi - \\dot{\\theta}\\sin\\varphi$$
    $$\\omega_z = \\dot{\\psi}\\cos\\theta + \\dot{\\varphi}$$
    <p>Ця система трьох диференціальних рівнянь і називається <strong>кінематичними рівняннями Ейлера</strong>. Вони дозволяють, знаючи закон зміни кутів тіла з часом, знайти компоненти кутової швидкості у зв'язаній системі відліку.</p>
    
    <p><strong>2. Зворотні рівняння Ейлера:</strong> Якщо розв'язати цю систему відносно похідних кутів, отримаємо вирази, необхідні для інтегрування рівнянь руху в кутових координатах:</p>
    $$\\dot{\\theta} = \\omega_x\\cos\\varphi - \\omega_y\\sin\\varphi$$
    $$\\dot{\\psi} = \\frac{\\omega_x\\sin\\varphi + \\omega_y\\cos\\varphi}{\\sin\\theta}$$
    $$\\dot{\\varphi} = \\omega_z - (\\omega_x\\sin\\varphi + \\omega_y\\cos\\varphi)\\cot\\theta$$
    <p><em>Примітка:</em> При $\\theta \\to 0$ або $\\theta \\to \\pi$ у виразах виникає знаменник $\\sin\\theta = 0$ (математична сингулярність, відома як "блокування карданного підвісу"). Це вказує на те, що при збігу осей $Z$ та $z$ кути прецесії та власного обертання перестають бути незалежними.</p>
  `,
  figure: `
    Векторне розкладання кутової швидкості у зв'язаних осях.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g stroke="#484f58" stroke-width="1.5" fill="none">
          <line x1="200" y1="130" x2="200" y2="30" /> <text x="190" y="35" fill="#58a6ff" font-size="10" font-weight="bold">z</text>
          <line x1="200" y1="130" x2="290" y2="145" /> <text x="295" y="145" fill="#58a6ff" font-size="10" font-weight="bold">x (на нас)</text>
          <line x1="200" y1="130" x2="110" y2="145" /> <text x="95" y="145" fill="#58a6ff" font-size="10" font-weight="bold">y</text>
        </g>
        
        <line x1="200" y1="130" x2="270" y2="130" stroke="#3fb950" stroke-width="1.5" />
        <text x="275" y="132" fill="#3fb950" font-size="9">лінія вузлів ON</text>
        
        <line x1="200" y1="130" x2="230" y2="60" stroke="#ff7b72" stroke-width="1.5" marker-end="url(#arr-10-r)" />
        <text x="235" y="65" fill="#ff7b72" font-size="10">ω_ψ (dψ/dt)</text>
        
        <line x1="200" y1="130" x2="250" y2="130" stroke="#3fb950" stroke-width="2" marker-end="url(#arr-10-g)" />
        <text x="240" y="120" fill="#3fb950" font-size="10">ω_θ</text>
        
        <line x1="200" y1="130" x2="245" y2="45" stroke="#e8c96b" stroke-width="2.5" marker-end="url(#arr-10-y)" />
        <text x="250" y="40" fill="#e8c96b" font-size="11" font-weight="bold">ω (повна)</text>
        
        <defs>
          <marker id="arr-10-r" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#ff7b72" /></marker>
          <marker id="arr-10-g" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#3fb950" /></marker>
          <marker id="arr-10-y" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
        </defs>
      </svg>
    </div>
  `
},

11: {
  essence: `
    <p><strong>Імпульс, момент імпульсу та кінетична енергія АТТ:</strong> інтегральні динамічні характеристики абсолютно твердого тіла, отримані шляхом підсумовування (інтегрування) відповідних величин для кожної мікрочастинки (елемента маси $dm$) тіла з урахуванням кінематичного закону розподілу швидкостей Пуансо.</p>
    <ul>
      <li><strong>Повний імпульс АТТ ($\\mathbf{P}$):</strong> тривіально зводиться до руху центру мас: $\\mathbf{P} = M\\mathbf{v}_{\\text{cm}}$. Внутрішнє обертання навколо полюса не робить внеску в сумарний імпульс тіла.</li>
      <li><strong>Повний момент імпульсу ($\\mathbf{L}$):</strong> на відміну від матеріальної точки, вектор $\\mathbf{L}$ обертального руху АТТ у загальному випадку <strong>не є колінеарним</strong> вектору кутової швидкості $\\vec{\\omega}$. Напрямок моменту імпульсу залежить від розподілу маси всередині тіла і визначається лінійним тензорним перетворенням.</li>
      <li><strong>Кінетична енергія (Теорема Кеніга):</strong> складається з кінетичної енергії поступального руху всього тіла разом із центром мас та кінетичної енергії чистого обертального руху навколо миттєвої осі, що проходить через цей центр мас.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Момент імпульсу та виникнення тензора інерції:</strong> Розглянемо обертання тіла навколо нерухомого полюса (або ЦМ). Момент імпульсу системи точок за визначенням: $\\mathbf{L} = \\sum (\\mathbf{r}_a \\times \\mathbf{p}_a) = \\sum m_a \\left[ \\mathbf{r}_a \\times (\\vec{\\omega} \\times \\mathbf{r}_a) \\right]$. 
    <br>Розкриємо подвійний векторний добуток за формулою «бац мінус цаб» і перейдемо до компонентного запису:</p>
    $$L_i = \\sum_a m_a \\left( r_{a}^2 \\omega_i - r_{a,i} (r_{a,j} \\omega_j) \\right) = \\left[ \\sum_a m_a (r_a^2 \\delta_{ij} - r_{a,i} r_{a,j}) \\right] \\omega_j$$
    <p>Вираз у квадратних дужках залежить суто від розподілу геометрії мас і є компонентами <strong>Тензора моменту інерції $I_{ij}$</strong>. Таким чином, зв'язок між $\\mathbf{L}$ та $\\vec{\\omega}$ має вигляд:</p>
    $$L_i = I_{ij} \\omega_j \\quad \\Longleftrightarrow \\quad \\mathbf{L} = \\hat{I} \\vec{\\omega}$$
    
    <p><strong>2. Кінетична енергія обертання АТТ:</strong> Підставимо формулу Пуансо для швидкостей $\\mathbf{v}_a = \\vec{\\omega} \\times \\mathbf{r}_a$ у класичний вираз для кінетичної енергії системи точок $T = \\frac{1}{2}\\sum m_a v_a^2$:</p>
    $$T_{\\text{rot}} = \\frac{1}{2} \\sum_a m_a (\\vec{\\omega} \\times \\mathbf{r}_a) \\cdot (\\vec{\\omega} \\times \\mathbf{r}_a)$$
    <p>Використовуючи властивість циклічної перестановки векторів у мішаному добутку, перенесемо один вектор $\\vec{\\omega}$ на початок: $T_{\\text{rot}} = \\frac{1}{2} \\vec{\\omega} \\cdot \\sum_a \\left[ \\mathbf{r}_a \\times m_a (\\vec{\\omega} \\times \\mathbf{r}_a) \\right] = \\frac{1}{2} \\vec{\\omega} \\cdot \\mathbf{L}$.
    <br>Враховуючи, що $L_i = I_{ij}\\omega_j$, отримуємо остаточну квадратичну форму для енергії:</p>
    $$T_{\\text{rot}} = \\frac{1}{2} I_{ij} \\omega_i \\omega_j = \\frac{1}{2} (\\vec{\\omega} \\cdot \\hat{I} \\vec{\\omega})$$
    <p>У головних осях інерції тензор стає діагональним, і вирази суттєво спрощуються: $T_{\\text{rot}} = \\frac{1}{2}(I_1 \\omega_x^2 + I_2 \\omega_y^2 + I_3 \\omega_z^2)$.</p>
  `,
  figure: `
    Неколінеарність векторів моменту імпульсу L та кутової швидкості ω.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g transform="translate(200,75) rotate(25)">
          <ellipse cx="0" cy="0" rx="70" ry="30" fill="#1c2230" stroke="#30363d" stroke-width="1.5" />
          <line x1="-90" y1="0" x2="90" y2="0" stroke="#484f58" stroke-width="0.5" stroke-dasharray="4,4" />
          <text x="75" y="-5" fill="#7d8590" font-size="9">головна вісь інерції</text>
        </g>
        
        <circle cx="200" cy="75" r="4" fill="#ff7b72" />
        
        <line x1="200" y1="75" x2="200" y2="20" stroke="#e8c96b" stroke-width="2.5" marker-end="url(#arr-11-w)" />
        <text x="185" y="25" fill="#e8c96b" font-size="11" font-weight="bold">ω</text>
        
        <line x1="200" y1="75" x2="245" y2="30" stroke="#bc8cff" stroke-width="2" marker-end="url(#arr-11-l)" />
        <text x="250" y="30" fill="#bc8cff" font-size="11" font-weight="bold">L = Î·ω</text>
        
        <path d="M 200 45 A 35 35 0 0 1 223 48" stroke="#484f58" stroke-width="1" fill="none" />
        
        <defs>
          <marker id="arr-11-w" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
          <marker id="arr-11-l" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#bc8cff" /></marker>
        </defs>
      </svg>
    </div>
  `
},

12: {
  essence: `
    <p><strong>Тензор моменту інерції АТТ та його властивості:</strong> Тензор моменту інерції $I_{ij}$ є симетричним тензором другого рангу, який повністю характеризує інертні властивості абсолютно твердого тіла при обертальному русі відносно обраного полюса. У дискретному та неперервному представленнях його компоненти визначаються як:</p>
    $$I_{ij} = \\sum_a m_a (r_a^2 \\delta_{ij} - r_{a,i}r_{a,j}) = \\int_V \\rho(\\mathbf{r}) (r^2 \\delta_{ij} - x_i x_j) dV$$
    <p><strong>Головні властивості тензора інерції:</strong></p>
    <ul>
      <li><strong>Симетрія ($I_{ij} = I_{ji}$):</strong> Тензор містить лише 6 незалежних компонент. Діагональні елементи ($I_{xx}, I_{yy}, I_{zz}$) називаються <em>осьовими моментами інерції</em>, а позадіагональні ($I_{xy}, I_{xz}, I_{yz}$) — <em>відцентровими моментами інерції</em> (продуктами інерції).</li>
      <li><strong>Існування головних осей:</strong> Оскільки матриця $I_{ij}$ є дійсною та симетричною, її завжди можна звести до діагонального вигляду шляхом ортогонального повороту системи координат. Осі, в яких тензор є діагональним ($I_{ij} = 0$ при $i \\neq j$), називаються <strong>головними осями інерції</strong>, а відповідні значення $I_1, I_2, I_3$ — <strong>головними моментами інерції</strong>.</li>
      <li><strong>Теорема Гюйгенса-Штейнера:</strong> Тензор інерції $I_{ij}$ відносно довільного полюса пов'язаний із тензором інерції $I_{ij}^{\\text{cm}}$ відносно центру мас співвідношенням: $I_{ij} = I_{ij}^{\\text{cm}} + M(d^2 \\delta_{ij} - d_i d_j)$, де $\\mathbf{d}$ — вектор зсуву від ЦМ до нового полюса.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Класичні приклади розрахунку головних моментів інерції (відносно ЦМ):</strong></p>
    <ul>
      <li><strong>Тонкий однорідний стержень</strong> довжиною $l$ вздовж осі $x$:
      $$I_1 = 0, \\quad I_2 = I_3 = \\frac{1}{12}M l^2$$</li>
      <li><strong>Однорідний диск (циліндр)</strong> радіуса $R$ з віссю симетрії $z$:
      $$I_1 = I_2 = \\frac{1}{4}M R^2, \\quad I_3 = \\frac{1}{2}M R^2$$</li>
      <li><strong>Однорідна сфера (куля)</strong> радіуса $R$ (повна просторова симетрія):
      $$I_1 = I_2 = I_3 = \\frac{2}{5}M R^2$$</li>
    </ul>
    <p><strong>2. Еліпсоїд інерції:</strong> Якщо відкласти вздовж напрямку одиничного вектора обертання $\\mathbf{n}$ відрізок довжиною $1/\\sqrt{I_n}$ (де $I_n = I_{ij}n_i n_j$), то кінці цих відрізків опишуть замкнену поверхню другого порядку — <em>еліпсоїд інерції</em>: $I_1 x^2 + I_2 y^2 + I_3 z^2 = 1$. Геометрична форма цього еліпсоїда обернено відображає розподіл маси тіла.</p>
  `,
  figure: `
    Еліпсоїд інерції та головні осі абсолютно твердого тіла.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g stroke="#484f58" stroke-width="1" fill="none">
          <line x1="200" y1="75" x2="200" y2="15" stroke-dasharray="3,3" /> <text x="190" y="25" fill="#7d8590" font-size="10">z (I₃)</text>
          <line x1="200" y1="75" x2="310" y2="75" stroke-dasharray="3,3" /> <text x="315" y="80" fill="#7d8590" font-size="10">x (I₁)</text>
          <line x1="200" y1="75" x2="130" y2="120" stroke-dasharray="3,3" /> <text x="115" y="125" fill="#7d8590" font-size="10">y (I₂)</text>
        </g>
        
        <ellipse cx="200" cy="75" rx="65" ry="35" fill="none" stroke="#bc8cff" stroke-width="1.5" />
        <ellipse cx="200" cy="75" rx="65" ry="12" fill="none" stroke="#bc8cff" stroke-width="0.75" stroke-dasharray="2,2" />
        
        <line x1="200" y1="75" x2="245" y2="35" stroke="#e8c96b" stroke-width="2" marker-end="url(#arr-12-n)" />
        <text x="250" y="35" fill="#e8c96b" font-size="10" font-weight="bold">n (вісь обертання)</text>
        <text x="210" y="60" fill="#3fb950" font-size="9">R = 1/√I_n</text>
        
        <defs>
          <marker id="arr-12-n" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
        </defs>
      </svg>
    </div>
  `
},

13: {
  essence: `
    <p><strong>Динамічні рівняння Ейлера та їх властивості:</strong> Динамічні рівняння Ейлера є основними диференціальними рівняннями руху АТТ навколо нерухомої точки (або центру мас). Вони описують зміну вектора кутової швидкості $\\vec{\\omega}$ з часом під дією зовнішніх моментів сил.</p>
    <p><strong>Особливість виведення:</strong> Фундаментальний закон динаміки обертання $\\frac{d\\mathbf{L}}{dt} = \\mathbf{M}$ справедливий виключно у <em>нерухомій (лабораторній)</em> системі відліку. Проте в цій системі компоненти тензора інерції $I_{ij}(t)$ безперервно змінюються під час руху тіла, що робить аналітичне розв'язання майже неможливим. Для подолання цієї проблеми рівняння проектують на <strong>рухомі головні осі інерції $xyz$</strong>, жорстко зв'язані з тілом, де $I_1, I_2, I_3 = \\mathbf{const}$.</p>
  `,
  math: `
    <p><strong>1. Математичний вивід динамічних рівнянь:</strong> Зв'язок між похідною вектора у нерухомому просторі $(\\frac{d}{dt})_{\\text{space}}$ та у зв'язаній системі $(\\frac{d}{dt})_{\\text{body}}$ визначається кінематичним оператором: $(\\frac{d\\mathbf{A}}{dt})_{\\text{space}} = (\\frac{d\\mathbf{A}}{dt})_{\\text{body}} + \\vec{\\omega} \\times \\mathbf{A}$.</p>
    <p>Застосуємо це операторне співвідношення до вектора моменту імпульсу $\\mathbf{L}$:</p>
    $$\\left( \\frac{d\\mathbf{L}}{dt} \\right)_{\\text{space}} = \\left( \\frac{d\\mathbf{L}}{dt} \\right)_{\\text{body}} + \\vec{\\omega} \\times \\mathbf{L} = \\mathbf{M}$$
    <p>Перейдемо до компонентного запису в головних осях інерції, де $L_1 = I_1\\omega_1, L_2 = I_2\\omega_2, L_3 = I_3\\omega_3$. Враховуючи, що за визначенням АТТ $\\dot{I}_i \\equiv 0$, отримуємо систему <strong>динамічних рівнянь Ейлера</strong>:</p>
    $$I_1 \\dot{\\omega}_x + (I_3 - I_2) \\omega_y \\omega_z = M_x$$
    $$I_2 \\dot{\\omega}_y + (I_1 - I_3) \\omega_z \\omega_x = M_y$$
    $$I_3 \\dot{\\omega}_z + (I_2 - I_1) \\omega_x \\omega_y = M_z$$
    
    <p><strong>2. Фундаментальні властивості рівнянь Ейлера:</strong></p>
    <ul>
      <li><strong>Нелінійність:</strong> Рівняння містять перехресні добутки компонент кутових швидкостей ($\\omega_i \\omega_j$). Це робить систему інтегровною в елементарних функціях лише у трьох класичних випадках (випадки Ейлера-Поансо, Лагранжа-Пуассона та Ковалевської).</li>
      <li><strong>Гіроскопічний момент:</strong> Доданки вигляду $(I_k - I_j)\\omega_j\\omega_k$ відображають дію внутрішніх інерційних сил, які прагнуть перерозподілити момент імпульсу при обертанні навколо неосновних осей симетрії тіла.</li>
    </ul>
  `,
  figure: `
    Трансформація похідної вектора L між лабораторною та рухомою системами.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g stroke="#30363d" stroke-width="1" fill="none">
          <line x1="60" y1="120" x2="60" y2="40" />
          <line x1="60" y1="120" x2="140" y2="120" />
          <text x="55" y="35" fill="#30363d" font-size="9">Z_lab</text>
        </g>
        
        <g stroke-width="1.5" fill="none">
          <line x1="220" y1="120" x2="220" y2="30" stroke="#58a6ff" /> 
          <text x="210" y="25" fill="#58a6ff" font-size="10">z_body</text>
          <line x1="220" y1="120" x2="320" y2="120" stroke="#58a6ff" /> 
          <text x="325" y="125" fill="#58a6ff" font-size="10">x_body</text>
          
          <line x1="220" y1="120" x2="270" y2="50" stroke="#e8c96b" stroke-width="2.5" marker-end="url(#arr-13-w)" />
          <text x="275" y="45" fill="#e8c96b" font-size="10" font-weight="bold">ω</text>
          
          <line x1="220" y1="120" x2="290" y2="90" stroke="#3fb950" stroke-width="2" marker-end="url(#arr-13-g)" />
          <text x="285" y="105" fill="#3fb950" font-size="9" font-weight="bold">ω × L (зміна орбіти)</text>
        </g>
        
        <defs>
          <marker id="arr-13-w" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
          <marker id="arr-13-g" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#3fb950" /></marker>
        </defs>
      </svg>
    </div>
  `
},

14: {
  essence: `
    <p><strong>Вільне обертання АТТ (Обертання за інерцією):</strong> Розглядається рух абсолютно твердого тіла навколо нерухомої точки (або центру мас) за повної відсутності зовнішніх моментів сил ($\\mathbf{M} = 0$). У цьому випадку інтегралами руху є повна кінетична енергія $T = \\text{const}$ та вектор моменту імпульсу в лабораторній системі $\\mathbf{L} = \\text{const}$.</p>
    <p>Динамічні рівняння Ейлера для вільного руху стають автономними й нелінійними:</p>
    $$I_1 \\dot{\\omega}_x + (I_3 - I_2) \\omega_y \\omega_z = 0$$
    $$I_2 \\dot{\\omega}_y + (I_1 - I_3) \\omega_z \\omega_x = 0$$
    $$I_3 \\dot{\\omega}_z + (I_2 - I_1) \\omega_x \\omega_y = 0$$
    <p><strong>Аналіз стійкості (Теорема обертання тензора):</strong> Вільне обертання навколо головних осей, що відповідають максимальному ($I_{\\text{max}}$) та мінімальному ($I_{\\text{min}}$) моментам інерції, є <strong>строго стійким</strong>. Обертання навколо проміжної осі ($I_{\\text{mid}}$) є <strong>нестійким</strong> — щонайменше збурення призводить до хаотичного перекидання осі тіла (фізичний феномен, відомий як <em>ефект Джанібекова</em>).</p>
  `,
  math: `
    <p><strong>1. Регулярна прецесія симетричного дзиґи:</strong> Розглянемо динамічно симетричне тіло, у якого два головні моменти інерції збігаються: $I_1 = I_2 \\neq I_3$ (наприклад, однорідний циліндр або диск). Підставимо цю умову в третє рівняння Ейлера:</p>
    $$I_3 \\dot{\\omega}_z + (I_1 - I_1) \\omega_x \\omega_y = 0 \\quad \\Rightarrow \\quad \\dot{\\omega}_z = 0 \\quad \\Rightarrow \\quad \\omega_z = \\omega_3 = \\text{const}$$
    <p>Власна кутова швидкість уздовж осі симетрії є постійною. Перепишемо перші два рівняння, увівши постійну частоту $\\Omega_p = \\omega_3 \\frac{I_3 - I_1}{I_1}$:</p>
    $$\\dot{\\omega}_x + \\Omega_p \\omega_y = 0, \\quad \\dot{\\omega}_y - \\Omega_p \\omega_x = 0$$
    <p>Диференціюванням система зводиться до гармонічного осцилятора: $\\ddot{\\omega}_x + \\Omega_p^2 \\omega_x = 0$. Її розв'язок описує рівномірне обертання вектора кутової швидкості навколо осі симетрії тіла з частотою $\\Omega_p$:</p>
    $$\\omega_x(t) = \\omega_\\perp \\cos(\\Omega_p t + \\alpha), \\quad \\omega_y(t) = \\omega_\\perp \\sin(\\Omega_p t + \\alpha)$$
    <p>Цей рух називається <strong>вільною регулярною прецесією</strong>. Кінець вектора $\\vec{\\omega}$ описує в просторі конус навколо нерухомого вектора моменту імпульсу $\\mathbf{L}$ (геометрична інтерпретація Пуансо через конуси).</p>
  `,
  figure: `
    Вільна регулярна прецесія симетричного тензора обертання.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="160" viewBox="0 0 400 160" class="bg-gray-950 rounded border border-gray-800">
        <line x1="200" y1="140" x2="200" y2="30" stroke="#bc8cff" stroke-width="2.5" marker-end="url(#arr-14-l)" />
        <text x="180" y="25" fill="#bc8cff" font-size="11" font-weight="bold">L (const вісь)</text>
        
        <ellipse cx="200" cy="50" rx="40" ry="12" fill="none" stroke="#484f58" stroke-dasharray="3,3" />
        
        <g>
          <animateTransform attributeName="transform" type="rotate" from="0 200 140" to="360 200 140" dur="4s" repeatCount="indefinite" />
          
          <line x1="200" y1="140" x2="240" y2="50" stroke="#58a6ff" stroke-width="1.5" />
          <text x="245" y="45" fill="#58a6ff" font-size="9">вісь z</text>
          
          <line x1="200" y1="140" x2="220" y2="50" stroke="#e8c96b" stroke-width="2" marker-end="url(#arr-14-w)" />
          <text x="215" y="35" fill="#e8c96b" font-size="10" font-weight="bold">ω</text>
        </g>
        
        <defs>
          <marker id="arr-14-l" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#bc8cff" /></marker>
          <marker id="arr-14-w" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
        </defs>
      </svg>
    </div>
  `
},

15: {
  essence: `
    <p><strong>Рух зі зв'язками. Рівняння Лагранжа першого роду (Рівняння з множниками зв'язків):</strong> розглядає рух механічної системи, на координати та швидкості точок якої накладено просторові або кінематичні обмеження — <strong>зв'язки</strong>.</p>
    <ul>
      <li><strong>Голономні зв'язки:</strong> геометричні обмеження, що виражаються рівняннями алгебраїчного вигляду між координатами точок та часом: $f_\\alpha(\\mathbf{r}_1, \\mathbf{r}_2, ..., \\mathbf{r}_N, t) = 0$.</li>
      <li><strong>Склерономні та реономні:</strong> стаціонарні (не залежать від часу явно) та нестаціонарні (залежать від $t$) зв'язки відповідно.</li>
    </ul>
    <p><strong>Принцип звільнення від зв'язків:</strong> Дія зв'язків на систему замінюється введенням невідомих наперед <strong>реакцій зв'язків $\\mathbf{R}_a$</strong>. Тоді рівняння Ньютона набувають вигляду $m_a \\ddot{\\mathbf{r}}_a = \\mathbf{F}_a + \\mathbf{R}_a$. Головний недолік — кількість невідомих реакцій перевищує кількість рівнянь руху.</p>
    <p><strong>Рівняння Лагранжа 1-го роду</strong> розв'язують цю проблему для ідеальних зв'язків, виражаючи вектори реакцій $\\mathbf{R}_a$ через градієнти поверхонь зв'язків та скалярні <em>невизначені множники Лагранжа</em> $\\lambda_\\alpha(t)$.</p>
  `,
  math: `
    <p><strong>1. Постулат ідеальності зв'язків (Принцип Даламбера-Лагранжа):</strong> Зв'язки називаються <em>ідеальними</em>, якщо сумарна віртуальна робота їхніх реакцій на будь-яких віртуальних (миттєвих можливих) переміщеннях системи $\\delta\\mathbf{r}_a$ дорівнює нулю (відсутнє кулонівське тертя об поверхню обмеження):</p>
    $$\\sum_{a=1}^N \\mathbf{R}_a \\cdot \\delta\\mathbf{r}_a = 0$$
    <p>Варіюючи рівняння голономних зв'язків $f_\\alpha(\\mathbf{r}_a, t) = 0$, отримаємо геометричну умову для можливих переміщень: $\\sum_a \\frac{\\partial f_\\alpha}{\\partial \\mathbf{r}_a} \\cdot \\delta\\mathbf{r}_a = 0$. Згідно з методом множників Лагранжа, вектор реакції є лінійною комбінацією градієнтів функцій зв'язку:</p>
    $$\\mathbf{R}_a = \\sum_{\\alpha=1}^k \\lambda_\\alpha \\frac{\\partial f_\\alpha}{\\partial \\mathbf{r}_a}$$
    
    <p><strong>2. Повна система рівнянь Лагранжа першого роду:</strong> Підставляючи вираз для реакції у другий закон Ньютона, отримуємо замкнену систему диференціально-алгебраїчних рівнянь (ДАУ):</p>
    $$m_a \\ddot{\\mathbf{r}}_a = \\mathbf{F}_a + \\sum_{\\alpha=1}^k \\lambda_\\alpha \\frac{\\partial f_\\alpha}{\\partial \\mathbf{r}_a}, \\quad a = 1, ..., N$$
    $$f_\\alpha(\\mathbf{r}_1, ..., \\mathbf{r}_N, t) = 0, \\quad \\alpha = 1, ..., k$$
    <p><strong>Головна перевага методу:</strong> Рівняння дозволяють одночасно знайти як закон руху системи $\\mathbf{r}_a(t)$, так і величину сил реакцій зв'язків через знайдені множники $\\lambda_\\alpha(t)$ (наприклад, силу натягу нитки математичного маятника або силу тиску частинки на сферу).</p>
  `,
  figure: `
    Формування сили реакції ідеального зв'язку через градієнт поверхні.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <path d="M 50 120 Q 200 40 350 100" fill="none" stroke="#484f58" stroke-width="2" />
        <text x="60" y="80" fill="#7d8590" font-size="10">Поверхня зв'язку f(r) = 0</text>
        
        <circle cx="185" cy="73" r="5" fill="#bc8cff" />
        
        <line x1="185" y1="73" x2="245" y2="60" stroke="#3fb950" stroke-width="1.5" marker-end="url(#arr-15-g)" />
        <text x="235" y="52" fill="#3fb950" font-size="10">δr (віртуальне)</text>
        
        <line x1="185" y1="73" x2="155" y2="25" stroke="#ff7b72" stroke-width="2" marker-end="url(#arr-15-r)" />
        <text x="110" y="25" fill="#ff7b72" font-size="10" font-weight="bold">R = λ·∇f (нормаль)</text>
        
        <path d="M 178 62 L 188 56 L 195 67" fill="none" stroke="#484f58" stroke-width="0.75" />
        
        <defs>
          <marker id="arr-15-g" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#3fb950" /></marker>
          <marker id="arr-15-r" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#ff7b72" /></marker>
        </defs>
      </svg>
    </div>
  `
},

16: {
  essence: `
    <p><strong>Рівняння Лагранжа другого роду. Функція Лагранжа:</strong> являють собою замкнену систему диференціальних рівнянь руху другого порядку, сформульовану в <strong>узагальнених координатах</strong> ($q_1, q_2, ..., q_s$), де $s = 3N - k$ — кількість ступенів вільності системи. Цей підхід дозволяє повністю виключити з розгляду сили реакцій ідеальних зв'язків.</p>
    <p><strong>Функція Лагранжа (Лагранжіан $L$):</strong> Для потенціальних систем функція Лагранжа визначається як різниця між кінетичною енергією системи $T$ та її потенціальною енергією $U$:</p>
    $$L(q, \\dot{q}, t) = T(q, \\dot{q}, t) - U(q, t)$$
    <p>Лагранжіан є скалярною функцією, що повністю задає динамічний стан системи у конфігураційному просторі. Рівняння руху (рівняння Лагранжа 2-го роду) мають вигляд:</p>
    $$\\frac{d}{dt}\\left(\\frac{\\partial L}{\\partial \\dot{q}_i}\\right) - \\frac{\\partial L}{\\partial q_i} = 0, \\quad i = 1, 2, ..., s$$
    <p>Тут $p_i = \\frac{\\partial L}{\\partial \\dot{q}_i}$ називається <em>узагальненим імпульсом</em>, а $Q_i = \\frac{\\partial L}{\\partial q_i}$ — <em>узагальненою силою</em>.</p>
  `,
  math: `
    <p><strong>1. Строгий вивід рівнянь Лагранжа 2-го роду з принципу Даламбера-Лагранжа:</strong></p>
    <p>Запишемо принцип Даламбера-Лагранжа для системи $N$ точок з ідеальними зв'язками: $\\sum_{a=1}^N (m_a \\ddot{\\mathbf{r}}_a - \\mathbf{F}_a) \\cdot \\delta\\mathbf{r}_a = 0$. Перейдемо від декартових радіус-векторів $\\mathbf{r}_a(q_1, ..., q_s, t)$ до узагальнених координат за допомогою диференціювання:</p>
    $$\\delta\\mathbf{r}_a = \\sum_{i=1}^s \\frac{\\partial \\mathbf{r}_a}{\\partial q_i} \\delta q_i, \\quad \\mathbf{v}_a = \\dot{\\mathbf{r}}_a = \\sum_{i=1}^s \\frac{\\partial \\mathbf{r}_a}{\\partial q_i} \\dot{q}_i + \\frac{\\partial \\mathbf{r}_a}{\\partial t}$$
    <p>Звідси випливають дві важливі кінематичні тотожності («правило скорочення крапок»): $\\frac{\\partial \\mathbf{v}_a}{\\partial \\dot{q}_i} = \\frac{\\partial \\mathbf{r}_a}{\\partial q_i}$ та $\\frac{d}{dt}\\left(\\frac{\\partial \\mathbf{r}_a}{\\partial q_i}\\right) = \\frac{\\partial \\mathbf{v}_a}{\\partial q_i}$. Перетворимо доданок з прискоренням:</p>
    $$\\sum_a m_a \\ddot{\\mathbf{r}}_a \\cdot \\frac{\\partial \\mathbf{r}_a}{\\partial q_i} = \\sum_a m_a \\frac{d}{dt}(\\mathbf{v}_a) \\cdot \\frac{\\partial \\mathbf{v}_a}{\\partial \\dot{q}_i} = \\frac{d}{dt}\\left[ \\sum_a m_a \\mathbf{v}_a \\cdot \\frac{\\partial \\mathbf{v}_a}{\\partial \\dot{q}_i} \\right] - \\sum_a m_a \\mathbf{v}_a \\cdot \\frac{d}{dt}\\left(\\frac{\\partial \\mathbf{v}_a}{\\partial \\dot{q}_i}\\right)$$
    <p>Враховуючи, що кінетична енергія $T = \\frac{1}{2}\\sum m_a v_a^2$, цей вираз згортається у: $\\frac{d}{dt}\\left(\\frac{\\partial T}{\\partial \\dot{q}_i}\\right) - \\frac{\\partial T}{\\partial q_i}$.
    <br>Робота активних потенціальних сил дає: $\\sum_a \\mathbf{F}_a \\cdot \\frac{\\partial \\mathbf{r}_a}{\\partial q_i} = -\\frac{\\partial U}{\\partial q_i}$. Оскільки $U$ не залежить від узагальнених швидкостей ($\\frac{\\partial U}{\\partial \\dot{q}_i} = 0$), об'єднуємо $T$ і $U$ під знак похідної, отримуючи шукане рівняння:</p>
    $$\\frac{d}{dt}\\left(\\frac{\\partial (T-U)}{\\partial \\dot{q}_i}\\right) - \\frac{\\partial (T-U)}{\\partial q_i} = 0 \\quad \\Rightarrow \\quad \\frac{d}{dt}\\left(\\frac{\\partial L}{\\partial \\dot{q}_i}\\right) - \\frac{\\partial L}{\\partial q_i} = 0$$
  `,
  figure: `
    Перехід від декартового простору сил до конфігураційного простору узагальнених координат.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g transform="translate(10, 0)">
          <text x="20" y="25" fill="#7d8590" font-size="10" font-weight="bold">Декартовий простір (3N координат)</text>
          <line x1="30" y1="120" x2="130" y2="120" stroke="#484f58" stroke-width="1" marker-end="url(#arr-16-grey)" />
          <line x1="30" y1="120" x2="30" y2="40" stroke="#484f58" stroke-width="1" marker-end="url(#arr-16-grey)" />
          <circle cx="70" cy="80" r="4" fill="#ff7b72" />
          <line x1="70" y1="80" x2="110" y2="60" stroke="#ff7b72" stroke-width="1.5" marker-end="url(#arr-16-red)" />
          <text x="112" y="58" fill="#ff7b72" font-size="9">F_активна</text>
          <line x1="70" y1="80" x2="40" y2="55" stroke="#58a6ff" stroke-width="1.5" marker-end="url(#arr-16-blue)" />
          <text x="15" y="50" fill="#58a6ff" font-size="9">R_реакція (Складно!)</text>
        </g>
        
        <g stroke="#3fb950" stroke-width="2" fill="none">
          <line x1="165" y1="80" x2="215" y2="80" marker-end="url(#arr-16-green)" />
          <text x="160" y="100" fill="#3fb950" font-size="9">Параметризація q_i</text>
        </g>
        
        <g transform="translate(210, 0)">
          <text x="20" y="25" fill="#bc8cff" font-size="10" font-weight="bold">Конфігураційний простір (s вимірів)</text>
          <path d="M 40 110 Q 80 50 140 70" fill="none" stroke="#bc8cff" stroke-width="2" />
          <circle cx="88" cy="74" r="5" fill="#bc8cff" />
          <text x="98" y="74" fill="#e8c96b" font-size="10" font-weight="bold">L = T - U</text>
          <text x="40" y="130" fill="#7d8590" font-size="9">Один скаляр замість всіх векторів сил</text>
        </g>
        
        <defs>
          <marker id="arr-16-grey" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#484f58" /></marker>
          <marker id="arr-16-red" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#ff7b72" /></marker>
          <marker id="arr-16-blue" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#58a6ff" /></marker>
          <marker id="arr-16-green" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#3fb950" /></marker>
        </defs>
      </svg>
    </div>
  `
},

17: {
  essence: `
    <p><strong>Калібрувальна (градієнтна) інваріантність рівнянь Лагранжа:</strong> фундаментальна властивість рівнянь руху, яка стверджує, що динаміка системи (а отже, і вигляд диференціальних рівнянь другого роду) не змінюється при додаванні до лагранжіана повної похідної за часом від довільної однозначної скалярної функції координат і часу.</p>
    <p>Якщо здійснити «калібрувальне перетворення» функції Лагранжа:</p>
    $$L'(q, \\dot{q}, t) = L(q, \\dot{q}, t) + \\frac{d}{dt}F(q, t)$$
    <p>то траєкторії руху механічної системи, отримані з $L'$ та $L$, будуть <strong>абсолютно тотожними</strong>. Ця властивість відображає неоднозначність визначення лагранжіана і грає ключову роль при описі взаємодії частинок із зовнішніми калібрувальними полями (наприклад, електромагнітними).</p>
  `,
  math: `
    <p><strong>1. Математичне доведення інваріантності:</strong></p>
    <p>Нехай $L' = L + \\frac{dF}{dt}$. Розпишемо повну похідну функції $F(q, t)$ за ланцюговим правилом: $\\frac{dF}{dt} = \\sum_j \\frac{\\partial F}{\\partial q_j}\\dot{q}_j + \\frac{\\partial F}{\\partial t}$.
    <br>Підставимо калібрований лагранжіан $L'$ у ліву частину оператора Лагранжа:</p>
    $$\\frac{d}{dt}\\left(\\frac{\\partial L'}{\\partial \\dot{q}_i}\\right) - \\frac{\\partial L'}{\\partial q_i} = \\left[ \\frac{d}{dt}\\left(\\frac{\\partial L}{\\partial \\dot{q}_i}\\right) - \\frac{\\partial L}{\\partial q_i} \\right] + \\left[ \\frac{d}{dt}\\left(\\frac{\\partial}{\\partial \\dot{q}_i}\\left(\\frac{dF}{dt}\\right)\\right) - \\frac{\\partial}{\\partial q_i}\\left(\\frac{dF}{dt}\\right) \\right]$$
    <p>Обчислимо окремо вирази у других квадратних дужках. Оскільки $\\frac{dF}{dt}$ лінійно залежить від узагальнених швидкостей $\\dot{q}$, маємо: $\\frac{\\partial}{\\partial \\dot{q}_i}\\left(\\frac{dF}{dt}\\right) = \\frac{\\partial F}{\\partial q_i}$.
    <br>Тоді перший доданок перетворюється на: $\\frac{d}{dt}\\left(\\frac{\\partial F}{\\partial q_i}\\right) = \\sum_j \\frac{\\partial^2 F}{\\partial q_j \\partial q_i}\\dot{q}_j + \\frac{\\partial^2 F}{\\partial t \\partial q_i}$.</p>
    <p>Другий доданок дає: $\\frac{\\partial}{\\partial q_i}\\left(\\frac{dF}{dt}\\right) = \\sum_j \\frac{\\partial^2 F}{\\partial q_i \\partial q_j}\\dot{q}_j + \\frac{\\partial^2 F}{\\partial q_i \\partial t}$.
    <br>Внаслідок рівності мішаних похідних (теорема Клеро-Шварца): $\\frac{\\partial^2 F}{\\partial q_j \\partial q_i} = \\frac{\\partial^2 F}{\\partial q_i \\partial q_j}$ та $\\frac{\\partial^2 F}{\\partial t \\partial q_i} = \\frac{\\partial^2 F}{\\partial q_i \\partial t}$. Таким чином, додаткові члени взаємно знищуються:</p>
    $$\\frac{d}{dt}\\left(\\frac{\\partial}{\\partial \\dot{q}_i}\\left(\\frac{dF}{dt}\\right)\\right) - \\frac{\\partial}{\\partial q_i}\\left(\\frac{dF}{dt}\\right) \\equiv 0 \\quad \\Rightarrow \\quad \\frac{d}{dt}\\left(\\frac{\\partial L'}{\\partial \\dot{q}_i}\\right) - \\frac{\\partial L'}{\\partial q_i} = \\frac{d}{dt}\\left(\\frac{\\partial L}{\\partial \\dot{q}_i}\\right) - \\frac{\\partial L}{\\partial q_i} = 0$$
    <p><strong>2. Варіаційне обґрунтування (Принцип Гамільтона):</strong> Дія системи за визначенням: $S' = \\int_{t_1}^{t_2} L' dt = \\int_{t_1}^{t_2} L dt + \\int_{t_1}^{t_2} \\frac{dF}{dt} dt = S + F(q(t_2), t_2) - F(q(t_1), t_1)$. Оскільки на кінцях інтегрування варіації координат дорівнюють нулю ($\\delta q(t_1) = \\delta q(t_2) = 0$), варіація додаткового члена повністю зникає: $\\delta S' \\equiv \\delta S = 0$. Траєкторії екстремуму дії не змінюються.</p>
  `,
  figure: `
    Варіаційна стійкість екстремальної траєкторії при калібрувальному зсуві дії.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <circle cx="80" cy="100" r="4" fill="#58a6ff" /> <text x="65" y="115" fill="#58a6ff" font-size="10">q(t₁)</text>
        <circle cx="320" cy="50" r="4" fill="#58a6ff" /> <text x="325" y="65" fill="#58a6ff" font-size="10">q(t₂)</text>
        
        <path d="M 80 100 Q 200 40 320 50" fill="none" stroke="#e8c96b" stroke-width="2.5" />
        <text x="180" y="35" fill="#e8c96b" font-size="10" font-weight="bold">Траєкторія руху (δS = 0)</text>
        
        <path d="M 80 100 Q 200 70 320 50" fill="none" stroke="#484f58" stroke-width="1" stroke-dasharray="3,3" />
        <path d="M 80 100 Q 200 15 320 50" fill="none" stroke="#484f58" stroke-width="1" stroke-dasharray="3,3" />
        
        <g transform="translate(0, 10)" opacity="0.3">
          <path d="M 80 100 Q 200 40 320 50" fill="none" stroke="#ff7b72" stroke-width="1.5" />
          <text x="210" y="85" fill="#ff7b72" font-size="9">Зсув контуру на dF/dt</text>
        </g>
        
        <text x="35" y="140" fill="#7d8590" font-size="9">Значення дії S змінюється на константу, але її мінімум лишається на місці</text>
      </svg>
    </div>
  `
},

18: {
  essence: `
    <p><strong>Функція Лагранжа для зарядів в електромагнітному полі:</strong> описує рух частинки маси $m$ із зарядом $e$ у зовнішньому електромагнітному полі, заданому скалярним потенціалом $\\phi(\\mathbf{r}, t)$ та векторним потенціалом $\\mathbf{A}(\\mathbf{r}, t)$.</p>
    <p>Оскільки сила Лоренца $\\mathbf{F} = e\\mathbf{E} + e\\left[\\mathbf{v} \\times \\mathbf{B}\\right]$ явно залежить від швидкості частинки, вона не є чисто потенціальною силою. Для опису такої системи вводиться <strong>узагальнений (швидкісний) потенціал $U^*(\\mathbf{r}, \\mathbf{v}, t)$</strong>, а функція Лагранжа набуває вигляду:</p>
    $$L(\\mathbf{r}, \\mathbf{v}, t) = T - U^* = \\frac{m v^2}{2} - e\\phi + e(\\mathbf{A} \\cdot \\mathbf{v})$$
    <p><strong>Калібрувальний зв'язок:</strong> Це рівняння безпосередньо ілюструє попередню тему. Калібрувальне перетворення потенціалів поля $\\mathbf{A}' = \\mathbf{A} + \\nabla f$, $\\phi' = \\phi - \\frac{\\partial f}{\\partial t}$ змінює лагранжіан рівно на повну похідну за часом: $L' = L + e\\frac{df}{dt}$, що підтверджує інваріантність рівнянь руху.</p>
  `,
  math: `
    <p><strong>1. Доведення: Отримання сили Лоренца з рівнянь Лагранжа:</strong></p>
    <p>Перевіримо, чи збігаються рівняння Лагранжа для $L = \\frac{1}{2}m v^2 - e\\phi + e A_k v_k$ із другим законом Ньютона. Обчислимо узагальнений імпульс (канонічний імпульс заряду в полі):</p>
    $$p_i = \\frac{\\partial L}{\\partial v_i} = m v_i + e A_i \\quad \\Rightarrow \\quad \\mathbf{p} = m\\mathbf{v} + e\\mathbf{A}$$
    <p>Тепер знайдемо повну похідну за часом від узагальненого імпульсу:</p>
    $$\\frac{d}{dt}\\left(\\frac{\\partial L}{\\partial v_i}\\right) = m \\dot{v}_i + e \\frac{dA_i}{dt} = m \\dot{v}_i + e \\left( \\frac{\\partial A_i}{\\partial t} + \\sum_j \\frac{\\partial A_i}{\\partial x_j} v_j \\right)$$
    <p>Обчислимо узагальнену силу (просторову похідну лагранжіана):</p>
    $$\\frac{\\partial L}{\\partial x_i} = -e \\frac{\\partial \\phi}{\\partial x_i} + e \\sum_j \\frac{\\partial A_j}{\\partial x_i} v_j$$
    <p>Підставимо ці вирази у рівняння Лагранжа $\\frac{d}{dt}\\left(\\frac{\\partial L}{\\partial v_i}\\right) - \\frac{\\partial L}{\\partial x_i} = 0$:</p>
    $$m \\dot{v}_i = -e \\left( \\frac{\\partial \\phi}{\\partial x_i} + \\frac{\\partial A_i}{\\partial t} \\right) + e \\sum_j v_j \\left( \\frac{\\partial A_j}{\\partial x_i} - \\frac{\\partial A_i}{\\partial x_j} \\right)$$
    <p>Згадуючи визначення напруженостей через потенціали: $\\mathbf{E} = -\\nabla \\phi - \\frac{\\partial \\mathbf{A}}{\\partial t}$ та тензор Максвелла $B_k = (\\nabla \\times \\mathbf{A})_k$, де $\\left(\\frac{\\partial A_j}{\\partial x_i} - \\frac{\\partial A_i}{\\partial x_j}\\right) v_j = \\left[\\mathbf{v} \\times (\\nabla \\times \\mathbf{A})\\right]_i$, отримуємо класичне векторне рівняння Лоренца:</p>
    $$m \\mathbf{a} = e\\mathbf{E} + e\\left[\\mathbf{v} \\times \\mathbf{B}\\right]$$
  `,
  figure: `
    Канонічний імпульс заряду p як векторна сума кінетичного та польового внесків.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <path d="M 50 130 C 120 100, 180 40, 320 60" fill="none" stroke="#484f58" stroke-width="1" stroke-dasharray="3,3" />
        
        <circle cx="170" cy="73" r="5" fill="#ff7b72" />
        <text x="165" y="90" fill="#ff7b72" font-size="10" font-weight="bold">q, m</text>
        
        <line x1="170" y1="73" x2="260" y2="45" stroke="#e8c96b" stroke-width="2" marker-end="url(#arr-18-y)" />
        <text x="220" y="38" fill="#e8c96b" font-size="10">p_кінетичний = mv</text>
        
        <line x1="260" y1="45" x2="290" y2="105" stroke="#58a6ff" stroke-width="1.5" marker-end="url(#arr-18-b)" />
        <text x="285" y="85" fill="#58a6ff" font-size="10">eA (поле)</text>
        
        <line x1="170" y1="73" x2="290" y2="105" stroke="#bc8cff" stroke-width="2.5" marker-end="url(#arr-18-p)" />
        <text x="210" y="115" fill="#bc8cff" font-size="11" font-weight="bold">p = mv + eA</text>
        
        <defs>
          <marker id="arr-18-y" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
          <marker id="arr-18-b" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#58a6ff" /></marker>
          <marker id="arr-18-p" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#bc8cff" /></marker>
        </defs>
      </svg>
    </div>
  `
},

19: {
  essence: `
    <p><strong>Функція Лагранжа для АТТ. Умови кочення:</strong> Параметризація руху твердого тіла в аналітичній механіці зазвичай здійснюється за допомогою 6 узагальнених координат: 3 декартових координат центру мас $(X_c, Y_c, Z_c)$ та 3 кутів Ейлера $(\\psi, \\theta, \\varphi)$ для орієнтації.</p>
    <p>Згідно з теоремою Кеніга, лагранжіан вільного АТТ у полі тяжіння має вигляд:</p>
    $$L = T_{\\text{trans}} + T_{\\text{rot}} - U = \\frac{1}{2} M (\\dot{X}_c^2 + \\dot{Y}_c^2 + \\dot{Z}_c^2) + \\frac{1}{2}(I_1 \\omega_1^2 + I_2 \\omega_2^2 + I_3 \\omega_3^2) - M g Z_c$$
    <p>Тут компоненти $\\omega_i$ виражаються через похідні кутів Ейлера за допомогою <em>кінематичних рівнянь Ейлера</em> (питання №10).</p>
    <p><strong>Умови кочення (Зв'язки кочення без проковзування):</strong> Коли тіло котиться по поверхні, виникає кінематичне обмеження: <strong>швидкість точки дотику тіла з поверхнею $\\mathbf{v}_P$ строго дорівнює нулю</strong>:</p>
    $$\\mathbf{v}_P = \\mathbf{v}_c + \\vec{\\omega} \\times \\mathbf{R} = 0$$
    <p>Це обмеження пов'язує лінійні швидкості центру мас із кутовими швидкостями обертання. Оскільки цей вираз містить швидкості у диференціальній (неінтегровній) формі, кочення без проковзування є класичним прикладом <strong>неголономного зв'язку</strong>.</p>
  `,
  math: `
    <p><strong>1. Кінематичний аналіз на прикладі кочення однорідного диска:</strong></p>
    <p>Нехай однорідний вертикальний диск радіуса $R$ котиться по горизонтальній осі $X$. Його положення задається координатою ЦМ $X_c$ та кутом власного обертання $\\varphi$. Умова кочення без проковзування дає векторну тотожність: $v_c - \\omega R = 0$. У диференціалах: $dX_c - R d\\varphi = 0$.
    <br>Цей зв'язок є лінійним відносно швидкостей: $\\dot{X}_c = R \\dot{\\varphi}$. Оскільки його можна проінтегрувати безпосередньо ($X_c = R\\varphi + C$), цей конкретний зв'язок для одновимірного кочення є <em>голономним</em>, що зменшує кількість ступенів вільності з 2 до 1.</p>
    <p>Лагранжіан такого диска ($I = \\frac{1}{2}MR^2$):</p>
    $$L = T_{\\text{trans}} + T_{\\text{rot}} = \\frac{1}{2}M\\dot{X}_c^2 + \\frac{1}{2}I\\dot{\\varphi}^2 = \\frac{1}{2}M(R\\dot{\\varphi})^2 + \\frac{1}{4}MR^2\\dot{\\varphi}^2 = \\frac{3}{4}M R^2 \\dot{\\varphi}^2$$
    <p><strong>2. Двовимірне кочення Кулі (чиста неголономність):</strong> При коченні кулі по площині $XY$ умови мають вигляд $\\dot{X}_c = R\\omega_y$, $\\dot{Y}_c = -R\\omega_x$. Спроба інтегрування цих рівнянь веде до пфаффових форм, які не мають глобального інтегрального аналога в координатах. Для розв'язання таких задач використовують рівняння Лагранжа з множниками або рівняння Рауса/Аппеля.</p>
  `,
  figure: `
    Розподіл швидкостей АТТ при коченні без проковзування через миттєвий центр швидкостей P.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <line x1="50" y1="130" x2="350" y2="130" stroke="#484f58" stroke-width="2" />
        
        <circle cx="200" cy="70" r="60" fill="none" stroke="#58a6ff" stroke-width="1.5" />
        
        <circle cx="200" cy="70" r="4" fill="#ff7b72" />
        <line x1="200" y1="70" x2="280" y2="70" stroke="#ff7b72" stroke-width="2" marker-end="url(#arr-19-r)" />
        <text x="240" y="62" fill="#ff7b72" font-size="10" font-weight="bold">v_c = ωR</text>
        <text x="185" y="65" fill="#7d8590" font-size="9">C (ЦМ)</text>
        
        <line x1="200" y1="10" x2="360" y2="10" stroke="#e8c96b" stroke-width="1.5" marker-end="url(#arr-19-y)" />
        <text x="280" y="25" fill="#e8c96b" font-size="10">v_top = 2v_c</text>
        
        <circle cx="200" cy="130" r="4" fill="#3fb950" />
        <text x="175" y="142" fill="#3fb950" font-size="10" font-weight="bold">P (v_P = 0)</text>
        
        <path d="M 170 30 A 45 45 0 0 1 230 30" fill="none" stroke="#bc8cff" stroke-width="1.5" marker-end="url(#arr-19-p)" />
        <text x="195" y="45" fill="#bc8cff" font-size="11" font-weight="bold">ω</text>
        
        <defs>
          <marker id="arr-19-r" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#ff7b72" /></marker>
          <marker id="arr-19-y" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
          <marker id="arr-19-p" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#bc8cff" /></marker>
        </defs>
      </svg>
    </div>
  `
},

20: {
  essence: `
    <p><strong>Кінетична енергія як функція узагальнених швидкостей:</strong> досліджує внутрішню математичну структуру головного динамічного доданку лагранжіана. У декартових координатах кінетична енергія є строго однорідною квадратичною формою швидкостей: $T = \\frac{1}{2}\\sum m_a \\mathbf{v}_a^2$.</p>
    <p>Проте при переході до узагальнених координат ($q_1, ..., q_s$) через закон зв'язку $\\mathbf{r}_a = \\mathbf{r}_a(q_1, ..., q_s, t)$, структура кінетичної енергії суттєво ускладнюється і в загальному випадку перетворюється на <strong>неоднорідну функцію</strong> узагальнених швидкостей $\\dot{q}_i$, яку за теоремою Ейлера про однорідні функції можна розкласти на три складові:</p>
    $$T(q, \\dot{q}, t) = T_2 + T_1 + T_0$$
    <ul>
      <li><strong>$T_2$:</strong> квадратична форма відносно узагальнених швидкостей (однорідна функція 2-го порядку).</li>
      <li><strong>$T_1$:</strong> лінійна форма відносно узагальнених швидкостей (однорідна функція 1-го порядку).</li>
      <li><strong>$T_0$:</strong> нульова форма, що взагалі не залежить від швидкостей, а є функцією лише координат і часу.</li>
    </ul>
    <p><strong>Важливий наслідок:</strong> Якщо зв'язки у системі є стаціонарними (<em>склерономними</em>, тобто $\\mathbf{r}_a$ не залежать від часу $t$ явно), то доданки $T_1$ та $T_0$ тотожно дорівнюють нулю, і кінетична енергія залишається строго однорідною квадратичною формою швидкостей: $T = T_2$.</p>
  `,
  math: `
    <p><strong>1. Математичний вивід структури кінетичної енергії:</strong></p>
    <p>Продиференціюємо радіус-вектор $\\mathbf{r}_a(q, t)$ за часом для знаходження швидкості: $\\mathbf{v}_a = \\sum_{i=1}^s \\frac{\\partial \\mathbf{r}_a}{\\partial q_i} \\dot{q}_i + \\frac{\\partial \\mathbf{r}_a}{\\partial t}$.
    <br>Підставимо цей вираз у визначення кінетичної енергії $T = \\frac{1}{2}\\sum_a m_a \\mathbf{v}_a^2$ та розкриємо квадрат суми:</p>
    $$T = \\frac{1}{2}\\sum_a m_a \\left( \\sum_i \\frac{\\partial \\mathbf{r}_a}{\\partial q_i} \\dot{q}_i + \\frac{\\partial \\mathbf{r}_a}{\\partial t} \\right) \\cdot \\left( \\sum_j \\frac{\\partial \\mathbf{r}_a}{\\partial q_j} \\dot{q}_j + \\frac{\\partial \\mathbf{r}_a}{\\partial t} \\right)$$
    <p>Розпишемо отримані доданки відповідно до їхнього степеня відносно швидкостей $\\dot{q}$:</p>
    $$T_2 = \\frac{1}{2} \\sum_{i,j=1}^s a_{ij}(q, t) \\dot{q}_i \\dot{q}_j, \\quad \\text{де } a_{ij}(q, t) = \\sum_a m_a \\frac{\\partial \\mathbf{r}_a}{\\partial q_i} \\cdot \\frac{\\partial \\mathbf{r}_a}{\\partial q_j} \\text{ --- симетричний метричний тензор}$$
    $$T_1 = \\sum_{i=1}^s b_i(q, t) \\dot{q}_i, \\quad \\text{де } b_i(q, t) = \\sum_a m_a \\frac{\\partial \\mathbf{r}_a}{\\partial q_i} \\cdot \\frac{\\partial \\mathbf{r}_a}{\\partial t}$$
    $$T_0 = \\frac{1}{2} \\sum_a m_a \\left( \\frac{\\partial \\mathbf{r}_a}{\\partial t} \\right)^2$$
    <p><strong>2. Теорема Ейлера про однорідні функції:</strong> Оскільки $T_2$ є однорідною функцією другого степеня відносно швидкостей, для неї виконується тотожність Ейлера, яка критично необхідна для виведення інтегралу енергії:</p>
    $$\\sum_{i=1}^s \\dot{q}_i \\frac{\\partial T_2}{\\partial \\dot{q}_i} = 2 T_2, \\quad \\sum_{i=1}^s \\dot{q}_i \\frac{\\partial T_1}{\\partial \\dot{q}_i} = T_1$$
  `,
  figure: `
    Структура кінетичної енергії у склерономних та реономних системах.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g transform="translate(10, 0)">
          <rect x="10" y="30" width="160" height="90" fill="#0d3320" stroke="#3fb950" stroke-width="1" rx="6" />
          <text x="25" y="50" fill="#3fb950" font-size="11" font-weight="bold">Склерономні (∂r/∂t = 0)</text>
          <text x="35" y="80" fill="#e6edf3" font-size="14" font-weight="bold">T = T₂</text>
          <text x="25" y="105" fill="#7d8590" font-size="9">Строго квадратична форма</text>
        </g>
        
        <g stroke="#e8c96b" stroke-width="1.5" fill="none">
          <line x1="185" y1="75" x2="215" y2="75" marker-end="url(#arr-20-y)" />
          <text x="188" y="65" fill="#e8c96b" font-size="9">Зв'язок f(r,t)=0</text>
        </g>
        
        <g transform="translate(220, 0)">
          <rect x="10" y="30" width="160" height="90" fill="#1f3a5f" stroke="#58a6ff" stroke-width="1" rx="6" />
          <text x="25" y="50" fill="#58a6ff" font-size="11" font-weight="bold">Реономні (∂r/∂t ≠ 0)</text>
          <text x="35" y="80" fill="#e6edf3" font-size="13" font-weight="bold">T = T₂ + T₁ + T₀</text>
          <text x="25" y="105" fill="#7d8590" font-size="9">Неоднорідна функція швидкості</text>
        </g>
        
        <defs>
          <marker id="arr-20-y" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
        </defs>
      </svg>
    </div>
  `
},

21: {
  essence: `
    <p><strong>Метод циклічної змінної. Інтеграл енергії:</strong> досліджує фундаментальні закони збереження (перші інтеграли руху) в апараті Лагранжа, які виникають безпосередньо з форми самої функції Лагранжа $L$.</p>
    <ul>
      <li><strong>Циклічна координата:</strong> узагальнена координата $q_c$, яка <strong>явно не входить</strong> до функції Лагранжа ($\\frac{\\partial L}{\\partial q_c} = 0$). Наявність такої координати свідчить про симетрію системи (трансляційну або осьову обертальну).</li>
      <li><strong>Метод циклічної змінної:</strong> дозволяє миттєво знайти перший інтеграл руху: узагальнений імпульс, що відповідає циклічній координаті, є строгою константою руху ($p_c = \\mathbf{const}$). Це дозволяє зменшити порядок системи рівнянь руху на 2 одиниці.</li>
      <li><strong>Узагальнено-елементарний інтеграл енергії (Функція Якобі $h$):</strong> перший інтеграл руху, який виникає тоді, коли функція Лагранжа <strong>не залежить від часу явно</strong> ($\\frac{\\partial L}{\\partial t} = 0$, однорідність часу).</li>
    </ul>
  `,
  math: `
    <p><strong>1. Теорема про циклічні координати:</strong> Запишемо рівняння Лагранжа для циклічної координати $q_c$, для якої за визначенням $\\frac{\\partial L}{\\partial q_c} = 0$:</p>
    $$\\frac{d}{dt}\\left( \\frac{\\partial L}{\\partial \\dot{q}_c} \\right) - \\frac{\\partial L}{\\partial q_c} = 0 \\quad \\Rightarrow \\quad \\frac{d}{dt}\\left( \\frac{\\partial L}{\\partial \\dot{q}_c} \\right) = 0 \\quad \\Rightarrow \\quad p_c = \\frac{\\partial L}{\\partial \\dot{q}_c} = \\mathbf{const}$$
    
    <p><strong>2. Вивід узагальненого інтегралу енергії (функції Якобі $h$):</strong> Знайдемо повну похідну лагранжіана $L(q, \\dot{q}, t)$ за часом:</p>
    $$\\frac{dL}{dt} = \\sum_{i=1}^s \\frac{\\partial L}{\\partial q_i}\\dot{q}_i + \\sum_{i=1}^s \\frac{\\partial L}{\\partial \\dot{q}_i}\\ddot{q}_i + \\frac{\\partial L}{\\partial t}$$
    <p>Замінимо у першій сумі частинну похідну $\\frac{\\partial L}{\\partial q_i}$ через рівняння Лагранжа на $\\frac{d}{dt}\\left(\\frac{\\partial L}{\\partial \\dot{q}_i}\\right)$:</p>
    $$\\frac{dL}{dt} = \\sum_{i=1}^s \\left[ \\frac{d}{dt}\\left(\\frac{\\partial L}{\\partial \\dot{q}_i}\\right) \\dot{q}_i + \\frac{\\partial L}{\\partial \\dot{q}_i}\\frac{d\\dot{q}_i}{dt} \\right] + \\frac{\\partial L}{\\partial t} = \\sum_{i=1}^s \\frac{d}{dt}\\left( \\dot{q}_i \\frac{\\partial L}{\\partial \\dot{q}_i} \\right) + \\frac{\\partial L}{\\partial t}$$
    <p>Перенесемо повну похідну в один бік. Отримаємо фундаментальну диференціальну тотожність:</p>
    $$\\frac{d}{dt}\\left( \\sum_{i=1}^s \\dot{q}_i \\frac{\\partial L}{\\partial \\dot{q}_i} - L \\right) = -\\frac{\\partial L}{\\partial t}$$
    <p>Вираз у дужках називається <strong>функцією Якобі $h$</strong> (або енергетичною функцією Лагранжа). Якщо лагранжіан не залежить від часу явно ($\\frac{\\partial L}{\\partial t} = 0$), то функція Якобі є інтегралом руху:</p>
    $$h = \\sum_{i=1}^s \\dot{q}_i \\frac{\\partial L}{\\partial \\dot{q}_i} - L = \\mathbf{const}$$
    
    <p><strong>3. Зв'язок функції Якобі з повною механічною енергією ($E = T + U$):</strong> Розпишемо $h$ для потенціальної системи ($L = T_2 + T_1 + T_0 - U$). За теоремою Ейлера (з питання №20):</p>
    $$h = \\sum_i \\dot{q}_i \\frac{\\partial (T_2 + T_1 + T_0 - U)}{\\partial \\dot{q}_i} - L = 2T_2 + T_1 - (T_2 + T_1 + T_0 - U) = T_2 - T_0 + U$$
    <p><strong>Наслідок:</strong> Якщо зв'язки стаціонарні (склерономні), то $T_1 = 0, T_0 = 0, T = T_2$. Тоді функція Якобі тотожно збігається з повною механічною енергією системи: $h = T_2 + U = T + U = E = \\mathbf{const}$.</p>
  `,
  figure: `
    Збереження узагальненого інтеграла енергії h (функції Якобі) у фазовому просторі.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <path d="M 60 110 C 130 50, 270 40, 340 90" fill="none" stroke="#e8c96b" stroke-width="2.5" />
        <circle cx="180" cy="58" r="5" fill="#3fb950" />
        
        <line x1="40" y1="130" x2="360" y2="130" stroke="#484f58" stroke-width="1" marker-end="url(#arr-21-grey)" />
        <line x1="40" y1="130" x2="40" y2="20" stroke="#484f58" stroke-width="1" marker-end="url(#arr-21-grey)" />
        <text x="350" y="145" fill="#7d8590" font-size="10">Координати (q)</text>
        <text x="15" y="25" fill="#7d8590" font-size="10">Швидкості (q̇)</text>
        
        <text x="170" y="45" fill="#e8c96b" font-size="11" font-weight="bold">h = ∑q̇_i(∂L/∂q̇_i) - L = const</text>
        <text x="50" y="25" fill="#7d8590" font-size="9">Умова виконання: ∂L/∂t = 0 (однорідність часу)</text>
        
        <defs>
          <marker id="arr-21-grey" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#484f58" /></marker>
        </defs>
      </svg>
    </div>
  `
},

22: {
  essence: `
    <p><strong>Математичний маятник:</strong> ідеалізована система, що складається з невагомої нерозтяжної нитки довжиною $l$, на якій у полі тяжіння $g$ підвішена матеріальна точка масою $m$. Система має 1 ступінь вільності, де узагальненою координатою є кут відхилення від вертикалі $\\theta$.</p>
    <p><strong>Обмеженість гармонічного наближення:</strong> У шкільному курсі розглядаються лише малі коливання ($\\sin\\theta \\approx \\theta$), де період не залежить від амплітуди (ізохронність). Проте в теоретичній механіці розглядається загальний нелінійний випадок. Оскільки сила вертаючого моменту пропорційна $\\sin\\theta$, при великих кутах відхилення період коливань починає суттєво зростати разом із ростом амплітуди $\\theta_0$.</p>
  `,
  math: `
    <p><strong>1. Вивід рівняння руху через закон збереження енергії:</strong></p>
    <p>Лагранжіан маятника: $L = T - U = \\frac{1}{2}ml^2\\dot{\\theta}^2 - mgl(1 - \\cos\\theta)$. Оскільки $\\frac{\\partial L}{\\partial t} = 0$, зберігається повна енергія $E$:</p>
    $$E = \\frac{1}{2}ml^2\\dot{\\theta}^2 + mgl(1 - \\cos\\theta) = \\mathbf{const}$$
    <p>У точці максимального відхилення $\\theta_0$ швидкість $\\dot{\\theta} = 0$, тому $E = mgl(1 - \\cos\\theta_0)$. Прирівнюючи вирази, маємо:</p>
    $$\\dot{\\theta} = \\frac{d\\theta}{dt} = \\sqrt{\\frac{2g}{l}(\\cos\\theta - \\cos\\theta_0)}$$
    <p><strong>2. Знаходження періоду коливань у квадратурах:</strong> Повний період коливань $T$ — це вчетверо більше часу руху від $0$ до $\\theta_0$:</p>
    $$T = 4\\sqrt{\\frac{l}{2g}} \\int_0^{\\theta_0} \\frac{d\\theta}{\\sqrt{\\cos\\theta - \\cos\\theta_0}} = 4\\sqrt{\\frac{l}{g}} \\int_0^{\\theta_0} \\frac{d\\theta}{\\sqrt{\\sin^2(\\theta_0/2) - \\sin^2(\\theta/2)}}$$
    <p>Цей інтеграл не береться в елементарних функціях і зводиться до <strong>повного еліптичного інтеграла першого роду $K(k)$</strong>:</p>
    $$T = 4\\sqrt{\\frac{l}{g}} K\\left(\\sin\\frac{\\theta_0}{2}\\right), \\quad \\text{де } K(k) = \\int_0^{\\pi/2} \\frac{d\\phi}{\\sqrt{1 - k^2\\sin^2\\phi}}$$
    <p><strong>3. Аналіз залежності $T(\\theta_0)$:</strong> Розкладаючи еліптичний інтеграл у ряд при малих (але не нескінченно малих) $\\theta_0$, отримуємо поправку до стандартної формули Гюйгенса:</p>
    $$T \\approx 2\\pi\\sqrt{\\frac{l}{g}} \\left( 1 + \\frac{1}{16}\\theta_0^2 + \\frac{11}{3072}\\theta_0^4 + \\dots \\right)$$
    <p>Висновок: зі збільшенням амплітуди маятник починає «відставати» від свого гармонічного аналога.</p>
  `,
  figure: `
    Нелінійні коливання маятника та зростання періоду з амплітудою.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="160" viewBox="0 0 400 160" class="bg-gray-950 rounded border border-gray-800">
        <line x1="200" y1="10" x2="200" y2="30" stroke="#484f58" stroke-width="3" />
        <line x1="150" y1="10" x2="250" y2="10" stroke="#484f58" stroke-width="2" />
        
        <g>
          <animateTransform attributeName="transform" type="rotate" values="-60 200 10; 60 200 10; -60 200 10" dur="4s" repeatCount="indefinite" calcMode="spline" keySplines="0.42 0 0.58 1; 0.42 0 0.58 1" />
          <line x1="200" y1="10" x2="200" y2="120" stroke="#7d8590" stroke-width="1.5" />
          <circle cx="200" cy="120" r="8" fill="#ff7b72" />
          <text x="210" y="125" fill="#ff7b72" font-size="10">m</text>
        </g>
        
        <path d="M 140 100 A 100 100 0 0 0 260 100" stroke="#30363d" stroke-width="1" stroke-dasharray="4,4" fill="none" />
        <text x="50" y="50" fill="#e8c96b" font-size="11" font-weight="bold">T = T_0(1 + θ₀²/16)</text>
        
        <g transform="translate(300, 40)">
          <rect x="0" y="0" width="60" height="80" fill="none" stroke="#484f58" stroke-width="0.5" />
          <path d="M 5 75 Q 30 70, 55 10" stroke="#bc8cff" stroke-width="2" fill="none" />
          <text x="5" y="92" fill="#7d8590" font-size="8">θ_0</text>
          <text x="-15" y="15" fill="#bc8cff" font-size="8" transform="rotate(-90)">Період T</text>
        </g>
      </svg>
    </div>
  `
},

23: {
  essence: `
    <p><strong>Рух важкої симетричної дзиґи (Дзиґа Лагранжа):</strong> досліджує динаміку абсолютно твердого тіла з нерухомою точкою опори, у якого два головні моменти інерції збігаються ($I_1 = I_2$), а центр мас зміщений вздовж осі симетрії на відстань $h$.</p>
    <p>Система має 3 ступені вільності (кути Ейлера: $\\psi$ — прецесія, $\\theta$ — нутація, $\\varphi$ — власне обертання). Завдяки високій симетрії лагранжіан дзиґи не залежить явно від кутів $\\psi$ та $\\varphi$, що призводить до появи <strong>трьох фундаментальних інтегралів руху</strong>:</p>
    <ul>
      <li><strong>Енергія $E$:</strong> зберігається, бо лагранжіан не залежить від часу явно.</li>
      <li><strong>Проекція моменту імпульсу $L_z = p_\\psi$:</strong> на вертикальну вісь лабораторної системи $Z$.</li>
      <li><strong>Проекція моменту імпульсу $L_3 = p_\\varphi$:</strong> на власну вісь симетрії дзиґи $z$.</li>
    </ul>
    <p>Наявність трьох інтегралів для трьох ступенів вільності робить задачу Лагранжа <strong>повністю інтегровною у квадратурах</strong>.</p>
  `,
  math: `
    <p><strong>1. Функція Лагранжа у кутах Ейлера:</strong></p>
    $$L = \\frac{I_1}{2}(\\dot{\\theta}^2 + \\dot{\\psi}^2\\sin^2\\theta) + \\frac{I_3}{2}(\\dot{\\varphi} + \\dot{\\psi}\\cos\\theta)^2 - mgh\\cos\\theta$$
    <p><strong>2. Визначення циклічних імпульсів:</strong></p>
    $$p_\\varphi = \\frac{\\partial L}{\\partial \\dot{\\varphi}} = I_3(\\dot{\\varphi} + \\dot{\\psi}\\cos\\theta) = M_3 = \\mathbf{const}$$
    $$p_\\psi = \\frac{\\partial L}{\\partial \\dot{\\psi}} = I_1\\dot{\\psi}\\sin^2\\theta + M_3\\cos\\theta = M_z = \\mathbf{const}$$
    <p><strong>3. Ефективний потенціал та квадратура для нутації:</strong> Виражаючи швидкості $\\dot{\\psi}$ та $\\dot{\\varphi}$ через константи $M_z, M_3$ та підставляючи в інтеграл енергії, отримуємо одновимірне рівняння для кута нутації $\\theta$:</p>
    $$E' = \\frac{I_1 \\dot{\\theta}^2}{2} + U_{\\text{eff}}(\\theta), \\quad \\text{де } U_{\\text{eff}}(\\theta) = \\frac{(M_z - M_3\\cos\\theta)^2}{2I_1\\sin^2\\theta} + mgh\\cos\\theta$$
    <p>Розв'язок для часу $t(\\theta)$ отримується інтегруванням (квадратурою):</p>
    $$t = \\int \\frac{d\\theta}{\\sqrt{\\frac{2}{I_1}(E' - U_{\\text{eff}}(\\theta))}}$$
    <p>Це інтеграл від кореня з полінома третього степеня відносно $u = \\cos\\theta$, що зводить задачу до <strong>еліптичних функцій Якобі</strong>. Рух осі дзиґи супроводжується прецесією та коливаннями за кутом $\\theta$ (нутаціями).</p>
  `,
  figure: `
    Нутація та прецесія осі важкої симетричної дзиґи.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <line x1="200" y1="140" x2="200" y2="20" stroke="#484f58" stroke-width="1" stroke-dasharray="4,4" />
        <text x="205" y="25" fill="#7d8590" font-size="9">Вертикаль Z</text>
        
        <g>
          <animateTransform attributeName="transform" type="rotate" from="0 200 140" to="360 200 140" dur="10s" repeatCount="indefinite" />
          <path d="M 200 140 L 260 40" stroke="#58a6ff" stroke-width="2" />
          <ellipse cx="260" cy="40" rx="25" ry="10" fill="#1f3a5f" stroke="#58a6ff" stroke-width="1" />
          <circle cx="260" cy="40" r="2" fill="#e8c96b" />
          
          <path d="M 260 40 Q 275 20, 290 45 T 320 40" fill="none" stroke="#bc8cff" stroke-width="1" stroke-dasharray="2,2" opacity="0.6">
             <animate attributeName="d" values="M 260 40 Q 265 20, 270 40 T 280 40; M 260 40 Q 275 10, 290 40 T 320 40; M 260 40 Q 265 20, 270 40 T 280 40" dur="3s" repeatCount="indefinite" />
          </path>
        </g>
        
        <text x="40" y="40" fill="#58a6ff" font-size="11" font-weight="bold">Ефекти:</text>
        <text x="40" y="60" fill="#bc8cff" font-size="10">1. Прецесія (ψ)</text>
        <text x="40" y="75" fill="#3fb950" font-size="10">2. Нутація (θ)</text>
        <text x="245" y="130" fill="#ff7b72" font-size="10" font-weight="bold">mg (тяжіння)</text>
      </svg>
    </div>
  `
},

24: {
  essence: `
    <p><strong>Гармонічні коливання з одним та двома ступенями вільності:</strong> описують малі рухи механічної системи поблизу точки стійкої потенціальної рівноваги. Оскільки коливання вважаються малими, потенціальну енергію $U(q)$ можна розкласти в ряд Тейлора в околі мінімуму ($q_0=0$) і обмежитися першим незникаючим квадратичним членом, що автоматично робить систему лінійною.</p>
    <ul>
      <li><strong>Один ступінь вільності (простий осцилятор):</strong> рух описується одним диференціальним рівнянням, а система здійснює чисті синусоїдальні коливання на єдиній власній частоті $\\omega_0$.</li>
      <li><strong>Два ступені вільності (зв'язані коливання):</strong> система складається з двох партикулярних осциляторів, які обмінюються енергією через елемент зв'язку (наприклад, дві кульки на пружинах, з'єднані третьою пружиною). Така система має <strong>дві власні (нормальні) частоти</strong>, а її загальний рух є суперпозицією двох гармонічних коливань.</li>
      <li><strong>Явище биттів (Beats):</strong> якщо зв'язок між двома однаковими осциляторами є дуже слабким, власні частоти стають близькими. Це призводить до періодичного перетікання кінетичної енергії від одного осцилятора до іншого із частотою биттів.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Один ступінь вільності:</strong> Лагранжіан має вигляд $L = T - U = \\frac{1}{2}m\\dot{q}^2 - \\frac{1}{2}kq^2$. Рівняння Лагранжа другого роду дає класичне рівняння: $m\\ddot{q} + kq = 0 \\Rightarrow \\ddot{q} + \\omega_0^2 q = 0$, де $\\omega_0 = \\sqrt{\\frac{k}{m}}$. Його розв'язок: $q(t) = A\\cos(\\omega_0 t + \\alpha)$.</p>
    
    <p><strong>2. Два ступені вільності (Зв'язані осцилятори):</strong> Розглянемо дві однакові маси $m$, підвішені на пружинах жорсткості $k$ і з'єднані пружиною зв'язку жорсткості  $\\varkappa$. Лагранжіан системи:</p>
    $$L = \\frac{m}{2}(\\dot{q}_1^2 + \\dot{q}_2^2) - \\frac{k}{2}(q_1^2 + q_2^2) - \\frac{\\varkappa}{2}(q_1 - q_2)^2$$
    <p>Запишемо систему рівнянь руху Лагранжа:</p>
    $$m\\ddot{q}_1 + (k + \\varkappa)q_1 - \\varkappa q_2 = 0$$
    $$m\\ddot{q}_2 + (k + \\varkappa)q_2 - \\varkappa q_1 = 0$$
    <p>Шукаємо розв'язок у вигляді гармонічних коливань: $q_1 = A_1 \\cos(\\omega t)$, $q_2 = A_2 \\cos(\\omega t)$. Підстановка веде до однорідної системи лінійних алгебраїчних рівнянь відносно амплітуд:</p>
    $$\\begin{pmatrix} k + \\varkappa - m\\omega^2 & -\\varkappa \\\\ -\\varkappa & k + \\varkappa - m\\omega^2 \\end{pmatrix} \\begin{pmatrix} A_1 \\\\ A_2 \\end{pmatrix} = 0$$
    <p>Рівняння частот (характеристичний визначник дорівнює нулю $\\det = 0$) дає дві власні частоти системи:</p>
    $$\\omega_1 = \\sqrt{\\frac{k}{m}} \\quad \\text{--- синфазна мода } (A_1 = A_2)$$
    $$\\omega_2 = \\sqrt{\\frac{k + 2\\varkappa}{m}} \\quad \\text{--- антисинфазна мода } (A_1 = -A_2)$$
  `,
  figure: `
    Синфазна та антисинфазна моди коливань системи двох зв'язаних тіл.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <line x1="40" y1="20" x2="40" y2="130" stroke="#484f58" stroke-width="2" />
        <line x1="360" y1="20" x2="360" y2="130" stroke="#484f58" stroke-width="2" />
        
        <g>
          <circle cx="130" cy="50" r="8" fill="#58a6ff">
            <animate attributeName="cx" values="110;150;110" dur="3s" repeatCount="indefinite" calcMode="spline" keySplines="0.42 0 0.58 1; 0.42 0 0.58 1" />
          </circle>
          <circle cx="270" cy="50" r="8" fill="#58a6ff">
            <animate attributeName="cx" values="250;290;250" dur="3s" repeatCount="indefinite" calcMode="spline" keySplines="0.42 0 0.58 1; 0.42 0 0.58 1" />
          </circle>
          <text x="160" y="35" fill="#58a6ff" font-size="10" font-weight="bold">Мода 1: Синфазна (ω₁)</text>
        </g>
        
        <g transform="translate(0, 50)">
          <circle cx="130" cy="50" r="8" fill="#bc8cff">
            <animate attributeName="cx" values="110;150;110" dur="1.8s" repeatCount="indefinite" calcMode="spline" keySplines="0.42 0 0.58 1; 0.42 0 0.58 1" />
          </circle>
          <circle cx="270" cy="50" r="8" fill="#bc8cff">
            <animate attributeName="cx" values="290;250;290" dur="1.8s" repeatCount="indefinite" calcMode="spline" keySplines="0.42 0 0.58 1; 0.42 0 0.58 1" />
          </circle>
          <text x="150" y="35" fill="#bc8cff" font-size="10" font-weight="bold">Мода 2: Антисинфазна (ω₂)</text>
        </g>
      </svg>
    </div>
  `
},

25: {
  essence: `
    <p><strong>Нормальні координати гармонічних коливань у системі з багатьма ступенями вільності:</strong> переводить математичний опис коливань системи $N$ взаємодіючих частинок із декартового базису у спеціальний абстрактний лінійний простір, де диференціальні рівняння руху повністю розчіплюються.</p>
    <ul>
      <li><strong>Проблема вихідного базису:</strong> У довільних узагальнених координатах $q_i$ рівняння руху зв'язані між собою через перехресні члени в матрицях інерції та жорсткості. Це означає, що зміщення однієї координати негайно викликає рух усіх інших.</li>
      <li><strong>Нормальні координати ($\\xi_i$):</strong> це такі спеціальні лінійні комбінації вихідних узагальнених координат, у яких лагранжіан розпадається на суму незалежних доданків. Кожна нормальна координата відповідає окремому незалежному гармонічному коливанню всієї системи на одній із власних частот.</li>
      <li><strong>Нормальна мода:</strong> тип коливань, за якого всі точки системи коливаються з <strong>однаковою частотою та однаковою фазою</strong>, одночасно проходячи через положення рівноваги. Кількість нормальних мод строго дорівнює кількості ступенів вільності системи $s$.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Матрична формулювання лагранжіана малих коливань:</strong> Розкладемо кінетичну $T$ та потенціальну $U$ енергії системи $s$ ступенів вільності поблизу рівноваги, обмежившись найнижчими квадратичними членами:</p>
    $$T = \\frac{1}{2}\\sum_{i,j=1}^s K_{ij} \\dot{q}_i \\dot{q}_j = \\frac{1}{2}(\\dot{q}^T \\hat{K} \\dot{q}), \\quad U = \\frac{1}{2}\\sum_{i,j=1}^s P_{ij} q_i q_j = \\frac{1}{2}(q^T \\hat{P} q)$$
    <p>де $\\hat{K}$ — позитивно визначена матриця інерційних коефіцієнтів, а $\\hat{P}$ — симетрична матриця жорсткості. Рівняння руху в матричній формі: $\\hat{K}\\ddot{q} + \\hat{P}q = 0$.</p>
    
    <p><strong>2. Діагоналізація та перехід до нормальних координат:</strong> Згідно з теоремою лінійної алгебри, дві симетричні квадратичні форми (де одна є позитивно визначеною) можна одночасно звести до діагонального вигляду єдиним лінійним перетворенням. Шукаємо матрицю переходу $\\hat{C}$, таку що $q = \\hat{C}\\xi$, де $\\xi$ — вектор нормальних координат. Перетворення повинно задовольняти умовам ортогоналізації:</p>
    $$\\hat{C}^T \\hat{K} \\hat{C} = \\hat{I} \\quad \\text{--- одинична матриця}$$
    $$\\hat{C}^T \\hat{P} \\hat{C} = \\hat{\\Lambda} = \\begin{pmatrix} \\omega_1^2 & 0 & \\dots & 0 \\\\ 0 & \\omega_2^2 & \\dots & 0 \\\\ \\dots & \\dots & \\dots & \\dots \\\\ 0 & 0 & \\dots & \\omega_s^2 \\end{pmatrix} \\quad \\text{--- діагональна матриця власних частот}$$
    
    <p><strong>3. Розчеплені рівняння руху:</strong> Підставимо $q = \\hat{C}\\xi$ в лагранжіан $L = T - U$ і врахуємо умови діагоналізації:</p>
    $$L = \\frac{1}{2} \\sum_{i=1}^s \\dot{\\xi}_i^2 - \\frac{1}{2} \\sum_{i=1}^s \\omega_i^2 \\xi_i^2$$
    <p>Застосовуючи рівняння Лагранжа до кожної координати $\\xi_i$ окремо, отримуємо систему повністю розчеплених, незалежних рівнянь гармонічних коливань:</p>
    $$\\ddot{\\xi}_i + \\omega_i^2 \\xi_i = 0 \\quad \\Rightarrow \\quad \\xi_i(t) = C_i \\cos(\\omega_i t + \\alpha_i), \\quad i = 1, 2, \\dots, s$$
  `,
  figure: `
    Матричне розчеплення взаємодії точок при переході до головного базису мод.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g transform="translate(30, 35)">
          <rect x="0" y="0" width="80" height="80" fill="none" stroke="#ff7b72" stroke-width="1.5" />
          <line x1="0" y1="0" x2="80" y2="80" stroke="#ff7b72" stroke-width="2" />
          <circle cx="25" cy="55" r="4" fill="#ff7b72" />
          <circle cx="60" cy="20" r="4" fill="#ff7b72" />
          <text x="12" y="-10" fill="#ff7b72" font-size="10" font-weight="bold">Базис q_i (Зв'язаний)</text>
          <text x="15" y="45" fill="#7d8590" font-size="8">Перехресні</text>
          <text x="15" y="55" fill="#7d8590" font-size="8">члени P_ij ≠ 0</text>
        </g>
        
        <g stroke="#e8c96b" stroke-width="2" fill="none">
          <line x1="145" y1="75" x2="225" y2="75" marker-end="url(#arr-25-y)" />
          <text x="150" y="65" fill="#e8c96b" font-size="9" font-family="monospace">Перехід q = C·ξ</text>
        </g>
        
        <g transform="translate(260, 35)">
          <rect x="0" y="0" width="80" height="80" fill="none" stroke="#3fb950" stroke-width="1.5" />
          <line x1="0" y1="0" x2="80" y2="80" stroke="#3fb950" stroke-width="3" />
          <text x="8" y="-10" fill="#3fb950" font-size="10" font-weight="bold">Базис ξ_i (Нормальний)</text>
          <text x="15" y="45" fill="#7d8590" font-size="8">Діагональ</text>
          <text x="15" y="55" fill="#7d8590" font-size="8">Λ_ii = ω_i²</text>
        </g>
        
        <defs>
          <marker id="arr-25-y" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
        </defs>
      </svg>
    </div>
  `
},

26: {
  essence: `
    <p><strong>Гармонічні коливання в лінійних ланцюжках з однією та двома частинками у комірці:</strong> досліджує малі коливання нескінченних одновимірних періодичних структур. Ця фундаментальна модель є кінематичною основою динаміки кристалічної ґратки у фізиці твердого тіла.</p>
    <ul>
      <li><strong>Одноатомний ланцюжок (одна частинка в комірці):</strong> складається з ідентичних мас $m$, з'єднаних однаковими пружинами жорсткості $k$. Ситема має одну безперервну <strong>акустичну гілку</strong> спектра частот. При малих хвильових числах ($q \\to 0$) такі коливання відповідають звичайним звуковим хвилям.</li>
      <li><strong>Двоатомний ланцюжок (дві частинки в комірці):</strong> складається з мас $M$ та $m$, що чергуються. Періодичний елемент (комірка) містить дві різні частинки. Така система має складніший спектр, який розпадається на дві незалежні гілки:
        <ul>
          <li><em>Акустична гілка:</em> сусідні атоми коливаються майже синфазно; при $q \\to 0$ частота прямує до нуля.</li>
          <li><em>Оптична гілка:</em> сусідні різні атоми коливаються у протифазі навколо спільного центру мас комірки; при $q \\to 0$ частота прямує до макроскопічного максимуму.</li>
        </ul>
      </li>
      <li><strong>Заборонена зона (Фононна щілина):</strong> у двоатомному ланцюжку між макроскопічними частотами акустичної та оптичної гілок існує область частот, у якій хвилі не можуть поширюватися кристалом (затухають).</li>
    </ul>
  `,
  math: `
    <p><strong>1. Двоатомний ланцюжок (Загальний вивід спектра частот):</strong></p>
    <p>Нехай у комірці з індексом $n$ важкий атом маси $M$ має зсув $u_n$, а легкий атом маси $m$ — зсув $v_n$. Квадратичний лагранжіан взаємодії найближчих сусідів із жорсткістю пружин $k$ має вигляд:</p>
    $$L = \\frac{1}{2} \\sum_n \\left( M \\dot{u}_n^2 + m \\dot{v}_n^2 \\right) - \\frac{k}{2} \\sum_n \\left[ (v_n - u_n)^2 + (u_{n+1} - v_n)^2 \\right]$$
    <p>Запишемо повну систему зв'язаних рівнянь руху Лагранжа для обох типів частинок:</p>
    $$M \\ddot{u}_n = k (v_n + v_{n-1} - 2u_n), \\quad m \\ddot{v}_n = k (u_{n+1} + u_n - 2v_n)$$
    <p>Шукаємо розв'язок у вигляді біжучих гармонічних хвиль (Блохівських мод) з частотою $\\omega$ та хвильовим числом $q$, де $a$ — період ґратки:</p>
    $$u_n = A \\exp[i(qna - \\omega t)], \\quad v_n = B \\exp[i(qna - \\omega t)]$$
    <p>Підстановка розв'язків та скорочення на спільну експоненту веде до матричного рівняння:</p>
    $$\\begin{pmatrix} 2k - M\\omega^2 & -k(1 + e^{-iqa}) \\\\ -k(1 + e^{iqa}) & 2k - m\\omega^2 \\end{pmatrix} \\begin{pmatrix} A \\\\ B \\end{pmatrix} = 0$$
    <p>Рівність визначника матриці нулю ($\\det = 0$) дає <strong>дисперсійне співвідношення</strong> для двоатомного ланцюжка:</p>
    $$\\omega^2_{\\pm}(q) = k \\left( \\frac{1}{M} + \\frac{1}{m} \\right) \\pm k \\sqrt{\\left(\\frac{1}{M} + \\frac{1}{m}\\right)^2 - \\frac{4}{Mm}\\sin^2\\left(\\frac{qa}{2}\\right)}$$
    <p>Знак «мінус» відповідає акустичній гілці (при $q \\to 0$, $\\omega_- \\propto q$), а знак «плюс» — оптичній гілці (при $q \\to 0$, $\\omega_+ \\to \\sqrt{2k(1/M + 1/m)}$).</p>
  `,
  figure: `
    Дисперсійні гілки (акустична та оптична) у спектрі двоатомного ланцюжка.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <line x1="50" y1="130" x2="350" y2="130" stroke="#484f58" stroke-width="1" />
        <line x1="50" y1="130" x2="50" y2="20" stroke="#484f58" stroke-width="1" />
        <text x="345" y="145" fill="#7d8590" font-size="10">Хвильове число (q)</text>
        <text x="15" y="25" fill="#7d8590" font-size="10">Частота (ω)</text>
        <text x="45" y="145" fill="#484f58" font-size="9">0</text>
        <text x="190" y="145" fill="#484f58" font-size="9">π/a</text>
        <line x1="200" y1="130" x2="200" y2="20" stroke="#30363d" stroke-dasharray="2,2" />
        
        <path d="M 50 40 Q 120 42 200 60" fill="none" stroke="#58a6ff" stroke-width="2" />
        <text x="60" y="35" fill="#58a6ff" font-size="9" font-weight="bold">Оптична гілка (ω₊)</text>
        <circle cx="125" cy="43" r="3" fill="#58a6ff">
          <animate attributeName="cy" values="43;45;43" dur="2s" repeatCount="indefinite" />
        </circle>
        
        <path d="M 50 130 Q 120 115 200 95" fill="none" stroke="#3fb950" stroke-width="2" />
        <text x="75" y="110" fill="#3fb950" font-size="9" font-weight="bold">Акустична гілка (ω₋)</text>
        <circle cx="125" cy="114" r="3" fill="#3fb950">
          <animate attributeName="cy" values="114;110;114" dur="2s" repeatCount="indefinite" />
        </circle>
        
        <rect x="51" y="61" width="148" height="33" fill="#ff7b72" opacity="0.05" />
        <text x="210" y="82" fill="#ff7b72" font-size="9" font-style="italic">Заборонена зона (Gap)</text>
      </svg>
    </div>
  `
},

27: {
  essence: `
    <p><strong>Комбінаційні частоти ангармонічних одновимірних коливань:</strong> розглядає поведінку нелінійного осцилятора, у якого розклад потенціальної енергії $U(q)$ містить вищі члени третього та четвертого степенів (кубічна та квартова ангармонічність). Наявність цих членів порушує принцип суперпозиції.</p>
    <p>Якщо на таку нелінійну систему діє зовнішня періодична збурююча сила, яка містить дві різні базові частоти $\\omega_1$ та $\\omega_2$, виникає ефект <strong>нелінійного змішування мод</strong>. У спектрі результуючих коливань системи, окрім класичного лінійного відгуку на частотах збурення, з'являється нескінченний набір нових частот, які називаються <strong>комбінаційними частотами</strong>:</p>
    $$\\omega_{\\text{comb}} = |n \\omega_1 \\pm m \\omega_2|, \\quad \\text{де } n, m = 0, 1, 2, \\dots$$
    <p>Цей ефект широко використовується в сучасній нелінійній оптиці, акустиці та радіофізиці для генерації вищих гармонік та сумарно-різницевих частот.</p>
  `,
  math: `
    <p><strong>1. Аналітичний аналіз за допомогою методу послідовних наближень (теорія збурень):</strong></p>
    <p>Розглянемо рівняння руху ангармонічного одновимірного осцилятора з малою кубічною нелінійністю (параметр $\\alpha \\ll 1$), на який діють дві гармонічні сили:</p>
    $$\\ddot{q} + \\omega_0^2 q = -\\alpha q^2 + f_1 \\cos(\\omega_1 t) + f_2 \\cos(\\omega_2 t)$$
    <p>Шукаємо наближений розв'язок у вигляді ряду за малим параметром: $q(t) = q_0(t) + \\alpha q_1(t) + \\dots$.</p>
    <p><strong>Нульове наближення (лінійне рівняння, $\\alpha=0$):</strong></p>
    $$\\ddot{q}_0 + \\omega_0^2 q_0 = f_1 \\cos(\\omega_1 t) + f_2 \\cos(\\omega_2 t) \\quad \\Rightarrow \\quad q_0(t) = a_1 \\cos(\\omega_1 t) + a_2 \\cos(\\omega_2 t)$$
    <p><strong>Перше наближення (врахування нелінійності):</strong> Підставимо $q_0(t)$ у праву частину рівняння для першої поправки:</p>
    $$\\ddot{q}_1 + \\omega_0^2 q_1 = -q_0^2 = -\\left( a_1 \\cos(\\omega_1 t) + a_2 \\cos(\\omega_2 t) \\right)^2$$
    <p>Розкриємо квадрат суми, використовуючи тригонометричні формули добутку косинусів:</p>
    $$-q_0^2 = -\\frac{a_1^2 + a_2^2}{2} - \\frac{a_1^2}{2}\\cos(2\\omega_1 t) - \\frac{a_2^2}{2}\\cos(2\\omega_2 t) - a_1 a_2 \\cos((\\omega_1 + \\omega_2)t) - a_1 a_2 \\cos((\\omega_1 - \\omega_2)t)$$
    <p><strong>Висновок:</strong> Права частина є змушуючою силою, яка містить **нові частоти**. Частинний розв'язок для $q_1(t)$ неминуче міститиме гармоніки на комбінаційних частотах першого порядку: 
    <br><strong>$2\\omega_1, 2\\omega_2$</strong> (другі гармоніки), а також <strong>$\\omega_1 + \\omega_2$</strong> (сумарна) та <strong>$|\\omega_1 - \\omega_2|$</strong> (різницева частота).</p>
  `,
  figure: `
    Спектральний склад коливань лінійного та ангармонічного осцилятора.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g transform="translate(0, 0)">
          <line x1="30" y1="60" x2="180" y2="60" stroke="#484f58" stroke-width="1" />
          <line x1="60" y1="60" x2="60" y2="20" stroke="#58a6ff" stroke-width="2" />
          <line x1="120" y1="60" x2="120" y2="15" stroke="#58a6ff" stroke-width="2" />
          <text x="55" y="73" fill="#7d8590" font-size="9">ω₁</text>
          <text x="115" y="73" fill="#7d8590" font-size="9">ω₂</text>
          <text x="40" y="10" fill="#58a6ff" font-size="9" font-weight="bold">Лінійний відгук</text>
        </g>
        
        <g stroke="#e8c96b" stroke-width="1.5" fill="none">
          <line x1="190" y1="45" x2="215" y2="45" marker-end="url(#arr-27-y)" />
          <text x="188" y="35" fill="#e8c96b" font-size="8">Нелінійність</text>
        </g>
        
        <g transform="translate(200, 0)">
          <line x1="200" y1="60" x2="20" y2="60" stroke="#484f58" stroke-width="1" />
          <line x1="50" y1="60" x2="50" y2="25" stroke="#58a6ff" stroke-width="1.5" />
          <line x1="90" y1="60" x2="90" y2="20" stroke="#58a6ff" stroke-width="1.5" />
          <line x1="40" y1="60" x2="40" y2="40" stroke="#bc8cff" stroke-width="1.5" />
          <line x1="140" y1="60" x2="140" y2="35" stroke="#bc8cff" stroke-width="1.5" />
          <line x1="100" y1="60" x2="100" y2="45" stroke="#bc8cff" stroke-width="1.5" />
          <line x1="170" y1="60" x2="170" y2="48" stroke="#bc8cff" stroke-width="1.5" />
          
          <text x="30" y="73" fill="#bc8cff" font-size="8">ω₂-ω₁</text>
          <text x="95" y="73" fill="#bc8cff" font-size="8">ω₁+ω₂</text>
          <text x="135" y="73" fill="#bc8cff" font-size="8">2ω₁</text>
          <text x="165" y="73" fill="#bc8cff" font-size="8">2ω₂</text>
          <text x="40" y="10" fill="#bc8cff" font-size="9" font-weight="bold">Комбінаційні частоти</text>
        </g>
        
        <defs>
          <marker id="arr-27-y" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
        </defs>
      </svg>
    </div>
  `
},

28: {
  essence: `
    <p><strong>Залежність частоти ангармонічних одновимірних коливань від амплітуди:</strong> Одне з найголовніших розходжень між лінійними та нелінійними системами. У лінійному гармонічному осциляторі частота $\\omega_0 = \\sqrt{k/m}$ визначається виключно внутрішніми параметрами системи й абсолютно не залежить від енергії чи амплітуди коливань (ізохронність).</p>
    <p>Проте, якщо ми виходимо за межі малих коливань і враховуємо ангармонічні добавки до потенціалу (кубічну $\\alpha q^3$ або квартову $\\beta q^4$), ізохронність миттєво руйнується. Власна частота нелінійного осцилятора $\\omega$ стає функцією амплітуди коливань $A$:</p>
    <ul>
      <li><strong>Квартова ангармонічність ($\\beta > 0$):</strong> робить потенціальну яму «крутішою», ніж парабола (жорстка пружина). Зі зростанням амплітуди частота коливань <strong>збільшується</strong>.</li>
      <li><strong>Кубічна ангармонічність:</strong> робить потенціальну яму асиметричною та більш «пологою» з одного боку (м'яка пружина). Зі зростанням амплітуди частота коливань <strong>зменшується</strong>.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Метод Пуанкаре–Ліндштедта (Усунення секулярних членів):</strong></p>
    <p>Розглянемо осцилятор із квартовою нелінійністю: $\\ddot{q} + \\omega_0^2 q = -\\beta q^3$. Пряме застосування теорії збурень веде до появи резонансних доданків типу $t \\sin(\\omega_0 t)$ (<em>секулярні члени</em>), які безмежно зростають при $t \\to \\infty$, що фізично абсурдно для консервативної системи. 
    <br>Для усунення цієї розбіжності метод Пуанкаре пропонує шукати не лише розклад координати $q(t) = q_0(t) + \\beta q_1(t) + \\dots$, а й розклад самої частоти: $\\omega^2 = \\omega_0^2 + \\beta \\Delta_1 + \\dots$.</p>
    <p>Перепишемо рівняння руху через нову безрозмірну шкалу часу $\\tau = \\omega t$, де $\\frac{d^2}{dt^2} = \\omega^2 \\frac{d^2}{d\\tau^2}$:</p>
    $$\\left(\\omega_0^2 + \\beta \\Delta_1\\right) \\frac{d^2 q}{d\\tau^2} + \\omega_0^2 q = -\\beta q^3$$
    <p>Зберемо члени однакового порядку за малим параметром $\\beta$:</p>
    <p><strong>Нульовий порядок ($\\\beta=0$):</strong> $\\omega_0^2 \\frac{d^2 q_0}{d\\tau^2} + \\omega_0^2 q_0 = 0 \\Rightarrow q_0(\\tau) = A \\cos\\tau$.</p>
    <p><strong>Перший порядок (поправка):</strong> $\\omega_0^2 \\left( \\frac{d^2 q_1}{d\\tau^2} + q_1 \\right) = -\\Delta_1 \\frac{d^2 q_0}{d\\tau^2} - q_0^3 = \\Delta_1 A \\cos\\tau - A^3 \\cos^3\\tau$.</p>
    <p>Використовуємо тригонометричну тотожність $\\cos^3\\tau = \\frac{3}{4}\\cos\\tau + \\frac{1}{4}\\cos(3\\tau)$:</p>
    $$\\omega_0^2 \\left( \\frac{d^2 q_1}{d\\tau^2} + q_1 \\right) = \\left( \\Delta_1 A - \\frac{3}{4}A^3 \\right) \\cos\\tau - \\frac{1}{4}A^3 \\cos(3\\tau)$$
    <p><strong>2. Критерій усунення розбіжності та фінальна частота:</strong> Справа стоїть член $\\cos\\tau$, який має частоту, що точно збігається з власною частотою лівої частини (резонанс). Він породить секулярний член, що прямує до нескінченності. Щоб цього не сталося, ми зобов'язані тотожно занулити його амплітуду:</p>
    $$\\Delta_1 A - \\frac{3}{4}A^3 = 0 \\quad \\Rightarrow \\quad \\Delta_1 = \\frac{3}{4}A^2$$
    <p>Підставимо знайдену поправку $\\Delta_1$ у вираз для повної частоти $\\omega^2 = \\omega_0^2 + \\beta \\Delta_1$:</p>
    $$\\omega^2 = \\omega_0^2 + \\frac{3}{4}\\beta A^2 \\quad \\Rightarrow \\quad \\omega(A) \\approx \\omega_0 \\left( 1 + \\frac{3}{8}\\frac{\\beta}{\\omega_0^2} A^2 \\right)$$
    <p>Це і є шукана університетська формула залежності частоти ангармонічних коливань від амплітуди $A$.</p>
  `,
  figure: `
    Зсув резонансної кривої нелінійного осцилятора (ефект жорсткої пружини).
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <line x1="60" y1="130" x2="360" y2="130" stroke="#484f58" stroke-width="1" />
        <line x1="60" y1="130" x2="60" y2="20" stroke="#484f58" stroke-width="1" />
        <text x="350" y="145" fill="#7d8590" font-size="10">Амплітуда (A)</text>
        <text x="25" y="25" fill="#7d8590" font-size="10">Частота (ω)</text>
        
        <line x1="160" y1="130" x2="160" y2="30" stroke="#58a6ff" stroke-width="1" stroke-dasharray="3,3" />
        <text x="145" y="25" fill="#58a6ff" font-size="9">Лінійна (ω₀ = const)</text>
        
        <path d="M 160 130 Q 170 80, 260 30" fill="none" stroke="#bc8cff" stroke-width="2.5" />
        <text x="245" y="23" fill="#bc8cff" font-size="10" font-weight="bold">ω(A) ~ A² (β &gt; 0)</text>
        
        <circle cx="190" cy="74" r="4" fill="#e8c96b">
          <animate attributeName="cx" values="160;230;160" dur="4s" repeatCount="indefinite" />
          <animate attributeName="cy" values="130;45;130" dur="4s" repeatCount="indefinite" />
        </circle>
      </svg>
    </div>
  `
},

29: {
  essence: `
    <p><strong>Параметричний резонанс:</strong> тип динамічної нестійкості механічної системи, за якого розгойдування коливань відбувається внаслідок <strong>періодичної зміни якогось внутрішнього параметра</strong> самої системи (наприклад, довжини підвісу маятника або його моменту інерції) під дією зовнішніх сил.</p>
    <p><strong>Головна відмінність від звичайного резонансу:</strong></p>
    <ul>
      <li>При <em>звичайному резонансі</em> зовнішня сила діє безпосередньо на координату точки ($f \\cos\\omega t$) і входить у праву частину рівняння руху як неоднорідність. Зростання амплітуди лінійне ($A \\propto t$).</li>
      <li>При <em>параметричному резонансі</em> зовнішня сила змінює коефіцієнти самого дифура (входить у ліву частину як множник при координаті). Зростання амплітуди має <strong>експоненціальний характер ($A \\propto e^{\\gamma t}$)</strong>, що робить цей ефект набагато небезпечнішим для інженерних споруд.</li>
    </ul>
    <p><strong>Найефективніша умова розгойдування:</strong> Параметричний резонанс є максимально потужним, якщо частота зміни параметра системи $\\gamma$ є вдвічі більшою за власну частоту вільних коливань осцилятора: $\\gamma \\approx 2\\omega_0$.</p>
  `,
  math: `
    <p><strong>1. Рівняння Матьє та аналіз зон нестійкості:</strong></p>
    <p>Розглянемо математичний маятник, довжина якого періодично модулюється із частотою $\\gamma$ та малою амплітудою $\\mu \\ll 1$: $l(t) = l_0(1 - \\mu \\cos\\gamma t)$. Рівняння малих коливань набуває вигляду <strong>рівняння Матьє</strong>:</p>
    $$\\ddot{q} + \\omega_0^2 (1 + \\mu \\cos\\gamma t) q = 0$$
    <p>Дослідимо систему поблизу головного резонансу: $\\gamma = 2\\omega_0 + \\epsilon$, де $\\epsilon \\ll \\omega_0$ — мала розбудова частоти. Шукаємо розв'язок у вигляді поєднання коливань із повільно змінюваними амплітудами:</p>
    $$q(t) = A(t) \\cos\\left(\\frac{\\gamma}{2}t\\right) + B(t) \\sin\\left(\\frac{\\gamma}{2}t\\right)$$
    <p><strong>2. Критерій експоненціального зростання (Ширина зони нестійкості):</strong></p>
    <p>Підставимо $q(t)$ у рівняння Матьє, знехтуємо вищими похідними $\\ddot{A}, \\ddot{B}$ та тригонометричними членами потрійних частот. Метод усереднення веде до системи зв'язаних лінійних рівнянь першого порядку:</p>
    $$\\dot{A} = \\frac{1}{2} \\left( \\epsilon + \\frac{1}{2}\\mu \\omega_0 \\right) B, \\quad \\dot{B} = -\\frac{1}{2} \\left( \\epsilon - \\frac{1}{2}\\mu \\omega_0 \\right) A$$
    <p>Шукаємо розв'язок у вигляді $\\exp(s t)$. Характеристичний показник зростання (інкремент нестійкості) дорівнює:</p>
    $$s = \\frac{1}{2} \\sqrt{\\left(\\frac{\\mu \\omega_0}{2}\\right)^2 - \\epsilon^2}$$
    <p><strong>Умова виникнення параметричного резонансу:</strong> Система стає динамічно нестійкою, а амплітуда починає експоненціально зростати, коли показник $s$ є дійсним числом ($s^2 > 0$). Це визначає строгі межі <strong>зони параметричного резонансу</strong> для частоти параметричного збудження:</p>
    $$2\\omega_0 - \\frac{\\mu \\omega_0}{2} < \\gamma < 2\\omega_0 + \\frac{\\mu \\omega_0}{2}$$
    <p>Якщо частота модуляції потрапляє всередину цього інтервалу, амплітуда коливань нестримно розлітається.</p>
  `,
  figure: `
    Експоненціальне розгойдування амплітуди при параметричному резонансі на частоті γ = 2ω₀.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <line x1="40" y1="75" x2="360" y2="75" stroke="#484f58" stroke-width="1" />
        <line x1="40" y1="140" x2="40" y2="10" stroke="#484f58" stroke-width="1" />
        <text x="345" y="90" fill="#7d8590" font-size="10">Час (t)</text>
        <text x="15" y="20" fill="#7d8590" font-size="10">Зсув (q)</text>
        
        <path d="M 40 75 Q 160 65 340 15" fill="none" stroke="#ff7b72" stroke-dasharray="3,3" stroke-width="1" />
        <path d="M 40 75 Q 160 85 340 135" fill="none" stroke="#ff7b72" stroke-dasharray="3,3" stroke-width="1" />
        
        <path d="M 40 75 Q 60 45 80 75 Q 100 110 120 75 Q 140 30 160 75 Q 185 130 210 75 Q 240 10 270 75 Q 305 145 340 75" fill="none" stroke="#3fb950" stroke-width="2">
          <style>
            path { stroke-dasharray: 1000; stroke-dashoffset: 1000; animation: draw 5s linear infinite; }
            @keyframes draw { to { stroke-dashoffset: 0; } }
          </style>
        </path>
        <text x="180" y="25" fill="#ff7b72" font-size="10" font-weight="bold">A(t) ~ exp(s·t)</text>
      </svg>
    </div>
  `
},

30: {
  essence: `
    <p><strong>Варіаційний принцип у конфігураційному просторі (Принцип найменшої дії Гамільтона):</strong> інтегральний варіаційний принцип, який стверджує, що з усіх математично можливих (уявних) шляхів переходу системи між двома фіксованими станами за заданий проміжок часу, <strong>істинним (фізичним) є той шлях, для якого функціонал механічної дії $S$ є стаціонарним</strong> (набуває екстремального значення, найчастіше — мінімуму).</p>
    <p><strong>Суть методу:</strong> Замість того, щоб розв'язувати диференціальні рівняння руху в кожен миттєвий момент часу (локальний підхід Ньютона), варіаційний принцип розглядає рух системи «глобально» — на всьому проміжку часу від $t_1$ до $t_2$. Справжня траєкторія системи у конфігураційному просторі виділяється умовою рівності нулю першої варіації дії: $\\delta S = 0$.</p>
  `,
  math: `
    <p><strong>1. Визначення функціоналу дії та його варіювання:</strong></p>
    <p>Функціонал дії Гамільтона $S$ визначається як інтеграл за часом від функції Лагранжа вздовж траєкторії руху системи:</p>
    $$S[q(t)] = \\int_{t_1}^{t_2} L(q_1, \\dots, q_s, \\dot{q}_1, \\dots, \\dot{q}_s, t) \\, dt$$
    <p>Розглянемо варіювання траєкторії: $q_i(t) \\to q_i(t) + \\delta q_i(t)$. За умовою принципу Гамільтона, кінці траєкторії є жорстко закріпленими, тобто варіації на границях інтегрування тотожно дорівнюють нулю: $\\delta q_i(t_1) = \\delta q_i(t_2) = 0$. 
    <br>Знайдемо першу варіацію дії $\\delta S$ та прирівняємо її до нуля:</p>
    $$\\delta S = \\int_{t_1}^{t_2} \\delta L \\, dt = \\int_{t_1}^{t_2} \\sum_{i=1}^s \\left( \\frac{\\partial L}{\\partial q_i} \\delta q_i + \\frac{\\partial L}{\\partial \\dot{q}_i} \\delta \\dot{q}_i \\right) dt = 0$$
    <p><strong>2. Інтегрування частинами та вивід рівнянь руху:</strong> Враховуючи, що варіація швидкості є похідною від варіації координати $\\delta \\dot{q}_i = \\frac{d}{dt}(\\delta q_i)$, інтегруємо другий доданок у дужках частинами:</p>
    $$\\int_{t_1}^{t_2} \\frac{\\partial L}{\\partial \\dot{q}_i} \\frac{d}{dt}(\\delta q_i) \\, dt = \\left. \\frac{\\partial L}{\\partial \\dot{q}_i} \\delta q_i \\right|_{t_1}^{t_2} - \\int_{t_1}^{t_2} \\frac{d}{dt}\\left(\\frac{\\partial L}{\\partial \\dot{q}_i}\\right) \\delta q_i \\, dt$$
    <p>Позаінтегральний член зникає, оскільки $\\delta q_i(t_1) = \\delta q_i(t_2) = 0$. Підставляємо вираз назад в інтеграл дії:</p>
    $$\\delta S = \\int_{t_1}^{t_2} \\sum_{i=1}^s \\left[ \\frac{\\partial L}{\\partial q_i} - \\frac{d}{dt}\\left(\\frac{\\partial L}{\\partial \\dot{q}_i}\\right) \\right] \\delta q_i \\, dt = 0$$
    <p>Внаслідок абсолютної довільності та незалежності варіацій координат $\\delta q_i(t)$ всередині інтервалу (за фундаментальною лемою варіаційного числення), підінтегральний вираз для кожної координати окремо має дорівнювати нулю. Це повертає нас до рівнянь Лагранжа другого роду:</p>
    $$\\frac{d}{dt}\\left(\\frac{\\partial L}{\\partial \\dot{q}_i}\\right) - \\frac{\\partial L}{\\partial q_i} = 0, \\quad i = 1, 2, \\dots, s$$
  `,
  figure: `
    Екстремальна (істинна) траєкторія та її варіаційні околиці у конфігураційному просторі.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <circle cx="60" cy="110" r="4" fill="#58a6ff" />
        <text x="50" y="130" fill="#58a6ff" font-size="10">Точка 1 (t₁)</text>
        <circle cx="340" cy="40" r="4" fill="#58a6ff" />
        <text x="325" y="60" fill="#58a6ff" font-size="10">Точка 2 (t₂)</text>
        
        <path d="M 60 110 Q 180 30 340 40" fill="none" stroke="#e8c96b" stroke-width="2.5" />
        <text x="160" y="25" fill="#e8c96b" font-size="10" font-weight="bold">Дійсна траєкторія (δS = 0)</text>
        
        <path d="M 60 110 Q 170 65 340 40" fill="none" stroke="#484f58" stroke-width="1" stroke-dasharray="3,3" />
        <path d="M 60 110 Q 210 15 340 40" fill="none" stroke="#484f58" stroke-width="1" stroke-dasharray="3,3" />
        
        <line x1="180" y1="53" x2="175" y2="76" stroke="#ff7b72" stroke-width="1.2" marker-end="url(#arr-30-r)" />
        <text x="182" y="70" fill="#ff7b72" font-size="10">δq(t)</text>
        
        <defs>
          <marker id="arr-30-r" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#ff7b72" /></marker>
        </defs>
      </svg>
    </div>
  `
},

31: {
  essence: `
    <p><strong>Симетрія простору-часу та закони збереження. Теорема Ньотер:</strong> встановлює фундаментальний зв'язок між глибокими геометричними властивостями нашого Всесвіту (симетріями) та динамічними законами збереження фізичних величин. 
    <br><strong>Теорема Нетер стверджує:</strong> кожній неперервній однопараметричній групі симетрії лагранжіана механічної системи відповідає строгий закон збереження певної фізичної величини (інтеграл руху).</p>
    <p>Три класичні закони збереження механіки Ньютона повністю виводяться з геометричних симетрій чотиривимірного простору-часу:</p>
    <ul>
      <li><strong>Однорідність часу $\\Rightarrow$ Закон збереження енергії:</strong> Фізичні властивості системи не змінюються при зсуві початку відліку часу ($t \\to t + \\epsilon$). Лагранжіан не залежить від часу явно ($\\frac{\\partial L}{\\partial t} = 0$).</li>
      <li><strong>Однорідність простору $\\Rightarrow$ Закон збереження імпульсу:</strong> Властивості системи інваріантні відносно паралельного перенесення всієї системи у просторі як цілого на довільний малий вектор ($\\mathbf{r} \\to \\mathbf{r} + \\vec{\\epsilon}$).</li>
      <li><strong>Ізотропність простору $\\Rightarrow$ Закон збереження моменту імпульсу:</strong> Властивості системи інваріантні відносно просторового повороту системи як цілого на довільний малий кут навколо будь-якої осі ($\\mathbf{r} \\to \\mathbf{r} + \\delta\\vec{\\varphi} \\times \\mathbf{r}$).</li>
    </ul>
  `,
  math: `
    <p><strong>1. Суворий вивід Закону збереження імпульсу з однорідності простору за Нетер:</strong></p>
    <p>Розглянемо паралельний зсув замкненої системи $N$ частинок на нескінченно малий вектор $\\vec{\\epsilon} = \\mathbf{const}$. При цьому координати всіх точок змінюються однакове: $\\mathbf{r}_a \\to \\mathbf{r}_a + \\vec{\\epsilon}$, а швидкості лишаються незмінними ($\\delta \\mathbf{v}_a = \\dot{\\vec{\\epsilon}} = 0$).</p>
    <p>Внаслідок однорідності простору лагранжіан системи має бути абсолютно інваріантним відносно цього перетворення, тобто його повна варіація $\\delta L$ дорівнює нулю:</p>
    $$\\delta L = \\sum_{a=1}^N \\left( \\frac{\\partial L}{\\partial \\mathbf{r}_a} \\cdot \\delta \\mathbf{r}_a + \\frac{\\partial L}{\\partial \\mathbf{v}_a} \\cdot \\delta \\mathbf{v}_a \\right) = \\sum_{a=1}^N \\frac{\\partial L}{\\partial \\mathbf{r}_a} \\cdot \\vec{\\epsilon} = \\vec{\\epsilon} \\cdot \\left( \\sum_{a=1}^N \\frac{\\partial L}{\\partial \\mathbf{r}_a} \\right) = 0$$
    <p>Оскільки вектор зсуву $\\vec{\\epsilon}$ є абсолютно довільним, сума частинних похідних лагранжіана за координатами має тотожно дорівнювати нулю. Замінимо $\\frac{\\partial L}{\\partial \\mathbf{r}_a}$ за рівняннями Лагранжа на похідну від імпульсу $\\frac{d}{dt}\\left(\\frac{\\partial L}{\\partial \\mathbf{v}_a}\\right) = \\dot{\\mathbf{p}}_a$:</p>
    $$\\sum_{a=1}^N \\frac{\\partial L}{\\partial \\mathbf{r}_a} = 0 \\quad \\Rightarrow \\quad \\sum_{a=1}^N \\frac{d}{dt} \\left( \\frac{\\partial L}{\\partial \\mathbf{v}_a} \\right) = \\frac{d}{dt} \\left( \\sum_{a=1}^N \\mathbf{p}_a \\right) = 0$$
    <p>Вираз під знаком похідної є повним імпульсом системи $\\mathbf{P}$. Його похідна за часом дорівнює нулю, що доводить закон збереження імпульсу як прямий наслідок геометричної однорідності простору:</p>
    $$\\mathbf{P} = \\sum_{a=1}^N \\mathbf{p}_a = \\mathbf{const} \\quad \\Rightarrow \\quad \\frac{d\\mathbf{P}}{dt} = 0$$
  `,
  figure: `
    Геометрична однорідність простору та інваріантність лагранжіана замкненої системи.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g id="sys-origin">
          <circle cx="100" cy="50" r="6" fill="#58a6ff" />
          <circle cx="70" cy="110" r="10" fill="#bc8cff" />
          <line x1="100" y1="50" x2="70" y2="110" stroke="#30363d" stroke-width="1" />
          <text x="75" y="40" fill="#7d8590" font-size="9">Лагранжіан L</text>
        </g>
        
        <g stroke="#e8c96b" stroke-width="1.5" fill="none">
          <line x1="100" y1="50" x2="250" y2="50" stroke-dasharray="3,3" marker-end="url(#arr-31-y)" />
          <line x1="70" y1="110" x2="220" y2="110" stroke-dasharray="3,3" marker-end="url(#arr-31-y)" />
          <text x="150" y="42" fill="#e8c96b" font-size="10" font-family="monospace">вектор зсуву ε</text>
        </g>
        
        <g id="sys-shifted" transform="translate(150, 0)">
          <circle cx="100" cy="50" r="6" fill="#58a6ff" opacity="0.6" />
          <circle cx="70" cy="110" r="10" fill="#bc8cff" opacity="0.6" />
          <line x1="100" y1="50" x2="70" y2="110" stroke="#30363d" stroke-width="1" />
          <text x="75" y="40" fill="#3fb950" font-size="9" font-weight="bold">L' = L (δL = 0)</text>
        </g>
        
        <text x="95" y="140" fill="#3fb950" font-size="11" font-weight="bold">Наслідок: dP/dt = 0 (Імпульс зберігається)</text>
        
        <defs>
          <marker id="arr-31-y" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
        </defs>
      </svg>
    </div>
  `
},

32: {
  essence: `
    <p><strong>Перетворення Лежандра. Канонічні рівняння Гамільтона:</strong> математичний апарат, що дозволяє перейти від лагранжого опису механічної системи в просторі узагальнених координат і швидкостей $(q, \\dot{q}, t)$ до гамільтонового опису у фазовому просторі узагальнених координат і імпульсів $(q, p, t)$.</p>
    <ul>
      <li><strong>Перетворення Лежандра:</strong> гладке відображення, яке замінює незалежні змінні функції (швидкості $\\dot{q}$) на похідні цієї функції за даними змінними (імпульси $p$), не втрачаючи при цьому інформації про саму систему.</li>
      <li><strong>Функція Гамільтона (Гамільтоніан $H$):</strong> енергетична функція фазового простору, яка для склерономних потенціальних систем чисельно збігається з повною механічною енергією системи ($H = T + U$).</li>
      <li><strong>Канонічні рівняння:</strong> система $2s$ диференціальних рівнянь першого порядку, що мають дивовижну кососиметричну структуру. Вони набагато зручніші для якісного та чисельного аналізу, ніж $s$ рівнянь Лагранжа другого порядку.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Математичне визначення узагальненого імпульсу та перетворення Лежандра:</strong></p>
    <p>Визначимо узагальнений імпульс $p_i$ як частинну похідну лагранжіана за узагальненою швидкістю: $p_i = \\frac{\\partial L(q, \\dot{q}, t)}{\\partial \\dot{q}_i}$. Припустимо, що матриця Гессе є невиродженою ($\\det\\|\\partial^2 L / \\partial \\dot{q}_i \\partial \\dot{q}_j\\| \\neq 0$), що дозволяє однозначно виразити швидкості через імпульси: $\\dot{q}_i = \\dot{q}_i(q, p, t)$.</p>
    <p>Функція Гамільтона $H(q, p, t)$ задається за допомогою перетворення Лежандра:</p>
    $$H(q, p, t) = \\sum_{i=1}^s p_i \\dot{q}_i - L(q, \\dot{q}(q,p,t), t)$$
    
    <p><strong>2. Диференціал Гамільтоніана та вивід рівнянь руху:</strong> Знайдемо повний диференціал функції $H$ двома способами. 
    <br><em>Спосіб 1:</em> прямо із визначення функції $H(q,p,t)$:</p>
    $$dH = \\sum_{i=1}^s (\\dot{q}_i \\, dp_i + p_i \\, d\\dot{q}_i) - \\sum_{i=1}^s \\left( \\frac{\\partial L}{\\partial q_i} \\, dq_i + \\frac{\\partial L}{\\partial \\dot{q}_i} \\, d\\dot{q}_i \\right) - \\frac{\\partial L}{\\partial t} \\, dt$$
    <p>Оскільки за визначенням $p_i = \\frac{\\partial L}{\\partial \\dot{q}_i}$, другого та четвертого доданків взаємно знищуються:</p>
    $$dH = \\sum_{i=1}^s \\dot{q}_i \\, dp_i - \\sum_{i=1}^s \\frac{\\partial L}{\\partial q_i} \\, dq_i - \\frac{\\partial L}{\\partial t} \\, dt$$
    <p>Замінимо $\\frac{\\partial L}{\\partial q_i}$ за рівняннями Лагранжа на $\\dot{p}_i$:</p>
    $$dH = \\sum_{i=1}^s \\dot{q}_i \\, dp_i - \\sum_{i=1}^s \\dot{p}_i \\, dq_i - \\frac{\\partial L}{\\partial t} \\, dt$$
    <p><em>Спосіб 2:</em> формальний запис диференціала як функції незалежних змінних $(q, p, t)$:</p>
    $$dH = \\sum_{i=1}^s \\left( \\frac{\\partial H}{\\partial p_i} \\, dp_i + \\frac{\\partial H}{\\partial q_i} \\, dq_i \\right) + \\frac{\\partial H}{\\partial t} \\, dt$$
    
    <p><strong>3. Канонічна система Гамільтона:</strong> Прирівнюючи коефіцієнти біля незалежних диференціалів $dp_i$, $dq_i$ та $dt$ у обох виразах, отримуємо **канонічні рівняння Гамільтона**:</p>
    $$\\dot{q}_i = \\frac{\\partial H}{\\partial p_i}, \\quad \\dot{p}_i = -\\frac{\\partial H}{\\partial q_i}, \\quad \\frac{\\partial H}{\\partial t} = -\\frac{\\partial L}{\\partial t}$$
  `,
  figure: `
    Геометричний зміст перетворення Лежандра (зміна опуклої функції дотичними).
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <line x1="50" y1="130" x2="350" y2="130" stroke="#484f58" stroke-width="1" />
        <line x1="50" y1="130" x2="50" y2="20" stroke="#484f58" stroke-width="1" />
        <text x="340" y="145" fill="#7d8590" font-size="10">Швидкість (q̇)</text>
        <text x="15" y="25" fill="#7d8590" font-size="10">L, H</text>
        
        <path d="M 50 130 Q 180 50 320 20" fill="none" stroke="#58a6ff" stroke-width="2" />
        <text x="260" y="45" fill="#58a6ff" font-size="10" font-weight="bold">L(q̇)</text>
        
        <line x1="50" y1="95" x2="280" y2="10" stroke="#e8c96b" stroke-width="1.5" />
        <circle cx="165" cy="53" r="3" fill="#ff7b72" />
        
        <line x1="50" y1="130" x2="50" y2="95" stroke="#bc8cff" stroke-width="2.5" />
        <text x="15" y="115" fill="#bc8cff" font-size="11" font-weight="bold">-H(p)</text>
        
        <text x="100" y="85" fill="#e8c96b" font-size="9">нахил = p = ∂L/∂q̇</text>
        <text x="60" y="145" fill="#7d8590" font-size="8">Взаємозв'язок: H = p·q̇ - L</text>
      </svg>
    </div>
  `
},

33: {
  essence: `
    <p><strong>Варіаційний принцип у фазовому просторі (Принцип найменшої дії у формі Пуанкаре–Каратеодорі):</strong> розширення класичного принципу Гамільтона на випадок, коли варіювання траєкторії системи здійснюється безпосередньо у фазовому просторі $2s$ вимірів.</p>
    <p><strong>Основна концептуальна відмінність:</strong></p>
    <ul>
      <li>У <em>конфігураційному просторі</em> (Лагранж) координати $q_i$ є жорстко зв'язаними зі швидкостями через операцію диференціювання $\\dot{q}_i = \\frac{dq_i}{dt}$. Варіюючи координату $\\delta q$, ми автоматично жорстко змінювали варіацію швидкості $\\delta \\dot{q} = \\frac{d}{dt}(\\delta q)$.</li>
      <li>У <em>фазовому просторі</em> (Гамільтон) координати $q_i$ та імпульси $p_i$ розглядаються математично як **абсолютно незалежні змінні**. При варіюванні функціоналу дії варіації $\\delta q_i(t)$ та $\\delta p_i(t)$ вибираються автономно одна від одної.</li>
      <li>Гранична умова фіксації кінців накладається **тільки на координати**: $\\delta q_i(t_1) = \\delta q_i(t_2) = 0$. Імпульси $p_i(t)$ на границях інтегрування $t_1, t_2$ можуть варіюватися абсолютно вільно ($\\delta p_i(t_1) \\neq 0$).</li>
    </ul>
  `,
  math: `
    <p><strong>1. Функціонал дії у фазовому просторі:</strong> Запишемо дію, підставивши лагранжіан, виражений через перетворення Лежандра ($L = \\sum p_i \\dot{q}_i - H$):</p>
    $$S[q(t), p(t)] = \\int_{t_1}^{t_2} \\left[ \\sum_{i=1}^s p_i \\dot{q}_i - H(q, p, t) \\right] dt$$
    <p><strong>2. Варіювання незалежних траєкторій координати та імпульсу:</strong></p>
    <p>Знайдемо повну варіацію функціоналу дії $\\delta S = 0$, варіюючи окремо $q_i \\to q_i + \\delta q_i$ та $p_i \\to p_i + \\delta p_i$:</p>
    $$\\delta S = \\int_{t_1}^{t_2} \\sum_{i=1}^s \\left( \\dot{q}_i \\, \\delta p_i + p_i \\, \\delta \\dot{q}_i - \\frac{\\partial H}{\\partial q_i} \\, \\delta q_i - \\frac{\\partial H}{\\partial p_i} \\, \\delta p_i \\right) dt = 0$$
    <p>Інтегруємо другий доданок ($p_i \\, \\delta \\dot{q}_i = p_i \\frac{d}{dt}(\\delta q_i)$) частинами за часом:</p>
    $$\\int_{t_1}^{t_2} p_i \\frac{d}{dt}(\\delta q_i) \\, dt = \\left. p_i \\delta q_i \\right|_{t_1}^{t_2} - \\int_{t_1}^{t_2} \\dot{p}_i \\, \\delta q_i \\, dt$$
    <p>Позаинтегральний член тотожно зникає через граничні умови для координат ($\\delta q_i(t_1) = \\delta q_i(t_2) = 0$). Зберемо інтеграл назад, групуючи члени окремо при незалежних варіаціях $\\delta p_i$ та $\\delta q_i$:</p>
    $$\\delta S = \\int_{t_1}^{t_2} \\sum_{i=1}^s \\left[ \\left( \\dot{q}_i - \\frac{\\partial H}{\\partial p_i} \\right) \\delta p_i - \\left( \\dot{p}_i + \\frac{\\partial H}{\\partial q_i} \\right) \\delta q_i \\right] dt = 0$$
    <p><strong>3. Отримання рівнянь Гамільтона:</strong> Через повну математичну незалежність і довільність варіацій $\\delta q_i(t)$ та $\\delta p_i(t)$ всередині часового проміжку, обидві круглі дужки під інтегралом мають незалежно дорівнювати нулю для кожного індексу $i$. Це безпосередньо дає систему канонічних рівнянь:</p>
    $$\\dot{q}_i - \\frac{\\partial H}{\\partial p_i} = 0 \\quad \\Rightarrow \\quad \\dot{q}_i = \\frac{\\partial H}{\\partial p_i}$$
    $$\\dot{p}_i + \\frac{\\partial H}{\\partial q_i} = 0 \\quad \\Rightarrow \\quad \\dot{p}_i = -\\frac{\\partial H}{\\partial q_i}$$
  `,
  figure: `
    Варіювання фазової траєкторії. Вільні імпульси та закріплені координати на межах.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <line x1="40" y1="120" x2="360" y2="120" stroke="#484f58" stroke-width="1" />
        <line x1="50" y1="130" x2="50" y2="20" stroke="#484f58" stroke-width="1" />
        <text x="350" y="135" fill="#7d8590" font-size="10">Координата (q)</text>
        <text x="25" y="25" fill="#7d8590" font-size="10">Імпульс (p)</text>
        
        <line x1="100" y1="130" x2="100" y2="20" stroke="#30363d" stroke-dasharray="4,4" />
        <text x="90" y="145" fill="#58a6ff" font-size="9">q(t₁)=q₁</text>
        <line x1="300" y1="130" x2="300" y2="20" stroke="#30363d" stroke-dasharray="4,4" />
        <text x="290" y="145" fill="#58a6ff" font-size="9">q(t₂)=q₂</text>
        
        <path d="M 100 90 Q 200 30 300 60" fill="none" stroke="#3fb950" stroke-width="2.5" />
        <text x="160" y="40" fill="#3fb950" font-size="10" font-weight="bold">Дійсний рух (δS = 0)</text>
        
        <path d="M 100 110 Q 190 15 300 40" fill="none" stroke="#ff7b72" stroke-width="1" stroke-dasharray="2,2" />
        
        <line x1="100" y1="110" x2="100" y2="90" stroke="#ff7b72" stroke-width="1.5" />
        <text x="62" y="105" fill="#ff7b72" font-size="9">δp(t₁) ≠ 0</text>
        <line x1="300" y1="60" x2="300" y2="40" stroke="#ff7b72" stroke-width="1.5" />
        <text x="310" y="50" fill="#ff7b72" font-size="9">δp(t₂) ≠ 0</text>
      </svg>
    </div>
  `
},

34: {
  essence: `
    <p><strong>Канонічні перетворення і твірні функції:</strong> це заміна фазових змінних (старих координат і імпульсів $q, p$ на нові $Q, P$), яка повністю зберігає незмінною кососиметричну канонічну форму рівнянь Гамільтона.</p>
    <p>Головна мета таких перетворень — підібрати таку нову систему координат, у якій новий гамільтоніан $K(Q,P,t)$ став би тотожним нулем або залежав лише від імпульсів. Тоді рівняння руху розв'язуються миттєво.</p>
    <ul>
      <li><strong>Твірна функція:</strong> функція, яка одночасно залежить від однієї старої та однієї нової фазової змінної (і, можливо, часу) та повністю задає зв'язок між ними через свої частинні похідні.</li>
      <li><strong>Чотири базові типи твірних функцій (за залежністю від змінних):</strong>
        <ul>
          <li>$F_1(q, Q, t)$: зв'язує старі та нові координати.</li>
          <li>$F_2(q, P, t)$: найуживаніший тип (старі координати, нові імпульси).</li>
          <li>$F_3(p, Q, t)$: старі імпульси, нові координати.</li>
          <li>$F_4(p, P, t)$: старі імпульси, нові імпульси.</li>
        </ul>
      </li>
    </ul>
  `,
  math: `
    <p><strong>1. Умова канонічності та математичний вивід для функції $F_2(q, P, t)$:</strong></p>
    <p>Щоб нові змінні $(Q, P)$ були канонічними, вони мають задовольняти варіаційному принципу найменшої дії у фазовому просторі. Тобто підінтегральні вирази старої та нової дії можуть відрізнятися максимум на повний диференціал деякої функції $F$ (яка і є твірною):</p>
    $$\\sum_{i=1}^s p_i d q_i - H dt = \\sum_{i=1}^s P_i d Q_i - K dt + dF$$
    <p>Нехай твірна функція має вигляд $F = F_2(q, P, t) - \\sum P_i Q_i$. Підставимо її повний диференціал $dF_2$ у вираз:</p>
    $$\\sum_{i=1}^s p_i d q_i - H dt = \\sum_{i=1}^s P_i d Q_i - K dt + dF_2(q,P,t) - \\sum_{i=1}^s P_i d Q_i - \\sum_{i=1}^s Q_i d P_i$$
    <p>Після взаємного знищення членів $\\sum P_i d Q_i$, розпишемо повний диференціал $dF_2 = \\sum \\frac{\\partial F_2}{\\partial q_i} dq_i + \\sum \\frac{\\partial F_2}{\\partial P_i} dP_i + \\frac{\\partial F_2}{\\partial t} dt$:</p>
    $$\\sum_{i=1}^s p_i d q_i - H dt = \\sum_{i=1}^s \\frac{\\partial F_2}{\\partial q_i} dq_i + \\sum_{i=1}^s \\left( \\frac{\\partial F_2}{\\partial P_i} - Q_i \\right) dP_i + \\left( K + \\frac{\\partial F_2}{\\partial t} \\right) dt$$
    <p>Прирівнюючи коефіцієнти біля незалежних диференціалів $dq_i$, $dP_i$ та $dt$, отримуємо **формули канонічного перетворення другого типу**:</p>
    $$p_i = \\frac{\\partial F_2(q, P, t)}{\\partial q_i}, \\quad Q_i = \\frac{\\partial F_2(q, P, t)}{\\partial P_i}, \\quad K = H + \\frac{\\partial F_2(q, P, t)}{\\partial t}$$
    
    <p><strong>2. Важливі приклади канонічних перетворень:</strong></p>
    <ul>
      <li><strong>Тотожне перетворення:</strong> Задається функцією $F_2(q, P) = \\sum_{i=1}^s q_i P_i$. Тоді: $p_i = \\frac{\\partial F_2}{\\partial q_i} = P_i$, а $Q_i = \\frac{\\partial F_2}{\\partial P_i} = q_i$. Змінні не змінюються.</li>
      <li><strong>Взаємна заміна координат та імпульсів (Кососиметрія):</strong> Задається функцією $F_1(q, Q) = \\sum_{i=1}^s q_i Q_i$. Формули дають: $p_i = Q_i$, а $P_i = -q_i$. Координати стали імпульсами, а імпульси — координатами зі знаком мінус.</li>
    </ul>
  `,
  figure: `
    Збереження структури фазового простору при канонічному перенесенні змінних.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g transform="translate(0,0)">
          <line x1="40" y1="120" x2="150" y2="120" stroke="#484f58" />
          <line x1="50" y1="130" x2="50" y2="40" stroke="#484f58" />
          <text x="140" y="135" fill="#7d8590" font-size="9">q</text>
          <text x="35" y="45" fill="#7d8590" font-size="9">p</text>
          <rect x="70" y="60" width="40" height="40" fill="#58a6ff" fill-opacity="0.2" stroke="#58a6ff" stroke-width="1.5" />
          <text x="75" y="85" fill="#58a6ff" font-size="9">Площа dqp</text>
        </g>
        
        <g stroke="#e8c96b" stroke-width="1.5" fill="none">
          <path d="M 160 80 Q 200 60 230 80" marker-end="url(#arr-34-y)" />
          <text x="175" y="55" fill="#e8c96b" font-size="9" font-family="monospace">F₂(q, P, t)</text>
        </g>
        
        <g transform="translate(200,0)">
          <line x1="40" y1="120" x2="150" y2="120" stroke="#484f58" />
          <line x1="50" y1="130" x2="50" y2="40" stroke="#484f58" />
          <text x="140" y="135" fill="#7d8590" font-size="9">Q</text>
          <text x="35" y="45" fill="#7d8590" font-size="9">P</text>
          <path d="M 70 80 L 120 50 L 100 100 L 60 110 Z" fill="#bc8cff" fill-opacity="0.2" stroke="#bc8cff" stroke-width="1.5" />
          <text x="73" y="80" fill="#bc8cff" font-size="9">Площа dQP</text>
        </g>
        
        <defs>
          <marker id="arr-34-y" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
        </defs>
      </svg>
    </div>
  `
},

35: {
  essence: `
    <p><strong>Інтеграли руху та дужки Пуассона:</strong> фундаментальний алгебраїчний підхід до знаходження законів збереження та дослідження еволюції механічних систем у часі без безпосереднього інтегрування диференціальних рівнянь.</p>
    <ul>
      <li><strong>Дужки Пуассона:</strong> диференціальна операція над двома довільними функціями фазового простору $f(q, p, t)$ та $g(q, p, t)$, яка має властивості антисиметричності, лінійності та задовольняє тотожності Якобі.</li>
      <li><strong>Інтеграл руху (закон збереження):</strong> функція фазових змінних і часу $I(q, p, t)$, яка зберігає своє постійне значення вздовж будь-якої істинної (фізичної) траєкторії руху системи: $\\frac{dI}{dt} = 0$.</li>
      <li><strong>Теорема Пуассона про інтеграли руху:</strong> Якщо система має два незалежні інтеграли руху $I_1$ та $I_2$, то їхні дужки Пуассона $[I_1, I_2]$ також є інтегралом руху цієї системи. Це дозволяє генерувати нові закони збереження чисто алгебраїчно.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Математичне визначення дужок Пуассона:</strong></p>
    <p>Для двох диференційовних функцій $f(q, p, t)$ та $g(q, p, t)$ дужки Пуассона задаються сумою за всіма ступенями вільності:</p>
    $$[f, g] = \\sum_{i=1}^s \\left( \\frac{\\partial f}{\\partial q_i}\\frac{\\partial g}{\\partial p_i} - \\frac{\\partial f}{\\partial p_i}\\frac{\\partial g}{\\partial q_i} \\right)$$
    
    <p><strong>2. Фундаментальні (канонічні) дужки Пуассона:</strong> Якщо замість абстрактних функцій підставити самі фазові змінні, ми отримаємо базові співвідношення, які є критерієм канонічності будь-якого базису:</p>
    $$[q_i, q_j] = 0, \\quad [p_i, p_j] = 0, \\quad [q_i, p_j] = \\delta_{ij} \\quad (\\text{де } \\delta_{ij} - \\text{символ Кронекера})$$
    
    <p><strong>3. Рівняння руху та критерій збереження величини:</strong></p>
    <p>Знайдемо повну похідну за часом від довільної фізичної величини $f(q, p, t)$ вздовж траєкторії руху системи, використовуючи ланцюжкове правило диференціювання:</p>
    $$\\frac{df}{dt} = \\frac{\\partial f}{\\partial t} + \\sum_{i=1}^s \\left( \\frac{\\partial f}{\\partial q_i}\\dot{q}_i + \\frac{\\partial f}{\\partial p_i}\\dot{p}_i \\right)$$
    <p>Замінимо швидкості $\\dot{q}_i$ та $\\dot{p}_i$ за канонічними рівняннями Гамільтона на $\\frac{\\partial H}{\\partial p_i}$ та $-\\frac{\\partial H}{\\partial q_i}$ відповідно:</p>
    $$\\frac{df}{dt} = \\frac{\\partial f}{\\partial t} + \\sum_{i=1}^s \\left( \\frac{\\partial f}{\\partial q_i}\\frac{\\partial H}{\\partial p_i} - \\frac{\\partial f}{\\partial p_i}\\frac{\\partial H}{\\partial q_i} \\right) \\, \\Rightarrow \\, \\frac{df}{dt} = \\frac{\\partial f}{\\partial t} + [f, H]$$
    <p>Це найважливіший вираз теорфізу. З нього випливає **критерій інтеграла руху**: функція $f$ є законом збереження ($\\frac{df}{dt} = 0$) тоді й тільки тоді, коли:</p>
    $$\\frac{\\partial f}{\\partial t} + [f, H] = 0$$
    <p>Якщо величина $f$ не залежить від часу явно ($\\frac{\\partial f}{\\partial t}=0$), умова збереження перетворюється на вимогу її ортогональності гамільтоніану в сенсі Пуассона: <strong>$[f, H] = 0$</strong>.</p>
  `,
  figure: `
    Алгебраїчна структура дужок Пуассона. Комутативне змішування векторних полів.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <path d="M 50 100 Q 200 40 350 100" fill="none" stroke="#484f58" stroke-width="1" />
        <path d="M 50 80 Q 200 20 350 80" fill="none" stroke="#3fb950" stroke-width="1.5" />
        <text x="60" y="35" fill="#3fb950" font-size="10" font-weight="bold">Поверхня енергії H = const</text>
        
        <line x1="160" y1="53" x2="130" y2="20" stroke="#58a6ff" stroke-width="2" marker-end="url(#arr-35-b)" />
        <text x="110" y="18" fill="#58a6ff" font-size="10">X_f (Потік f)</text>
        
        <line x1="160" y1="53" x2="230" y2="48" stroke="#ff7b72" stroke-width="2" marker-end="url(#arr-35-r)" />
        <text x="235" y="45" fill="#ff7b72" font-size="10">X_H (Потік Гамільтона)</text>
        
        <circle cx="160" cy="53" r="4" fill="#e8c96b" />
        <text x="155" y="70" fill="#e8c96b" font-size="9">x=(q,p)</text>
        
        <text x="110" y="135" fill="#bc8cff" font-size="11" font-weight="bold" font-family="monospace">df/dt = ∂f/∂t + [f, H]</text>
        
        <defs>
          <marker id="arr-35-b" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#58a6ff" /></marker>
          <marker id="arr-35-r" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#ff7b72" /></marker>
        </defs>
      </svg>
    </div>
  `
},

36: {
  essence: `
    <p><strong>Рівняння Гамільтона–Якобі для твірної функції:</strong> це диференціальне рівняння в частинних похідних першого порядку відносно невідомої твірної функції $S(q, P, t)$, яка називається <strong>головною функцією Гамільтона</strong> (або класичною дією).</p>
    <p><strong>Головна ідея методу:</strong> Ми шукаємо таке канонічне перетворення $(q, p) \\to (Q, P)$, яке перевело б систему у стан повної статичності, де новий гамільтоніан $K \\equiv 0$. З канонічних рівнянь Гамільтона миттєво випливає, що в такій системі всі нові координати й імпульси стають сталими константами руху: $\\dot{Q}_i = 0 \\Rightarrow Q_i = \\beta_i = \\mathbf{const}$, $\\dot{P}_i = 0 \\Rightarrow P_i = \\alpha_i = \\mathbf{const}$.</p>
    <p>Як твірна функція такого перетворення обирається функція другого типу $F_2(q, P, t) \\equiv S(q, \\alpha, t)$, що зв'язує старі координати $q_i$ та нові постійні імпульси $\\alpha_i$.</p>
  `,
  math: `
    <p><strong>1. Математичний вивід рівняння Гамільтона–Якобі:</strong></p>
    <p>Згадаємо формулу трансформації гамільтоніана при канонічному перетворенні другого типу з питання №34: $K = H(q, p, t) + \\frac{\\partial F_2}{\\partial t}$. 
    <br>Оскільки ми вимагаємо, щоб новий гамільтоніан занулився ($K = 0$), отримуємо: $H(q, p, t) + \\frac{\\partial F_2}{\\partial t} = 0$.</p>
    <p>Підставимо в це рівняння вираз для старого імпульсу через твірну функцію $p_i = \\frac{\\partial F_2}{\\partial q_i} = \\frac{\\partial S}{\\partial q_i}$ та замінимо нові імпульси $L$ на константи $\\alpha_i$. Отримуємо **рівняння Гамільтона–Якобі**:</p>
    $$H\\left(q_1, \\dots, q_s, \\frac{\\partial S}{\\partial q_1}, \\dots, \\frac{\\partial S}{\\partial q_s}, t\\right) + \\frac{\\partial S}{\\partial t} = 0$$
    <p>Якщо вихідна система є консервативною ($H$ не залежить від $t$ явно), то залежність від часу можна відокремити з самого початку: $S(q, \\alpha, t) = S_0(q, \\alpha) - E t$, де $E = H = \\mathbf{const}$ — повна енергія, а $S_0$ — <em>укорочена дія</em>, яка задовольняє стаціонарному рівнянню:</p>
    $$H\\left(q, \\frac{\\partial S_0}{\\partial q}\\right) = E$$
    <p><strong>2. Знаходження закону руху (Теорема Якобі):</strong> Якщо знайдено повний інтеграл рівняння $S = S(q_1, \\dots, q_s, \\alpha_1, \\dots, \\alpha_s, t)$, що містить $s$ незалежних констант інтегрування $\\alpha_i$, то загальний розв'язок рівнянь руху (траєкторія) знаходиться чисто алгебраїчно з системи рівнянь:</p>
    $$\\frac{\\partial S(q, \\alpha, t)}{\\partial \\alpha_i} = \\beta_i, \\quad i = 1, 2, \\dots, s$$
    <p>Розв'язуючи цю систему відносно $q_i$, знаходимо явний закон руху $q_i = stroke_i(\\alpha, \\beta, t)$ без жодного подальшого інтегрування дифурів.</p>
  `,
  figure: `
    Концепція методу Гамільтона-Якобі: відображення складної траєкторії у фіксовану точку фазового простору констант (α, β).
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g transform="translate(0,0)">
          <path d="M 40 110 Q 90 30, 120 100 T 170 40" fill="none" stroke="#ff7b72" stroke-width="1.5" />
          <circle cx="170" cy="40" r="4" fill="#ff7b72" />
          <text x="40" y="25" fill="#ff7b72" font-size="10" font-weight="bold">Динамічний рух (q, p)</text>
          <text x="40" y="135" fill="#7d8590" font-size="8">Складні дифури 2-го порядку</text>
        </g>
        
        <g stroke="#e8c96b" stroke-width="1.5" fill="none">
          <path d="M 185 75 L 225 75" marker-end="url(#arr-36-y)" />
          <text x="188" y="65" fill="#e8c96b" font-size="9" font-family="monospace">S(q, α, t)</text>
        </g>
        
        <g transform="translate(210,0)">
          <line x1="40" y1="120" x2="150" y2="120" stroke="#484f58" />
          <line x1="50" y1="130" x2="50" y2="40" stroke="#484f58" />
          <text x="140" y="135" fill="#58a6ff" font-size="9">β</text>
          <text x="35" y="45" fill="#58a6ff" font-size="9">α</text>
          <circle cx="100" cy="70" r="5" fill="#58a6ff" />
          <text x="110" y="74" fill="#58a6ff" font-size="10" font-weight="bold">K ≡ 0 (Спокій)</text>
          <text x="55" y="25" fill="#7d8590" font-size="8">Траєкторія = Статична точка</text>
        </g>
        
        <defs>
          <marker id="arr-36-y" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
        </defs>
      </svg>
    </div>
  `
},

37: {
  essence: `
    <p><strong>Метод відокремлення змінних у рівнянні Гамільтона–Якобі в сферичній системі координат (ССК):</strong> це потужний практичний метод інтегрування рівняння Гамільтона–Якобі для систем, що мають просторову або осьову симетрію потенціалу $U(r, \\theta, \\varphi)$.</p>
    <p><strong>Суть методу відокремлення:</strong> Якщо вдається підібрати таку систему координат, у якій повний гамільтоніан розпадається на суму незалежних доданків, кожен з яких містить лише одну координату та її похідну, то укорочена дія $S_0$ шукається у вигляді простої сепарабельної суми:</p>
    $$S_0(r, \\theta, \\varphi) = S_r(r) + S_\\theta(\\theta) + S_\\varphi(\\varphi)$$
    <p>Це дозволяє звести одне складне диференціальне рівняння в частинних похідних до $s$ незалежних звичайних диференціальних рівнянь (ЗДР) першого порядку, які легко розв'язуються за допомогою звичайних одновимірних інтегралів (квадратур).</p>
  `,
  math: `
    <p><strong>1. Запис рівняння у сферичній системі координат:</strong></p>
    <p>Розглянемо рух частинки маси $\\mu$ у центрально-симетричному полі $U = U(r)$. У сферичних координатах $(r, \\theta, \\varphi)$ функція Гамільтона має вигляд:</p>
    $$H = \\frac{1}{2\\mu} \\left( p_r^2 + \\frac{p_\\theta^2}{r^2} + \\frac{p_\\varphi^2}{r^2\\sin^2\\theta} \\right) + U(r) = E$$
    <p>Замінимо імпульси відповідними частинними похідними укороченої дії $p_q = \\frac{\\partial S_0}{\\partial q}$:</p>
    $$\\frac{1}{2\\mu} \\left[ \\left(\\frac{\\partial S_0}{\\partial r}\\right)^2 + \\frac{1}{r^2}\\left(\\frac{\\partial S_0}{\\partial \\theta}\\right)^2 + \\frac{1}{r^2\\sin^2\\theta}\\left(\\frac{\\partial S_0}{\\partial \\varphi}\\right)^2 \\right] + U(r) = E$$
    
    <p><strong>2. Покрокове розчеплення змінних:</strong> Підставимо анзац відокремлення $S_0 = S_r(r) + S_\\theta(\\theta) + S_\\varphi(\\varphi)$ у рівняння. Похідні перетворяться на повні: $\\frac{\\partial S_0}{\\partial r} = \\frac{dS_r}{dr}$ і т.д. Помножимо все рівняння на $2\\mu r^2 \\sin^2\\theta$:</p>
    $$L\\sin^2\\theta \\left[ r^2 \\left(\\frac{dS_r}{dr}\\right)^2 + 2\\mu r^2 (U(r) - E) \\right] + \\sin^2\\theta \\left(\\frac{dS_\\theta}{d\\theta}\\right)^2 + \\left(\\frac{dS_\\varphi}{d\\varphi}\\right)^2 = 0$$
    <p>Відокремимо змінну $\\varphi$: перенесемо доданок з $\\varphi$ в один бік, а все інше — в інший. Ліва частина залежить лише від $r, \\theta$, а права — лише від $\\varphi$. Це можливо тоді й тільки тоді, коли обидві частини дорівнюють постійній константі (позначимо її $\\alpha_\\varphi^2 = L_z^2$ — збереження проекції моменту):</p>
    $$\\left(\\frac{dS_\\varphi}{d\\varphi}\\right)^2 = \\alpha_\\varphi^2 \\quad \\Rightarrow \\quad S_\\varphi(\\varphi) = \\alpha_\\varphi \\cdot \\varphi$$
    <p>Підставимо $\\alpha_\\varphi^2$ назад, поділимо на $\\sin^2\\theta$ та відокремимо змінну $\\theta$. Отримаємо нову константу відокремлення $\\alpha_\\theta^2 = L^2$ (повний момент імпульсу системи):</p>
    $$\\left(\\frac{dS_\\theta}{d\\theta}\\right)^2 + \\frac{\\alpha_\\varphi^2}{\\sin^2\\theta} = \\alpha_\\theta^2 \\quad \\Rightarrow \\quad S_\\theta(\\theta) = \\int \\sqrt{\\alpha_\\theta^2 - \\frac{\\alpha_\\varphi^2}{\\sin^2\\theta}} \\, d\\theta$$
    <p>Для радіальної частини залишається автономне рівняння відносно координати $r$:</p>
    $$r^2 \\left(\\frac{dS_r}{dr}\\right)^2 + 2\\mu r^2 (U(r) - E) + \\alpha_\\theta^2 = 0 \\quad \\Rightarrow \\quad S_r(r) = \\int \\sqrt{2\\mu(E - U(r)) - \\frac{\\alpha_\\theta^2}{r^2}} \\, dr$$
    
    <p><strong>3. Кінцевий повний інтеграл Гамільтона–Якобі у ССК:</strong></p>
    $$S(r, \\theta, \\varphi, E, \\alpha_\\theta, \\alpha_\\varphi, t) = \\int \\sqrt{2\\mu(E - U(r)) - \\frac{\\alpha_\\theta^2}{r^2}} \\, dr + \\int \\sqrt{\\alpha_\\theta^2 - \\frac{\\alpha_\\varphi^2}{\\sin^2\\theta}} \\, d\\theta + \\alpha_\\varphi \\varphi - E t$$
    <p>Цей вираз містить три константи відокремлення $(E, \\alpha_\\theta, \\alpha_\\varphi)$, що повністю задовольняє теоремі Якобі й дозволяє взяти фінальні траєкторії руху через просте диференціювання за константами.</p>
  `,
  figure: `
    Геометрія сферичної системи координат (ССК) та константи відокремлення руху.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <line x1="200" y1="130" x2="200" y2="20" stroke="#484f58" stroke-width="1" /> <text x="190" y="25" fill="#7d8590" font-size="10">Z (α_φ = L_z)</text>
        <line x1="200" y1="130" x2="320" y2="130" stroke="#484f58" stroke-width="1" /> <text x="325" y="135" fill="#7d8590" font-size="10">X</text>
        <line x1="200" y1="130" x2="120" y2="90" stroke="#484f58" stroke-width="1" /> <text x="105" y="95" fill="#7d8590" font-size="10">Y</text>
        
        <line x1="200" y1="130" x2="270" y2="50" stroke="#58a6ff" stroke-width="2" marker-end="url(#arr-37-b)" />
        <text x="240" y="80" fill="#58a6ff" font-size="10" font-weight="bold">r</text>
        
        <line x1="270" y1="50" x2="270" y2="115" stroke="#484f58" stroke-dasharray="2,2" />
        <line x1="200" y1="130" x2="270" y2="115" stroke="#484f58" stroke-dasharray="2,2" />
        
        <path d="M 200 100 A 30 30 0 0 0 220 112" fill="none" stroke="#e8c96b" stroke-width="1.2" />
        <text x="215" y="100" fill="#e8c96b" font-size="10">φ</text>
        
        <path d="M 200 80 Q 215 75 225 85" fill="none" stroke="#3fb950" stroke-width="1.2" />
        <text x="208" y="70" fill="#3fb950" font-size="10">θ</text>
        
        <circle cx="200" cy="75" r="40" fill="none" stroke="#bc8cff" stroke-width="0.75" stroke-dasharray="3,3" transform="rotate(-30 200 75)" />
        <text x="240" y="35" fill="#bc8cff" font-size="10" font-weight="bold">Орбіта (α_θ = L)</text>
        
        <defs>
          <marker id="arr-37-b" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#58a6ff" /></marker>
        </defs>
      </svg>
    </div>
  `
},

38: {
  essence: `
    <p><strong>Теорема віріала. Теорема та рівняння Ліувілля:</strong> два фундаментальні закони статистичної та гамільтонової механіки, які описують глобальну поведінку складних багаточастинкових систем.</p>
    <ul>
      <li><strong>Теорема віріала:</strong> встановлює стаціонарне співвідношення між середньою кінетичною енергією системи за великий проміжок часу та середньою роботою внутрішніх і зовнішніх сил (віріалом Клаузіуса). Для фінітного руху у кулонівських чи гравітаційних полях вона дає жорстку пропорцію між енергіями.</li>
      <li><strong>Теорема Ліувілля (Про збереження фазового об'єму):</strong> стверджує, що при русі класичної гамільтонової системи її фазовий об'єм (елемент простору координат та імпульсів $d\\Gamma = \\prod dq_i dp_i$) залишається незмінним у часі. Фазова крапля поводиться як нестислива рідина.</li>
      <li><strong>Рівняння Ліувілля:</strong> визначає еволюцію функції щільності розподілу ймовірностей $\\rho(q, p, t)$ у фазовому просторі і виражається через дужки Пуассона з гамільтоніаном.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Математичний вивід теореми віріала:</strong></p>
    <p>Розглянемо скалярну функцію $G = \\sum_{a=1}^N \\mathbf{p}_a \\cdot \\mathbf{r}_a$. Знайдемо її повну похідну за часом: $\\dot{G} = \\sum \\dot{\\mathbf{p}}_a \\cdot \\mathbf{r}_a + \\sum \\mathbf{p}_a \\cdot \\dot{\\mathbf{r}}_a = \\sum \\mathbf{F}_a \\cdot \\mathbf{r}_a + 2T$.
    <br>Усереднимо цей вираз за великий проміжок часу $\\tau \\to \\infty$: $\\langle \\dot{G} \\rangle = \\frac{1}{\\tau} \\int_0^\\tau \\dot{G} dt = \\frac{G(\\tau) - M(0)}{\\tau}$. 
    <br>Якщо рух є фінітним (обмеженим у просторі), то вектори $\\mathbf{r}_a$ та $\\mathbf{p}_a$ залишаються скінченними, тому при $\\tau \\to \\infty$ границя $\\langle \\dot{G} \\rangle = 0$. Отримуємо закон віріала:</p>
    $$2\\langle T \\rangle = -\\left\\langle \\sum_{a=1}^N \\mathbf{F}_a \\cdot \\mathbf{r}_a \\right\\rangle \\equiv \\langle W \\rangle \\quad (W \\text{ --- віріал Клаузіуса})$$
    <p>Якщо сили потенціальні й задаються однорідною функцією координат степеня $k$ (наприклад, для Кулона $U \\propto 1/r \\Rightarrow k = -1$), то за теоремою Ейлера $\\sum \\mathbf{F}_a \\cdot \\mathbf{r}_a = -k U$. Звідси: $2\\langle T \\rangle = k \\langle U \\rangle$. 
    <br>Для гравітації ($k=-1$): $2\\langle T \\rangle = -\\langle U \\rangle \\quad \\Rightarrow \\quad \\langle E \\rangle = \\langle T \\rangle + \\langle U \\rangle = -\\langle T \\rangle$.</p>
    
    <p><strong>2. Рівняння Ліувілля для густини ймовірності:</strong></p>
    <p>Уявімо фазовий об'єм як рідину з густиною розподілу $\\rho(q, p, t)$. Закон збереження кількості систем (рівняння безперервності) у фазовому просторі має вигляд: $\\frac{\\partial \\rho}{\\partial t} + \\sum \\left( \\frac{\\partial (\\rho \\dot{q}_i)}{\\partial q_i} + \\frac{\\partial (\\rho \\dot{p}_i)}{\\partial p_i} \\right) = 0$. 
    <br>Розкриємо похідні добутку та підставимо канонічні рівняння Гамільтона ($\\dot{q}_i = \\frac{\\partial H}{\\partial p_i}, \\dot{p}_i = -\\frac{\\partial H}{\\partial q_i}$):</p>
    $$\\frac{\\partial (\\dot{q}_i)}{\\partial q_i} + \\frac{\\partial (\\dot{p}_i)}{\\partial p_i} = \\frac{\\partial^2 H}{\\partial q_i \\partial p_i} - \\frac{\\partial^2 H}{\\partial p_i \\partial q_i} \\equiv 0 \\quad (\\text{фазове поле швидкостей є соленоїдальним})$$
    <p>Це спрощує рівняння безперервності до виразу повної похідної (що доводить нестисливість краплі): $\\frac{d\\rho}{dt} = 0$. Розписуючи через дужки Пуассона (з питання №35), отримуємо **рівняння Ліувілля**:</p>
    $$\\frac{\\partial \\rho}{\\partial t} + [\\rho, H] = 0$$
  `,
  figure: `
    Незмінність фазового об'єму (Теорема Ліувілля) як течія нестисливої фазової рідини.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g transform="translate(10,0)">
          <path d="M 40 40 Q 80 30 90 70 T 50 100 Z" fill="#58a6ff" fill-opacity="0.3" stroke="#58a6ff" stroke-width="1.5" />
          <text x="45" y="65" fill="#58a6ff" font-size="10">Стан t₁</text>
          <text x="42" y="115" fill="#7d8590" font-size="9">Об'єм Γ₁</text>
        </g>
        
        <path d="M 100 65 Q 180 40 240 75" fill="none" stroke="#484f58" stroke-dasharray="3,3" marker-end="url(#arr-38-g)" />
        <path d="M 80 90 Q 170 85 230 115" fill="none" stroke="#484f58" stroke-dasharray="3,3" />
        
        <g transform="translate(190,0)">
          <path d="M 60 75 Q 110 50 140 105 T 65 125 Z" fill="#bc8cff" fill-opacity="0.3" stroke="#bc8cff" stroke-width="1.5" />
          <text x="80" y="95" fill="#bc8cff" font-size="10">Стан t₂</text>
          <text x="80" y="140" fill="#7d8590" font-size="9">Об'єм Γ₂ = Γ₁</text>
        </g>
        
        <text x="135" y="25" fill="#3fb950" font-size="11" font-weight="bold">dΓ/dt = 0 (Нестисливість)</text>
        
        <defs>
          <marker id="arr-38-g" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#484f58" /></marker>
        </defs>
      </svg>
    </div>
  `
},

39: {
  essence: `
    <p><strong>ФНМ-частинка і її кінематика (координати, деформація, тензори деформацій та швидкості деформацій):</strong> Перехід до механіки суцільного середовища. Фізично нескінченно мала (ФНМ) частинка — це макроскопічний об'єм середовища, який містить величезну кількість молекул (що дозволяє знехтувати тепловим хаосом і ввести неперервні функції густини), але є нескінченно малим порівняно з масштабами всієї задачі.</p>
    <p><strong>Кінематичний опис:</strong> Рух суцільного середовища описується за допомогою векторного поля зміщення $\\mathbf{u}(\\mathbf{r}, t) = \\mathbf{r} - \\mathbf{r}_0$. Оскільки сусідні точки середовища можуть рухатися з різними швидкостями, елементарний об'єм ФНМ-частинки під час руху зазнає трьох типів кінематичних змін:</p>
    <ul>
      <li>Чисте поступальне перенесення (трансляція).</li>
      <li>Чистий поворот об'єму як цілого (вихровий рух, ротор поля швидкостей).</li>
      <li><strong>Власна деформація об'єму:</strong> відносна зміна відстаней між точками всередині частинки (розтяг, стиск, зсув фазових площин), що призводить до зміни її геометричної форми.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Тензор малої деформації (Тензор Коші–Гріна):</strong></p>
    <p>Розглянемо дві нескінченно близькі точки ФНМ-частинки, відстань між якими до деформації дорівнювала $dx_i$. Після деформації їхні координати змінилися на величину поля зміщень $u_i$. Знайдемо зміну квадрата відстані між ними ($dl^2 - dl_0^2$):</p>
    $$du_i = \\sum_j \\frac{\\partial u_i}{\\partial x_j} dx_j \\quad \\Rightarrow \\quad dl^2 - dl_0^2 \\approx 2 \\sum_{i,j=1}^3 \\varepsilon_{ij} dx_i dx_j$$
    <p>де $\\varepsilon_{ij}$ — компоненти <strong>симетричного тензора малих деформацій</strong>, який визначається як симетризована частина градієнта поля зміщень:</p>
    $$\\varepsilon_{ij} = \\frac{1}{2} \\left( \\frac{\\partial u_i}{\\partial x_j} + \\frac{\\partial u_j}{\\partial x_i} \\right) = \\begin{pmatrix} \\varepsilon_{xx} & \\varepsilon_{xy} & \\varepsilon_{xz} \\\\ \\varepsilon_{yx} & \\varepsilon_{yy} & \\varepsilon_{yz} \\\\ \\varepsilon_{zx} & \\varepsilon_{zy} & \\varepsilon_{zz} \\end{pmatrix}$$
    <p>Діагональні елементи ($\\varepsilon_{ii}$) описують відносне лінійне видовження вздовж осей, а позадіагональні ($\\varepsilon_{ij}, i \\neq j$) — кути зсуву між початково ортогональними напрямками.</p>
    
    <p><strong>2. Тензор швидкості деформації:</strong> У гідродинаміці замість поля зміщень $\\mathbf{u}$ використовують безпосередньо <strong>поле швидкостей рідини $\\mathbf{v}(\\mathbf{r}, t)$</strong>. Градієнт швидкості розкладається на антисиметричний тензор обертання (вихру) та симетричний <strong>тензор швидкості деформацій $e_{ij}$</strong>:</p>
    $$e_{ij} = \\frac{1}{2} \\left( \\frac{\\partial v_i}{\\partial x_j} + \\frac{\\partial v_j}{\\partial x_i} \\right)$$
    <p>Швидкість відносної зміни об'єму ФНМ-частинки (дивергенція поля швидкостей) дорівнює сліду цього тензора: $\\text{div}\\,\\mathbf{v} = \\sum e_{ii} = e_{xx} + e_{yy} + e_{zz}$. Для нестисливої рідини $\\text{div}\\,\\mathbf{v} \\equiv 0$.</p>
  `,
  figure: `
    Геометрична деформація ФНМ-частинки: чистий поздовжній розтяг та кутовий зсув граней.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <rect x="60" y="45" width="70" height="70" fill="none" stroke="#58a6ff" stroke-width="1.5" stroke-dasharray="3,3" />
        <text x="65" y="35" fill="#58a6ff" font-size="9">Початкова форма</text>
        
        <g stroke="#e8c96b" stroke-width="1.5" fill="none">
          <path d="M 150 80 L 190 80" marker-end="url(#arr-39-y)" />
          <text x="155" y="70" fill="#e8c96b" font-size="9" font-family="monospace">ε_ij</text>
        </g>
        
        <g transform="translate(220, 25)">
          <polygon points="20,20 110,20 130,90 40,90" fill="none" stroke="#bc8cff" stroke-width="2" />
          <text x="20" y="10" fill="#bc8cff" font-size="9" font-weight="bold">Деformована (Розтяг ε_xx + Зсув ε_xy)</text>
          
          <path d="M 40 90 L 40 70" stroke="#ff7b72" stroke-width="0.75" stroke-dasharray="2,2" />
          <path d="M 40 80 A 10 10 0 0 0 37 87" fill="none" stroke="#ff7b72" stroke-width="1" />
          <text x="45" y="85" fill="#ff7b72" font-size="8">кут зсуву</text>
        </g>
        
        <defs>
          <marker id="arr-39-y" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
        </defs>
      </svg>
    </div>
  `
},

40: {
  essence: `
    <p><strong>Закони збереження маси, імпульсу та моменту імпульсу суцільного середовища:</strong> три фундаментальні закони механіки, записані для макроскопічного рідкого чи деформівного об'єму $V$ суцільного середовища, обмеженого замкненою поверхнею $\\Omega$.</p>
    <ul>
      <li><strong>Збереження маси (Рівняння безперервності / нерозривності):</strong> стверджує, що зміна маси всередині фіксованого об'єму зумовлена виключно потоком речовини через його межі.</li>
      <li><strong>Збереження імпульсу:</strong> є еквівалентом другого закону Ньютона для континууму. Зміна імпульсу об'єму дорівнює сумі масових (об'ємних, наприклад, гравітація) та поверхневих (сили тиску, в'язкого тертя) сил, що діють на середовище.</li>
      <li><strong>Збереження моменту імпульсу:</strong> призводить до надзвичайно важливого висновку в механіці суцільних середовищ — <strong>симетрії тензора напружень</strong> ($\\sigma_{ij} = \\sigma_{ji}$), за умови відсутності внутрішніх розподілених моментів (моментних напружень).</li>
    </ul>
  `,
  math: `
    <p><strong>1. Закон збереження маси (Рівняння нерозривності):</strong></p>
    <p>Маса об'єму $V$ дорівнює $\\int_V \\rho \\, dV$. Потік маси через поверхню $\\Omega$ дорівнює $\\oint_\\Omega \\rho (\\mathbf{v} \\cdot \\mathbf{n}) \\, d\\Omega$. Зміна маси в часі дорівнює потоку з протилежним знаком:</p>
    $$\\frac{\\partial}{\\partial t} \\int_V \\rho \\, dV + \\oint_\\Omega \\rho v_i n_i \\, d\\Omega = 0$$
    <p>Застосуємо теорему Гаусса–Остроградського до другого доданка ($\\oint_\\Omega \\dots d\\Omega = \\int_V \\frac{\\partial}{\\partial x_i}(\\dots) dV$). Оскільки об'єм $V$ довільний, підінтегральний вираз має дорівнювати нулю. Отримуємо <strong>рівняння нерозривності в диференціальній формі</strong>:</p>
    $$\\frac{\\partial \\rho}{\\partial t} + \\frac{\\partial (\\rho v_i)}{\\partial x_i} = 0 \\quad \\Rightarrow \\quad \\frac{d\\rho}{dt} + \\rho \\, \\text{div}\\,\\mathbf{v} = 0$$
    
    <p><strong>2. Закон збереження імпульсу (Рівняння руху суцільного середовища):</strong></p>
    <p>Імпульс об'єму дорівнює $\\int_V \\rho \\mathbf{v} \\, dV$. На цей об'єм діють об'ємні сили з густиною $\\mathbf{F}$ (наприклад, $\\rho \\mathbf{g}$) та поверхневі сили, що задаються через тензор напружень Коші $\\sigma_{ij}$:</p>
    $$\\frac{d}{dt} \\int_V \\rho v_i \\, dV = \\int_V \\rho F_i \\, dV + \\oint_\\Omega \\sigma_{ji} n_j \\, d\\Omega$$
    <p>Переводячи поверхневий інтеграл в об'ємний ($\\oint_\\Omega \\sigma_{ji} n_j d\\Omega = \\int_V \\frac{\\partial \\sigma_{ji}}{\\partial x_j} dV$) та використовуючи закон збереження маси, отримуємо <strong>рівняння руху суцільного середовища в напруженнях</strong>:</p>
    $$\\rho \\frac{dv_i}{dt} = \\rho F_i + \\frac{\\partial \\sigma_{ji}}{\\partial x_j}$$
    <p><em>(При підставці конкретного виду тензора $\\sigma_{ij}$ для ідеальної рідини це рівняння переходить у рівняння Ейлера, а для в'язкої — у рівняння Навьє–Стокса).</em></p>
    
    <p><strong>3. Закон збереження моменту імпульсу та симетрія тензора напружень:</strong></p>
    <p>Запишемо рівняння зміни моменту імпульсу відносно початку координат:</p>
    $$\\frac{d}{dt} \\int_V \\epsilon_{ijk} x_j \\rho v_k \\, dV = \\int_V \\epsilon_{ijk} x_j \\rho F_k \\, dV + \\oint_\\Omega \\epsilon_{ijk} x_j \\sigma_{lk} n_l \\, d\\Omega$$
    <p>Перетворивши поверхневий інтеграл в об'ємний за Гауссом–Остроградським, розписавши похідну добутку $\\frac{\\partial (x_j \\sigma_{lk})}{\\partial x_l} = \\delta_{jl}\\sigma_{lk} + x_j \\frac{\\partial \\sigma_{lk}}{\\partial x_l} = \\sigma_{jk} + x_j \\frac{\\partial \\sigma_{lk}}{\\partial x_l}$, та врахувавши вже доведене рівняння імпульсів, отримуємо рівність під інтегралом:</p>
    $$\\int_V \\epsilon_{ijk} \\sigma_{jk} \\, dV = 0 \\quad \\Rightarrow \\quad \\epsilon_{ijk} \\sigma_{jk} = 0 \\quad \\Rightarrow \\quad \\sigma_{ji} = \\sigma_{ij}$$
    <p>Отже, закон збереження моменту імпульсу виконується тоді й тільки тоді, коли <strong>тензор напружень Коші є строго симетричним</strong>.</p>
  `,
  figure: `
    Баланс сил на елементарному об'ємі середовища: масові (F) та поверхневі (σ_ij) напруження.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <path d="M 80 40 Q 150 15 280 35 T 340 100 T 220 135 T 60 90 Z" fill="#58a6ff" fill-opacity="0.05" stroke="#484f58" stroke-dasharray="4,4" />
        <text x="120" y="35" fill="#484f58" font-size="10">Контрольний об'єм V</text>
        
        <path d="M 300 57 L 335 83 L 315 105 L 280 80 Z" fill="#58a6ff" fill-opacity="0.2" stroke="#58a6ff" stroke-width="1" />
        <line x1="307" y1="81" x2="350" y2="65" stroke="#58a6ff" stroke-width="1.5" marker-end="url(#arr-40-b)" />
        <text x="355" y="65" fill="#58a6ff" font-size="10">n (нормаль)</text>
        <text x="290" y="95" fill="#58a6ff" font-size="9">dΩ</text>
        
        <line x1="307" y1="81" x2="340" y2="110" stroke="#ff7b72" stroke-width="1.5" marker-end="url(#arr-40-r)" />
        <text x="345" y="115" fill="#ff7b72" font-size="10">σ_ji (напруження)</text>
        
        <circle cx="160" cy="85" r="4" fill="#e8c96b" />
        <line x1="160" y1="85" x2="160" y2="120" stroke="#e8c96b" stroke-width="1.5" marker-end="url(#arr-40-y)" />
        <text x="170" y="110" fill="#e8c96b" font-size="10">ρF (масова сила, g)</text>
        
        <defs>
          <marker id="arr-40-b" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#58a6ff" /></marker>
          <marker id="arr-40-r" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#ff7b72" /></marker>
          <marker id="arr-40-y" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
        </defs>
      </svg>
    </div>
  `
},

41: {
  essence: `
    <p><strong>Закон збереження енергії суцільного середовища (Перше начало термодинаміки для континууму):</strong> стверджує, що швидкість зміни повної енергії виділеного об'єму суцільного середовища дорівнює сумі потужностей зовнішніх об'ємних і поверхневих сил та припливу тепла в об'єм через його межі.</p>
    <p>Повна енергія одиниці маси речовини складається з двох частин:</p>
    <ul>
      <li><strong>Кінетична енергія макроскопічного руху:</strong> $\\frac{v^2}{2} = \\frac{1}{2}\\sum v_i^2$.</li>
      <li><strong>Внутрішня енергія $\\varepsilon$:</strong> термодинамічна енергія мікроскопічного теплового руху молекул та міжмолекулярної взаємодії.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Інтегральний баланс енергії:</strong></p>
    <p>Запишемо повну зміну енергії в об'ємі $V$. Вона дорівнює роботі масових сил $\\rho F_i v_i$, роботі поверхневих напружень $\\sigma_{ji} v_i n_j$ та тепловому потоку через вектор теплопроводності Умова–Пойнтінга–Фур'є $q_i$:</p>
    $$\\frac{d}{dt} \\int_V \\rho \\left( \\frac{v^2}{2} + \\varepsilon \\right) dV = \\int_V \\rho F_i v_i \\, dV + \\oint_\\Omega \\sigma_{ji} v_i n_j \\, d\\Omega - \\oint_\\Omega q_i n_i \\, d\\Omega$$
    
    <p><strong>2. Диференціальна форма закону збереження енергії:</strong></p>
    <p>Переведемо всі поверхневі інтеграли в об'ємні за теоремою Гаусса–Остроградського:</p>
    $$\\oint_\\Omega \\sigma_{ji} v_i n_j \\, d\\Omega = \\int_V \\frac{\\partial (\\sigma_{ji} v_i)}{\\partial x_j} dV = \\int_V \\left( v_i \\frac{\\partial \\sigma_{ji}}{\\partial x_j} + \\sigma_{ji} \\frac{\\partial v_i}{\\partial x_j} \\right) dV$$
    $$\\oint_\\Omega q_i n_i \\, d\\Omega = \\int_V \\frac{\\partial q_i}{\\partial x_i} dV = \\int_V \\text{div}\\,\\mathbf{q} \\, dV$$
    <p>Збираючи все під один інтеграл і використовуючи рівняння руху (імпульсів) з питання №40, ми можемо повністю відняти зміну макроскопічної кінетичної енергії (роботу сил, що йде на розгін частинок). У результаті залишається **рівняння балансу суто внутрішньої енергії**:</p>
    $$\\rho \\frac{d\\varepsilon}{dt} = \\sigma_{ji} \\frac{\\partial v_i}{\\partial x_j} - \\frac{\\partial q_i}{\\partial x_i}$$
    <p>Розкладемо градієнт швидкості на симетричний тензор швидкостей деформації $e_{ij}$ (з питання №39) та антисиметричний тензор обертання. Оскільки тензор $\\sigma_{ji}$ симетричний, його добуток на антисиметричну частину дорівнює нулю. Отримуємо остаточне **диференціальне рівняння енергії МСС**:</p>
    $$\\rho \\frac{d\\varepsilon}{dt} = \\sigma_{ij} e_{ij} - \\text{div}\\,\\mathbf{q}$$
    <p><em>Фізичний зміст членів:</em> ліва частина — швидкість накопичення внутрішнього тепла; $\\sigma_{ij} e_{ij}$ — дисипативна робота деформації (перехід механічної роботи у внутрішнє тепло через в'язкість або стиснення); $\\text{div}\\,\\mathbf{q}$ — теплопровідність Фур'є ($\\mathbf{q} = -\\varkappa \\, \\text{grad}\\,T$).</p>
  `,
  figure: `
    Схема енергетичного балансу континууму: кінетична та внутрішня енергія, робота деформації та потік тепла q.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <rect x="50" y="45" width="100" height="60" fill="#3fb950" fill-opacity="0.1" stroke="#3fb950" stroke-width="1.5" />
        <text x="60" y="65" fill="#3fb950" font-size="10" font-weight="bold">Енергія середовища</text>
        <text x="60" y="80" fill="#7d8590" font-size="9">ρ(v²/2 + ε)</text>
        
        <g stroke="#e8c96b" stroke-width="1.5" fill="none">
          <path d="M 160 75 L 230 75" marker-end="url(#arr-41-y)" stroke-dasharray="3,1" />
          <text x="168" y="65" fill="#e8c96b" font-size="9" font-family="monospace">σ_ij · e_ij</text>
        </g>
        
        <g transform="translate(240, 45)">
          <rect x="0" y="0" width="110" height="60" fill="#ff7b72" fill-opacity="0.1" stroke="#ff7b72" stroke-width="1.5" />
          <text x="10" y="25" fill="#ff7b72" font-size="10" font-weight="bold">Тепловий стан</text>
          <text x="10" y="45" fill="#7d8590" font-size="9">- div q (Фур'є)</text>
        </g>
        
        <text x="100" y="135" fill="#bc8cff" font-size="11" font-weight="bold" font-family="monospace">ρ dε/dt = σ_ij e_ij - div q</text>
        
        <defs>
          <marker id="arr-41-y" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
        </defs>
      </svg>
    </div>
  `
},

42: {
  essence: `
    <p><strong>Повна система рівнянь руху. Моделі суцільного середовища:</strong> Загальне рівняння руху суцільного середовища в напруженнях Коші $\\rho \\frac{dv_i}{dt} = \\rho F_i + \\frac{\\partial \\sigma_{ji}}{\\partial x_j}$ (з питання №40) містить занадто багато невідомих (густину, 3 компоненти швидкості та 6 незалежних компонент тензора напружень $\\sigma_{ij}$). Для замикання цієї системи вводяться <strong>реологічні (визначальні) рівняння стану</strong>, які математично задають модель конкретного середовища.</p>
    <p><strong>Головні класичні моделі суцільного середовища:</strong></p>
    <ul>
      <li><strong>Ідеальна (невимушена) рідина/газ:</strong> модель, у якій повністю нехтують в'язкістю (внутрішнім тертям) та теплопровідністю. Тензор напружень є чисто діагональним і визначається лише скалярним гідродинамічним тиском: $\\sigma_{ij} = -p \\delta_{ij}$.</li>
      <li><strong>В'язка (Ньютонівська) рідина:</strong> модель, у якій дотичні напруження лінійно залежать від швидкостей деформації шарів (закон в'язкості Ньютона). Тензор напружень містить доданок в'язких напружень $\\tau_{ij}$: $\\sigma_{ij} = -p \\delta_{ij} + \\tau_{ij}$.</li>
      <li><strong>Ідеально пружне тіло (середовище Гука):</strong> модель твердого тіла, у якому напруження лінійно пов'язані не зі швидкостями, а з самими величинами деформацій $\\varepsilon_{ij}$ (закон Гука). Після зняття зовнішнього навантаження середовище миттєво і повністю повертає свою початкову геометричну форму.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Замикання системи та отримання рівнянь Ейлера (Ідеальна рідина):</strong></p>
    <p>Підставимо визначальне рівняння ідеальної рідини $\\sigma_{ji} = -p \\delta_{ji}$ у загальне рівняння руху в напруженнях Коші:</p>
    $$\\frac{\\partial \\sigma_{ji}}{\\partial x_j} = \\frac{\\partial (-p \\delta_{ji})}{\\partial x_j} = -\\frac{\\partial p}{\\partial x_i}$$
    <p>Отримуємо знамените <strong>рівняння Ейлера для гідродинаміки ідеальної рідини</strong>:</p>
    $$\\rho \\left( \\frac{\\partial \\mathbf{v}}{\\partial t} + (\\mathbf{v} \\cdot \\nabla)\\mathbf{v} \\right) = \\rho \\mathbf{F} - \\nabla p$$
    <p>Ця система разом із рівнянням нерозривності $\\frac{\\partial \\rho}{\\partial t} + \\text{div}(\\rho \\mathbf{v}) = 0$ та термодинамічним рівнянням стану $p = p(\\rho, T)$ утворює **повну і замкнену систему рівнянь руху ідеального газу/рідини**.</p>
    
    <p><strong>2. Рівняння Нав'є–Стокса (В'язка стислива рідина):</strong> Для лінійної в'язкої рідини тензор напружень за гіпотезою Стокса визначається двома коефіцієнтами в'язкості (динамічною $\\eta$ та об'ємною $\\zeta$): $\\sigma_{ij} = -p \\delta_{ij} + 2\\eta (e_{ij} - \\frac{1}{3}\\delta_{ij}\\text{div}\\,\\mathbf{v}) + \\zeta \\delta_{ij}\\text{div}\\,\\mathbf{v}$. Підстановка в закон руху дає рівняння Нав'є–Стокса:</p>
    $$\\rho \\frac{d\\mathbf{v}}{dt} = \\rho \\mathbf{F} - \\nabla p + \\eta \\Delta \\mathbf{v} + \\left(\\zeta + \\frac{\\eta}{3}\\right)\\nabla(\\text{div}\\,\\mathbf{v})$$
  `,
  figure: `
    Класифікація моделей континууму за характером реологічного відгуку на зсув.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g transform="translate(20, 30)">
          <rect x="0" y="0" width="100" height="90" fill="#0d3320" stroke="#3fb950" stroke-width="1" rx="6" />
          <text x="12" y="25" fill="#3fb950" font-size="10" font-weight="bold">Ідеальна рідина</text>
          <text x="15" y="55" fill="#e6edf3" font-size="11" font-family="monospace">σ_ij = -p·δ_ij</text>
          <text x="15" y="75" fill="#7d8590" font-size="8">В'язкість η = 0</text>
        </g>
        
        <g transform="translate(145, 30)">
          <rect x="0" y="0" width="110" height="90" fill="#1f3a5f" stroke="#58a6ff" stroke-width="1" rx="6" />
          <text x="12" y="25" fill="#58a6ff" font-size="10" font-weight="bold">В'язка рідина</text>
          <text x="10" y="55" fill="#e6edf3" font-size="10" font-family="monospace">σ_ij = -pδ_ij + τ_ij</text>
          <text x="12" y="75" fill="#7d8590" font-size="8">Нав'є-Стокса (η ≠ 0)</text>
        </g>
        
        <g transform="translate(275, 30)">
          <rect x="0" y="0" width="105" height="90" fill="#3a1f42" stroke="#bc8cff" stroke-width="1" rx="6" />
          <text x="12" y="25" fill="#bc8cff" font-size="10" font-weight="bold">Пружне тіло</text>
          <text x="10" y="55" fill="#e6edf3" font-size="11" font-family="monospace">σ_ij = C_ijkl · ε_kl</text>
          <text x="12" y="75" fill="#7d8590" font-size="8">Закон Гука (Тверде)</text>
        </g>
      </svg>
    </div>
  `
},

43: {
  essence: `
    <p><strong>Закон Гука. Рівняння Ламе для ізотропного пружного середовища:</strong> описує замкнену динаміку деформацій в ідеально пружному твердому тілі, фізичні властивості якого є однаковими у всіх напрямках (ізотропія).</p>
    <ul>
      <li><strong>Узагальнений закон Гука:</strong> стверджує, що в лінійному наближенні тензор напружень $\\sigma_{ij}$ прямо пропорційний тензору малих деформацій $\\varepsilon_{ij}$ (з питання №39). У загальному анізотропному випадку зв'язок задається тензором жорсткості 4-го рангу, який містить 21 незалежну константу.</li>
      <li><strong>Спрощення для ізотропного середовища:</strong> завдяки повній просторовій симетрії кількість незалежних пружних констант скорочується **всього до двох**. Як ці базові константи обирають <strong>коефіцієнти (параметри) Ламе $\\lambda$ та $\\mu$</strong>.</li>
      <li><strong>Рівняння Ламе:</strong> є основним диференціальним рівнянням руху теорії пружності, записаним безпосередньо для невідомого векторного поля зміщень $\\mathbf{u}(\\mathbf{r}, t)$.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Математичний запис закону Гука для ізотропного тіла:</strong></p>
    <p>Найзагальніший лінійний зв'язок між двома симетричними тензорами 2-го рангу в ізотропному просторі може містити лише два незалежні доданки (один пропорційний самому тензору деформацій, а другий — його сліду, помноженому на одиничну матрицю $\\delta_{ij}$):</p>
    $$\\sigma_{ij} = \\lambda \\delta_{ij} \\sum_{k=1}^3 \\varepsilon_{kk} + 2\\mu \\varepsilon_{ij}$$
    <p>де $\\mu$ — коефіцієнт Ламе, який фізично дорівнює <em>модулю зсуву (G)</em>, а $\\lambda$ пов'язаний з модулем об'ємного стиску. Величина $\\sum \\varepsilon_{kk} = \\text{div}\\,\\mathbf{u}$ описує відносну зміну об'єму тіла.</p>
    
    <p><strong>2. Вивід рівняння Ламе:</strong> Підставимо ізотропний закон Гука в динамічне рівняння руху суцільного середовища $\\rho \\ddot{u}_i = \\rho F_i + \\frac{\\partial \\sigma_{ji}}{\\partial x_j}$. Знайдемо дивергенцію тензора напружень:</p>
    $$\\frac{\\partial \\sigma_{ji}}{\\partial x_j} = \\lambda \\delta_{ji} \\frac{\\partial (\\text{div}\\,\\mathbf{u})}{\\partial x_j} + 2\\mu \\frac{\\partial \\varepsilon_{ji}}{\\partial x_j} = \\lambda \\frac{\\partial (\\text{div}\\,\\mathbf{u})}{\\partial x_i} + 2\\mu \\cdot \\frac{1}{2} \\frac{\\partial}{\\partial x_j} \\left( \\frac{\\partial u_j}{\\partial x_i} + \\frac{\\partial u_i}{\\partial x_j} \\right)$$
    $$\\frac{\\partial \\sigma_{ji}}{\\partial x_j} = \\lambda \\frac{\\partial (\\text{div}\\,\\mathbf{u})}{\\partial x_i} + \\mu \\frac{\\partial^2 u_j}{\\partial x_i \\partial x_j} + \\mu \\frac{\\partial^2 u_i}{\\partial x_j^2} = (\\lambda + \\mu) \\frac{\\partial (\\text{div}\\,\\mathbf{u})}{\\partial x_i} + \\mu \\Delta u_i$$
    <p>Переводячи отриманий компонентний вираз у векторну форму, маємо фундаментальне <strong>динамічне рівняння Ламе</strong>:</p>
    $$\\rho \\frac{\\partial^2 \\mathbf{u}}{\\partial t^2} = \\rho \\mathbf{F} + (\\lambda + \\mu) \\, \\text{grad}(\\text{div}\\,\\mathbf{u}) + \\mu \\Delta \\mathbf{u}$$
    <p><strong>3. Хвильовий аналіз рівняння Ламе:</strong> Якщо зовнішні масові сили відсутні ($\\mathbf{F}=0$), за допомогою векторної тотожності $\\Delta \\mathbf{u} = \\text{grad}(\\text{div}\\,\\mathbf{u}) - \\text{rot}(\\text{rot}\\,\\mathbf{u})$ рівняння Ламе доводить існування в твердому тілі **двох типів незалежних пружних хвиль**:</p>
    <ul>
      <li>Поздовжні хвилі стиску-розтягу ($P$-хвилі, якщо $\\text{rot}\\,\\mathbf{u}=0$) з вищою швидкістю: $c_l = \\sqrt{\\frac{\\lambda + 2\\mu}{\\rho}}$.</li>
      <li>Поперечні хвилі зсуву ($S$-хвилі, якщо $\\text{div}\\,\\mathbf{u}=0$) з нижчою швидкістю: $c_t = \\sqrt{\\frac{\\mu}{\\rho}}$.</li>
    </ul>
  `,
  figure: `
    Поширення двох типів пружних хвиль (поздовжніх та поперечних) у пружному середовищі Ламе.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g transform="translate(0,0)">
          <text x="30" y="25" fill="#58a6ff" font-size="10" font-weight="bold">Поздовжня P-хвиля (стиснення)</text>
          <line x1="40" y1="40" x2="40" y2="75" stroke="#58a6ff" stroke-width="4" />
          <line x1="50" y1="40" x2="50" y2="75" stroke="#58a6ff" stroke-width="1" />
          <line x1="65" y1="40" x2="65" y2="75" stroke="#58a6ff" stroke-width="1" />
          <line x1="85" y1="40" x2="85" y2="75" stroke="#58a6ff" stroke-width="4" />
          <line x1="95" y1="40" x2="95" y2="75" stroke="#58a6ff" stroke-width="1" />
          <line x1="110" y1="40" x2="110" y2="75" stroke="#58a6ff" stroke-width="1" />
          <line x1="130" y1="40" x2="130" y2="75" stroke="#58a6ff" stroke-width="4" />
          
          <line x1="40" y1="57" x2="140" y2="57" stroke="#e8c96b" stroke-width="1.5" marker-end="url(#arr-43-y)" />
          <text x="50" y="92" fill="#7d8590" font-size="9">Швидкість c_l = √((λ+2μ)/ρ)</text>
        </g>
        
        <g transform="translate(190,0)">
          <text x="30" y="25" fill="#bc8cff" font-size="10" font-weight="bold">Поперечна S-хвиля (зсув граней)</text>
          <path d="M 30 57 Q 55 35 80 57 T 130 57 T 180 57" fill="none" stroke="#bc8cff" stroke-width="2" />
          <line x1="30" y1="57" x2="170" y2="57" stroke="#e8c96b" stroke-width="1.5" marker-end="url(#arr-43-y)" />
          <text x="35" y="92" fill="#7d8590" font-size="9">Швидкість c_t = √(μ/ρ)</text>
        </g>
        
        <defs>
          <marker id="arr-43-y" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
        </defs>
      </svg>
    </div>
  `
},

44: {
  essence: `
    <p><strong>Стаціонарні задачі теорії пружності (Статика пружного континууму):</strong> розглядають стан абсолютної механічної рівноваги твердого тіла під дією постійних у часі зовнішніх навантажень. Оскільки система стаціонарна, всі похідні за часом від поля зміщень дорівнюють нулю ($\\frac{\\partial \\mathbf{u}}{\\partial t} \\equiv 0$).</p>
    <p><strong>Математичне замикання стаціонарної системи:</strong> Загальне рівняння Ламе (з питання №43) перетворюється на статичне рівняння рівноваги Нав'є–Ламе. Розв'язок такої системи є однозначним лише за умови задання <strong>граничних умов (boundary conditions)</strong> на поверхні тіла $\\Omega$:</p>
    <ul>
      <li><strong>Перша гранична задача (Задача Діріхле):</strong> на поверхні тіла жорстко задано саме векторне поле зміщень: $\\mathbf{u}|_\\Omega = \\mathbf{u}_0(\\mathbf{r})$. <em>Приклад:</em> жорстке закріплення (защемлення) краю балки чи фундаменту, де $\\mathbf{u}_0 = 0$.</li>
      <li><strong>Друга гранична задача (Задача Неймана):</strong> на поверхні задано вектори зовнішніх сил (напружень), які врівноважуються внутрішніми силами Коші через нормаль: $\\sigma_{ij} n_j|_\\Omega = T_i(\\mathbf{r})$. <em>Приклад:</em> балка під дією зовнішнього тиску або вільна незакріплена поверхня тіла ($T_i = 0$).</li>
      <li><strong>Змішана гранична задача:</strong> на одних ділянках поверхні зафіксовано зміщення, а на інших — прикладено сили.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Рівняння стаціонарної рівноваги Ламе:</strong></p>
    <p>Приберемо часову похідну з класичного рівняння Ламе. Отримуємо систему трьох диференціальних рівнянь у частинних похідних другого порядку еліптичного типу відносно компонент вектора зміщень $\\mathbf{u}(x,y,z)$:</p>
    $$(\\lambda + \\mu) \\, \\text{grad}(\\text{div}\\,\\mathbf{u}) + \\mu \\Delta \\mathbf{u} + \\rho \\mathbf{F} = 0$$
    <p>Якщо масові сили відсутні ($\\mathbf{F}=0$), продиференціювавши це рівняння оператором дивергенції ($\\text{div}(\\Delta \\mathbf{u}) = \\Delta(\\text{div}\\,\\mathbf{u})$), ми отримаємо фундаментальну властивість стаціонарного пружного поля:</p>
    $$(\\lambda + 2\\mu) \\Delta (\\text{div}\\,\\mathbf{u}) = 0 \\quad \\Rightarrow \\quad \\Delta(\\text{div}\\,\\mathbf{u}) = 0$$
    <p><strong>Висновок:</strong> Функція відносної зміни об'єму $\\theta = \\text{div}\\,\\mathbf{u}$ в стаціонарному ізотропному тілі є <strong>гармонічною функцією</strong> (задовольняє рівнянню Лапласа $\\Delta \\theta = 0$).</p>
    
    <p><strong>2. Принцип Сен-Венана (Фундаментальний постулат статики МСС):</strong></p>
    <p>Якщо на невелику ділянку тіла діє система сил, що є статично еквівалентною нулю (сумарна сила і сумарний момент дорівнюють нулю), то викликані цією системою напруження стрімко (експоненціально) спадають при віддаленні від місця прикладання сили. На відстанях, що значно перевищують лінійні розміри самої ділянки навантаження, деформація тіла залежить виключно від <em>головного вектора та головного моменту</em> прикладених сил і абсолютно не залежить від конкретного способу їхнього розподілу.</p>
  `,
  figure: `
    Ілюстрація принципу Сен-Венана: локальність збурення від статично еквівалентних навантажень.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <rect x="40" y="35" width="320" height="80" fill="#1c2230" stroke="#484f58" stroke-width="1.5" />
        
        <g stroke="#ff7b72" stroke-width="2" fill="none">
          <line x1="15" y1="50" x2="38" y2="50" marker-end="url(#arr-44-r)" />
          <line x1="15" y1="100" x2="38" y2="100" marker-end="url(#arr-44-r)" />
          <line x1="42" y1="75" x2="15" y2="75" stroke-width="1.5" marker-end="url(#arr-44-left)" />
          <text x="5" y="25" fill="#ff7b72" font-size="9">Локальні сили</text>
        </g>
        
        <path d="M 40 50 C 70 50, 90 40, 140 45 T 360 45" fill="none" stroke="#ff7b72" stroke-width="1.5" opacity="0.8" />
        <path d="M 40 100 C 70 100, 90 110, 140 105 T 360 105" fill="none" stroke="#ff7b72" stroke-width="1.5" opacity="0.8" />
        <path d="M 40 75 C 80 75, 110 75, 140 75 L 360 75" fill="none" stroke="#58a6ff" stroke-width="1" />
        
        <line x1="200" y1="55" x2="200" y2="95" stroke="#3fb950" stroke-width="2" stroke-dasharray="3,3" />
        <line x1="280" y1="40" x2="280" y2="110" stroke="#3fb950" stroke-width="2" />
        
        <text x="210" y="85" fill="#3fb950" font-size="10" font-weight="bold">Область Сен-Венана</text>
        <text x="210" y="98" fill="#7d8590" font-size="8">Напруження однорідні (Δθ = 0)</text>
        
        <defs>
          <marker id="arr-44-r" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#ff7b72" /></marker>
          <marker id="arr-44-left" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#ff7b72" /></marker>
        </defs>
      </svg>
    </div>
  `
},

45: {
  essence: `
    <p><strong>Звук у пружному середовищі. Поздовжні та поперечні хвилі:</strong> описує динамічний процес поширення малих механічних збурень (акустичних хвиль) у твердому деформівному ізотропному середовищі.</p>
    <p>На відміну від газів та рідин, які не здатні чинити пружний опір зсуву граней і тому підтримують поширення <em>лише поздовжніх звукових хвиль</em>, у твердому тілі існують два типи відновлювальних сил: опір об'ємному стиску та опір зсувній деформації форми. Це призводить до того, що звук у твердому континуумі розщеплюється на два типи пружних хвиль, які поширюються з абсолютно різними швидкостями.</p>
    <ul>
      <li><strong>Поздовжні хвилі ($P$-хвилі, Primary waves):</strong> хвилі стиску-розтягу. Коливання елементарних об'ємів речовини відбуваються строго паралельно (вздовж) напрямку поширення самої хвилі. Вони проходять крізь будь-які середовища.</li>
      <li><strong>Поперечні хвилі ($S$-хвилі, Secondary waves):</strong> хвилі зсуву. Коливання частинок відбуваються у площині, яка є строго перпендикулярною (ортогональною) до вектора поширення хвилі. Такі хвилі можуть виникати <strong>виключно у твердих тілах</strong>, де модуль зсуву $\\mu \\neq 0$.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Розщеплення рівняння Ламе на два незалежні хвильові рівняння:</strong></p>
    <p>Запишемо динамічне рівняння Ламе за відсутності масових сил ($\\mathbf{F}=0$): $m \\ddot{\\mathbf{u}} = (\\lambda + \\mu) \\, \\text{grad}(\\text{div}\\,\\mathbf{u}) + \\mu \\Delta \\mathbf{u}$.</p>
    <p>Згідно з теоремою Гельмгольца, будь-яке векторне поле зміщень $\\mathbf{u}$ можна розкласти на суму потенціальної (безвихрової) та соленоїдальної (бездивергентної) частин за допомогою скалярного $\\phi$ та векторного $\\vec{\\psi}$ потенціалів: $\\mathbf{u} = \\text{grad}\\,\\phi + \\text{rot}\\,\\vec{\\psi}$, де за визначенням $\\text{rot}(\\text{grad}\\,\\phi) \\equiv 0$ та $\\text{div}(\\text{rot}\\,\\vec{\\psi}) \\equiv 0$.</p>
    <p>Підставимо це розкладання в рівняння Ламе. Використовуючи векторні тотожності, система повністю розпадається на два незалежні класичні хвильові рівняння другого порядку:</p>
    $$\\frac{\\partial^2 \\phi}{\\partial t^2} - c_l^2 \\Delta \\phi = 0 \\quad \\Rightarrow \\quad c_l = \\sqrt{\\frac{\\lambda + 2\\mu}{\\rho}} \\quad \\text{--- Швидкість поздовжнього звуку}$$
    $$\\frac{\\partial^2 \\vec{\\psi}}{\\partial t^2} - c_t^2 \\Delta \\vec{\\psi} = 0 \\quad \\Rightarrow \\quad c_t = \\sqrt{\\frac{\\mu}{\\rho}} \\quad \\text{--- Швидкість поперечного звуку}$$
    
    <p><strong>2. Аналітичний аналіз співвідношення швидкостей:</strong></p>
    <p>Оскільки параметри Ламе за умовою термодинамічної стійкості континууму мають бути строго позитивними ($\\lambda > 0, \\mu > 0$), виконується залізна нерівність: $c_l > \\sqrt{2} \\, c_t$.</p>
    <p>Поздовжній звук у будь-якому твердому тілі поширюється значно швидше, ніж поперечний. Саме тому при землетрусах сейсмографи спочатку фіксують поздовжні $P$-хвилі (стиснення землі), а вже потім — більш руйнівні поперечні $S$-хвилі (зсув ґрунту).</p>
  `,
  figure: `
    Графіки хвиль у пружному просторі: поздовжній профіль густини та поперечна поляризація.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <g transform="translate(10, 20)">
          <path d="M 30 40 Q 50 20 70 40 T 110 40 T 150 40" fill="none" stroke="#58a6ff" stroke-width="1.5" />
          <text x="30" y="10" fill="#58a6ff" font-size="10" font-weight="bold">P-хвиля (Поздовжня)</text>
          <text x="40" y="65" fill="#7d8590" font-size="8">v || k (Стиснення)</text>
          
          <line x1="60" y1="40" x2="100" y2="40" stroke="#e8c96b" stroke-width="1.5" marker-end="url(#arr-45-y)" marker-start="url(#arr-44-left)" />
        </g>
        
        <line x1="200" y1="15" x2="200" y2="135" stroke="#30363d" stroke-dasharray="2,2" />
        
        <g transform="translate(210, 20)">
          <path d="M 30 40 Q 55 10 80 40 T 130 40 T 180 40" fill="none" stroke="#bc8cff" stroke-width="2" />
          <text x="25" y="10" fill="#bc8cff" font-size="10" font-weight="bold">S-хвиля (Поперечна)</text>
          <text x="35" y="65" fill="#7d8590" font-size="8">v ⊥ k (Зсув граней)</text>
          
          <line x1="80" y1="15" x2="80" y2="65" stroke="#e8c96b" stroke-width="1.5" marker-end="url(#arr-45-y)" marker-start="url(#arr-44-left)" />
        </g>
        
        <text x="110" y="135" fill="#3fb950" font-size="11" font-weight="bold">Нерівність швидкостей: c_l &gt; √2 · c_t</text>
        
        <defs>
          <marker id="arr-45-y" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#e8c96b" /></marker>
        </defs>
      </svg>
    </div>
  `
},

46: {
  essence: `
    <p><strong>Закон Нав’є. Рівняння Нав'є–Стокса. Повна система рівнянь руху гідродинаміки:</strong> описує динаміку реальних (в'язких) стисливих і нестисливих рідин або газів з урахуванням сил внутрішнього тертя (в'язкості) за законом лінійного тертя Ньютона–Нав'є.</p>
    <p><strong>Фізична суть моделі:</strong> На відміну від ідеальної рідини, у в'язкому потоці при зсуві шарів один відносно одного виникають не лише сили нормального тиску, а й дотичні напруження. Закон Нав'є стверджує, що в'язка частина тензора напружень лінійно залежить від тензора швидкостей деформації $e_{ij}$ (з питання №39). Коефіцієнтами пропорційності є дві константи: <strong>динамічна в'язкість $\\eta$</strong> (опір зсуву) та <strong>об'ємна (друга) в'язкість $\\zeta$</strong> (опір швидкому стисненню).</p>
  `,
  math: `
    <p><strong>1. Феноменологічний закон Нав'є для тензора напружень Коші:</strong></p>
    <p>Для ізотропної Ньютонівської рідини найзагальніший лінійний зв'язок між тензором напружень $\\sigma_{ij}$ та тензором швидкостей деформації $e_{ij} = \\frac{1}{2}(\\frac{\\partial v_i}{\\partial x_j} + \\frac{\\partial v_j}{\\partial x_i})$ має вигляд:</p>
    $$\\sigma_{ij} = -p \\delta_{ij} + 2\\eta \\left( e_{ij} - \\frac{1}{3}\\delta_{ij} \\, \\text{div}\\,\\mathbf{v} \\right) + \\zeta \\delta_{ij} \\, \\text{div}\\,\\mathbf{v}$$
    <p>де $p$ — термодинамічний тиск, а $\\text{div}\\,\\mathbf{v} = \\sum e_{kk}$ — швидкість відносної зміни об'єму ФНМ-частинки рідини.</p>
    
    <p><strong>2. Вивід рівняння Нав'є–Стокса:</strong> Підставимо закон Нав'є в загальне рівняння руху суцільного середовища Коші $\\rho \\frac{dv_i}{dt} = \\rho F_i + \\frac{\\partial \\sigma_{ji}}{\\partial x_j}$. Диференціюючи за координатами, отримуємо <strong>рівняння Нав'є–Стокса для стисливої рідини</strong>:</p>
    $$\\rho \\left( \\frac{\\partial \\mathbf{v}}{\\partial t} + (\\mathbf{v} \\cdot \\nabla)\\mathbf{v} \\right) = \\rho \\mathbf{F} - \\nabla p + \\eta \\Delta \\mathbf{v} + \\left( \\zeta + \\frac{\\eta}{3} \\right) \\nabla(\\text{div}\\,\\mathbf{v})$$
    <p>Для **нестисливої рідини** ($\\rho = \\mathbf{const} \\Rightarrow \\text{div}\\,\\mathbf{v} = 0$), рівняння набуває класичного вигляду (де $\\nu = \\eta/\\rho$ — кінематична в'язкість):</p>
    $$\\frac{\\partial \\mathbf{v}}{\\partial t} + (\\mathbf{v} \\cdot \\nabla)\\mathbf{v} = \\mathbf{F} - \\frac{1}{\\rho}\\nabla p + \\nu \\Delta \\mathbf{v}$$
    
    <p><strong>3. Повна система рівнянь гідродинаміки стисливої рідини:</strong> Складається з 5 диференціальних рівнянь відносно 5 невідомих полів ($\\rho$, $p$, $T$ та 3 компоненти швидкості $\\mathbf{v}$):</p>
    <ul>
      <li>Рівняння Нав'є–Стокса (3 скалярні рівняння руху).</li>
      <li>Рівняння нерозривності маси: $\\frac{\\partial \\rho}{\\partial t} + \\text{div}(\\rho \\mathbf{v}) = 0$ (1 рівняння).</li>
      <li>Рівняння збереження енергії (теплопровідності) або термодинамічне рівняння стану, наприклад, ідеального газу: $p = \\rho R T$ (1 рівняння).</li>
    </ul>
  `,
  figure: `
    Профіль швидкостей в'язкої рідини в каналі (парабола Пуазейля) через дію сил Нав'є.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <line x1="40" y1="25" x2="360" y2="25" stroke="#484f58" stroke-width="3" />
        <line x1="40" y1="125" x2="360" y2="125" stroke="#484f58" stroke-width="3" />
        <text x="45" y="18" fill="#7d8590" font-size="9">Нерухома стінка (v=0)</text>
        
        <path d="M 60 25 Q 220 75 60 125" fill="none" stroke="#58a6ff" stroke-width="1.5" stroke-dasharray="3,3" />
        
        <g stroke="#58a6ff" stroke-width="1.5" fill="none">
          <line x1="60" y1="40" x2="110" y2="40" marker-end="url(#arr-46-b)" />
          <line x1="60" y1="55" x2="160" y2="55" marker-end="url(#arr-46-b)" />
          <line x1="60" y1="75" x2="215" y2="75" stroke-width="2" marker-end="url(#arr-46-b)" />
          <line x1="60" y1="95" x2="160" y2="95" marker-end="url(#arr-46-b)" />
          <line x1="60" y1="110" x2="110" y2="110" marker-end="url(#arr-46-b)" />
        </g>
        <text x="225" y="80" fill="#58a6ff" font-size="10" font-weight="bold">v_max (центр)</text>
        
        <line x1="160" y1="55" x2="120" y2="55" stroke="#ff7b72" stroke-width="1.5" marker-end="url(#arr-46-r)" />
        <text x="110" y="48" fill="#ff7b72" font-size="9">F_тертя</text>
        
        <text x="240" y="142" fill="#bc8cff" font-size="10" font-weight="bold">η Δv — в'язка дисипація</text>
        
        <defs>
          <marker id="arr-46-b" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#58a6ff" /></marker>
          <marker id="arr-46-r" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#ff7b72" /></marker>
        </defs>
      </svg>
    </div>
  `
},

47: {
  essence: `
    <p><strong>Рівняння руху ідеальної рідини. Закони Бернуллі, Паскаля і теорема Томсона:</strong> розглядає динаміку та кінематику спрощеної моделі континууму, у якій повністю нехтують силами внутрішнього тертя ($\\eta = 0, \\zeta = 0$). Рух описується рівнянням Ейлера.</p>
    <p><strong>Фундаментальні закони ідеального потоку:</strong></p>
    <ul>
      <li><strong>Закон Паскаля (Гідростатика):</strong> у нерухомій рідині тиск у будь-якій точці є однаковим у всіх напрямках і передається по всьому об'єму без змін.</li>
      <li><strong>Закон Бернуллі (Стаціонарна гідродинаміка):</strong> є законом збереження енергії для лінії течії в стаціонарному потоці нестисливої рідини. Сума статичного, динамічного та гідростатичного тисків є константою.</li>
      <li><strong>Теорема Томсона (Кельвіна) про збереження циркуляції:</strong> стверджує, що в баротропній ідеальній рідині під дією потенціальних масових сил циркуляція вектора швидкості по будь-якому замкненому рідкому контуру залишається постійною в часі ($d\\Gamma/dt = 0$). Обертовий рух (вихри) не може народитися чи зникнути сам по собі.</li>
    </ul>
  `,
  math: `
    <p><strong>1. Інтегрування рівняння Ейлера вздовж лінії течії (Вивід закону Бернуллі):</strong></p>
    <p>Розглянемо стаціонарний ($\\\frac{\\partial \\mathbf{v}}{\\partial t} = 0$) рух нестисливої рідини у полі тяжіння ($\\mathbf{F} = \\mathbf{g} = -g\\nabla z$). Запишемо рівняння Ейлера:</p>
    $$(\\mathbf{v} \\cdot \\nabla)\\mathbf{v} = -g\\nabla z - \\frac{1}{\\rho}\\nabla p$$
    <p>Використовуючи векторну тотожность Громеки–Ламба $(\\mathbf{v} \\cdot \\nabla)\\mathbf{v} = \\nabla\\left(\\frac{v^2}{2}\\right) - \\mathbf{v} \\times (\\nabla \\times \\mathbf{v})$, помножимо рівняння скалярно на елементарне переміщення вздовж лінії течії $d\\mathbf{r}$ (оскільки $d\\mathbf{r} \\parallel \\mathbf{v}$, член $\\left[\\mathbf{v} \\times \\mathbf{rot}\\,\\mathbf{v}\\right] \\cdot d\\mathbf{r} \\equiv 0$):</p>
    $$\\nabla\\left(\\frac{v^2}{2}\\right) \\cdot d\\mathbf{r} + g\\nabla z \\cdot d\\mathbf{r} + \\frac{1}{\\rho}\\nabla p \\cdot d\\mathbf{r} = 0 \\quad \\Rightarrow \\quad d\\left( \\frac{v^2}{2} + g z + \\frac{p}{\\rho} \\right) = 0$$
    <p>Інтегруючи вздовж лінії течії, отримуємо знамените <strong>рівняння Бернуллі</strong>:</p>
    $$\\frac{\\rho v^2}{2} + \\rho g z + p = \\mathbf{const}$$
    
    <p><strong>2. Математичне доведення теореми Томсона:</strong></p>
    <p>Циркуляція швидкості за визначенням: $\\Gamma = \\oint_C \\mathbf{v} \\cdot d\\mathbf{r}$. Знайдемо її повну похідну за часом (враховуючи, що контур $C$ рухається разом із рідиною):</p>
    $$\\frac{d\\Gamma}{dt} = \\oint_C \\frac{d\\mathbf{v}}{dt} \\cdot d\\mathbf{r} + \\oint_C \\mathbf{v} \\cdot \\frac{d(d\\mathbf{r})}{dt} = \\oint_C \\left( -\\frac{1}{\\rho}\\nabla p - \\nabla U \\right) \\cdot d\\mathbf{r} + \\oint_C \\mathbf{v} \\cdot d\\mathbf{v}$$
    <p>Для баротропної рідини ($\\rho = \\rho(p)$) член $\\frac{1}{\\rho}dp = d\\int \\frac{dp}{\\rho}$ є повним диференціалом. Тоді весь підінтегральний вираз є повним диференціалом гладких функцій координат і швидкості:</p>
    $$\\frac{d\\Gamma}{dt} = \\oint_C d\\left( -\\int \\frac{dp}{\\rho} - U + \\frac{v^2}{2} \\right) \\equiv 0$$
    <p>Інтеграл від повного диференціала по замкненому контуру тотожно дорівнює нулю. Це повністю доводить <strong>теорему Томсона: $\\Gamma = \\mathbf{const}$</strong>.</p>
  `,
  figure: `
    Закон Бернуллі у звуженні труби: падіння статичного тиску при зростанні швидкості.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <path d="M 30 30 L 140 30 Q 200 60 260 60 L 370 60 L 370 110 L 260 110 Q 200 110 140 140 L 30 140 Z" fill="#1c2230" stroke="#484f58" stroke-width="1.5" />
        
        <path d="M 30 55 L 140 55 Q 200 75 260 75 L 370 75" fill="none" stroke="#58a6ff" stroke-width="1" />
        <path d="M 30 85 L 140 85 Q 200 85 260 95 L 370 95" fill="none" stroke="#58a6ff" stroke-width="1" />
        <path d="M 30 115 L 140 115 Q 200 95 260 102 L 370 102" fill="none" stroke="#58a6ff" stroke-width="1" />
        
        <g>
          <line x1="80" y1="85" x2="120" y2="85" stroke="#3fb950" stroke-width="2" marker-end="url(#arr-47-g)" />
          <text x="75" y="75" fill="#3fb950" font-size="9" font-weight="bold">v₁ (мала)</text>
          <text x="75" y="105" fill="#ff7b72" font-size="10" font-weight="bold">P₁ (ВЕЛИКИЙ)</text>
        </g>
        
        <g transform="translate(220, 10)">
          <line x1="20" y1="75" x2="80" y2="75" stroke="#3fb950" stroke-width="2.5" marker-end="url(#arr-47-g)" />
          <text x="25" y="65" fill="#3fb950" font-size="9" font-weight="bold">v₂ (ВЕЛИКА)</text>
          <text x="25" y="95" fill="#ff7b72" font-size="10" font-weight="bold">P₂ (малий)</text>
        </g>
        
        <text x="110" y="18" fill="#e8c96b" font-size="11" font-weight="bold" font-family="monospace">ρv²/2 + p = const</text>
        
        <defs>
          <marker id="arr-47-g" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#3fb950" /></marker>
        </defs>
      </svg>
    </div>
  `
},

48: {
  essence: `
    <p><strong>Рівняння руху в’язкої рідини. Ламінарна течія у круглій трубі. Формула Пуазейля:</strong> розглядає стаціонарний, шаруватий (ламінарний) рух в'язкої нестисливої рідини всередині нескінченної прямої труби круглого перерізу радіуса $R$ під дією постійного поздовжнього градієнта тиску.</p>
    <p><strong>Характер течії Пуазейля:</strong> Через дію сил внутрішнього тертя (в'язкості) шари рідини гальмуються об стінки. Безпосередньо на стінці труби швидкість дорівнює нулю (<em>умова прилипання Нав'є</em>), а в міру віддалення від стінок до центру труби швидкість монотонно зростає, формуючи строго <strong>параболічний профіль розподілу швидкостей</strong>.</p>
    <p>Формула Пуазейля пов'язує макроскопічну об'ємну витрату рідини $Q$ (об'єм, що протікає через переріз за одиницю часу) з геометрією труби, в'язкістю та перепадом тиску.</p>
  `,
  math: `
    <p><strong>1. Вивід параболічного профілю швидкостей з рівняння Нав'є–Стокса:</strong></p>
    <p>Запишемо рівняння Нав'є–Стокса для стаціонарного ($\\\frac{\\partial \\mathbf{v}}{\\partial t} = 0$) руху нестисливої рідини у циліндричних координатах $(r, \\varphi, z)$, де вісь $z$ спрямована вздовж осі труби. Рух є чисто поздовжнім ($v_r = 0, v_\\varphi = 0, v_z = v(r)$). Рівняння набуває вигляду:</p>
    $$\\eta \\Delta v = \\frac{\\partial p}{\\partial z} \\quad \\Rightarrow \\quad \\frac{\\eta}{r} \\frac{d}{dr} \\left( r \\frac{dv}{dr} \\right) = -\\frac{\\Delta p}{L}$$
    <p>де $\\frac{\\Delta p}{L}$ — постійний спад тиску на одиницю довжини труби. Проінтегруємо це звичайне диференціальне рівняння двічі за радіусом $r$:</p>
    $$r \\frac{dv}{dr} = -\\frac{\\Delta p}{2\\eta L} r^2 + C_1 \\quad \\Rightarrow \\quad v(r) = -\\frac{\\Delta p}{4\\eta L} r^2 + C_1 \\ln r + C_2$$
    <p><strong>2. Застосування граничних умов:</strong> Константа $C_1 = 0$, оскільки швидкість на осі труби ($v(0)$) має бути скінченною ($\\ln 0 \\to -\\infty$). Константу $C_2$ знаходимо з умови прилипання на стінці труби ($v(R) = 0$):</p>
    $$0 = -\\frac{\\Delta p}{4\\eta L} R^2 + C_2 \\quad \\Rightarrow \\quad C_2 = \\frac{\\Delta p}{4\\eta L} R^2$$
    <p>Отримуємо закон розподілу швидкостей (парабола Пуазейля): $v(r) = \\frac{\\Delta p}{4\\eta L} (R^2 - r^2)$. Максимальна швидкість досягається строго на осі: $v_{\\text{max}} = \\frac{\\Delta p R^2}{4\\eta L}$.</p>
    
    <p><strong>3. Вивід формулі Пуазейля (Об'ємна витрата $Q$):</strong> Знайдемо повний потік рідини через поперечний переріз труби, інтегруючи елементарні кільцеві потоки $dQ = v(r) \\cdot 2\\pi r \\, dr$:</p>
    $$Q = \\int_0^R v(r) \\cdot 2\\pi r \\, dr = \\frac{2\\pi \\Delta p}{4\\eta L} \\int_0^R (R^2 r - r^3) \\, dr = \\frac{\\pi \\Delta p}{2\\eta L} \\left. \\left( \\frac{R^2 r^2}{2} - \\frac{r^4}{4} \\right) \\right|_0^R$$
    <p>Отримуємо класичну <strong>закон-формулу Пуазейля</strong>:</p>
    $$Q = \\frac{\\pi R^4 \\Delta p}{8\\eta L}$$
    <p><em>Гідродинамічний аналог закону Ома:</em> Витрата $Q$ (струм) прямо пропорційна перепаду тиску $\\Delta p$ (напруга) і обернено пропорційна гідравлічному опору $R_{\\text{hydr}} = \\frac{8\\eta L}{\\pi R^4}$. Зверни увагу на колосальну чутливість до радіуса ($R^4$).</p>
  `,
  figure: `
    Циліндричні шари течії Пуазейля та епюра зсувних напружень Коші.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <line x1="40" y1="20" x2="360" y2="20" stroke="#484f58" stroke-width="2" />
        <line x1="40" y1="130" x2="360" y2="130" stroke="#484f58" stroke-width="2" />
        <line x1="200" y1="20" x2="200" y2="130" stroke="#30363d" stroke-dasharray="2,2" />
        
        <path d="M 60 20 Q 240 75 60 130" fill="none" stroke="#58a6ff" stroke-width="2" />
        
        <line x1="60" y1="40" x2="130" y2="40" stroke="#58a6ff" stroke-width="1" marker-end="url(#arr-48-b)" />
        <line x1="60" y1="60" x2="210" y2="60" stroke="#58a6ff" stroke-width="1.2" marker-end="url(#arr-48-b)" />
        <line x1="60" y1="75" x2="238" y2="75" stroke="#58a6ff" stroke-width="2" marker-end="url(#arr-48-b)" />
        <line x1="60" y1="90" x2="210" y2="90" stroke="#58a6ff" stroke-width="1.2" marker-end="url(#arr-48-b)" />
        <line x1="60" y1="110" x2="130" y2="110" stroke="#58a6ff" stroke-width="1" marker-end="url(#arr-48-b)" />
        
        <text x="245" y="80" fill="#58a6ff" font-size="10" font-weight="bold">v_max</text>
        <text x="70" y="32" fill="#7d8590" font-size="8">v(R) = 0 (прилипання)</text>
        
        <line x1="200" y1="75" x2="200" y2="20" stroke="#ff7b72" stroke-width="1" />
        <text x="188" y="45" fill="#ff7b72" font-size="10" font-weight="bold">R</text>
        
        <text x="260" y="142" fill="#bc8cff" font-size="11" font-weight="bold">Q ~ R⁴ · Δp</text>
        
        <defs>
          <marker id="arr-48-b" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#58a6ff" /></marker>
        </defs>
      </svg>
    </div>
  `
},

49: {
  essence: `
    <p><strong>Рівняння руху в’язкої рідини. Ламінарне обтікання кулі. Формула Стокса:</strong> досліджує рух повільного (безвихрового, ламінарного) рівномірного потоку в'язкої нестисливої рідини навколо нерухомої твердої кулі радіуса $R$ (або, що еквівалентно, рівномірне падіння кулі в безмежному об'ємі спокійної рідини).</p>
    <p><strong>Умова повзучої течії (Стоксів рух):</strong> Цей аналітичний розв'язок справедливий виключно для дуже малих <strong>чисел Рейнольдса ($Re = \\frac{\\rho v R}{\\eta} \\ll 1$)</strong>. При такому режимі інерційними силами (перехресним нелінійним членом $(\\mathbf{v} \\cdot \\nabla)\\mathbf{v}$ у рівнянні Нав'є–Стокса) можна повністю знехтувати порівняно з головними силами в'язкого зсуву шарів.</p>
    <p>Формула Стокса визначає сумарну силу опору середовища, яка діє на кулю, і складається з двох компонентів: сили нормального тиску та сили дотичного в'язкого тертя об її поверхню.</p>
  `,
  math: `
    <p><strong>1. Лінеаризація Нав'є–Стокса та функція току Стокса:</strong></p>
    <p>Відкидаючи нелінійний інерційний член, запишемо стаціонарне лінеаризоване рівняння Нав'є–Стокса (рівняння повзучої течії):</p>
    $$\\nabla p = \\eta \\Delta \\mathbf{v}, \\quad \\text{div}\\,\\mathbf{v} = 0$$
    <p>У сферичній системі координат $(r, \\theta, \\varphi)$ через осесиметричність задачі вводять функцію току Стокса $\\psi(r, \\theta)$. Рівняння зводиться до двократного бігармонічного оператора: $D^4 \\psi = 0$, загальний розв'язок якого шукається у вигляді: $\\psi(r, \\theta) = \\left( \\frac{A}{r} + B r + C r^2 + D r^3 \\right) \\sin^2\\theta$.</p>
    <p><strong>2. Визначення констант з граничних умов:</strong></p>
    <ul>
      <li>На нескінченності ($r \\to \\infty$) потік має бути однорідним із швидкістю $v_\\infty \\quad \\Rightarrow \\quad C = \\frac{1}{2}v_\\infty, \\, D = 0$.</li>
      <li>На поверхні кулі ($r = R$) виконується умова прилипання (компоненти швидкості $v_r=0, v_\\theta=0$), що дає алгебраїчні константи: $A = \\frac{1}{4}v_\\infty R^3, \\, B = -\\frac{3}{4}v_\\infty R$.</li>
    </ul>
    
    <p><strong>3. Обчислення сили опору та фінальна формула Стокса:</strong></p>
    <p>Знаючи розподіл швидкостей, розрахуємо компоненти тензора напружень на поверхні кулі. Нормальний тиск дає розподіл $p(\\theta) = p_0 - \\frac{3\\eta v_\\infty}{2R}\\cos\\theta$, а дотичне в'язке напруження тертя дорівнює $\\tau_{r\\theta} = \\frac{3\\eta v_\\infty}{2R}\\sin\\theta$.
    <br>Інтегруючи проекції цих напружень на напрямок руху по всій сферичній поверхні кулі $d\\Omega = 2\\pi R^2 \\sin\\theta \\, d\\theta$, отримуємо сумарну силу:</p>
    $$F_{\\text{pressure}} = \\int_0^\\pi \\left(-\\frac{3\\eta v_\\infty}{2R}\\cos\\theta\\right)(-\\cos\\theta) \\cdot 2\\pi R^2 \\sin\\theta \\, d\\theta = 2\\pi \\eta R v_\\infty$$
    $$F_{\\text{friction}} = \\int_0^\\pi \\left(\\frac{3\\eta v_\\infty}{2R}\\sin\\theta\\right)(\\sin\\theta) \\cdot 2\\pi R^2 \\sin\\theta \\, d\\theta = 4\\pi \\eta R v_\\infty$$
    <p>Повна сила опору є сумою цих двох внесків, що дає знаменну <strong>формулу Стокса</strong>:</p>
    $$F = F_{\\text{pressure}} + F_{\\text{friction}} = 6\\pi \\eta R v$$
    <p><em>Важливий наслідок:</em> Сила опору лінійно залежить як від радіуса кулі $R$, так і від швидкості руху $v$, що кардинально відрізняє цей режим від турбулентного (де сила пропорційна $v^2$).</p>
  `,
  figure: `
    Ламінарні лінії току в'язкої рідини при обтіканні кулі Стокса (Re << 1).
    <div class="w-full flex center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <path d="M 30 30 L 120 30 Q 200 15 280 30 L 370 30" fill="none" stroke="#58a6ff" stroke-width="1" opacity="0.6" />
        <path d="M 30 50 Q 120 45 150 35 Q 200 15 250 35 Q 280 45 370 50" fill="none" stroke="#58a6ff" stroke-width="1.2" />
        <path d="M 30 100 Q 120 105 150 115 Q 200 135 250 115 Q 280 105 370 100" fill="none" stroke="#58a6ff" stroke-width="1.2" />
        <path d="M 30 120 L 120 120 Q 200 135 280 120 L 370 120" fill="none" stroke="#58a6ff" stroke-width="1" opacity="0.6" />
        
        <circle cx="200" cy="75" r="30" fill="#1c2230" stroke="#bc8cff" stroke-width="2" />
        <text x="190" y="79" fill="#bc8cff" font-size="10" font-weight="bold">R</text>
        
        <line x1="40" y1="75" x2="90" y2="75" stroke="#3fb950" stroke-width="1.5" marker-end="url(#arr-49-g)" />
        <text x="45" y="65" fill="#3fb950" font-size="10" font-weight="bold">v_∞ (Re &lt;&lt; 1)</text>
        
        <line x1="200" y1="75" x2="270" y2="75" stroke="#ff7b72" stroke-width="2" marker-end="url(#arr-49-r)" />
        <text x="240" y="65" fill="#ff7b72" font-size="10" font-weight="bold">F = 6πηRv</text>
        
        <defs>
          <marker id="arr-49-g" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#3fb950" /></marker>
          <marker id="arr-49-r" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#ff7b72" /></marker>
        </defs>
      </svg>
    </div>
  `
},

50: {
  essence: `
    <p><strong>Звук у рідинах та газах:</strong> описує процес поширення малих механічних збурень густини та тиску в ідеальному (нев'язкому) стисливому флюїді. Оскільки рідини та гази мають модуль зсуву $\\mu \\equiv 0$, вони не здатні чинити пружний опір деформаціям зсуву граней. Як наслідок, поперечні хвилі в таких середовищах існувати не можуть, і <strong>звук у рідинах та газах є строго поздовжньою хвилею</strong> стиску та розрядження.</p>
    <p><strong>Термодинамічний характер акустичних хвиль:</strong> Коливання в звуковій хвилі відбуваються настільки швидко, що за період одного коливання елементарний об'єм газу не встигає обмінятися теплом із сусідніми ділянками. Тому процес поширення звуку є <strong>строго адіабатичним (ізоентропійним, $S=\\mathbf{const}$)</strong>, а не ізотермічним, як помилково вважав Ісаак Ньютон.</p>
  `,
  math: `
    <p><strong>1. Лінеаризація рівнянь гідродинаміки Ейлера:</strong></p>
    <p>Розглянемо спокійний однорідний флюїд із постійною початковою густиною $\\rho_0$ та тиском $p_0$ за відсутності зовнішніх сил ($\\mathbf{F}=0$). Введемо малі акустичні збурення: $\\rho = \\rho_0 + \\rho'$, $p = p_0 + p'$, де $\\rho' \\ll \\rho_0, p' \\ll p_0$, а швидкість частинок $\\mathbf{v}$ є малою величиною першого порядку.</p>
    <p>Підставимо ці вирази в рівняння нерозривності $\\frac{\\partial \\rho}{\\partial t} + \\text{div}(\\rho \\mathbf{v}) = 0$ та рівняння Ейлера $\\rho \\frac{d\\mathbf{v}}{dt} = -\\nabla p$. Нехтуючи нелінійними членами другого порядку малості (такими як $(\\mathbf{v} \\cdot \\nabla)\\mathbf{v}$ та $\\rho'\\mathbf{v}$), отримуємо <strong>лінеаризовану систему акустики</strong>:</p>
    $$\\frac{\\partial \\rho'}{\\partial t} + \\rho_0 \\, \\text{div}\\,\\mathbf{v} = 0, \\quad \\rho_0 \\frac{\\partial \\mathbf{v}}{\\partial t} = -\\nabla p'$$
    
    <p><strong>2. Вивід класичного хвильового рівняння:</strong></p>
    <p>Оскільки процес адіабатичний, збурення тиску прямо пов'язане зі збуренням густини через похідну термодинамічного рівняння стану: $p' = \\left(\\frac{\\partial p}{\\partial \\rho}\\right)_S \\rho'$. Тоді з рівняння Ейлера маємо: $\\rho_0 \\frac{\\partial \\mathbf{v}}{\\partial t} = -\\left(\\frac{\\partial p}{\\partial \\rho}\\right)_S \\nabla \\rho'$.</p>
    <p>Продиференціюємо рівняння нерозривності за часом і підставимо в нього дивергенцію від похідної швидкості:</p>
    $$\\frac{\\partial^2 \\rho'}{\\partial t^2} + \\rho_0 \\, \\text{div}\\left( \\frac{\\partial \\mathbf{v}}{\\partial t} \\right) = 0 \\quad \\Rightarrow \\quad \\frac{\\partial^2 \\rho'}{\\partial t^2} - \\left(\\frac{\\partial p}{\\partial \\rho}\\right)_S \\Delta \\rho' = 0$$
    <p>Ми отримали класичне тривимірне <strong>хвильове рівняння</strong> другого порядку. Аналогічні рівняння виконуються для збурення тиску $p'$ та для потенціалу швидкості $\\phi$. Швидкість поширення звуку $c$ дорівнює:</p>
    $$c = \\sqrt{\\left(\\frac{\\partial p}{\\partial \\rho}\\right)_S}$$
    
    <p><strong>3. Формули Ньютона–Лапласа для газів:</strong></p>
    <p>Для ідеального газу адіабатичне рівняння стану (рівняння Пуассона) має вигляд: $p = C \\rho^\\gamma$, де $\\gamma = C_p/C_v$ — показник адіабати (коефіцієнт Пуассона). Обчислимо похідну:</p>
    $$c^2 = \\left(\\frac{\\partial p}{\\partial \\rho}\\right)_S = C \\gamma \\rho^{\\gamma-1} = \\gamma \\frac{p_0}{\\rho_0}$$
    <p>Згадуючи рівняння Менделєєва–Клапейрона ($p_0/\\rho_0 = RT/M$), отримуємо знамениту <strong>формулу Лапласа для швидкості звуку в газі</strong>: $c = \\sqrt{\\frac{\\gamma R T}{M}}$. 
    <br><em>(Ньютонівська гіпотеза ізотермічного поширення давала вираз $c = \\sqrt{RT/M}$, що занижувало швидкість звуку в повітрі приблизно на 15-20% порівняно з експериментом, оскільки повітря не встигає термостатуватись під час швидкого стиснення хвилею).</em></p>
  `,
  figure: `
    Поздовжня звукова хвиля в газі: періодичні зони стиснення і розрядження мікрочастинок.
    <div class="w-full flex justify-center my-4">
      <svg width="400" height="150" viewBox="0 0 400 150" class="bg-gray-950 rounded border border-gray-800">
        <path d="M 40 75 Q 90 25 140 75 T 240 75 T 340 75" fill="none" stroke="#e8c96b" stroke-width="1.5" />
        <line x1="30" y1="75" x2="370" y2="75" stroke="#484f58" stroke-dasharray="3,3" />
        <text x="345" y="65" fill="#e8c96b" font-size="10">p'(x)</text>
        
        <g fill="#58a6ff">
          <rect x="80" y="95" width="2" height="30" opacity="0.9" />
          <rect x="85" y="95" width="3" height="30" opacity="1" />
          <rect x="92" y="95" width="4" height="30" opacity="1" />
          <rect x="99" y="95" width="3" height="30" opacity="1" />
          <rect x="104" y="95" width="2" height="30" opacity="0.9" />
          
          <rect x="135" y="95" width="1" height="30" opacity="0.2" />
          <rect x="160" y="95" width="1" height="30" opacity="0.2" />
          
          <rect x="180" y="95" width="2" height="30" opacity="0.9" />
          <rect x="185" y="95" width="3" height="30" opacity="1" />
          <rect x="192" y="95" width="4" height="30" opacity="1" />
          <rect x="199" y="95" width="3" height="30" opacity="1" />
          <rect x="204" y="95" width="2" height="30" opacity="0.9" />
          
          <rect x="235" y="95" width="1" height="30" opacity="0.2" />
          <rect x="260" y="95" width="1" height="30" opacity="0.2" />
          
          <rect x="280" y="95" width="2" height="30" opacity="0.9" />
          <rect x="285" y="95" width="3" height="30" opacity="1" />
          <rect x="292" y="95" width="4" height="30" opacity="1" />
          <rect x="299" y="95" width="3" height="30" opacity="1" />
          <rect x="304" y="95" width="2" height="30" opacity="0.9" />
        </g>
        
        <line x1="40" y1="135" x2="110" y2="135" stroke="#3fb950" stroke-width="1.5" marker-end="url(#arr-50-g)" />
        <text x="120" y="138" fill="#3fb950" font-size="9" font-weight="bold">Поширення хвилі (c)</text>
        
        <text x="40" y="115" fill="#58a6ff" font-size="10" font-weight="bold">стиснення</text>
        <text x="125" y="115" fill="#7d8590" font-size="9">розрядження</text>
        
        <defs>
          <marker id="arr-50-g" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse"><path d="M 0 2 L 10 5 L 0 8 z" fill="#3fb950" /></marker>
        </defs>
      </svg>
    </div>
  `
}

}; // end FULL_CONTENT
// ────────────────────────────────────────────────
// RENDER HELPERS
// ────────────────────────────────────────────────
function renderBlock(label, bgClass, content) {
  return `<div class="block ${bgClass}">
    <div class="block-label">${label}</div>
    ${content}
  </div>`;
}

function renderFull(n) {
  const d = FULL_CONTENT[n];
  return `
    ${renderBlock("🌿 Суть та Візуальний образ", "block-essence", d.essence)}
    ${renderBlock("∑ Математичний вивід (формули)", "block-math", d.math)}
    <div class="block block-figure">
      <div class="block-label">🖼 Ілюстрація</div>
      <div class="figure-placeholder">
        📐 ${d.figure}<br><br>
        <small>Місце для схеми / малюнка</small>
      </div>
    </div>`;
}

function renderStub() {
  return `
    ${renderBlock("🌿 Суть та Візуальний образ", "block-stub", '<p class="stub-text">⬡ Конспект ще не заповнено. Клацніть, щоб додати нотатки…</p>')}
    ${renderBlock("∑ Математичний вивід (формули)", "block-stub", '<p class="stub-text">⬡ Формули будуть тут…</p>')}
    ${renderBlock("🖼 Ілюстрація", "block-stub", '<p class="stub-text">⬡ Місце для схеми або малюнка…</p>')}`;
}

// ────────────────────────────────────────────────
// BUILD DOM
// ────────────────────────────────────────────────
function sectionFor(n) {
  return SECTIONS.find(s => n >= s.range[0] && n <= s.range[1]);
}

function buildSidebar() {
  const nav = document.getElementById('navList');
  let currentSection = null;
  TOPICS.forEach(t => {
    const sec = sectionFor(t.n);
    if (sec && sec !== currentSection) {
      currentSection = sec;
      const label = document.createElement('div');
      label.className = 'section-label';
      label.textContent = sec.label;
      nav.appendChild(label);
    }
    const item = document.createElement('div');
    item.className = 'nav-item' + (t.optional ? ' italic-q' : '');
    item.dataset.n = t.n;
    item.innerHTML = `
      <span class="num">${t.n}.</span>
      <span>${t.text}${t.optional ? '<span class="tag tag-optional">∗</span>' : ''}</span>`;
    item.addEventListener('click', () => scrollToTopic(t.n));
    nav.appendChild(item);
  });
}

function buildMain() {
  const main = document.getElementById('mainContent');
  let currentSection = null;

  TOPICS.forEach(t => {
    const sec = sectionFor(t.n);
    if (sec && sec !== currentSection) {
      currentSection = sec;
      const hdr = document.createElement('div');
      hdr.style.cssText = 'font-size:.65rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:var(--text-dim);padding:.25rem 0 .75rem;margin-top:' + (sec === SECTIONS[0] ? '0' : '1rem');
      hdr.textContent = sec.label;
      main.appendChild(hdr);
    }

    const card = document.createElement('div');
    card.className = 'topic-card';
    card.id = 'topic-' + t.n;

    card.innerHTML = `
      <div class="topic-trigger">
        <span class="topic-num">${t.n}.</span>
        <span class="topic-title${t.optional ? ' italic-q' : ''}">${t.text}${t.optional ? '&nbsp;<span class="tag tag-optional">∗ замінне</span>' : ''}</span>
        <span class="topic-arrow">▶</span>
      </div>
      <div class="topic-body">
        <div class="section-divider"></div>
        ${FULL_CONTENT[t.n] ? renderFull(t.n) : renderStub()}
      </div>`;

    card.querySelector('.topic-trigger').addEventListener('click', () => toggleCard(card, t.n));
    main.appendChild(card);
  });
}

// ────────────────────────────────────────────────
// INTERACTIONS
// ────────────────────────────────────────────────
let openSet = new Set();

function toggleCard(card, n) {
  const isOpen = card.classList.contains('open');
  card.classList.toggle('open');
  if (isOpen) openSet.delete(n);
  else openSet.add(n);
  updateProgress();
  updateNavActive(n, !isOpen);
  if (!isOpen) {
    // re-render KaTeX for newly opened card
    renderMathInElement(card, {
      delimiters: [
        {left:"$$", right:"$$", display:true},
        {left:"$",  right:"$",  display:false}
      ],
      throwOnError: false
    });
  }
}

function scrollToTopic(n) {
  const card = document.getElementById('topic-' + n);
  if (!card) return;
  card.scrollIntoView({behavior:'smooth', block:'start'});
  if (!card.classList.contains('open')) {
    toggleCard(card, n);
  }
  updateNavActive(n, true);
}

function updateNavActive(n, on) {
  document.querySelectorAll('.nav-item').forEach(el => {
    if (+el.dataset.n === n) el.classList.toggle('active', on);
  });
}

function updateProgress() {
  const count = openSet.size;
  document.getElementById('progressCount').textContent = `${count} / 50`;
  document.getElementById('progressFill').style.width = (count/50*100) + '%';
}

// ────────────────────────────────────────────────
// SEARCH
// ────────────────────────────────────────────────
document.getElementById('searchInput').addEventListener('input', function() {
  const q = this.value.toLowerCase().trim();
  document.querySelectorAll('.nav-item').forEach(el => {
    const match = el.textContent.toLowerCase().includes(q);
    el.style.display = (q === '' || match) ? '' : 'none';
  });
  document.querySelectorAll('.topic-card').forEach(card => {
    const title = card.querySelector('.topic-title').textContent.toLowerCase();
    card.style.display = (q === '' || title.includes(q)) ? '' : 'none';
  });
});

// ────────────────────────────────────────────────
// INIT
// ────────────────────────────────────────────────
buildSidebar();
buildMain();

// Render KaTeX for first 3 (visible stubs)
document.addEventListener('DOMContentLoaded', () => {
  renderMathInElement(document.getElementById('mainContent'), {
    delimiters: [
      {left:"$$", right:"$$", display:true},
      {left:"$",  right:"$",  display:false}
    ],
    throwOnError: false
  });
});

// Also trigger after scripts load (since we use defer)
window.addEventListener('load', () => {
  if (typeof renderMathInElement !== 'undefined') {
    renderMathInElement(document.getElementById('mainContent'), {
      delimiters: [
        {left:"$$", right:"$$", display:true},
        {left:"$",  right:"$",  display:false}
      ],
      throwOnError: false
    });
  }
});
</script>
</body>
</html>
