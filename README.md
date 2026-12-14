<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#101016">
  <meta name="description" content="معرض أعمال xCOFx — تصاميم ومشاريع إبداعية.">
  <title>xCOFx — معرض الأعمال</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Tajawal:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      color-scheme: dark;
      --bg: #101016;
      --surface: #18181f;
      --surface-raised: #202029;
      --text: #f5f3f8;
      --muted: #9c9aa8;
      --line: rgba(255,255,255,.09);
      --accent: #bd8cff;
      --accent-2: #8e61fa;
      --green: #93e8c1;
      --radius: 22px;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; scroll-padding-top: 90px; }
    body {
      margin: 0;
      background:
        radial-gradient(ellipse at 82% 4%, rgba(128, 77, 212, .16), transparent 34rem),
        radial-gradient(ellipse at 10% 47%, rgba(74, 95, 155, .09), transparent 30rem),
        var(--bg);
      color: var(--text);
      font-family: "Tajawal", sans-serif;
      line-height: 1.7;
      min-height: 100vh;
    }

    button, input, textarea { font: inherit; }
    button, a { -webkit-tap-highlight-color: transparent; }
    a { color: inherit; text-decoration: none; }
    button { color: inherit; }
    .container { width: min(1120px, calc(100% - 40px)); margin-inline: auto; }
    .english { font-family: "DM Sans", sans-serif; letter-spacing: -.04em; }

    .header {
      position: sticky;
      top: 0;
      z-index: 5;
      border-bottom: 1px solid var(--line);
      background: rgba(16, 16, 22, .78);
      backdrop-filter: blur(18px);
    }
    .nav { min-height: 74px; display: flex; align-items: center; justify-content: space-between; gap: 20px; }
    .brand { display: inline-flex; align-items: center; gap: 10px; font-size: 19px; font-weight: 800; }
    .brand-mark {
      display: grid; width: 36px; height: 36px; place-items: center; border-radius: 12px;
      color: #17121e; background: linear-gradient(140deg, #e4caff, #9b6cf0);
      font: 800 17px "DM Sans", sans-serif;
    }
    .nav-links { display: flex; align-items: center; gap: 30px; color: var(--muted); font-size: 14px; }
    .nav-links a { transition: color .2s ease; }
    .nav-links a:hover { color: var(--text); }

    .button {
      display: inline-flex; align-items: center; justify-content: center; gap: 9px;
      min-height: 44px; padding: 10px 18px; border: 1px solid transparent; border-radius: 13px;
      background: linear-gradient(135deg, #d2b2ff, #a177f5); color: #1b1427;
      font-weight: 800; cursor: pointer; transition: transform .2s ease, box-shadow .2s ease, background .2s ease;
    }
    .button:hover { transform: translateY(-2px); box-shadow: 0 9px 26px rgba(155,108,240,.25); }
    .button:active { transform: translateY(0); }
    .button-secondary { border-color: var(--line); background: rgba(255,255,255,.04); color: var(--text); }
    .button-secondary:hover { background: rgba(255,255,255,.08); box-shadow: none; }
    .button-small { min-height: 40px; padding: 8px 14px; font-size: 13px; }
    .button svg, .text-link svg { width: 17px; height: 17px; }

    .hero { position: relative; overflow: hidden; padding: 104px 0 90px; }
    .hero::after {
      content: ""; position: absolute; z-index: -1; top: 38px; left: 7%; width: 220px; height: 220px;
      border: 1px solid rgba(189,140,255,.15); border-radius: 50%; box-shadow: 0 0 0 34px rgba(189,140,255,.025), 0 0 0 70px rgba(189,140,255,.018);
      animation: float 8s ease-in-out infinite;
    }
    .eyebrow { display: inline-flex; align-items: center; gap: 9px; color: var(--green); font-size: 14px; font-weight: 700; }
    .eyebrow::before { content: ""; width: 8px; height: 8px; border-radius: 50%; background: currentColor; box-shadow: 0 0 14px currentColor; }
    h1 { margin: 18px 0 12px; font-size: clamp(48px, 8vw, 88px); line-height: 1.06; letter-spacing: -.065em; }
    h1 .accent { color: var(--accent); }
    .hero-copy { max-width: 550px; margin: 0; color: var(--muted); font-size: clamp(16px, 2vw, 19px); }
    .hero-actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 29px; }
    .hero-note { display: flex; align-items: center; gap: 9px; margin-top: 30px; color: var(--muted); font-size: 13px; }
    .hero-note svg { width: 17px; height: 17px; color: var(--accent); }

    .section { padding: 58px 0 76px; }
    .section-top { display: flex; justify-content: space-between; align-items: end; gap: 20px; margin-bottom: 27px; }
    .section-kicker { color: var(--accent); font-size: 13px; font-weight: 700; }
    h2 { margin: 3px 0 0; font-size: clamp(30px, 4vw, 43px); line-height: 1.25; letter-spacing: -.04em; }
    .section-description { margin: 7px 0 0; color: var(--muted); font-size: 15px; }
    .project-count { color: var(--muted); font-size: 13px; white-space: nowrap; }

    .filters { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 22px; }
    .filter {
      padding: 8px 15px; border: 1px solid var(--line); border-radius: 999px;
      background: transparent; color: var(--muted); font-size: 13px; cursor: pointer; transition: .2s ease;
    }
    .filter:hover, .filter.active { border-color: rgba(189,140,255,.45); background: rgba(189,140,255,.12); color: #e2caff; }
    .grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 20px; }
    .card {
      overflow: hidden; border: 1px solid var(--line); border-radius: var(--radius);
      background: rgba(24,24,31,.85); animation: appear .55s both;
      transition: transform .25s ease, border-color .25s ease, box-shadow .25s ease;
    }
    .card:hover { transform: translateY(-6px); border-color: rgba(189,140,255,.38); box-shadow: 0 20px 55px rgba(0,0,0,.24); }
    .card-image { position: relative; display: block; overflow: hidden; aspect-ratio: 1.55; background: linear-gradient(135deg, #292239, #1d2734); }
    .card-image img { width: 100%; height: 100%; object-fit: cover; display: block; transition: transform .55s cubic-bezier(.2,.7,.2,1); }
    .card:hover .card-image img { transform: scale(1.055); }
    .image-placeholder { display: grid; height: 100%; place-items: center; color: rgba(255,255,255,.5); }
    .image-placeholder svg { width: 39px; height: 39px; }
    .card-body { padding: 19px; }
    .card-meta { display: flex; align-items: center; justify-content: space-between; gap: 10px; margin-bottom: 8px; }
    .tag { padding: 4px 10px; border-radius: 999px; background: rgba(189,140,255,.1); color: #d3b8ff; font-size: 11px; }
    .card h3 { margin: 0; font-size: 20px; line-height: 1.45; }
    .card-description { display: -webkit-box; overflow: hidden; min-height: 48px; margin: 8px 0 15px; color: var(--muted); font-size: 14px; -webkit-box-orient: vertical; -webkit-line-clamp: 2; }
    .card-actions { display: flex; align-items: center; justify-content: space-between; gap: 10px; }
    .text-link { display: inline-flex; align-items: center; gap: 7px; color: #d8c1ff; font-size: 13px; font-weight: 700; transition: gap .2s ease; }
    .text-link:hover { gap: 11px; }
    .delete-button { border: 0; background: transparent; color: #a7a4b0; font-size: 12px; cursor: pointer; }
    .delete-button:hover { color: #ff9aab; }

    .empty-state {
      grid-column: 1 / -1; padding: 58px 20px; border: 1px dashed rgba(255,255,255,.16);
      border-radius: var(--radius); text-align: center; background: rgba(255,255,255,.018);
    }
    .empty-icon { display: grid; width: 54px; height: 54px; margin: 0 auto 13px; place-items: center; border-radius: 17px; background: rgba(189,140,255,.12); color: var(--accent); }
    .empty-icon svg { width: 25px; height: 25px; }
    .empty-state h3 { margin: 0 0 5px; font-size: 20px; }
    .empty-state p { margin: 0 0 17px; color: var(--muted); font-size: 14px; }

    .contact { padding: 30px 0 84px; }
    .contact-box {
      display: flex; align-items: center; justify-content: space-between; gap: 25px; padding: 35px;
      border: 1px solid rgba(189,140,255,.2); border-radius: 26px;
      background: radial-gradient(ellipse at 90% 0%, rgba(152,103,230,.16), transparent 55%), var(--surface);
    }
    .contact-box h2 { font-size: clamp(25px, 4vw, 34px); }
    .contact-box p { margin: 6px 0 0; color: var(--muted); }
    footer { padding: 20px 0 26px; border-top: 1px solid var(--line); color: var(--muted); font-size: 12px; }
    .footer-inner { display: flex; justify-content: space-between; gap: 15px; }
    .social-link { color: #d7bcff; transition: color .2s; }
    .social-link:hover { color: white; }

    dialog {
      width: min(530px, calc(100% - 28px)); max-height: min(88vh, 760px); padding: 0;
      overflow: auto; border: 1px solid rgba(255,255,255,.12); border-radius: 23px;
      background: #191920; color: var(--text); box-shadow: 0 25px 100px rgba(0,0,0,.6);
    }
    dialog::backdrop { background: rgba(5,5,10,.74); backdrop-filter: blur(5px); }
    .modal-head { display: flex; align-items: center; justify-content: space-between; gap: 15px; padding: 21px 23px; border-bottom: 1px solid var(--line); }
    .modal-head h2 { font-size: 22px; }
    .close-button { display: grid; width: 34px; height: 34px; place-items: center; border: 1px solid var(--line); border-radius: 10px; background: transparent; color: var(--muted); cursor: pointer; }
    .close-button:hover { color: var(--text); background: var(--surface-raised); }
    .project-form { display: grid; gap: 15px; padding: 21px 23px 24px; }
    .field { display: grid; gap: 6px; }
    .field label { color: #e6e2eb; font-size: 13px; font-weight: 700; }
    .field input, .field textarea {
      width: 100%; padding: 11px 13px; border: 1px solid rgba(255,255,255,.12); border-radius: 11px;
      outline: none; background: #111116; color: var(--text); font-size: 14px; transition: border-color .2s;
    }
    .field input:focus, .field textarea:focus { border-color: var(--accent); }
    .field textarea { min-height: 85px; resize: vertical; }
    .field input::placeholder, .field textarea::placeholder { color: #72707b; }
    .field-hint { color: var(--muted); font-size: 11px; }
    .image-options { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .image-preview { display: none; width: 100%; max-height: 170px; object-fit: cover; border: 1px solid var(--line); border-radius: 11px; }
    .form-actions { display: flex; justify-content: flex-end; gap: 9px; margin-top: 3px; }
    .toast {
      position: fixed; z-index: 10; inset-inline-start: 20px; bottom: 20px; max-width: calc(100% - 40px);
      padding: 12px 17px; border: 1px solid var(--line); border-radius: 12px; background: #24242d;
      color: var(--text); box-shadow: 0 12px 40px rgba(0,0,0,.3); font-size: 13px;
      opacity: 0; transform: translateY(12px); pointer-events: none; transition: .25s ease;
    }
    .toast.show { opacity: 1; transform: translateY(0); }
    .toast.error { border-color: rgba(255,130,150,.45); }
    .reveal { opacity: 0; transform: translateY(16px); transition: opacity .65s ease, transform .65s ease; }
    .reveal.visible { opacity: 1; transform: translateY(0); }

    @keyframes float { 0%, 100% { transform: translateY(0) rotate(0); } 50% { transform: translateY(-15px) rotate(8deg); } }
    @keyframes appear { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }
    @media (max-width: 800px) {
      .grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .hero { padding: 82px 0 68px; }
    }
    @media (max-width: 570px) {
      .container { width: min(100% - 30px, 1120px); }
      .nav { min-height: 66px; }
      .nav-links { display: none; }
      .nav > .button { min-height: 39px; padding: 8px 12px; font-size: 12px; }
      .hero { padding: 68px 0 57px; }
      .hero::after { left: -85px; width: 160px; height: 160px; }
      .section { padding: 44px 0 58px; }
      .section-top { align-items: start; flex-direction: column; gap: 8px; }
      .grid { grid-template-columns: 1fr; gap: 14px; }
      .card-image { aspect-ratio: 1.75; }
      .contact-box { align-items: flex-start; flex-direction: column; padding: 25px 21px; }
      .footer-inner { align-items: flex-start; flex-direction: column; gap: 4px; }
      .image-options { grid-template-columns: 1fr; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; }
      .reveal { opacity: 1; transform: none; }
    }
  </style>
</head>
<body>
  <header class="header">
    <nav class="nav container" aria-label="التنقل الرئيسي">
      <a class="brand" href="#home" aria-label="xCOFx، الصفحة الرئيسية">
        <span class="brand-mark">x</span><span class="english">xCOFx</span>
      </a>
      <div class="nav-links">
        <a href="#home">الرئيسية</a>
        <a href="#work">أعمالي</a>
        <a href="#contact">تواصل معي</a>
      </div>
      <button class="button button-small" type="button" data-open-modal>
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" aria-hidden="true"><path d="M12 5v14M5 12h14"/></svg>
        أضف عملًا
      </button>
    </nav>
  </header>

  <main>
    <section class="hero container" id="home">
      <span class="eyebrow">أهلًا، أنا xCOFx</span>
      <h1>أصنع أشياء<br><span class="accent">تستحق المشاهدة.</span></h1>
      <p class="hero-copy">مساحتي لعرض أعمالي ومشاريعي الإبداعية. أضف مشروعك الأول وابدأ ببناء معرضك الخاص.</p>
      <div class="hero-actions">
        <a class="button" href="#work">
          اكتشف أعمالي
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M19 12H5m7 7-7-7 7-7"/></svg>
        </a>
        <a class="button button-secondary" href="https://guns.lol/xCOFx" target="_blank" rel="noopener noreferrer">حساباتي وروابطي</a>
      </div>
      <div class="hero-note">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true"><path d="M12 3 14.8 9.2 21 12l-6.2 2.8L12 21l-2.8-6.2L3 12l6.2-2.8L12 3Z"/></svg>
        <span>صمّم بطريقتك، واعرض أعمالك بكل سهولة</span>
      </div>
    </section>

    <section class="section container reveal" id="work">
      <div class="section-top">
        <div>
          <span class="section-kicker">معرضي</span>
          <h2>أعمال مختارة</h2>
          <p class="section-description">كل فكرة لها حكاية — وهذه بعض من حكاياتي.</p>
        </div>
        <span class="project-count" id="project-count" aria-live="polite"></span>
      </div>
      <div class="filters" id="filters" aria-label="تصفية الأعمال"></div>
      <div class="grid" id="projects-grid"></div>
    </section>

    <section class="contact container reveal" id="contact">
      <div class="contact-box">
        <div>
          <span class="section-kicker">خلّينا نحكي</span>
          <h2>عندك فكرة حلوة؟</h2>
          <p>يسعدني أسمع منك — تواصل معي على حساباتي.</p>
        </div>
        <a class="button" href="https://guns.lol/xCOFx" target="_blank" rel="noopener noreferrer">
          تواصل معي
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M7 17 17 7M7 7h10v10"/></svg>
        </a>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-inner">
      <span>© <span id="year"></span> <span class="english">xCOFx</span> — بكل حب.</span>
      <a class="social-link" href="https://guns.lol/xCOFx" target="_blank" rel="noopener noreferrer">حساباتي وروابطي ↗</a>
    </div>
  </footer>

  <dialog id="project-dialog" aria-labelledby="dialog-title">
    <div class="modal-head">
      <h2 id="dialog-title">أضف عملًا جديدًا</h2>
      <button class="close-button" type="button" data-close-modal aria-label="إغلاق">✕</button>
    </div>
    <form class="project-form" id="project-form">
      <div class="field">
        <label for="project-title">اسم المشروع *</label>
        <input id="project-title" name="title" maxlength="70" required placeholder="مثال: تصميم هويتي الجديدة">
      </div>
      <div class="field">
        <label for="project-description">وصف قصير</label>
        <textarea id="project-description" name="description" maxlength="220" placeholder="احكِ باختصار عن هذا العمل..."></textarea>
      </div>
      <div class="field">
        <label for="project-category">التصنيف</label>
        <input id="project-category" name="category" maxlength="30" placeholder="مثال: تصميم، برمجة، فن">
      </div>
      <div class="field">
        <label>صورة المشروع</label>
        <div class="image-options">
          <input id="project-image-url" name="imageUrl" type="url" placeholder="الصق رابط الصورة (اختياري)" aria-label="رابط صورة المشروع">
          <input id="project-image-file" name="imageFile" type="file" accept="image/*" aria-label="اختر صورة من جهازك">
        </div>
        <span class="field-hint">اختاري صورة من جهازك أو ضعي رابطًا مباشرًا. الحد الأقصى للملف 1.5 ميغابايت.</span>
        <img class="image-preview" id="image-preview" alt="معاينة صورة المشروع">
      </div>
      <div class="field">
        <label for="project-link">رابط المشروع أو الزر</label>
        <input id="project-link" name="link" type="url" placeholder="https://example.com">
      </div>
      <div class="form-actions">
        <button class="button button-secondary" type="button" data-close-modal>إلغاء</button>
        <button class="button" type="submit">حفظ العمل</button>
      </div>
    </form>
  </dialog>
  <div class="toast" id="toast" role="status" aria-live="polite"></div>

  <script>
    (() => {
      const STORAGE_KEY = "xcofx-portfolio-projects-v1";
      const MAX_IMAGE_BYTES = 1.5 * 1024 * 1024;
      const grid = document.getElementById("projects-grid");
      const filters = document.getElementById("filters");
      const count = document.getElementById("project-count");
      const dialog = document.getElementById("project-dialog");
      const form = document.getElementById("project-form");
      const imageFile = document.getElementById("project-image-file");
      const imageUrl = document.getElementById("project-image-url");
      const imagePreview = document.getElementById("image-preview");
      const toast = document.getElementById("toast");
      let projects = loadProjects();
      let activeFilter = "الكل";
      let toastTimer;

      document.getElementById("year").textContent = new Date().getFullYear();

      function loadProjects() {
        try {
          const value = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
          return Array.isArray(value) ? value.filter((item) =>
            item && typeof item.id === "string" && typeof item.title === "string"
          ) : [];
        } catch (error) {
          console.error("تعذّر تحميل الأعمال المحفوظة:", error);
          showToast("تعذّر قراءة الأعمال المحفوظة من المتصفح.", true);
          return [];
        }
      }

      function saveProjects(nextProjects) {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(nextProjects));
          projects = nextProjects;
          return true;
        } catch (error) {
          console.error("تعذّر حفظ الأعمال:", error);
          showToast("تعذّر الحفظ. قد تكون مساحة المتصفح ممتلئة؛ جرّبي صورة أصغر أو رابط صورة.", true);
          return false;
        }
      }

      function showToast(message, isError) {
        toast.textContent = message;
        toast.classList.toggle("error", Boolean(isError));
        toast.classList.add("show");
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => toast.classList.remove("show"), 3600);
      }

      function safeExternalUrl(value) {
        if (!value) return "";
        try {
          const url = new URL(value);
          return url.protocol === "https:" || url.protocol === "http:" ? url.href : "";
        } catch {
          return "";
        }
      }

      function makeIcon() {
        const wrapper = document.createElement("span");
        wrapper.className = "image-placeholder";
        wrapper.innerHTML = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" aria-hidden="true"><rect x="3" y="3" width="18" height="18" rx="4"/><circle cx="8.5" cy="8.5" r="1.5"/><path d="m21 15-5-5L5 21"/></svg>';
        return wrapper;
      }

      function render() {
        const categories = ["الكل", ...new Set(projects.map((project) => project.category).filter(Boolean))];
        filters.replaceChildren();
        filters.hidden = projects.length === 0;
        categories.forEach((category) => {
          const button = document.createElement("button");
          button.type = "button";
          button.className = `filter${activeFilter === category ? " active" : ""}`;
          button.textContent = category;
          button.addEventListener("click", () => {
            activeFilter = category;
            render();
          });
          filters.append(button);
        });

        const visibleProjects = activeFilter === "الكل"
          ? projects
          : projects.filter((project) => project.category === activeFilter);
        count.textContent = projects.length ? `${projects.length} ${projects.length === 1 ? "عمل" : "أعمال"}` : "";
        grid.replaceChildren();

        if (!visibleProjects.length) {
          const empty = document.createElement("div");
          empty.className = "empty-state";
          const icon = document.createElement("div");
          icon.className = "empty-icon";
          icon.innerHTML = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" aria-hidden="true"><path d="M12 5v14M5 12h14"/></svg>';
          const title = document.createElement("h3");
          title.textContent = projects.length ? "ما فيه أعمال بهذا التصنيف" : "هنا تبدأ الحكاية";
          const description = document.createElement("p");
          description.textContent = projects.length ? "اختاري تصنيفًا ثانيًا لمشاهدة أعمالك." : "أضيفي أول مشروع لك — صورة ووصف ورابط، وكل شيء يصير جاهزًا.";
          empty.append(icon, title, description);
          if (!projects.length) {
            const addButton = document.createElement("button");
            addButton.className = "button button-small";
            addButton.type = "button";
            addButton.textContent = "أضيفي أول عمل";
            addButton.addEventListener("click", openDialog);
            empty.append(addButton);
          }
          grid.append(empty);
          return;
        }

        visibleProjects.forEach((project, index) => {
          const card = document.createElement("article");
          card.className = "card";
          card.style.animationDelay = `${Math.min(index * 70, 350)}ms`;

          const imageBox = document.createElement(project.link ? "a" : "div");
          imageBox.className = "card-image";
          const safeLink = safeExternalUrl(project.link);
          if (safeLink) {
            imageBox.href = safeLink;
            imageBox.target = "_blank";
            imageBox.rel = "noopener noreferrer";
            imageBox.setAttribute("aria-label", `فتح مشروع ${project.title}`);
          }
          const safeImage = safeExternalUrl(project.image);
          if (safeImage) {
            const image = document.createElement("img");
            image.src = safeImage;
            image.alt = project.title;
            image.loading = "lazy";
            image.onerror = () => image.replaceWith(makeIcon());
            imageBox.append(image);
          } else if (typeof project.image === "string" && project.image.startsWith("data:image/")) {
            const image = document.createElement("img");
            image.src = project.image;
            image.alt = project.title;
            image.loading = "lazy";
            image.onerror = () => image.replaceWith(makeIcon());
            imageBox.append(image);
          } else {
            imageBox.append(makeIcon());
          }

          const body = document.createElement("div");
          body.className = "card-body";
          const meta = document.createElement("div");
          meta.className = "card-meta";
          const tag = document.createElement("span");
          tag.className = "tag";
          tag.textContent = project.category || "مشروع";
          meta.append(tag);
          const title = document.createElement("h3");
          title.textContent = project.title;
          const description = document.createElement("p");
          description.className = "card-description";
          description.textContent = project.description || "أحد أعمالي ومشاريعي الإبداعية.";
          const actions = document.createElement("div");
          actions.className = "card-actions";
          if (safeLink) {
            const link = document.createElement("a");
            link.className = "text-link";
            link.href = safeLink;
            link.target = "_blank";
            link.rel = "noopener noreferrer";
            link.textContent = "شاهد المشروع";
            link.insertAdjacentHTML("beforeend", '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M7 17 17 7M7 7h10v10"/></svg>');
            actions.append(link);
          } else {
            const label = document.createElement("span");
            label.className = "project-count";
            label.textContent = "من أعمالي";
            actions.append(label);
          }
          const remove = document.createElement("button");
          remove.className = "delete-button";
          remove.type = "button";
          remove.textContent = "حذف";
          remove.setAttribute("aria-label", `حذف ${project.title}`);
          remove.addEventListener("click", () => {
            if (!window.confirm(`هل تريدين حذف "${project.title}" من أعمالك؟`)) return;
            const nextProjects = projects.filter((item) => item.id !== project.id);
            if (saveProjects(nextProjects)) {
              if (!nextProjects.some((item) => item.category === activeFilter) && activeFilter !== "الكل") activeFilter = "الكل";
              render();
              showToast("تم حذف العمل.");
            }
          });
          actions.append(remove);
          body.append(meta, title, description, actions);
          card.append(imageBox, body);
          grid.append(card);
        });
      }

      function openDialog() {
        form.reset();
        imagePreview.removeAttribute("src");
        imagePreview.style.display = "none";
        dialog.showModal();
        document.getElementById("project-title").focus();
      }

      document.querySelectorAll("[data-open-modal]").forEach((button) => button.addEventListener("click", openDialog));
      document.querySelectorAll("[data-close-modal]").forEach((button) => button.addEventListener("click", () => dialog.close()));
      dialog.addEventListener("click", (event) => {
        if (event.target === dialog) dialog.close();
      });

      imageFile.addEventListener("change", () => {
        const file = imageFile.files && imageFile.files[0];
        if (!file) return;
        if (!file.type.startsWith("image/")) {
          showToast("اختاري ملف صورة صالحًا.", true);
          imageFile.value = "";
          return;
        }
        if (file.size > MAX_IMAGE_BYTES) {
          showToast("حجم الصورة أكبر من 1.5 ميغابايت. اختاري صورة أصغر.", true);
          imageFile.value = "";
          return;
        }
        const reader = new FileReader();
        reader.onload = () => {
          imagePreview.src = reader.result;
          imagePreview.style.display = "block";
        };
        reader.onerror = () => showToast("تعذّرت قراءة الصورة. جرّبي ملفًا آخر.", true);
        reader.readAsDataURL(file);
      });

      imageUrl.addEventListener("input", () => {
        imageFile.value = "";
        const url = safeExternalUrl(imageUrl.value.trim());
        imagePreview.style.display = url ? "block" : "none";
        if (url) imagePreview.src = url;
      });

      form.addEventListener("submit", (event) => {
        event.preventDefault();
        const data = new FormData(form);
        const uploadedImage = imagePreview.src.startsWith("data:image/") ? imagePreview.src : "";
        const project = {
          id: window.crypto && typeof window.crypto.randomUUID === "function"
            ? window.crypto.randomUUID()
            : `${Date.now()}-${Math.random().toString(36).slice(2)}`,
          title: String(data.get("title") || "").trim(),
          description: String(data.get("description") || "").trim(),
          category: String(data.get("category") || "").trim() || "متنوع",
          image: uploadedImage || safeExternalUrl(String(data.get("imageUrl") || "").trim()),
          link: safeExternalUrl(String(data.get("link") || "").trim())
        };
        if (!project.title) {
          showToast("اكتبي اسم المشروع أولًا.", true);
          return;
        }
        if (saveProjects([project, ...projects])) {
          activeFilter = "الكل";
          render();
          dialog.close();
          showToast("تمت إضافة عملك بنجاح.");
        }
      });

      if ("IntersectionObserver" in window) {
        const observer = new IntersectionObserver((entries) => {
          entries.forEach((entry) => {
            if (entry.isIntersecting) {
              entry.target.classList.add("visible");
              observer.unobserve(entry.target);
            }
          });
        }, { threshold: 0.12 });
        document.querySelectorAll(".reveal").forEach((element) => observer.observe(element));
      } else {
        document.querySelectorAll(".reveal").forEach((element) => element.classList.add("visible"));
      }

      render();
    })();
  </script>
</body>
</html>

