# -fenk
"نحو جيل جديد من الويب الذكي
# -dj@fenk.co
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="ضيبآ ويب – FENK: منصة رقمية حديثة بخدمات ذكية وتجربة عربية متكاملة." />
  <title>ضيبآ ويب – FENK</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">

  <style>
    :root{
      --bg:#0b0f19;
      --bg2:#111827;
      --card:rgba(255,255,255,.06);
      --card-border:rgba(255,255,255,.12);
      --text:#f8fafc;
      --muted:#cbd5e1;
      --accent:#f97316;
      --accent2:#fb923c;
      --shadow: 0 20px 60px rgba(0,0,0,.35);
      --radius:24px;
    }

    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{
      margin:0;
      font-family:"Cairo", system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background:
        radial-gradient(circle at top right, rgba(249,115,22,.22), transparent 30%),
        radial-gradient(circle at bottom left, rgba(59,130,246,.14), transparent 28%),
        linear-gradient(180deg, var(--bg) 0%, #0f172a 100%);
      color:var(--text);
      min-height:100vh;
    }

    a{color:inherit; text-decoration:none}
    img{max-width:100%; display:block}

    .container{
      width:min(1180px, calc(100% - 32px));
      margin-inline:auto;
    }

    header{
      position:sticky;
      top:0;
      z-index:50;
      backdrop-filter: blur(18px);
      background: rgba(11,15,25,.65);
      border-bottom:1px solid rgba(255,255,255,.08);
    }

    .nav{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:16px;
      padding:16px 0;
    }

    .brand{
      display:flex;
      align-items:center;
      gap:12px;
      font-weight:800;
      letter-spacing:.3px;
    }

    .logo{
      width:44px;
      height:44px;
      border-radius:14px;
      display:grid;
      place-items:center;
      background: linear-gradient(135deg, var(--accent), #ffb36b);
      box-shadow: 0 10px 25px rgba(249,115,22,.28);
      color:#fff;
      font-weight:900;
    }

    .brand small{
      display:block;
      color:var(--muted);
      font-weight:600;
      font-size:.8rem;
      margin-top:2px;
    }

    .menu{
      display:flex;
      gap:18px;
      flex-wrap:wrap;
      align-items:center;
      color:var(--muted);
      font-weight:600;
    }

    .menu a:hover{color:#fff}

    .cta{
      padding:12px 18px;
      border-radius:999px;
      background: linear-gradient(135deg, var(--accent), var(--accent2));
      color:#fff;
      font-weight:800;
      box-shadow: 0 12px 30px rgba(249,115,22,.25);
      border:none;
      cursor:pointer;
    }

    .hero{
      padding:72px 0 42px;
    }

    .hero-grid{
      display:grid;
      grid-template-columns: 1.2fr .8fr;
      gap:24px;
      align-items:stretch;
    }

    .hero-main, .panel, .section-card{
      background: var(--card);
      border: 1px solid var(--card-border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
    }

    .hero-main{
      padding:34px;
      position:relative;
      overflow:hidden;
    }

    .badge{
      display:inline-flex;
      align-items:center;
      gap:8px;
      padding:8px 14px;
      border-radius:999px;
      background: rgba(255,255,255,.08);
      color:#fff;
      border:1px solid rgba(255,255,255,.08);
      font-size:.92rem;
      margin-bottom:18px;
    }

    h1{
      margin:0;
      font-size:clamp(2rem, 4vw, 4rem);
      line-height:1.15;
    }

    .lead{
      color:var(--muted);
      font-size:1.05rem;
      line-height:1.9;
      margin:18px 0 28px;
      max-width:62ch;
    }

    .hero-actions{
      display:flex;
      gap:12px;
      flex-wrap:wrap;
      margin-bottom:22px;
    }

    .secondary{
      padding:12px 18px;
      border-radius:999px;
      border:1px solid rgba(255,255,255,.14);
      background:rgba(255,255,255,.04);
      color:#fff;
      font-weight:700;
    }

    .stats{
      display:grid;
      grid-template-columns: repeat(3, 1fr);
      gap:12px;
      margin-top:26px;
    }

    .stat{
      padding:16px;
      border-radius:20px;
      background:rgba(255,255,255,.05);
      border:1px solid rgba(255,255,255,.08);
    }

    .stat strong{
      display:block;
      font-size:1.25rem;
      margin-bottom:4px;
    }

    .stat span{
      color:var(--muted);
      font-size:.92rem;
    }

    .panel{
      padding:24px;
      display:flex;
      flex-direction:column;
      justify-content:space-between;
      gap:18px;
      background:
        linear-gradient(180deg, rgba(249,115,22,.14), rgba(255,255,255,.05)),
        var(--card);
    }

    .panel h2{
      margin:0 0 8px;
      font-size:1.35rem;
    }

    .panel p{
      margin:0;
      color:var(--muted);
      line-height:1.8;
    }

    .contact-box{
      padding:18px;
      border-radius:20px;
      background:rgba(255,255,255,.06);
      border:1px solid rgba(255,255,255,.08);
    }

    .contact-box strong{
      display:block;
      margin-bottom:6px;
    }

    .contact-box a{
      color:#fff;
      font-weight:700;
      word-break:break-all;
    }

    main{padding:18px 0 72px}

    .section{
      margin-top:24px;
    }

    .section-header{
      display:flex;
      align-items:end;
      justify-content:space-between;
      gap:16px;
      margin-bottom:14px;
    }

    .section-header h3{
      margin:0;
      font-size:1.5rem;
    }

    .section-header p{
      margin:0;
      color:var(--muted);
    }

    .grid{
      display:grid;
      grid-template-columns: repeat(3, 1fr);
      gap:16px;
    }

    .section-card{
      padding:22px;
    }

    .section-card h4{
      margin:0 0 8px;
      font-size:1.1rem;
    }

    .section-card p{
      margin:0;
      color:var(--muted);
      line-height:1.8;
    }

    .pill-list{
      display:flex;
      flex-wrap:wrap;
      gap:10px;
      margin-top:14px;
    }

    .pill{
      padding:8px 12px;
      border-radius:999px;
      background:rgba(255,255,255,.06);
      border:1px solid rgba(255,255,255,.08);
      color:#fff;
      font-size:.92rem;
    }

    .contact{
      display:grid;
      grid-template-columns: .9fr 1.1fr;
      gap:16px;
      align-items:stretch;
    }

    form{
      display:grid;
      gap:12px;
    }

    label{
      font-weight:700;
      font-size:.95rem;
    }

    input, textarea{
      width:100%;
      border-radius:16px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(15,23,42,.75);
      color:#fff;
      padding:14px 16px;
      font:inherit;
      outline:none;
    }

    input::placeholder, textarea::placeholder{color:#94a3b8}

    textarea{min-height:140px; resize:vertical}

    .form-actions{
      display:flex;
      gap:12px;
      flex-wrap:wrap;
      align-items:center;
      margin-top:4px;
    }

    footer{
      padding:24px 0 34px;
      color:var(--muted);
      border-top:1px solid rgba(255,255,255,.08);
      background: rgba(0,0,0,.12);
    }

    .footer-inner{
      display:flex;
      justify-content:space-between;
      gap:14px;
      flex-wrap:wrap;
      align-items:center;
    }

    .footer-inner strong{color:#fff}

    @media (max-width: 900px){
      .hero-grid,
      .grid,
      .contact{
        grid-template-columns: 1fr;
      }

      .stats{
        grid-template-columns: 1fr;
      }

      .menu{
        display:none;
      }

      .hero{
        padding-top:34px;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <a class="brand" href="#home" aria-label="العودة إلى الصفحة الرئيسية">
        <div class="logo">F</div>
        <div>
          ضيبآ ويب – FENK
          <small>الإنترنت يأتي إليك</small>
        </div>
      </a>

      <nav class="menu" aria-label="التنقل الرئيسي">
        <a href="#about">عن المشروع</a>
        <a href="#services">الخدمات</a>
        <a href="#contact">تواصل معنا</a>
      </nav>

      <a class="cta" href="mailto:dj@fenk.com">ابدأ الآن</a>
    </div>
  </header>

  <section class="hero" id="home">
    <div class="container hero-grid">
      <div class="hero-main">
        <span class="badge">✨ منصة عربية حديثة · تجربة موحدة · واجهة أنيقة</span>
        <h1>مرحبًا بك في ضيبآ ويب – FENK</h1>
        <p class="lead">
          منصة رقمية حديثة تهدف إلى جمع الخدمات الذكية، البحث، التواصل، والتجربة السريعة
          في واجهة واحدة أنيقة ومناسبة للمستخدم العربي.
        </p>

        <div class="hero-actions">
          <a class="cta" href="#services">استكشف الخدمات</a>
          <a class="secondary" href="mailto:dj@fenk.com">راسلنا عبر البريد</a>
        </div>

        <div class="stats" aria-label="إحصائيات سريعة">
          <div class="stat">
            <strong>واجهة عربية</strong>
            <span>RTL واضحة وسهلة الاستخدام</span>
          </div>
          <div class="stat">
            <strong>تصميم متجاوب</strong>
            <span>يعمل على الهاتف والكمبيوتر</span>
          </div>
          <div class="stat">
            <strong>تواصل مباشر</strong>
            <span>dj@fenk.com</span>
          </div>
        </div>
      </div>

      <aside class="panel" aria-label="معلومات سريعة">
        <div>
          <h2>FENK DJ</h2>
          <p>
            خدمة ذكية رسمية للمشروع، مع حضور بصري عصري وروح تقنية واضحة.
          </p>
        </div>

        <div class="contact-box">
          <strong>البريد الرسمي</strong>
          <a href="mailto:dj@fenk.com">dj@fenk.com</a>
        </div>

        <div class="contact-box">
          <strong>عنوان المشروع</strong>
          <span>ضيبآ ويب – FENK</span>
        </div>
      </aside>
    </div>
  </section>

  <main class="container">
    <section class="section" id="about">
      <div class="section-header">
        <div>
          <h3>عن المشروع</h3>
          <p>تعريف مختصر واحترافي للمنصة.</p>
        </div>
      </div>

      <div class="section-card">
        <p>
          ضيبآ ويب – FENK هي واجهة رقمية تهدف إلى تقديم تجربة حديثة ومبسطة للمستخدم،
          مع تركيز على السرعة، الوضوح، والتواصل المباشر.
        </p>
        <div class="pill-list">
          <span class="pill">تجربة مستخدم</span>
          <span class="pill">تصميم حديث</span>
          <span class="pill">هوية عربية</span>
          <span class="pill">خدمات رقمية</span>
        </div>
      </div>
    </section>

    <section class="section" id="services">
      <div class="section-header">
        <div>
          <h3>الخدمات</h3>
          <p>أقسام يمكن تطويرها لاحقًا بسهولة.</p>
        </div>
      </div>

      <div class="grid">
        <article class="section-card">
          <h4>FENK AI</h4>
          <p>مساحة ذكية للمحادثة، المساعدة، والإنشاء.</p>
        </article>

        <article class="section-card">
          <h4>FENK Search</h4>
          <p>محرك بحث مخصص لتجربة أسرع وأكثر تنظيمًا.</p>
        </article>

        <article class="section-card">
          <h4>FENK Mail</h4>
          <p>بريد رسمي للتواصل والإشعارات والرسائل المهمة.</p>
        </article>
      </div>
    </section>

    <section class="section" id="contact">
      <div class="section-header">
        <div>
          <h3>تواصل معنا</h3>
          <p>نموذج بسيط يمكنك ربطه بأي خدمة لاحقًا.</p>
        </div>
      </div>

      <div class="contact">
        <div class="section-card">
          <h4>معلومات التواصل</h4>
          <p>البريد الرسمي للمشروع:</p>
          <p style="margin-top:10px;">
            <a href="mailto:dj@fenk.com" style="font-weight:800; color:#fff;">dj@fenk.com</a>
          </p>
          <p style="margin-top:18px;">
            يمكنك تغيير هذا العنوان لاحقًا إلى نموذج إرسال فعلي أو ربطه بخدمة استلام رسائل.
          </p>
        </div>

        <div class="section-card">
          <form>
            <div>
              <label for="name">الاسم</label>
              <input id="name" type="text" placeholder="اكتب اسمك" />
            </div>

            <div>
              <label for="email">البريد الإلكتروني</label>
              <input id="email" type="email" placeholder="name@example.com" />
            </div>

            <div>
              <label for="message">الرسالة</label>
              <textarea id="message" placeholder="اكتب رسالتك هنا..."></textarea>
            </div>

            <div class="form-actions">
              <button type="submit" class="cta">إرسال</button>
              <a class="secondary" href="mailto:dj@fenk.com">أو مراسلة مباشرة</a>
            </div>
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-inner">
      <div><strong>ضيبآ ويب – FENK</strong> · dj@fenk.com</div>
      <div>© 2026 جميع الحقوق محفوظة</div>
    </div>
  </footer>
</body>
</html>
