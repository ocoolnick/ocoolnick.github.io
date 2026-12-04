<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Окул Николай Юрьевич — Ведущий менеджер продукта, VK</title>
<style>
  :root{
    --ink:#0f172a;
    --ink-2:#334155;
    --muted:#64748b;
    --accent:#0077FF;
    --accent-2:#0055cc;
    --accent-soft:#eaf2ff;
    --line:#e2e8f0;
    --bg:#eef2f7;
  }
  *{box-sizing:border-box}
  html,body{margin:0;padding:0}
  body{
    background:var(--bg);
    font-family:"Segoe UI",-apple-system,BlinkMacSystemFont,"Inter","Helvetica Neue",Arial,sans-serif;
    color:var(--ink);
    font-size:11pt;
    line-height:1.55;
    -webkit-font-smoothing:antialiased;
    padding:32px 20px 48px;
  }

  /* На экране — широкий лист */
  .page{
    width:100%;
    max-width:1150px;
    margin:0 auto;
    background:#fff;
    border-radius:10px;
    box-shadow:0 20px 50px -20px rgba(15,23,42,.28), 0 8px 20px -12px rgba(15,23,42,.15);
    overflow:hidden;
  }

  /* ============ HERO ============ */
  .hero{
    position:relative;
    padding:40px 56px 28px;
    background:
      radial-gradient(1000px 320px at 100% -30%, rgba(0,119,255,.14), transparent 60%),
      linear-gradient(180deg, #fafcff 0%, #ffffff 100%);
    border-bottom:1px solid var(--line);
  }
  .doc-label{
    display:inline-flex;
    align-items:center;
    gap:8px;
    font-size:8.5pt;
    letter-spacing:.3em;
    text-transform:uppercase;
    color:var(--accent);
    font-weight:700;
    margin:0 0 10px;
  }
  .doc-label::before{
    content:"";
    width:24px;height:2px;
    background:var(--accent);
    border-radius:2px;
  }
  h1{
    font-size:28pt;
    letter-spacing:-.4px;
    margin:0 0 12px;
    font-weight:700;
    color:var(--ink);
    line-height:1.1;
  }
  .position{
    display:inline-block;
    font-size:11.5pt;
    color:var(--accent-2);
    font-weight:600;
    background:var(--accent-soft);
    padding:7px 16px;
    border-radius:999px;
    margin:0 0 18px;
    line-height:1.35;
  }
  .contacts{
    list-style:none;
    display:flex;
    flex-wrap:wrap;
    gap:8px 24px;
    margin:0;
    padding:0;
    font-size:10.5pt;
    color:var(--ink-2);
  }
  .contacts li{display:flex;align-items:center;gap:8px}
  .contacts li::before{
    content:"";
    width:6px;height:6px;
    border-radius:50%;
    background:var(--accent);
    opacity:.7;
  }
  .contacts a{color:var(--ink-2);text-decoration:none}
  .contacts a:hover{color:var(--accent)}

  /* ============ GRID ============ */
  .grid{
    display:grid;
    grid-template-columns:minmax(0,1fr) 90mm;
    gap:0;
  }
  .main{padding:32px 40px 40px 56px;min-width:0}
  .side{
    padding:32px 40px 40px 32px;
    background:#fafbfd;
    border-left:1px solid var(--line);
    min-width:0;
  }

  /* ============ HEADINGS ============ */
  h2{
    display:flex;
    align-items:center;
    gap:9px;
    font-size:10pt;
    text-transform:uppercase;
    letter-spacing:.2em;
    font-weight:700;
    color:var(--ink);
    margin:0 0 14px;
  }
  h2::before{
    content:"";
    width:4px;height:16px;
    background:linear-gradient(180deg, var(--accent), var(--accent-2));
    border-radius:2px;
  }
  .main > section + section{margin-top:22px}
  .side > section + section{margin-top:22px}

  p{margin:0 0 8px;color:var(--ink-2)}
  .lead{text-align:justify;hyphens:auto;font-size:10.8pt;line-height:1.6}

  /* ============ PROJECT ============ */
  .project{
    position:relative;
    border-radius:10px;
    padding:18px 22px 16px 24px;
    background:
      linear-gradient(135deg, rgba(0,119,255,.06), rgba(0,119,255,.02) 60%, transparent),
      #ffffff;
    border:1px solid #d6e6ff;
    box-shadow:0 1px 0 rgba(0,119,255,.06), 0 8px 20px -14px rgba(0,119,255,.4);
  }
  .project::before{
    content:"";
    position:absolute;
    left:0;top:16px;bottom:16px;
    width:4px;
    border-radius:0 4px 4px 0;
    background:linear-gradient(180deg, var(--accent), var(--accent-2));
  }
  .project .ptitle{
    font-weight:700;
    font-size:12pt;
    color:var(--ink);
    margin:0 0 3px;
    line-height:1.3;
  }
  .project .pmeta{
    font-size:10pt;
    color:var(--accent-2);
    font-weight:600;
    margin:0 0 10px;
  }
  .project ul{margin:0;padding:0;list-style:none}
  .project li{
    position:relative;
    padding-left:16px;
    margin-bottom:6px;
    font-size:10.5pt;
    line-height:1.55;
    color:var(--ink-2);
    text-align:justify;
    hyphens:auto;
  }
  .project li:last-child{margin-bottom:0}
  .project li::before{
    content:"";
    position:absolute;
    left:2px;top:.62em;
    width:6px;height:6px;
    border:1.5px solid var(--accent);
    border-radius:50%;
  }

  /* ============ TIMELINE ============ */
  .timeline{position:relative;padding-left:23px}
  .timeline::before{
    content:"";
    position:absolute;
    left:6px;top:8px;bottom:8px;
    width:2px;
    background:linear-gradient(180deg, #cfe0ff, #e8effb);
    border-radius:2px;
  }
  .job{
    position:relative;
    margin-bottom:16px;
    page-break-inside:avoid;
  }
  .job:last-child{margin-bottom:0}
  .job::before{
    content:"";
    position:absolute;
    left:-22px;top:6px;
    width:8px;height:8px;
    border-radius:50%;
    background:#fff;
    border:2.5px solid var(--accent);
    box-shadow:0 0 0 3px #fff;
  }
  .job.current::before{
    background:var(--accent);
    box-shadow:0 0 0 3px #fff, 0 0 0 6px rgba(0,119,255,.15);
  }
  .job-head{
    display:flex;
    justify-content:space-between;
    align-items:baseline;
    gap:12px;
    margin-bottom:2px;
    flex-wrap:wrap;
  }
  .job-title{font-weight:700;font-size:11.5pt;color:var(--ink)}
  .job-dates{
    font-size:9.5pt;
    color:var(--muted);
    white-space:nowrap;
    font-variant-numeric:tabular-nums;
    background:#f1f5f9;
    padding:2px 8px;
    border-radius:5px;
  }
  .job-company{
    font-size:10pt;
    color:var(--accent-2);
    font-weight:600;
    margin-bottom:6px;
  }
  .job ul{margin:0;padding:0;list-style:none}
  .job li{
    position:relative;
    padding-left:12px;
    margin-bottom:3px;
    font-size:10.2pt;
    line-height:1.5;
    color:var(--ink-2);
    text-align:justify;
    hyphens:auto;
  }
  .job li::before{
    content:"";
    position:absolute;
    left:2px;top:.65em;
    width:3px;height:3px;
    border-radius:50%;
    background:#94a3b8;
  }

  /* ============ CHIPS ============ */
  .chips{
    display:flex;
    flex-wrap:wrap;
    gap:6px;
  }
  .chip{
    display:inline-block;
    font-size:9.5pt;
    color:var(--ink-2);
    background:#fff;
    border:1px solid var(--line);
    padding:4px 11px;
    border-radius:999px;
    white-space:nowrap;
    line-height:1.35;
    transition:all .15s;
  }
  .chip.accent{
    background:var(--accent-soft);
    border-color:#cfe0ff;
    color:var(--accent-2);
    font-weight:600;
  }
  @media screen{
    .chip:hover{border-color:var(--accent);color:var(--accent-2)}
  }

  /* ============ TOOLS ============ */
  .tool{margin-bottom:11px}
  .tool:last-child{margin-bottom:0}
  .tool-head{
    display:flex;
    justify-content:space-between;
    align-items:baseline;
    gap:6px;
    font-size:9.8pt;
    margin-bottom:5px;
    color:var(--ink-2);
  }
  .tool-name{font-weight:600;color:var(--ink)}
  .tool-level{color:var(--muted);font-size:9pt;white-space:nowrap}
  .bar{
    height:5px;
    background:#e8eef7;
    border-radius:3px;
    overflow:hidden;
  }
  .bar > i{
    display:block;
    height:100%;
    background:linear-gradient(90deg, var(--accent), var(--accent-2));
    border-radius:3px;
  }

  /* ============ EDUCATION ============ */
  .edu-title{font-weight:700;font-size:10.2pt;margin-bottom:3px;color:var(--ink);line-height:1.4}
  .edu-meta{font-size:9.5pt;color:var(--muted);margin-bottom:5px}
  .edu-note{font-size:9.8pt;color:var(--ink-2);margin:0;line-height:1.5}

  /* ============ FOOTER ============ */
  .foot{
    text-align:center;
    font-size:9pt;
    color:#94a3b8;
    letter-spacing:.1em;
    text-transform:uppercase;
    padding:22px 56px 28px;
    border-top:1px solid var(--line);
  }

  /* ============ PRINT (A4) ============ */
  @page{size:A4;margin:0}
  @media print{
    body{background:#fff;padding:0;font-size:10.5pt}
    .page{
      width:210mm;max-width:none;min-height:auto;margin:0;border-radius:0;
      box-shadow:none;
    }
    .hero{padding:14mm 15mm 10mm}
    .main{padding:8mm 8mm 10mm 15mm}
    .side{padding:8mm 15mm 10mm 8mm}
    .grid{grid-template-columns:minmax(0,1fr) 68mm}
    .project,.job,li{page-break-inside:avoid}
    .chip{background:#fff !important}
    h2{page-break-after:avoid}
  }

  /* ============ MOBILE ============ */
  @media screen and (max-width:900px){
    body{padding:10px 6px 30px;font-size:11pt}
    .page{width:100%;min-height:0;border-radius:10px}
    .hero{padding:24px 20px 18px}
    .grid{grid-template-columns:1fr}
    .main{padding:20px 20px 6px}
    .side{padding:20px 20px 24px;border-left:0;border-top:1px solid var(--line)}
    h1{font-size:24pt}
    .position{font-size:10.5pt}
    .job-head{flex-direction:column;align-items:flex-start;gap:4px}
    .job-dates{font-size:9pt}
  }
</style>
</head>
<body>

<div class="page">

  <header class="hero">
    <p class="doc-label">Резюме</p>
    <h1>Окул Николай Юрьевич</h1>
    <div class="position">Ведущий менеджер продукта — лид-формы и реклама мобильных приложений, VK</div>
    <ul class="contacts">
      <li><a href="tel:+79244416000">+7 924 441-60-00</a></li>
      <li><a href="mailto:TLNK@mail.ru">TLNK@mail.ru</a></li>
      <li>Москва</li>
      <li>06.10.1988</li>
    </ul>
  </header>

  <div class="grid">

    <div class="main">

      <section>
        <h2>О себе</h2>
        <p class="lead">Предприниматель с инженерным образованием и опытом управления бизнесом. Почти два года самостоятельно проектировал и разрабатывал SaaS-приложение для закупок и доставки из Китая — от идеи и логики до запуска. Код генерировал ИИ, но все продуктовые решения, структуру, сценарии и критерии качества определял я сам. До этого несколько лет руководил направлением ВЭД-закупок и фулфилмента: отвечал за P&amp;L, поставки, процессы и коммуникацию с партнёрами. Умею разложить сложную задачу на этапы, довести до результата и работать с данными. Ищу роль, где смогу применить этот опыт в продуктовой команде.</p>
      </section>

      <section>
        <h2>Ключевой проект</h2>
        <div class="project">
          <p class="ptitle">SaaS-приложение для закупок и доставки из Китая</p>
          <p class="pmeta">Самостоятельная разработка с ИИ · 2024–2026 · завершён полтора месяца назад</p>
          <ul>
            <li>Выявил боль: ручная обработка закупок, грузов и финансов в разных валютах — у предпринимателей и небольших компаний.</li>
            <li>Сформулировал, каким должен быть продукт: модули товаров, грузов и финансов в трёх валютах, логика сценариев, структура данных.</li>
            <li>Спроектировал UX и логику, написал постановки, протестировал и довёл до работающего приложения.</li>
            <li>Код генерировал ИИ-инструмент (DeepSeek), но все продуктовые решения и критерии качества определял я — фактически выполнил роль продакт-менеджера без профильного опыта в найме.</li>
            <li>Освоил вайбкодинг с нуля — доказательство способности быстро разобраться в новой технологии и применить её к реальной задаче.</li>
          </ul>
        </div>
      </section>

      <section>
        <h2>Опыт работы</h2>
        <div class="timeline">

          <div class="job current">
            <div class="job-head">
              <span class="job-title">Менеджер по продажам</span>
              <span class="job-dates">окт 2026 — н. в.</span>
            </div>
            <div class="job-company">Sharmax Motors — моторизированная техника</div>
            <ul>
              <li>Продажи техники, консультирование клиентов, обработка заявок.</li>
              <li>Изучаю продукт, процессы компании и внутренние регламенты.</li>
            </ul>
          </div>

          <div class="job">
            <div class="job-head">
              <span class="job-title">Индивидуальный предприниматель</span>
              <span class="job-dates">2017 — 2026</span>
            </div>
            <div class="job-company">ВЭД-закупки из Китая, фулфилмент для маркетплейсов</div>
            <ul>
              <li>Управлял операционным направлением с полной ответственностью за P&amp;L, поставки и процессы.</li>
              <li>Принимал решения на данных: юнит-экономика, конверсия, стоимость привлечения, узкие места.</li>
              <li>Восстановил направление в Москве с нуля после закрытия границ; объединил закупки и фулфилмент в один продукт.</li>
              <li>Выстроил работу с китайскими партнёрами, клиентами и логистикой — кросс-функциональная коммуникация без переводчика.</li>
            </ul>
          </div>

          <div class="job">
            <div class="job-head">
              <span class="job-title">Инженер</span>
              <span class="job-dates">2012 — 2017</span>
            </div>
            <div class="job-company">ВГТРК, ГТРК «Амур»</div>
            <ul>
              <li>Техническая поддержка и эксплуатация информационных систем.</li>
              <li>Обеспечение стабильной работы оборудования и программного обеспечения.</li>
            </ul>
          </div>

          <div class="job">
            <div class="job-head">
              <span class="job-title">Главный специалист</span>
              <span class="job-dates">2011 — 2012</span>
            </div>
            <div class="job-company">Министерство социальной защиты — отдел ТСР</div>
            <ul>
              <li>Работа с обращениями и документами, консультирование граждан.</li>
              <li>Межведомственное взаимодействие, подготовка решений.</li>
            </ul>
          </div>

        </div>
      </section>

    </div>

    <aside class="side">

      <section>
        <h2>Компетенции</h2>
        <div class="chips">
          <span class="chip accent">Продуктовый менеджмент</span>
          <span class="chip accent">Гипотезы и A/B</span>
          <span class="chip">Постановка задач</span>
          <span class="chip">Проектирование UX</span>
          <span class="chip">Работа с метриками</span>
          <span class="chip">Юнит-экономика</span>
          <span class="chip">P&amp;L</span>
          <span class="chip">Кросс-функциональная коммуникация</span>
          <span class="chip">Hands-on до запуска</span>
          <span class="chip">Внимательность к деталям</span>
        </div>
      </section>

      <section>
        <h2>Инструменты</h2>

        <div class="tool">
          <div class="tool-head">
            <span class="tool-name">Excel / Google Sheets</span>
            <span class="tool-level">уверенно</span>
          </div>
          <div class="bar"><i style="width:85%"></i></div>
        </div>

        <div class="tool">
          <div class="tool-head">
            <span class="tool-name">Jira / Confluence / Coda</span>
            <span class="tool-level">освою быстро</span>
          </div>
          <div class="bar"><i style="width:60%"></i></div>
        </div>

        <div class="tool">
          <div class="tool-head">
            <span class="tool-name">SQL / статистика</span>
            <span class="tool-level">базово</span>
          </div>
          <div class="bar"><i style="width:45%"></i></div>
        </div>

        <div class="tool">
          <div class="tool-head">
            <span class="tool-name">ИИ-инструменты (DeepSeek)</span>
            <span class="tool-level">уверенно</span>
          </div>
          <div class="bar"><i style="width:80%"></i></div>
        </div>
      </section>

      <section>
        <h2>Образование</h2>
        <div class="edu-title">Благовещенский государственный педагогический университет</div>
        <div class="edu-meta">2007 — 2012</div>
        <p class="edu-note">Инженер информационных систем и технологий.</p>
        <p class="edu-note" style="margin-top:6px">Староста группы со 2 курса — представлял интересы студентов.</p>
      </section>

      <section>
        <h2>Личные качества</h2>
        <div class="chips">
          <span class="chip">Ответственность</span>
          <span class="chip">Настойчивость</span>
          <span class="chip">Системность</span>
          <span class="chip">Обучаемость</span>
          <span class="chip">Ориентация на результат</span>
          <span class="chip">Честность</span>
        </div>
      </section>

    </aside>

  </div>

  <div class="foot">Окул Николай Юрьевич · +7 924 441-60-00 · TLNK@mail.ru</div>

</div>

</body>
</html>
