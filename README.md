# my-first-site
<!DOCTYPE html>
<html lang="ru" data-theme="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Gold Detailing — детейлинг-студия премиум-класса</title>

  <!-- Schema.org: LocalBusiness -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "AutoDetailing",
    "name": "Gold Detailing",
    "image": "https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1200&q=80",
    "telephone": "+7-999-123-45-67",
    "email": "info@golddetailing.ru",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "ул. Автомобильная, 15",
      "addressLocality": "Москва",
      "addressCountry": "RU"
    },
    "openingHours": "Mo-Su 09:00-21:00",
    "priceRange": "2500-25000",
    "aggregateRating": {
      "@type": "AggregateRating",
      "ratingValue": "4.9",
      "reviewCount": "120"
    }
  }
  </script>

  <!-- Schema.org: FAQPage -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "FAQPage",
    "mainEntity": [
      {"@type": "Question","name": "Сколько сохнет керамика?","acceptedAnswer": {"@type": "Answer","text": "Полное отверждение занимает до 7 дней. Мыть авто можно через 3 дня после нанесения."}},
      {"@type": "Question","name": "Можно ли мыть на обычной мойке после покрытия?","acceptedAnswer": {"@type": "Answer","text": "Да, но рекомендуем бесконтактную мойку и избегать агрессивной химии."}},
      {"@type": "Question","name": "Делаете ли предпродажную подготовку?","acceptedAnswer": {"@type": "Answer","text": "Да, это одна из самых частых услуг: мойка, химчистка, полировка и защита."}},
      {"@type": "Question","name": "Сколько времени занимает химчистка?","acceptedAnswer": {"@type": "Answer","text": "От 6 до 12 часов в зависимости от состояния салона и класса авто."}}
    ]
  }
  </script>

  <!-- Яндекс.Метрика — вставь свой ID вместо XXXXXXXX -->
  <script>
    // (function(m,e,t,r,i,k,a){m[i]=m[i]||function(){(m[i].a=m[i].a||[]).push(arguments)};
    // m[i].l=1*new Date();k=e.createElement(t),a=e.getElementsByTagName(t)[0],k.async=1,k.src=r,a.parentNode.insertBefore(k,a)})
    // (window, document, "script", "https://mc.yandex.ru/metrika/tag.js", "ym");
    // ym(XXXXXXXX, "init", { clickmap:true, trackLinks:true, accurateTrackBounce:true, webvisor:true });
  </script>

  <style>
    :root {
      --bg: #0d0d0d;
      --bg-soft: #151515;
      --card: #1a1a1a;
      --gold: #d4af37;
      --gold-light: #f5d76e;
      --text: #f2f2f2;
      --muted: #9a9a9a;
      --border: rgba(212, 175, 55, 0.18);
      --shadow: rgba(0,0,0,0.5);
    }

    [data-theme="light"] {
      --bg: #f7f7f5;
      --bg-soft: #efefec;
      --card: #ffffff;
      --gold: #b8912a;
      --gold-light: #d4af37;
      --text: #1a1a1a;
      --muted: #6b6b6b;
      --border: rgba(184, 145, 42, 0.25);
      --shadow: rgba(0,0,0,0.12);
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-padding-top: 110px; }

    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
      overflow-x: hidden;
      transition: background 0.3s, color 0.3s;
    }

    a { text-decoration: none; color: inherit; }
    img { max-width: 100%; display: block; }

    .container { max-width: 1200px; margin: 0 auto; padding: 0 20px; }

    /* ---------- Прогресс-бар чтения ---------- */
    .progress-bar {
      position: fixed;
      top: 0;
      left: 0;
      height: 3px;
      width: 0%;
      background: linear-gradient(90deg, var(--gold), var(--gold-light));
      z-index: 300;
      transition: width 0.1s linear;
    }

    /* ---------- Анимация появления ---------- */
    .reveal {
      opacity: 0;
      transform: translateY(30px);
      transition: opacity 0.7s ease, transform 0.7s ease;
    }
    .reveal.visible { opacity: 1; transform: translateY(0); }

    /* ---------- Шапка ---------- */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: color-mix(in srgb, var(--bg) 92%, transparent);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
    }

    .header-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 12px 0;
      gap: 12px;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 700;
      font-size: 20px;
      letter-spacing: 1px;
      white-space: nowrap;
    }

    .logo-mark {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--gold), var(--gold-light));
      display: grid;
      place-items: center;
      color: #0d0d0d;
      font-weight: 900;
      font-size: 18px;
    }

    .logo span { color: var(--gold); }

    .header-tools {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .search-box {
      position: relative;
      display: flex;
      align-items: center;
    }

    .search-box input {
      width: 160px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px 12px;
      color: var(--text);
      font-size: 13px;
      outline: none;
      transition: border-color 0.2s, width 0.2s;
      font-family: inherit;
    }

    .search-box input:focus { border-color: var(--gold); width: 200px; }

    .theme-toggle {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background: var(--card);
      border: 1px solid var(--border);
      color: var(--gold);
      font-size: 18px;
      cursor: pointer;
      display: grid;
      place-items: center;
      transition: transform 0.2s, border-color 0.2s;
    }

    .theme-toggle:hover { transform: rotate(20deg); border-color: var(--gold); }

    .btn {
      display: inline-block;
      background: linear-gradient(135deg, var(--gold), var(--gold-light));
      color: #0d0d0d;
      font-weight: 700;
      padding: 12px 24px;
      border-radius: 8px;
      border: none;
      cursor: pointer;
      transition: transform 0.2s, box-shadow 0.2s;
      font-size: 15px;
    }

    .btn:hover { transform: translateY(-2px); box-shadow: 0 8px 24px rgba(212, 175, 55, 0.35); }

    .btn-outline {
      background: transparent;
      color: var(--gold);
      border: 1px solid var(--gold);
    }

    .btn-outline:hover { background: rgba(212, 175, 55, 0.1); box-shadow: none; }

    /* ---------- Hero ---------- */
    .hero {
      position: relative;
      min-height: 88vh;
      display: flex;
      align-items: center;
      background:
        linear-gradient(90deg, rgba(13,13,13,0.95) 0%, rgba(13,13,13,0.6) 60%, rgba(13,13,13,0.2) 100%),
        url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1600&q=80') center/cover no-repeat;
    }

    .hero-content { max-width: 620px; padding: 80px 0; }

    .hero h1 {
      font-size: clamp(32px, 5vw, 54px);
      line-height: 1.1;
      margin-bottom: 20px;
      font-weight: 800;
    }

    .hero h1 span { color: var(--gold); }
    .hero p { color: #cfcfcf; font-size: 18px; margin-bottom: 32px; }
    .hero-actions { display: flex; flex-wrap: wrap; gap: 14px; }

    /* ---------- Секции ---------- */
    section { padding: 80px 0; }
    .section-title { text-align: center; margin-bottom: 48px; }

    .section-title h2 {
      font-size: clamp(26px, 4vw, 38px);
      font-weight: 800;
      margin-bottom: 12px;
    }

    .section-title h2 span { color: var(--gold); }
    .section-title p { color: var(--muted); max-width: 560px; margin: 0 auto; }

    /* ---------- Цифры ---------- */
    .stats { background: var(--bg-soft); }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 24px;
    }

    .stat-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 32px 24px;
      text-align: center;
    }

    .stat-num {
      font-size: 44px;
      font-weight: 900;
      color: var(--gold);
      line-height: 1;
      margin-bottom: 8px;
    }

    .stat-card p { color: var(--muted); font-size: 14px; }

    /* ---------- Услуги ---------- */
    .services { background: var(--bg-soft); }

    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 24px;
    }

    .service-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 28px;
      transition: transform 0.25s, border-color 0.25s;
    }

    .service-card:hover { transform: translateY(-6px); border-color: var(--gold); }

    .service-icon { font-size: 32px; margin-bottom: 14px; }
    .service-card h3 { font-size: 20px; margin-bottom: 10px; }
    .service-card p { color: var(--muted); font-size: 14px; margin-bottom: 18px; }

    .price { font-size: 24px; font-weight: 800; color: var(--gold); }
    .price small { font-size: 13px; color: var(--muted); font-weight: 400; }

    /* ---------- Полный прайс ---------- */
    .price-table {
      width: 100%;
      border-collapse: collapse;
      background: var(--card);
      border-radius: 14px;
      overflow: hidden;
      border: 1px solid var(--border);
    }

    .price-table th,
    .price-table td {
      padding: 14px 20px;
      text-align: left;
      font-size: 15px;
      border-bottom: 1px solid color-mix(in srgb, var(--border) 60%, transparent);
    }

    .price-table th {
      background: color-mix(in srgb, var(--card) 80%, var(--bg-soft));
      color: var(--gold);
      font-weight: 700;
    }

    .price-table td:last-child { text-align: right; color: var(--gold); font-weight: 700; }
    .price-table tr:last-child td { border-bottom: none; }

    /* ---------- Калькулятор ---------- */
    .calculator { background: var(--bg-soft); }

    .calc-box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 32px;
      display: grid;
      grid-template-columns: 1.2fr 1fr;
      gap: 32px;
      align-items: center;
    }

    .calc-fields { display: grid; gap: 20px; }
    .calc-group label { display: block; font-size: 14px; color: var(--muted); margin-bottom: 8px; }
    .calc-options { display: flex; flex-wrap: wrap; gap: 10px; }

    .calc-option {
      padding: 10px 18px;
      border-radius: 30px;
      border: 1px solid color-mix(in srgb, var(--border) 80%, transparent);
      background: var(--bg-soft);
      color: var(--muted);
      cursor: pointer;
      font-size: 14px;
      transition: all 0.2s;
      user-select: none;
    }

    .calc-option:hover { border-color: var(--gold); }

    .calc-option.active {
      background: linear-gradient(135deg, var(--gold), var(--gold-light));
      color: #0d0d0d;
      border-color: var(--gold);
      font-weight: 700;
    }

    .calc-result {
      text-align: center;
      padding: 28px;
      background: linear-gradient(135deg, rgba(212,175,55,0.12), rgba(212,175,55,0.03));
      border-radius: 14px;
      border: 1px solid var(--border);
    }

    .calc-result .label { color: var(--muted); font-size: 14px; margin-bottom: 8px; }
    .calc-result .sum { font-size: 40px; font-weight: 900; color: var(--gold); margin-bottom: 16px; }
    .calc-result .btn { width: 100%; }

    /* ---------- Слайдеры до/после ---------- */
    .compare-slider {
      position: relative;
      width: 100%;
      aspect-ratio: 16 / 9;
      border-radius: 16px;
      overflow: hidden;
      border: 1px solid var(--border);
      cursor: ew-resize;
      user-select: none;
      touch-action: none;
    }

    .compare-slider .img-before,
    .compare-slider .img-after {
      position: absolute;
      inset: 0;
      background-size: cover;
      background-position: center;
    }

    .compare-slider .img-before {
      background-image: linear-gradient(135deg, #333, #111);
      display: grid;
      place-items: center;
      color: #888;
      font-size: 14px;
    }

    .compare-slider .img-after {
      background-image: linear-gradient(135deg, #d4af37, #6b5a1a);
      background-size: cover;
      background-position: center;
      display: grid;
      place-items: center;
      color: #0d0d0d;
      font-weight: 700;
      font-size: 14px;
      clip-path: inset(0 0 0 50%);
    }

    .compare-handle {
      position: absolute;
      top: 0;
      bottom: 0;
      left: 50%;
      width: 3px;
      background: var(--gold);
      transform: translateX(-50%);
      pointer-events: none;
    }

    .compare-handle::after {
      content: '⇔';
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      width: 44px;
      height: 44px;
      border-radius: 50%;
      background: var(--gold);
      color: #0d0d0d;
      display: grid;
      place-items: center;
      font-size: 20px;
      font-weight: 900;
      box-shadow: 0 4px 16px var(--shadow);
    }

    .compare-label {
      position: absolute;
      top: 16px;
      padding: 6px 14px;
      border-radius: 30px;
      font-size: 13px;
      font-weight: 700;
      z-index: 2;
      pointer-events: none;
    }

    .compare-label.before {
      left: 16px;
      background: rgba(13,13,13,0.8);
      color: #ccc;
      border: 1px solid #444;
    }

    .compare-label.after {
      right: 16px;
      background: rgba(13,13,13,0.8);
      color: var(--gold);
      border: 1px solid var(--gold);
    }

    .compare-tabs {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      margin-bottom: 28px;
    }

    .compare-tab {
      padding: 10px 20px;
      border-radius: 30px;
      border: 1px solid color-mix(in srgb, var(--border) 80%, transparent);
      background: var(--bg-soft);
      color: var(--muted);
      cursor: pointer;
      font-size: 14px;
      transition: all 0.2s;
    }

    .compare-tab:hover { border-color: var(--gold); }

    .compare-tab.active {
      background: linear-gradient(135deg, var(--gold), var(--gold-light));
      color: #0d0d0d;
      border-color: var(--gold);
      font-weight: 700;
    }

    .compare-panel { display: none; }
    .compare-panel.active { display: block; }

    /* ---------- Портфолио ---------- */
    .portfolio-filters {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      margin-bottom: 32px;
    }

    .filter-btn {
      padding: 10px 20px;
      border-radius: 30px;
      border: 1px solid color-mix(in srgb, var(--border) 80%, transparent);
      background: var(--bg-soft);
      color: var(--muted);
      cursor: pointer;
      font-size: 14px;
      transition: all 0.2s;
    }

    .filter-btn:hover { border-color: var(--gold); }

    .filter-btn.active {
      background: linear-gradient(135deg, var(--gold), var(--gold-light));
      color: #0d0d0d;
      border-color: var(--gold);
      font-weight: 700;
    }

    .portfolio-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 24px;
    }

    .portfolio-item {
      position: relative;
      border-radius: 14px;
      overflow: hidden;
      border: 1px solid var(--border);
      transition: opacity 0.3s, transform 0.3s;
    }

    .portfolio-item.hidden { display: none; }

    .portfolio-item .compare-slider {
      aspect-ratio: 4 / 3;
      border-radius: 0;
      border: none;
    }

    .portfolio-item .compare-handle::after { width: 36px; height: 36px; font-size: 16px; }
    .portfolio-item .compare-label { top: 10px; padding: 4px 10px; font-size: 11px; }
    .portfolio-item .compare-label.before { left: 10px; }
    .portfolio-item .compare-label.after { right: 10px; }

    .portfolio-meta {
      position: absolute;
      bottom: 0;
      left: 0;
      right: 0;
      padding: 16px;
      background: linear-gradient(transparent, rgba(0,0,0,0.85));
      font-size: 13px;
      color: #ddd;
      pointer-events: none;
      z-index: 3;
    }

    .portfolio-meta strong { color: var(--gold); display: block; }

    /* ---------- Кейсы с видео ---------- */
    .cases-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 24px;
    }

    .case-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
    }

    .case-video {
      position: relative;
      aspect-ratio: 16 / 9;
      background: linear-gradient(135deg, #333, #111);
      display: grid;
      place-items: center;
      cursor: pointer;
    }

    .case-video::after {
      content: '▶';
      width: 64px;
      height: 64px;
      border-radius: 50%;
      background: rgba(212, 175, 55, 0.9);
      color: #0d0d0d;
      display: grid;
      place-items: center;
      font-size: 26px;
      transition: transform 0.2s;
    }

    .case-video:hover::after { transform: scale(1.1); }

    .case-body { padding: 20px; }
    .case-body h4 { color: var(--gold); margin-bottom: 8px; font-size: 17px; }

    .case-body ul {
      list-style: none;
      display: grid;
      gap: 6px;
      font-size: 14px;
      color: var(--muted);
    }

    .case-body ul li::before { content: '▸ '; color: var(--gold); }

    /* ---------- Процесс ---------- */
    .process { background: var(--bg-soft); }

    .process-steps {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
      counter-reset: step;
    }

    .process-step {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 24px;
      position: relative;
      counter-increment: step;
    }

    .process-step::before {
      content: counter(step);
      position: absolute;
      top: -14px;
      left: 20px;
      width: 32px;
      height: 32px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--gold), var(--gold-light));
      color: #0d0d0d;
      display: grid;
      place-items: center;
      font-weight: 900;
      font-size: 15px;
    }

    .process-step h4 { margin: 8px 0 8px; font-size: 17px; }
    .process-step p { color: var(--muted); font-size: 14px; }

    /* ---------- Сравнение ---------- */
    .compare-table {
      width: 100%;
      border-collapse: collapse;
      background: var(--card);
      border-radius: 14px;
      overflow: hidden;
      border: 1px solid var(--border);
    }

    .compare-table th,
    .compare-table td {
      padding: 16px 20px;
      text-align: left;
      font-size: 15px;
      border-bottom: 1px solid color-mix(in srgb, var(--border) 60%, transparent);
    }

    .compare-table th {
      background: color-mix(in srgb, var(--card) 80%, var(--bg-soft));
      color: var(--gold);
      font-weight: 700;
    }

    .compare-table th:first-child { color: var(--muted); }
    .compare-table tr:last-child td { border-bottom: none; }
    .compare-table .yes { color: #4caf50; font-weight: 700; }
    .compare-table .no { color: var(--muted); }

    /* ---------- Команда ---------- */
    .team-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 24px;
    }

    .team-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 24px;
      text-align: center;
    }

    .team-avatar {
      width: 90px;
      height: 90px;
      border-radius: 50%;
      margin: 0 auto 16px;
      background: linear-gradient(135deg, #333, #1a1a1a);
      display: grid;
      place-items: center;
      font-size: 32px;
      color: var(--gold);
      border: 2px solid var(--gold);
    }

    .team-card h4 { margin-bottom: 6px; }
    .team-card .role { color: var(--gold); font-size: 14px; margin-bottom: 10px; }
    .team-card .exp { color: var(--muted); font-size: 13px; }

    /* ---------- Бренды / партнёры ---------- */
    .brands { background: var(--bg-soft); }

    .brands-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
      gap: 20px;
      align-items: center;
    }

    .brand-item {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 24px;
      text-align: center;
      color: var(--muted);
      font-weight: 700;
      letter-spacing: 1px;
      font-size: 15px;
      transition: all 0.2s;
    }

    .brand-item:hover { border-color: var(--gold); color: var(--gold); }

    /* ---------- Гарантия ---------- */
    .guarantee-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 24px;
    }

    .guarantee-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 28px;
      text-align: center;
    }

    .guarantee-card .num {
      font-size: 36px;
      font-weight: 900;
      color: var(--gold);
      margin-bottom: 8px;
    }

    .guarantee-card p { color: var(--muted); font-size: 14px; }

    /* ---------- Сертификаты ---------- */
    .certs-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
    }

    .cert-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 20px;
      text-align: center;
    }

    .cert-img {
      aspect-ratio: 4 / 3;
      border-radius: 8px;
      background: linear-gradient(135deg, #2a2a2a, #141414);
      display: grid;
      place-items: center;
      color: var(--gold);
      font-size: 13px;
      margin-bottom: 12px;
      border: 1px solid var(--border);
    }

    .cert-card p { color: var(--muted); font-size: 13px; }

    /* ---------- Отзывы ---------- */
    .reviews { background: var(--bg-soft); }

    .reviews-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 24px;
    }

    .review-card {
      background: var(--card);
      border-radius: 14px;
      padding: 28px;
      border: 1px solid var(--border);
    }

    .review-stars { color: var(--gold); margin-bottom: 14px; letter-spacing: 2px; }
    .review-card p { color: color-mix(in srgb, var(--text) 80%, var(--muted)); font-size: 15px; margin-bottom: 18px; }

    .review-author { display: flex; align-items: center; gap: 12px; }

    .avatar {
      width: 42px;
      height: 42px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--gold), var(--gold-light));
      display: grid;
      place-items: center;
      color: #0d0d0d;
      font-weight: 800;
    }

    .review-author span { font-size: 14px; color: var(--muted); }

    .review-sources {
      display: flex;
      justify-content: center;
      gap: 20px;
      flex-wrap: wrap;
      margin-top: 32px;
      font-size: 14px;
      color: var(--muted);
    }

    .review-sources a {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--card);
      padding: 10px 18px;
      border-radius: 30px;
      border: 1px solid var(--border);
      transition: border-color 0.2s;
    }

    .review-sources a:hover { border-color: var(--gold); }
    .review-sources b { color: var(--gold); }

    /* ---------- Блог ---------- */
    .blog-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 24px;
    }

    .blog-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
      transition: transform 0.25s, border-color 0.25s;
    }

    .blog-card:hover { transform: translateY(-6px); border-color: var(--gold); }

    .blog-img {
      aspect-ratio: 16 / 9;
      background: linear-gradient(135deg, #2a2a2a, #141414);
      display: grid;
      place-items: center;
      color: var(--muted);
      font-size: 13px;
    }

    .blog-body { padding: 20px; }
    .blog-body h4 { margin-bottom: 8px; font-size: 17px; }
    .blog-body p { color: var(--muted); font-size: 14px; margin-bottom: 12px; }
    .blog-body a { color: var(--gold); font-size: 14px; font-weight: 700; }

    /* ---------- FAQ ---------- */
    .faq-list {
      max-width: 800px;
      margin: 0 auto;
      display: grid;
      gap: 12px;
    }

    .faq-item {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
    }

    .faq-question {
      width: 100%;
      text-align: left;
      background: none;
      border: none;
      color: var(--text);
      padding: 20px 24px;
      font-size: 16px;
      font-weight: 600;
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-family: inherit;
    }

    .faq-question::after {
      content: '+';
      color: var(--gold);
      font-size: 22px;
      transition: transform 0.35s ease;
    }

    .faq-item.open .faq-question::after { transform: rotate(45deg); }

    .faq-answer-wrap {
      display: grid;
      grid-template-rows: 0fr;
      transition: grid-template-rows 0.4s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.35s ease;
      opacity: 0;
    }

    .faq-item.open .faq-answer-wrap { grid-template-rows: 1fr; opacity: 1; }
    .faq-answer-inner { overflow: hidden; }
    .faq-answer { padding: 0 24px 20px; color: var(--muted); font-size: 15px; }

    /* ---------- Возврат ---------- */
    .refund-box {
      max-width: 800px;
      margin: 0 auto;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 36px;
      text-align: center;
    }

    .refund-box .big {
      font-size: 28px;
      font-weight: 900;
      color: var(--gold);
      margin-bottom: 12px;
    }

    .refund-box p { color: var(--muted); font-size: 15px; }

    /* ---------- Подарочные сертификаты ---------- */
    .gift-box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 36px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 32px;
      align-items: center;
    }

    .gift-box h3 { font-size: 24px; margin-bottom: 12px; }
    .gift-box p { color: var(--muted); font-size: 15px; margin-bottom: 16px; }

    .gift-form { display: grid; gap: 12px; }

    .gift-form input,
    .gift-form select {
      background: var(--bg-soft);
      border: 1px solid color-mix(in srgb, var(--border) 80%, transparent);
      border-radius: 8px;
      padding: 12px 14px;
      color: var(--text);
      font-size: 15px;
      outline: none;
      font-family: inherit;
    }

    .gift-form input:focus,
    .gift-form select:focus { border-color: var(--gold); }

    /* ---------- Контакты + форма ---------- */
    .contact-wrap {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 40px;
      align-items: start;
    }

    .contact-info h3 { font-size: 22px; margin-bottom: 18px; }

    .contact-list {
      list-style: none;
      display: grid;
      gap: 16px;
      margin-bottom: 28px;
    }

    .contact-list li {
      display: flex;
      gap: 14px;
      align-items: flex-start;
      color: color-mix(in srgb, var(--text) 80%, var(--muted));
    }

    .contact-list .ico { color: var(--gold); font-size: 20px; }
    .contact-list strong { display: block; color: var(--text); }

    .map-wrap {
      border-radius: 14px;
      overflow: hidden;
      border: 1px solid var(--border);
      aspect-ratio: 16 / 10;
      background: var(--bg-soft);
    }

    .map-wrap iframe { width: 100%; height: 100%; border: 0; filter: grayscale(0.3); }

    form {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 28px;
      display: grid;
      gap: 16px;
    }

    .field label {
      display: block;
      font-size: 14px;
      margin-bottom: 6px;
      color: var(--muted);
    }

    .field input,
    .field select,
    .field textarea {
      width: 100%;
      background: var(--bg-soft);
      border: 1px solid color-mix(in srgb, var(--border) 80%, transparent);
      border-radius: 8px;
      padding: 12px 14px;
      color: var(--text);
      font-size: 15px;
      outline: none;
      transition: border-color 0.2s;
      font-family: inherit;
    }

    .field input:focus,
    .field select:focus,
    .field textarea:focus { border-color: var(--gold); }

    .field textarea { resize: vertical; min-height: 80px; }

    .field-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
    }

    /* Слоты времени */
    .slots {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .slot {
      padding: 8px 14px;
      border-radius: 20px;
      border: 1px solid color-mix(in srgb, var(--border) 80%, transparent);
      background: var(--bg-soft);
      color: var(--muted);
      font-size: 13px;
      cursor: pointer;
      transition: all 0.2s;
    }

    .slot.free:hover { border-color: var(--gold); }

    .slot.free.selected {
      background: linear-gradient(135deg, var(--gold), var(--gold-light));
      color: #0d0d0d;
      border-color: var(--gold);
      font-weight: 700;
    }

    .slot.busy {
      opacity: 0.4;
      cursor: not-allowed;
      text-decoration: line-through;
    }

    form .btn { width: 100%; padding: 14px; font-size: 16px; }

    /* ---------- Подвал ---------- */
    footer {
      border-top: 1px solid var(--border);
      padding: 28px 0;
      text-align: center;
      color: var(--muted);
      font-size: 14px;
    }

    footer span { color: var(--gold); }
    footer a { color: var(--gold); text-decoration: underline; }

    /* ---------- WhatsApp ---------- */
    .float-wa {
      position: fixed;
      bottom: 24px;
      right: 24px;
      z-index: 200;
      width: 56px;
      height: 56px;
      border-radius: 50%;
      background: #25D366;
      display: grid;
      place-items: center;
      box-shadow: 0 6px 20px rgba(37, 211, 102, 0.4);
      transition: transform 0.2s;
    }

    .float-wa:hover { transform: scale(1.1); }
    .float-wa svg { width: 30px; height: 30px; fill: #fff; }

    /* ---------- Кнопка «Наверх» ---------- */
    .to-top {
      position: fixed;
      bottom: 90px;
      right: 24px;
      z-index: 200;
      width: 44px;
      height: 44px;
      border-radius: 50%;
      background: var(--card);
      border: 1px solid var(--gold);
      color: var(--gold);
      font-size: 20px;
      cursor: pointer;
      display: grid;
      place-items: center;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.3s, transform 0.2s;
    }

    .to-top.show { opacity: 1; pointer-events: auto; }
    .to-top:hover { transform: translateY(-4px); }

    /* ---------- AI-чат ---------- */
    .chat-widget {
      position: fixed;
      bottom: 24px;
      left: 24px;
      z-index: 200;
    }

    .chat-toggle {
      width: 56px;
      height: 56px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--gold), var(--gold-light));
      display: grid;
      place-items: center;
      font-size: 26px;
      cursor: pointer;
      box-shadow: 0 6px 20px rgba(212, 175, 55, 0.4);
      border: none;
      transition: transform 0.2s;
    }

    .chat-toggle:hover { transform: scale(1.1); }

    .chat-window {
      position: absolute;
      bottom: 70px;
      left: 0;
      width: 340px;
      max-width: calc(100vw - 40px);
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
      display: none;
      box-shadow: 0 10px 40px var(--shadow);
      transform-origin: bottom left;
      animation: chatIn 0.25s ease;
    }

    @keyframes chatIn {
      from { opacity: 0; transform: scale(0.92) translateY(10px); }
      to { opacity: 1; transform: scale(1) translateY(0); }
    }

    .chat-window.open { display: block; }

    .chat-header {
      background: linear-gradient(135deg, var(--gold), var(--gold-light));
      color: #0d0d0d;
      padding: 12px 16px;
      font-weight: 700;
      font-size: 14px;
    }

    .chat-body {
      padding: 16px;
      font-size: 14px;
      color: color-mix(in srgb, var(--text) 80%, var(--muted));
      max-height: 280px;
      overflow-y: auto;
      display: grid;
      gap: 10px;
    }

    .chat-msg {
      background: var(--bg-soft);
      padding: 10px 14px;
      border-radius: 10px;
      border: 1px solid color-mix(in srgb, var(--border) 80%, transparent);
      line-height: 1.4;
    }

    .chat-msg.bot { border-left: 3px solid var(--gold); }
    .chat-msg.user { background: rgba(212,175,55,0.12); border-color: rgba(212,175,55,0.3); }

    .chat-msg .book-btn {
      display: inline-block;
      margin-top: 8px;
      background: linear-gradient(135deg, var(--gold), var(--gold-light));
      color: #0d0d0d;
      font-weight: 700;
      padding: 6px 12px;
      border-radius: 6px;
      font-size: 12px;
      cursor: pointer;
      border: none;
    }

    .chat-quick {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      padding: 0 16px 12px;
    }

    .chat-quick button {
      background: var(--bg-soft);
      border: 1px solid color-mix(in srgb, var(--border) 80%, transparent);
      color: var(--gold);
      padding: 6px 12px;
      border-radius: 20px;
      font-size: 12px;
      cursor: pointer;
      transition: all 0.2s;
      font-family: inherit;
    }

    .chat-quick button:hover { border-color: var(--gold); background: rgba(212,175,55,0.1); }

    .chat-input { display: flex; border-top: 1px solid var(--border); }

    .chat-input input {
      flex: 1;
      background: var(--bg-soft);
      border: none;
      padding: 12px 14px;
      color: var(--text);
      font-size: 14px;
      outline: none;
      font-family: inherit;
    }

    .chat-input button {
      background: var(--gold);
      border: none;
      color: #0d0d0d;
      font-weight: 700;
      padding: 0 16px;
      cursor: pointer;
    }

    /* ---------- Липкая мобильная панель ---------- */
    .mobile-bar {
      display: none;
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      z-index: 250;
      background: var(--card);
      border-top: 1px solid var(--border);
      padding: 8px 12px;
      gap: 8px;
    }

    .mobile-bar a {
      flex: 1;
      text-align: center;
      padding: 10px 4px;
      border-radius: 8px;
      font-size: 13px;
      font-weight: 700;
    }

    .mobile-bar .call { background: var(--bg-soft); color: var(--text); border: 1px solid var(--border); }
    .mobile-bar .wa { background: #25D366; color: #fff; }
    .mobile-bar .book { background: linear-gradient(135deg, var(--gold), var(--gold-light)); color: #0d0d0d; }

    /* ---------- Cookie-баннер ---------- */
    .cookie-banner {
      position: fixed;
      bottom: 80px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 260;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 16px 20px;
      display: flex;
      align-items: center;
      gap: 16px;
      max-width: 92vw;
      box-shadow: 0 10px 40px var(--shadow);
      font-size: 14px;
      color: var(--muted);
    }

    .cookie-banner.hidden { display: none; }
    .cookie-banner button { white-space: nowrap; padding: 8px 16px; font-size: 13px; }

    /* ---------- Лид-магнит (модалка) ---------- */
    .lead-modal {
      position: fixed;
      inset: 0;
      z-index: 300;
      background: rgba(0,0,0,0.7);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .lead-modal.show { display: flex; }

    .lead-box {
      background: var(--card);
      border: 1px solid var(--gold);
      border-radius: 16px;
      padding: 36px;
      max-width: 420px;
      width: 100%;
      text-align: center;
      position: relative;
      animation: chatIn 0.3s ease;
    }

    .lead-box h3 { font-size: 24px; margin-bottom: 12px; color: var(--gold); }
    .lead-box p { color: var(--muted); font-size: 15px; margin-bottom: 20px; }

    .lead-box input {
      width: 100%;
      background: var(--bg-soft);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 12px 14px;
      color: var(--text);
      font-size: 15px;
      outline: none;
      margin-bottom: 12px;
      font-family: inherit;
    }

    .lead-box input:focus { border-color: var(--gold); }
    .lead-box .btn { width: 100%; }

    .lead-close {
      position: absolute;
      top: 12px;
      right: 16px;
      background: none;
      border: none;
      color: var(--muted);
      font-size: 22px;
      cursor: pointer;
    }

    /* ---------- Модалка политики ---------- */
    .policy-modal {
      position: fixed;
      inset: 0;
      z-index: 300;
      background: rgba(0,0,0,0.7);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .policy-modal.show { display: flex; }

    .policy-box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 36px;
      max-width: 560px;
      width: 100%;
      max-height: 80vh;
      overflow-y: auto;
      position: relative;
    }

    .policy-box h3 { color: var(--gold); margin-bottom: 16px; }
    .policy-box p { color: var(--muted); font-size: 14px; margin-bottom: 12px; }

    /* ---------- Адаптив ---------- */
    @media (max-width: 860px) {
      .contact-wrap { grid-template-columns: 1fr; }
      .calc-box { grid-template-columns: 1fr; }
      .gift-box { grid-template-columns: 1fr; }
      .hero { min-height: 78vh; background-position: center; }
      .hero-content { padding: 60px 0; }
      .search-box { display: none; }
    }

    @media (max-width: 560px) {
      .header-inner { padding: 12px 0; }
      .logo { font-size: 17px; }
      .logo-mark { width: 32px; height: 32px; font-size: 15px; }
      header .btn { padding: 9px 16px; font-size: 13px; }
      section { padding: 56px 0; }
      .hero-actions .btn { width: 100%; text-align: center; }
      .service-card, form { padding: 22px; }
      .field-row { grid-template-columns: 1fr; }
      .compare-table th, .compare-table td { padding: 12px 10px; font-size: 13px; }
      .compare-slider { aspect-ratio: 4 / 3; }
      .mobile-bar { display: flex; }
      .float-wa { bottom: 80px; right: 16px; width: 50px; height: 50px; }
      .to-top { bottom: 140px; right: 16px; }
      .chat-widget { bottom: 80px; left: 16px; }
      .chat-toggle { width: 50px; height: 50px; font-size: 22px; }
      body { padding-bottom: 70px; }
      .cookie-banner { bottom: 140px; flex-direction: column; text-align: center; }
    }
  </style>
</head>
<body>

  <!-- Прогресс-бар чтения -->
  <div class="progress-bar" id="progressBar"></div>

  <!-- Шапка -->
  <header>
    <div class="container header-inner">
      <div class="logo">
        <div class="logo-mark">G</div>
        Gold<span>Detailing</span>
      </div>
      <div class="header-tools">
        <div class="search-box">
          <input type="text" id="siteSearch" placeholder="Поиск по сайту...">
        </div>
        <button class="theme-toggle" id="themeToggle" title="Сменить тему">🌙</button>
        <a href="#contact" class="btn">Записаться</a>
      </div>
    </div>
  </header>

  <!-- Hero -->
  <section class="hero">
    <div class="container">
      <div class="hero-content">
        <h1>Детейлинг <span>премиум-класса</span></h1>
        <p>Возвращаем вашему автомобилю идеальный вид: мойка, химчистка, полировка и керамическое покрытие. Работаем только с проверенной химией и заботой о каждой детали.</p>
        <div class="hero-actions">
          <a href="#services" class="btn">Наши услуги</a>
          <a href="#portfolio" class="btn btn-outline">Смотреть работы</a>
        </div>
      </div>
    </div>
  </section>

  <!-- Цифры -->
  <section class="stats">
    <div class="container">
      <div class="section-title">
        <h2>Нам <span>доверяют</span></h2>
      </div>
      <div class="stats-grid">
        <div class="stat-card reveal"><div class="stat-num" data-target="1200">0</div><p>авто обработано</p></div>
        <div class="stat-card reveal"><div class="stat-num" data-target="8">0</div><p>лет на рынке</p></div>
        <div class="stat-card reveal"><div class="stat-num" data-target="4.9" data-decimal="1">0</div><p>рейтинг на Яндекс.Картах</p></div>
        <div class="stat-card reveal"><div class="stat-num" data-target="98" data-suffix="%">0</div><p>клиентов возвращаются</p></div>
      </div>
    </div>
  </section>

  <!-- Услуги -->
  <section id="services" class="services">
    <div class="container">
      <div class="section-title">
        <h2>Наши <span>услуги</span></h2>
        <p>Полный спектр детейлинг-услуг для вашего автомобиля</p>
      </div>
      <div class="services-grid">
        <div class="service-card reveal"><div class="service-icon">🚿</div><h3>Мойка</h3><p>Бесконтактная мойка кузова, сушка, чернение шин и уборка салона.</p><div class="price">2 500 ₽ <small>/ авто</small></div></div>
        <div class="service-card reveal"><div class="service-icon">🧽</div><h3>Химчистка салона</h3><p>Глубокая чистка ткани и кожи, обработка пластика, устранение запахов.</p><div class="price">8 000 ₽ <small>/ авто</small></div></div>
        <div class="service-card reveal"><div class="service-icon">✨</div><h3>Полировка</h3><p>Абразивная полировка кузова, удаление царапин и восстановление блеска.</p><div class="price">12 000 ₽ <small>/ авто</small></div></div>
        <div class="service-card reveal"><div class="service-icon">🛡️</div><h3>Керамика</h3><p>Керамическое покрытие кузова: гидрофоб, защита от реагентов и УФ.</p><div class="price">25 000 ₽ <small>/ авто</small></div></div>
      </div>
    </div>
  </section>

  <!-- Полный прайс -->
  <section class="full-price">
    <div class="container">
      <div class="section-title">
        <h2>Полный <span>прайс</span></h2>
        <p>Прозрачные цены на все услуги</p>
      </div>
      <table class="price-table reveal">
        <thead><tr><th>Услуга</th><th>Цена</th></tr></thead>
        <tbody>
          <tr><td>Мойка кузова бесконтактная</td><td>2 500 ₽</td></tr>
          <tr><td>Мойка двигателя</td><td>3 000 ₽</td></tr>
          <tr><td>Чернение шин</td><td>500 ₽</td></tr>
          <tr><td>Уборка салона (пылесос + протирка)</td><td>1 500 ₽</td></tr>
          <tr><td>Химчистка салона полная</td><td>8 000 ₽</td></tr>
          <tr><td>Химчистка потолка</td><td>3 500 ₽</td></tr>
          <tr><td>Полировка кузова в 2 этапа</td><td>12 000 ₽</td></tr>
          <tr><td>Полировка фар</td><td>2 500 ₽</td></tr>
          <tr><td>Керамика 9H (2 слоя)</td><td>25 000 ₽</td></tr>
          <tr><td>Антидождь на стёкла</td><td>1 500 ₽</td></tr>
          <tr><td>Предпродажная подготовка</td><td>15 000 ₽</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- Калькулятор -->
  <section class="calculator">
    <div class="container">
      <div class="section-title">
        <h2>Калькулятор <span>стоимости</span></h2>
        <p>Выберите параметры — увидите итоговую сумму</p>
      </div>
      <div class="calc-box reveal">
        <div class="calc-fields">
          <div class="calc-group">
            <label>Класс автомобиля</label>
            <div class="calc-options" id="carClass">
              <span class="calc-option active" data-mult="1">Седан</span>
              <span class="calc-option" data-mult="1.2">Кроссовер</span>
              <span class="calc-option" data-mult="1.4">Внедорожник</span>
            </div>
          </div>
          <div class="calc-group">
            <label>Услуги</label>
            <div class="calc-options" id="calcServices">
              <span class="calc-option" data-price="2500">Мойка</span>
              <span class="calc-option" data-price="8000">Химчистка</span>
              <span class="calc-option" data-price="12000">Полировка</span>
              <span class="calc-option" data-price="25000">Керамика</span>
            </div>
          </div>
        </div>
        <div class="calc-result">
          <div class="label">Примерная стоимость</div>
          <div class="sum" id="calcSum">0 ₽</div>
          <a href="#contact" class="btn">Оставить заявку</a>
        </div>
      </div>
    </div>
  </section>

  <!-- Слайдеры до/после -->
  <section id="compare">
    <div class="container">
      <div class="section-title">
        <h2>До и <span>после</span></h2>
        <p>Потяните ползунок прямо по фото — результат говорит сам за себя</p>
      </div>
      <div class="compare-tabs">
        <button class="compare-tab active" data-compare="wash">Мойка</button>
        <button class="compare-tab" data-compare="interior">Химчистка</button>
        <button class="compare-tab" data-compare="polish">Полировка</button>
        <button class="compare-tab" data-compare="ceramic">Керамика</button>
      </div>

      <div class="compare-panel active" data-compare-panel="wash">
        <div class="compare-slider">
          <div class="img-before" style="background-image:url('https://images.unsplash.com/photo-1605618313023-3b5f1e3f5b5e?auto=format&fit=crop&w=1200&q=80');"></div>
          <div class="img-after" style="background-image:url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1200&q=80');"></div>
          <span class="compare-label before">До</span><span class="compare-label after">После</span>
          <div class="compare-handle"></div>
        </div>
      </div>

      <div class="compare-panel" data-compare-panel="interior">
        <div class="compare-slider">
          <div class="img-before" style="background-image:url('https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?auto=format&fit=crop&w=1200&q=80');"></div>
          <div class="img-after" style="background-image:url('https://images.unsplash.com/photo-1549317661-bd32c8ce0db2?auto=format&fit=crop&w=1200&q=80');"></div>
          <span class="compare-label before">До</span><span class="compare-label after">После</span>
          <div class="compare-handle"></div>
        </div>
      </div>

      <div class="compare-panel" data-compare-panel="polish">
        <div class="compare-slider">
          <div class="img-before" style="background-image:url('https://images.unsplash.com/photo-1552519507-da3b142c6e3d?auto=format&fit=crop&w=1200&q=80');"></div>
          <div class="img-after" style="background-image:url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1200&q=80');"></div>
          <span class="compare-label before">До</span><span class="compare-label after">После</span>
          <div class="compare-handle"></div>
        </div>
      </div>

      <div class="compare-panel" data-compare-panel="ceramic">
        <div class="compare-slider">
          <div class="img-before" style="background-image:url('https://images.unsplash.com/photo-1580273916550-e323be2ae537?auto=format&fit=crop&w=1200&q=80');"></div>
          <div class="img-after" style="background-image:url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1200&q=80');"></div>
          <span class="compare-label before">До</span><span class="compare-label after">После</span>
          <div class="compare-handle"></div>
        </div>
      </div>
    </div>
  </section>

  <!-- Портфолио -->
  <section id="portfolio">
    <div class="container">
      <div class="section-title">
        <h2>Наши <span>работы</span></h2>
        <p>Потяните ползунок на каждом фото — до и после. Фильтруйте по услуге</p>
      </div>
      <div class="portfolio-filters">
        <button class="filter-btn active" data-filter="all">Все</button>
        <button class="filter-btn" data-filter="wash">Мойка</button>
        <button class="filter-btn" data-filter="polish">Полировка</button>
        <button class="filter-btn" data-filter="ceramic">Керамика</button>
        <button class="filter-btn" data-filter="interior">Химчистка</button>
      </div>
      <div class="portfolio-grid" id="portfolioGrid">
        <div class="portfolio-item reveal" data-cat="polish">
          <div class="compare-slider">
            <div class="img-before" style="background-image:url('https://images.unsplash.com/photo-1552519507-da3b142c6e3d?auto=format&fit=crop&w=800&q=80');"></div>
            <div class="img-after" style="background-image:url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=800&q=80');"></div>
            <span class="compare-label before">До</span><span class="compare-label after">После</span>
            <div class="compare-handle"></div>
          </div>
          <div class="portfolio-meta"><strong>BMW X5</strong>Полировка в 2 этапа</div>
        </div>
        <div class="portfolio-item reveal" data-cat="interior">
          <div class="compare-slider">
            <div class="img-before" style="background-image:url('https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?auto=format&fit=crop&w=800&q=80');"></div>
            <div class="img-after" style="background-image:url('https://images.unsplash.com/photo-1549317661-bd32c8ce0db2?auto=format&fit=crop&w=800&q=80');"></div>
            <span class="compare-label before">До</span><span class="compare-label after">После</span>
            <div class="compare-handle"></div>
          </div>
          <div class="portfolio-meta"><strong>Mercedes E-Class</strong>Полная химчистка салона</div>
        </div>
        <div class="portfolio-item reveal" data-cat="ceramic">
          <div class="compare-slider">
            <div class="img-before" style="background-image:url('https://images.unsplash.com/photo-1580273916550-e323be2ae537?auto=format&fit=crop&w=800&q=80');"></div>
            <div class="img-after" style="background-image:url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=800&q=80');"></div>
            <span class="compare-label before">До</span><span class="compare-label after">После</span>
            <div class="compare-handle"></div>
          </div>
          <div class="portfolio-meta"><strong>Audi Q7</strong>Керамика 9H, 2 слоя</div>
        </div>
        <div class="portfolio-item reveal" data-cat="wash">
          <div class="compare-slider">
            <div class="img-before" style="background-image:url('https://images.unsplash.com/photo-1605618313023-3b5f1e3f5b5e?auto=format&fit=crop&w=800&q=80');"></div>
            <div class="img-after" style="background-image:url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=800&q=80');"></div>
            <span class="compare-label before">До</span><span class="compare-label after">После</span>
            <div class="compare-handle"></div>
          </div>
          <div class="portfolio-meta"><strong>Toyota Camry</strong>Бесконтактная мойка</div>
        </div>
      </div>
    </div>
  </section>

  <!-- Кейсы с видео -->
  <section class="cases">
    <div class="container">
      <div class="section-title">
        <h2>Кейсы <span>с видео</span></h2>
        <p>Короткие ролики — результат в движении</p>
      </div>
      <div class="cases-grid">
        <div class="case-card reveal">
          <div class="case-video" title="Видео-заглушка: BMW X5 керамика"></div>
          <div class="case-body">
            <h4>BMW X5 — Керамика</h4>
            <ul><li>Покрытие 9H, 2 слоя</li><li>Срок: 2 дня</li><li>Гидрофоб: 110°</li><li>Гарантия: 3 года</li></ul>
          </div>
        </div>
        <div class="case-card reveal">
          <div class="case-video" title="Видео-заглушка: Mercedes E-Class химчистка"></div>
          <div class="case-body">
            <h4>Mercedes E-Class — Химчистка</h4>
            <ul><li>Ткань + кожа</li><li>Срок: 1 день</li><li>Устранение запахов</li><li>Гарантия: 6 месяцев</li></ul>
          </div>
        </div>
        <div class="case-card reveal">
          <div class="case-video" title="Видео-заглушка: Audi Q7 полировка"></div>
          <div class="case-body">
            <h4>Audi Q7 — Полировка</h4>
            <ul><li>Абразивная, 3 этапа</li><li>Срок: 1,5 дня</li><li>Удаление царапин</li><li>Гарантия: 12 месяцев</li></ul>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Процесс -->
  <section class="process">
    <div class="container">
      <div class="section-title"><h2>Как мы <span>работаем</span></h2><p>Прозрачный процесс от заявки до приёмки</p></div>
      <div class="process-steps">
        <div class="process-step reveal"><h4>Заявка</h4><p>Оставляете заявку на сайте или звоните.</p></div>
        <div class="process-step reveal"><h4>Осмотр</h4><p>Оцениваем состояние авто и согласуем объём работ.</p></div>
        <div class="process-step reveal"><h4>Работа</h4><p>Выполняем услуги по регламенту и срокам.</p></div>
        <div class="process-step reveal"><h4>Приёмка</h4><p>Показываем результат и выдаём гарантию.</p></div>
      </div>
    </div>
  </section>

  <!-- Сравнение -->
  <section class="comparison">
    <div class="container">
      <div class="section-title"><h2>Обычная мойка <span>vs Детейлинг</span></h2><p>За что вы платите</p></div>
      <table class="compare-table reveal">
        <thead><tr><th>Критерий</th><th>Обычная мойка</th><th>Gold Detailing</th></tr></thead>
        <tbody>
          <tr><td>Химия</td><td class="no">Дешёвая, агрессивная</td><td class="yes">Профессиональная (Gyeon, Koch)</td></tr>
          <tr><td>Сушка</td><td class="no">Наспех, разводы</td><td class="yes">Микрофибра, без разводов</td></tr>
          <tr><td>Салон</td><td class="no">Пылесос поверхностно</td><td class="yes">Глубокая химчистка</td></tr>
          <tr><td>Защита кузова</td><td class="no">Нет</td><td class="yes">Керамика / воск</td></tr>
          <tr><td>Гарантия</td><td class="no">Нет</td><td class="yes">До 3 лет</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- Команда -->
  <section class="team">
    <div class="container">
      <div class="section-title"><h2>Наша <span>команда</span></h2><p>Люди, которым вы доверяете авто</p></div>
      <div class="team-grid">
        <div class="team-card reveal"><div class="team-avatar">👨‍🔧</div><h4>Алексей Иванов</h4><div class="role">Старший мастер</div><div class="exp">Стаж: 8 лет · Керамика, полировка</div></div>
        <div class="team-card reveal"><div class="team-avatar">👨‍🔧</div><h4>Дмитрий Петров</h4><div class="role">Мастер химчистки</div><div class="exp">Стаж: 5 лет · Кожа, ткань</div></div>
        <div class="team-card reveal"><div class="team-avatar">👩‍🔧</div><h4>Мария Смирнова</h4><div class="role">Мастер приёмки</div><div class="exp">Стаж: 4 года · Контроль качества</div></div>
      </div>
    </div>
  </section>

  <!-- Бренды -->
  <section class="brands">
    <div class="container">
      <div class="section-title"><h2>Работаем с <span>лучшими брендами</span></h2><p>Только проверенная химия и оборудование</p></div>
      <div class="brands-grid">
        <div class="brand-item reveal">GYEON</div>
        <div class="brand-item reveal">KOCH CHEMIE</div>
        <div class="brand-item reveal">SONAX</div>
        <div class="brand-item reveal">RUPES</div>
        <div class="brand-item reveal">KARCHER</div>
        <div class="brand-item reveal">MEGUIAR'S</div>
      </div>
    </div>
  </section>

  <!-- Партнёры -->
  <section class="partners">
    <div class="container">
      <div class="section-title"><h2>Наши <span>партнёры</span></h2><p>Работаем с ведущими автосалонами</p></div>
      <div class="brands-grid">
        <div class="brand-item reveal">АВТОСАЛОН 1</div>
        <div class="brand-item reveal">АВТОСАЛОН 2</div>
        <div class="brand-item reveal">АВТОСАЛОН 3</div>
        <div class="brand-item reveal">АВТОСАЛОН 4</div>
      </div>
    </div>
  </section>

  <!-- Гарантия -->
  <section class="guarantee">
    <div class="container">
      <div class="section-title"><h2>Наши <span>гарантии</span></h2><p>Отвечаем за результат</p></div>
      <div class="guarantee-grid">
        <div class="guarantee-card reveal"><div class="num">3 года</div><p>Гарантия на керамическое покрытие</p></div>
        <div class="guarantee-card reveal"><div class="num">12 мес.</div><p>Гарантия на полировку кузова</p></div>
        <div class="guarantee-card reveal"><div class="num">6 мес.</div><p>Гарантия на химчистку салона</p></div>
        <div class="guarantee-card reveal"><div class="num">100%</div><p>Бесплатная переделка при замечаниях</p></div>
      </div>
    </div>
  </section>

  <!-- Сертификаты -->
  <section class="certs">
    <div class="container">
      <div class="section-title"><h2>Наши <span>документы</span></h2><p>Сертификаты на химию и обучение мастеров</p></div>
      <div class="certs-grid">
        <div class="cert-card reveal"><div class="cert-img">ФОТО СЕРТИФИКАТА</div><p>Gyeon Certified Detailer</p></div>
        <div class="cert-card reveal"><div class="cert-img">ФОТО СЕРТИФИКАТА</div><p>Koch Chemie Professional</p></div>
        <div class="cert-card reveal"><div class="cert-img">ФОТО СЕРТИФИКАТА</div><p>Rupes Polishing Academy</p></div>
        <div class="cert-card reveal"><div class="cert-img">ФОТО СЕРТИФИКАТА</div><p>Обучение мастеров, 2025</p></div>
      </div>
    </div>
  </section>

  <!-- Отзывы -->
  <section class="reviews">
    <div class="container">
      <div class="section-title"><h2>Отзывы <span>клиентов</span></h2><p>Мы ценим доверие каждого владельца</p></div>
      <div class="reviews-grid">
        <div class="review-card reveal">
          <div class="review-stars">★★★★★</div>
          <p>«Делал керамику — результат превзошёл ожидания. Машина блестит как новая, грязь просто скатывается. Рекомендую!»</p>
          <div class="review-author"><div class="avatar">А</div><div><strong>Алексей</strong><span>Керамическое покрытие</span></div></div>
        </div>
        <div class="review-card reveal">
          <div class="review-stars">★★★★★</div>
          <p>«Химчистка салона — идеально. Убрали все пятна и запах, пластик как новый. Приятные цены и вежливый персонал.»</p>
          <div class="review-author"><div class="avatar">М</div><div><strong>Мария</strong><span>Химчистка салона</span></div></div>
        </div>
        <div class="review-card reveal">
          <div class="review-stars">★★★★★</div>
          <p>«Полировка убрала мелкие царапины полностью. Сделали быстро, качественно и с гарантией. Теперь только сюда.»</p>
          <div class="review-author"><div class="avatar">Д</div><div><strong>Дмитрий</strong><span>Полировка кузова</span></div></div>
        </div>
      </div>
      <div class="review-sources">
        <a href="https://yandex.ru/maps" target="_blank">⭐ <b>4.9</b> на Яндекс.Картах</a>
        <a href="https://2gis.ru" target="_blank">⭐ <b>4.8</b> в 2ГИС</a>
        <a href="https://avito.ru" target="_blank">⭐ <b>4.9</b> на Авито</a>
      </div>
    </div>
  </section>

  <!-- Блог -->
  <section class="blog">
    <div class="container">
      <div class="section-title"><h2>Полезные <span>статьи</span></h2><p>Советы по уходу за автомобилем</p></div>
      <div class="blog-grid">
        <div class="blog-card reveal">
          <div class="blog-img">ФОТО СТАТЬИ</div>
          <div class="blog-body"><h4>Как ухаживать за керамикой</h4><p>Правила мойки и ухода, чтобы покрытие служило все 3 года.</p><a href="#">Читать →</a></div>
        </div>
        <div class="blog-card reveal">
          <div class="blog-img">ФОТО СТАТЬИ</div>
          <div class="blog-body"><h4>Полировка vs химчистка</h4><p>Чем отличаются услуги и когда что нужно делать.</p><a href="#">Читать →</a></div>
        </div>
        <div class="blog-card reveal">
          <div class="blog-img">ФОТО СТАТЬИ</div>
          <div class="blog-body"><h4>5 признаков, что пора к детейлеру</h4><p>Когда обычной мойки уже недостаточно.</p><a href="#">Читать →</a></div>
        </div>
      </div>
    </div>
  </section>

  <!-- Гарантия возврата -->
  <section class="refund">
    <div class="container">
      <div class="refund-box reveal">
        <div class="big">Не понравился результат?</div>
        <p>Переделаем бесплатно или вернём деньги. Мы уверены в качестве наших работ и не боимся давать такую гарантию.</p>
      </div>
    </div>
  </section>

  <!-- Подарочные сертификаты -->
  <section class="gift">
    <div class="container">
      <div class="section-title"><h2>Подарочные <span>сертификаты</span></h2><p>Подари детейлинг близкому человеку</p></div>
      <div class="gift-box reveal">
        <div>
          <h3>Сертификат на любую услугу</h3>
          <p>Номинал от 2 500 ₽. Действует 12 месяцев. Красивый электронный сертификат придёт на почту.</p>
        </div>
        <form class="gift-form" onsubmit="event.preventDefault(); alert('Заявка на сертификат отправлена (демо)');">
          <input type="text" placeholder="Имя получателя" required>
          <input type="text" placeholder="Ваш телефон" required>
          <select>
            <option>Мойка — 2 500 ₽</option>
            <option>Химчистка — 8 000 ₽</option>
            <option>Полировка — 12 000 ₽</option>
            <option>Керамика — 25 000 ₽</option>
          </select>
          <button type="submit" class="btn">Заказать сертификат</button>
        </form>
      </div>
    </div>
  </section>

  <!-- FAQ -->
  <section class="faq">
    <div class="container">
      <div class="section-title"><h2>Частые <span>вопросы</span></h2><p>Отвечаем на главное</p></div>
      <div class="faq-list">
        <div class="faq-item">
          <button class="faq-question">Сколько сохнет керамика?</button>
          <div class="faq-answer-wrap"><div class="faq-answer-inner"><div class="faq-answer">Полное отверждение занимает до 7 дней. Мыть авто можно через 3 дня после нанесения.</div></div></div>
        </div>
        <div class="faq-item">
          <button class="faq-question">Можно ли мыть на обычной мойке после покрытия?</button>
          <div class="faq-answer-wrap"><div class="faq-answer-inner"><div class="faq-answer">Да, но рекомендуем бесконтактную мойку и избегать агрессивной химии.</div></div></div>
        </div>
        <div class="faq-item">
          <button class="faq-question">Делаете ли предпродажную подготовку?</button>
          <div class="faq-answer-wrap"><div class="faq-answer-inner"><div class="faq-answer">Да, это одна из самых частых услуг: мойка, химчистка, полировка и защита.</div></div></div>
        </div>
        <div class="faq-item">
          <button class="faq-question">Сколько времени занимает химчистка?</button>
          <div class="faq-answer-wrap"><div class="faq-answer-inner"><div class="faq-answer">От 6 до 12 часов в зависимости от состояния салона и класса авто.</div></div></div>
        </div>
      </div>
    </div>
  </section>

  <!-- Контакты + форма -->
  <section id="contact">
    <div class="container">
      <div class="section-title"><h2>Свяжитесь <span>с нами</span></h2><p>Оставьте заявку — перезвоним в течение 15 минут</p></div>
      <div class="contact-wrap">
        <div class="contact-info">
          <h3>Контакты</h3>
          <ul class="contact-list">
            <li><span class="ico">📍</span><div><strong>Адрес</strong>г. Москва, ул. Автомобильная, 15</div></li>
            <li><span class="ico">📞</span><div><strong>Телефон</strong>+7 (999) 123-45-67</div></li>
            <li><span class="ico">✉️</span><div><strong>Email</strong>info@golddetailing.ru</div></li>
            <li><span class="ico">🕒</span><div><strong>Режим работы</strong>Ежедневно с 9:00 до 21:00</div></li>
          </ul>
          <div class="map-wrap">
            <iframe src="https://yandex.ru/map-widget/v1/?ll=37.6173%2C55.7558&z=12" loading="lazy" title="Карта"></iframe>
          </div>
        </div>
        <form action="#" method="post" id="bookForm">
          <div class="field"><label for="name">Ваше имя</label><input type="text" id="name" name="name" placeholder="Иван" required></div>
          <div class="field"><label for="phone">Телефон</label><input type="tel" id="phone" name="phone" placeholder="+7 (___) ___-__-__" required></div>
          <div class="field"><label for="service">Услуга</label>
            <select id="service" name="service">
              <option>Мойка</option><option>Химчистка салона</option>
              <option>Полировка</option><option>Керамика</option>
            </select>
          </div>
          <div class="field"><label for="date">Дата</label><input type="date" id="date" name="date"></div>
          <div class="field">
            <label>Свободное время</label>
            <div class="slots" id="slots">
              <span class="slot free" data-time="9:00">9:00</span>
              <span class="slot busy" data-time="11:00">11:00</span>
              <span class="slot free" data-time="13:00">13:00</span>
              <span class="slot free" data-time="15:00">15:00</span>
              <span class="slot busy" data-time="17:00">17:00</span>
              <span class="slot free" data-time="19:00">19:00</span>
            </div>
          </div>
          <div class="field"><label for="message">Комментарий</label><textarea id="message" name="message" placeholder="Марка авто, пожелания..."></textarea></div>
          <button type="submit" class="btn">Отправить заявку</button>
        </form>
      </div>
    </div>
  </section>

  <footer>
    <div class="container">
      © 2025 <span>GoldDetailing</span> — детейлинг-студия премиум-класса ·
      <a href="#" id="policyLink">Политика конфиденциальности</a>
    </div>
  </footer>

  <!-- WhatsApp -->
  <a href="https://wa.me/79991234567" class="float-wa" target="_blank" aria-label="WhatsApp">
    <svg viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
  </a>

  <!-- Кнопка «Наверх» -->
  <button class="to-top" id="toTop" aria-label="Наверх">↑</button>

  <!-- AI-чат -->
  <div class="chat-widget">
    <div class="chat-window" id="chatWindow">
      <div class="chat-header">Gold Assistant</div>
      <div class="chat-body" id="chatBody">
        <div class="chat-msg bot">Здравствуйте! Я помогу с ценами, гарантией, записью и услугами. Напишите марку и модель авто, например «Kia Rio», и услугу — посчитаю стоимость.</div>
      </div>
      <div class="chat-quick" id="chatQuick">
        <button data-q="Kia Rio мойка">Kia Rio мойка</button>
        <button data-q="BMW X5 керамика">BMW X5 керамика</button>
        <button data-q="Цены">Цены</button>
        <button data-q="Гарантия">Гарантия</button>
        <button data-q="Адрес">Адрес</button>
      </div>
      <div class="chat-input">
        <input type="text" id="chatInput" placeholder="Например: Audi Q7 полировка">
        <button id="chatSend">➤</button>
      </div>
    </div>
    <button class="chat-toggle" id="chatToggle" aria-label="Чат">💬</button>
  </div>

  <!-- Липкая мобильная панель -->
  <div class="mobile-bar">
    <a href="tel:+79991234567" class="call">📞 Позвонить</a>
    <a href="https://wa.me/79991234567" class="wa" target="_blank">💬 WhatsApp</a>
    <a href="#contact" class="book">Записаться</a>
  </div>

  <!-- Cookie-баннер -->
  <div class="cookie-banner" id="cookieBanner">
    <span>Мы используем cookies для корректной работы сайта.</span>
    <button class="btn" id="cookieAccept">Принять</button>
  </div>

  <!-- Лид-магнит -->
  <div class="lead-modal" id="leadModal">
    <div class="lead-box">
      <button class="lead-close" id="leadClose">×</button>
      <h3>−10% на первую химчистку</h3>
      <p>Оставьте телефон — перезвоним и забронируем скидку.</p>
      <input type="tel" id="leadPhone" placeholder="+7 (___) ___-__-__">
      <button class="btn" id="leadSubmit">Получить скидку</button>
    </div>
  </div>

  <!-- Модалка политики -->
  <div class="policy-modal" id="policyModal">
    <div class="policy-box">
      <button class="lead-close" id="policyClose">×</button>
      <h3>Политика конфиденциальности</h3>
      <p>Настоящая политика описывает, как Gold Detailing обрабатывает персональные данные пользователей сайта.</p>
      <p>Мы собираем имя, телефон и email только для обработки заявок и обратной связи. Данные не передаются третьим лицам.</p>
      <p>Используя сайт, вы соглашаетесь с обработкой данных в соответствии с 152-ФЗ.</p>
    </div>
  </div>

  <script>
    /* ---------- Тема ---------- */
    const themeToggle = document.getElementById('themeToggle');
    const root = document.documentElement;
    const savedTheme = localStorage.getItem('theme') || 'dark';
    root.setAttribute('data-theme', savedTheme);
    themeToggle.textContent = savedTheme === 'dark' ? '🌙' : '☀️';

    themeToggle.addEventListener('click', () => {
      const cur = root.getAttribute('data-theme');
      const next = cur === 'dark' ? 'light' : 'dark';
      root.setAttribute('data-theme', next);
      localStorage.setItem('theme', next);
      themeToggle.textContent = next === 'dark' ? '🌙' : '☀️';
    });

    /* ---------- Прогресс-бар ---------- */
    const progressBar = document.getElementById('progressBar');
    window.addEventListener('scroll', () => {
      const h = document.documentElement;
      const scrolled = (h.scrollTop / (h.scrollHeight - h.clientHeight)) * 100;
      progressBar.style.width = scrolled + '%';
    });

    /* ---------- Кнопка «Наверх» ---------- */
    const toTop = document.getElementById('toTop');
    window.addEventListener('scroll', () => {
      toTop.classList.toggle('show', window.pageYOffset > 600);
    });
    toTop.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));

    /* ---------- Плавная прокрутка ---------- */
    function smoothScrollTo(target) {
      const headerHeight = document.querySelector('header').offsetHeight;
      const top = target.getBoundingClientRect().top + window.pageYOffset - headerHeight - 10;
      window.scrollTo({ top, behavior: 'smooth' });
    }

    document.querySelectorAll('a[href^="#"]').forEach(link => {
      link.addEventListener('click', e => {
        const id = link.getAttribute('href');
        if (id === '#') return;
        const target = document.querySelector(id);
        if (!target) return;
        e.preventDefault();
        smoothScrollTo(target);
      });
    });

    /* ---------- Анимация появления (в обе стороны, неограниченно) ---------- */
    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) entry.target.classList.add('visible');
        else entry.target.classList.remove('visible');
      });
    }, { threshold: 0.12 });

    document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

    /* ---------- Анимированные цифры ---------- */
    const statObserver = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting && !entry.target.dataset.done) {
          const el = entry.target;
          const target = parseFloat(el.dataset.target);
          const decimal = parseInt(el.dataset.decimal || '0');
          const suffix = el.dataset.suffix || '';
          const prefix = el.dataset.prefix || '';
          const duration = 1500;
          const start = performance.now();

          function tick(now) {
            const progress = Math.min((now - start) / duration, 1);
            const value = target * (1 - Math.pow(1 - progress, 3));
            el.textContent = prefix + value.toFixed(decimal) + suffix;
            if (progress < 1) requestAnimationFrame(tick);
          }
          requestAnimationFrame(tick);
          el.dataset.done = '1';
        }
      });
    }, { threshold: 0.5 });

    document.querySelectorAll('.stat-num').forEach(el => statObserver.observe(el));

    /* ---------- Калькулятор ---------- */
    let carMult = 1;
    const selectedServices = new Set();

    document.querySelectorAll('#carClass .calc-option').forEach(opt => {
      opt.addEventListener('click', () => {
        document.querySelectorAll('#carClass .calc-option').forEach(o => o.classList.remove('active'));
        opt.classList.add('active');
        carMult = parseFloat(opt.dataset.mult);
        updateCalc();
      });
    });

    document.querySelectorAll('#calcServices .calc-option').forEach(opt => {
      opt.addEventListener('click', () => {
        opt.classList.toggle('active');
        const price = parseFloat(opt.dataset.price);
        if (opt.classList.contains('active')) selectedServices.add(price);
        else selectedServices.delete(price);
        updateCalc();
      });
    });

    function updateCalc() {
      let sum = 0;
      selectedServices.forEach(p => sum += p);
      sum = Math.round(sum * carMult);
      document.getElementById('calcSum').textContent = sum.toLocaleString('ru-RU') + ' ₽';
    }

    /* ---------- Слайдеры до/после ---------- */
    function initCompareSlider(slider) {
      const imgAfter = slider.querySelector('.img-after');
      const handle = slider.querySelector('.compare-handle');
      let dragging = false;

      function setSlider(x) {
        const rect = slider.getBoundingClientRect();
        let pos = ((x - rect.left) / rect.width) * 100;
        pos = Math.max(0, Math.min(100, pos));
        imgAfter.style.clipPath = `inset(0 0 0 ${pos}%)`;
        handle.style.left = pos + '%';
      }

      slider.addEventListener('mousedown', e => { dragging = true; setSlider(e.clientX); });
      window.addEventListener('mousemove', e => { if (dragging) setSlider(e.clientX); });
      window.addEventListener('mouseup', () => { dragging = false; });

      slider.addEventListener('touchstart', e => { dragging = true; setSlider(e.touches[0].clientX); }, { passive: true });
      slider.addEventListener('touchmove', e => { if (dragging) setSlider(e.touches[0].clientX); }, { passive: true });
      slider.addEventListener('touchend', () => { dragging = false; });
    }

    document.querySelectorAll('.compare-slider').forEach(initCompareSlider);

    /* ---------- Вкладки слайдеров ---------- */
    document.querySelectorAll('.compare-tab').forEach(tab => {
      tab.addEventListener('click', () => {
        document.querySelectorAll('.compare-tab').forEach(t => t.classList.remove('active'));
        tab.classList.add('active');
        const key = tab.dataset.compare;
        document.querySelectorAll('.compare-panel').forEach(p => {
          p.classList.toggle('active', p.dataset.comparePanel === key);
        });
      });
    });

    /* ---------- Фильтр портфолио ---------- */
    document.querySelectorAll('.filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        const filter = btn.dataset.filter;
        document.querySelectorAll('#portfolioGrid .portfolio-item').forEach(item => {
          item.classList.toggle('hidden', !(filter === 'all' || item.dataset.cat === filter));
        });
      });
    });

    /* ---------- FAQ ---------- */
    document.querySelectorAll('.faq-question').forEach(q => {
      q.addEventListener('click', () => q.parentElement.classList.toggle('open'));
    });

    /* ---------- Слоты времени ---------- */
    document.querySelectorAll('#slots .slot.free').forEach(slot => {
      slot.addEventListener('click', () => {
        document.querySelectorAll('#slots .slot').forEach(s => s.classList.remove('selected'));
        slot.classList.add('selected');
      });
    });

    /* ---------- Форма ---------- */
    document.getElementById('bookForm').addEventListener('submit', e => {
      e.preventDefault();
      alert('Заявка отправлена (демо). В рабочей версии — отправка на почту/Telegram.');
    });

    /* ---------- Поиск по сайту ---------- */
    const searchInput = document.getElementById('siteSearch');
    searchInput.addEventListener('input', () => {
      const q = searchInput.value.toLowerCase().trim();
      document.querySelectorAll('section').forEach(sec => {
        const match = sec.textContent.toLowerCase().includes(q);
        sec.style.opacity = q === '' || match ? '1' : '0.3';
      });
    });

    /* ---------- Cookie-баннер ---------- */
    const cookieBanner = document.getElementById('cookieBanner');
    if (localStorage.getItem('cookieAccepted')) cookieBanner.classList.add('hidden');
    document.getElementById('cookieAccept').addEventListener('click', () => {
      localStorage.setItem('cookieAccepted', '1');
      cookieBanner.classList.add('hidden');
    });

    /* ---------- Лид-магнит ---------- */
    const leadModal = document.getElementById('leadModal');
    if (!localStorage.getItem('leadShown')) {
      setTimeout(() => {
        leadModal.classList.add('show');
        localStorage.setItem('leadShown', '1');
      }, 20000);
    }
    document.getElementById('leadClose').addEventListener('click', () => leadModal.classList.remove('show'));
    document.getElementById('leadSubmit').addEventListener('click', () => {
      alert('Скидка забронирована (демо)');
      leadModal.classList.remove('show');
    });
    leadModal.addEventListener('click', e => { if (e.target === leadModal) leadModal.classList.remove('show'); });

    /* ---------- Политика ---------- */
    const policyModal = document.getElementById('policyModal');
    document.getElementById('policyLink').addEventListener('click', e => {
      e.preventDefault();
      policyModal.classList.add('show');
    });
    document.getElementById('policyClose').addEventListener('click', () => policyModal.classList.remove('show'));
    policyModal.addEventListener('click', e => { if (e.target === policyModal) policyModal.classList.remove('show'); });

    /* ---------- Кейсы видео (заглушка) ---------- */
    document.querySelectorAll('.case-video').forEach(v => {
      v.addEventListener('click', () => alert('Здесь будет видео «до/после» (демо)'));
    });

    /* =========================================================
       AI-ЧАТ
       ========================================================= */
    const chatToggle = document.getElementById('chatToggle');
    const chatWindow = document.getElementById('chatWindow');
    const chatBody = document.getElementById('chatBody');
    const chatInput = document.getElementById('chatInput');
    const chatSend = document.getElementById('chatSend');

    chatToggle.addEventListener('click', () => {
      chatWindow.classList.toggle('open');
      if (chatWindow.classList.contains('open')) chatInput.focus();
    });

    function addMsg(text, type = 'bot', withBook = false, bookData = null) {
      const div = document.createElement('div');
      div.className = 'chat-msg ' + type;
      div.textContent = text;
      if (withBook && bookData) {
        const btn = document.createElement('button');
        btn.className = 'book-btn';
        btn.textContent = 'Записаться на эту сумму';
        btn.addEventListener('click', () => {
          document.getElementById('service').value = bookData.service;
          document.getElementById('message').value = bookData.car;
          smoothScrollTo(document.getElementById('contact'));
          chatWindow.classList.remove('open');
        });
        div.appendChild(document.createElement('br'));
        div.appendChild(btn);
      }
      chatBody.appendChild(div);
      chatBody.scrollTop = chatBody.scrollHeight;
    }

    const carModels = [
      { names: ['kia rio', 'рио', 'киа рио'], model: 'Kia Rio', cls: 'седан', mult: 1 },
      { names: ['lada vesta', 'веста', 'лада веста'], model: 'Lada Vesta', cls: 'седан', mult: 1 },
      { names: ['toyota camry', 'камри', 'тойота камри'], model: 'Toyota Camry', cls: 'седан', mult: 1 },
      { names: ['mercedes e', 'e-class', 'мерседес е'], model: 'Mercedes E-Class', cls: 'седан', mult: 1 },
      { names: ['bmw 3', 'бмв 3'], model: 'BMW 3 Series', cls: 'седан', mult: 1 },
      { names: ['audi a4', 'ауди а4'], model: 'Audi A4', cls: 'седан', mult: 1 },
      { names: ['hyundai solaris', 'солярис', 'соларис'], model: 'Hyundai Solaris', cls: 'седан', mult: 1 },
      { names: ['volkswagen passat', 'passat', 'пассат'], model: 'VW Passat', cls: 'седан', mult: 1 },
      { names: ['hyundai creta', 'creta', 'крета'], model: 'Hyundai Creta', cls: 'кроссовер', mult: 1.2 },
      { names: ['nissan x-trail', 'x-trail', 'икстрейл'], model: 'Nissan X-Trail', cls: 'кроссовер', mult: 1.2 },
      { names: ['kia sportage', 'sportage', 'спортейдж'], model: 'Kia Sportage', cls: 'кроссовер', mult: 1.2 },
      { names: ['toyota rav4', 'rav4', 'рав4'], model: 'Toyota RAV4', cls: 'кроссовер', mult: 1.2 },
      { names: ['bmw x5', 'x5', 'бмв х5'], model: 'BMW X5', cls: 'кроссовер', mult: 1.2 },
      { names: ['audi q7', 'q7', 'ауди q7'], model: 'Audi Q7', cls: 'кроссовер', mult: 1.2 },
      { names: ['mazda cx-5', 'cx-5'], model: 'Mazda CX-5', cls: 'кроссовер', mult: 1.2 },
      { names: ['volkswagen tiguan', 'tiguan', 'тигуан'], model: 'VW Tiguan', cls: 'кроссовер', mult: 1.2 },
      { names: ['uaz patriot', 'патриот', 'уаз'], model: 'УАЗ Патриот', cls: 'внедорожник', mult: 1.4 },
      { names: ['toyota land cruiser', 'land cruiser', 'ленд крузер'], model: 'Toyota Land Cruiser', cls: 'внедорожник', mult: 1.4 },
      { names: ['mercedes g', 'гелендваген', 'g-class'], model: 'Mercedes G-Class', cls: 'внедорожник', mult: 1.4 },
      { names: ['range rover', 'ленд ровер', 'rovers'], model: 'Range Rover', cls: 'внедорожник', mult: 1.4 },
      { names: ['lexus lx', 'lx'], model: 'Lexus LX', cls: 'внедорожник', mult: 1.4 },
      { names: ['nissan patrol', 'патрол'], model: 'Nissan Patrol', cls: 'внедорожник', mult: 1.4 }
    ];

    const servicePrices = [
      { keys: ['мойк', 'мойка', 'помыть', 'wash'], name: 'Мойка', price: 2500 },
      { keys: ['химчистк', 'химчистка', 'хим', 'салон'], name: 'Химчистка салона', price: 8000 },
      { keys: ['полировк', 'полировка', 'полир', 'царапин'], name: 'Полировка', price: 12000 },
      { keys: ['керамик', 'керамика', 'керам'], name: 'Керамика', price: 25000 }
    ];

    const knowledge = [
      { keys: ['цена', 'цены', 'стоимость', 'сколько', 'прайс'],
        answer: 'Базовые цены: мойка — 2 500 ₽, химчистка — 8 000 ₽, полировка — 12 000 ₽, керамика — 25 000 ₽. Напишите марку и модель авто (например, «Kia Rio мойка») — посчитаю точную стоимость с учётом класса.' },
      { keys: ['гарант', 'гарантия'],
        answer: 'Гарантия: керамика — 3 года, полировка — 12 месяцев, химчистка — 6 месяцев. При замечаниях переделываем бесплатно.' },
      { keys: ['запис', 'брон', 'окно', 'свободн', 'когда можно'],
        answer: 'Записаться можно через форму на сайте внизу или по телефону +7 (999) 123-45-67. Свободные окна обычно есть в течение 1–2 дней.' },
      { keys: ['адрес', 'где', 'находит', 'как добраться'],
        answer: 'Адрес: г. Москва, ул. Автомобильная, 15. Режим работы: ежедневно с 9:00 до 21:00.' },
      { keys: ['время', 'длит', 'срок'],
        answer: 'Сроки: мойка — 1–1,5 ч, химчистка — 6–12 ч, полировка — 1–1,5 дня, керамика — 2 дня (плюс сушка до 7 дней).' },
      { keys: ['телефон', 'контакт', 'связ', 'позвон'],
        answer: 'Телефон: +7 (999) 123-45-67, email: info@golddetailing.ru. Можно написать в WhatsApp — кнопка справа внизу.' },
      { keys: ['привет', 'здравств', 'добрый'],
        answer: 'Здравствуйте! Напишите марку и модель авто и услугу — посчитаю стоимость.' },
      { keys: ['спасибо', 'благодар'],
        answer: 'Пожалуйста! Будем рады видеть ваш автомобиль у нас.' },
      { keys: ['класс', 'седан', 'кроссовер', 'внедорожник'],
        answer: 'Мы делим авто на 3 класса: седан (множитель 1), кроссовер (1.2), внедорожник (1.4). Напишите модель — определю класс и посчитаю стоимость.' }
    ];

    function detectCar(text) {
      const lower = text.toLowerCase();
      for (const car of carModels) if (car.names.some(n => lower.includes(n))) return car;
      return null;
    }

    function detectService(text) {
      const lower = text.toLowerCase();
      for (const s of servicePrices) if (s.keys.some(k => lower.includes(k))) return s;
      return null;
    }

    function detectClassByWord(text) {
      const lower = text.toLowerCase();
      if (lower.includes('седан')) return { cls: 'седан', mult: 1 };
      if (lower.includes('кроссовер') || lower.includes('паркетник')) return { cls: 'кроссовер', mult: 1.2 };
      if (lower.includes('внедорожник') || lower.includes('джип')) return { cls: 'внедорожник', mult: 1.4 };
      return null;
    }

    function getBotAnswer(text) {
      const lower = text.toLowerCase().trim();
      const car = detectCar(text);
      const service = detectService(text);
      const classByWord = detectClassByWord(text);

      if (car && service) {
        const total = Math.round(service.price * car.mult);
        return {
          text: `${car.model} — это ${car.cls} (множитель ${car.mult}). Услуга «${service.name}»: ${total.toLocaleString('ru-RU')} ₽. Хотите записаться?`,
          book: { service: service.name, car: car.model }
        };
      }

      if (car && !service) {
        const list = servicePrices.map(s => `${s.name} — ${Math.round(s.price * car.mult).toLocaleString('ru-RU')} ₽`).join('; ');
        return { text: `${car.model} — это ${car.cls} (множитель ${car.mult}). Цены для этого класса: ${list}. Напишите услугу — назову точную сумму.` };
      }

      if (service && !car) {
        if (classByWord) {
          const total = Math.round(service.price * classByWord.mult);
          return { text: `Класс «${classByWord.cls}» (множитель ${classByWord.mult}). Услуга «${service.name}»: ${total.toLocaleString('ru-RU')} ₽.` };
        }
        return { text: `Услуга «${service.name}» — базовая цена ${service.price.toLocaleString('ru-RU')} ₽. Напишите марку и модель авто (например, «Kia Rio»), чтобы посчитать точную стоимость.` };
      }

      if (classByWord) {
        const list = servicePrices.map(s => `${s.name} — ${Math.round(s.price * classByWord.mult).toLocaleString('ru-RU')} ₽`).join('; ');
        return { text: `Класс «${classByWord.cls}» (множитель ${classByWord.mult}). Цены: ${list}.` };
      }

      for (const item of knowledge) if (item.keys.some(k => lower.includes(k))) return { text: item.answer };

      return { text: 'Я пока не понял вопрос. Могу посчитать стоимость по модели (например, «Kia Rio мойка»), рассказать про гарантию, сроки, адрес или запись.' };
    }

    function sendChat(text) {
      const msg = (text !== undefined ? text : chatInput.value).trim();
      if (!msg) return;
      addMsg(msg, 'user');
      chatInput.value = '';
      setTimeout(() => {
        const res = getBotAnswer(msg);
        addMsg(res.text, 'bot', !!res.book, res.book);
      }, 350);
    }

    chatSend.addEventListener('click', () => sendChat());
    chatInput.addEventListener('keypress', e => { if (e.key === 'Enter') sendChat(); });
    document.querySelectorAll('#chatQuick button').forEach(btn => {
      btn.addEventListener('click', () => sendChat(btn.dataset.q));
    });

    /* ---------- Аналитика: цели на клики (демо) ---------- */
    document.querySelectorAll('.btn').forEach(btn => {
      btn.addEventListener('click', () => {
        // В рабочей версии: ym(XXXXXXXX, 'reachGoal', 'btn_click');
        console.log('[analytics] click:', btn.textContent.trim());
      });
    });
  </script>

</body>
</html>