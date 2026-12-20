<!DOCTYPE html>
<html lang="ar" dir="rtl" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>أحمد علي الدهمشي | بورتفوليو علوم الحاسوب</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'IBM Plex Sans Arabic', sans-serif;
      background-color: #0b1120;
      color: #e2e8f0;
      background-image: radial-gradient(rgba(148, 163, 184, 0.12) 1px, transparent 1px);
      background-size: 24px 24px;
    }
    .mono { font-family: 'JetBrains Mono', monospace; }
    .card {
      background: rgba(15, 23, 42, 0.85);
      border: 1px solid #1e293b;
      border-radius: 16px;
      transition: border-color .2s ease, transform .2s ease;
    }
    .card:hover {
      border-color: #38bdf8;
      transform: translateY(-2px);
    }
    .chip {
      background: #1e293b;
      color: #cbd5e1;
      border: 1px solid #334155;
      font-size: 0.75rem;
      padding: 0.25rem 0.6rem;
      border-radius: 9999px;
    }
  </style>
</head>
<body class="antialiased selection:bg-sky-500/30 selection:text-sky-200">
  <!-- Navbar -->
  <header class="sticky top-0 z-30 backdrop-blur bg-slate-950/75 border-b border-slate-800/80">
    <div class="max-w-6xl mx-auto px-5 h-16 flex items-center justify-between">
      <a href="#" class="font-bold text-slate-100 tracking-tight">أحمد الدهمشي</a>
      <nav class="hidden md:flex items-center gap-6 text-sm text-slate-300">
        <a href="#about" class="hover:text-sky-400">نبذة</a>
        <a href="#academics" class="hover:text-sky-400">الأسس الأكاديمية</a>
        <a href="#projects" class="hover:text-sky-400">المشاريع</a>
        <a href="#skills" class="hover:text-sky-400">المهارات</a>
        <a href="#exploring" class="hover:text-sky-400">الاهتمامات الحالية</a>
        <a href="#contact" class="hover:text-sky-400">تواصل</a>
      </nav>
      <a href="#contact" class="text-xs sm:text-sm px-3.5 py-2 rounded-lg bg-sky-500/15 text-sky-300 border border-sky-400/30 hover:bg-sky-500/25">
        تواصل معي
      </a>
    </div>
  </header>

  <main class="max-w-6xl mx-auto px-5 py-12 space-y-16">
    <!-- Hero -->
    <section class="card p-7 sm:p-10">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-6">
        <div class="space-y-3 max-w-2xl">
          <div class="inline-flex items-center gap-2 text-xs mono text-emerald-300 bg-emerald-500/10 border border-emerald-500/25 px-3 py-1 rounded-full">
            <span>B.Sc. Computer Science · 2022–2026</span>
          </div>
          <h1 class="text-3xl sm:text-4xl font-bold text-white">أحمد علي الدهمشي</h1>
          <p class="text-slate-300 text-sm sm:text-base">
            كلية الهندسة · جامعة عمران · اليمن — مطور يجمع بين هندسة تطبيقات Android (MVVM)، تطوير الويب (PHP/MySQL)، والأسس المتينة في الخوارزميات وقواعد البيانات.
          </p>
        </div>
        <div class="flex flex-wrap gap-3">
          <a href="#projects" class="px-5 py-2.5 rounded-xl bg-sky-500 text-slate-950 font-semibold text-sm hover:bg-sky-400">استعراض المشاريع</a>
          <a href="#skills" class="px-5 py-2.5 rounded-xl bg-slate-800 text-slate-200 border border-slate-700 text-sm hover:border-slate-500">المهارات التقنية</a>
        </div>
      </div>
    </section>

    <!-- About -->
    <section id="about" class="space-y-5">
      <h2 class="text-2xl font-bold text-white">نبذة عني</h2>
      <div class="card p-6 space-y-5">
        <p class="text-slate-300 leading-relaxed">
          أعمل عبر طبقات النظام المختلفة من الواجهة إلى قاعدة البيانات. في أندرويد أبني تطبيقات بمعمارية MVVM وRoom وRetrofit وFirebase، وفي الويب أطور أنظمة PHP وMySQL مع المصادقة وإدارة الجلسات ولوحات التحكم. أتعلم بالتطبيق العملي؛ فتجربة اكتشاف الحرائق بالصور وCNN رسّخت لدي الفجوة الحقيقية بين الفهم النظري وتشغيل النظام.
        </p>
        <div class="grid sm:grid-cols-3 gap-4 pt-2">
          <div class="p-4 rounded-xl bg-slate-900/80 border border-slate-800">
            <div class="text-sky-400 font-semibold text-sm">Android Architecture</div>
            <div class="text-xs text-slate-400 mt-1">MVVM · Coroutines & Flow · Room · Retrofit</div>
          </div>
          <div class="p-4 rounded-xl bg-slate-900/80 border border-slate-800">
            <div class="text-sky-400 font-semibold text-sm">Web & Databases</div>
            <div class="text-xs text-slate-400 mt-1">PHP · MySQL · Oracle SQL · Prepared Statements</div>
          </div>
          <div class="p-4 rounded-xl bg-slate-900/80 border border-slate-800">
            <div class="text-sky-400 font-semibold text-sm">Applied AI</div>
            <div class="text-xs text-slate-400 mt-1">OpenCV · SSD MobileNet V3 · ML Kit · Weka</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Academic Foundations -->
    <section id="academics" class="space-y-5">
      <h2 class="text-2xl font-bold text-white">الأسس الأكاديمية</h2>
      <div class="grid md:grid-cols-2 gap-5">
        <article class="card p-6 space-y-2">
          <h3 class="text-lg font-semibold text-white">الخوارزميات وهياكل البيانات</h3>
          <p class="text-sm text-slate-300">تحليل التعقيد الزمني والمكاني (Big-O) وتطبيق البحث الخطي والثنائي، Merge Sort، العودية، و0/1 Knapsack بلغة Kotlin.</p>
        </article>
        <article class="card p-6 space-y-2">
          <h3 class="text-lg font-semibold text-white">الذكاء الاصطناعي وتعلم الآلة</h3>
          <p class="text-sm text-slate-300">تنقيب بيانات أمراض القلب في Weka، وكشف الكائنات في الزمن الحقيقي عبر Python وOpenCV وSSD MobileNet V3 (COCO).</p>
        </article>
        <article class="card p-6 space-y-2">
          <div class="flex items-center justify-between gap-2">
            <h3 class="text-lg font-semibold text-white">قواعد البيانات وOracle SQL</h3>
            <span class="text-[11px] px-2.5 py-0.5 rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-500/30">مرجع علمي معتمد</span>
          </div>
          <p class="text-sm text-slate-300">مرجع موثق بالاستعلامات والربط والتجميع ولقطات التنفيذ، اعتمدته الجامعة كمرجع علمي لمقرر قواعد البيانات.</p>
        </article>
        <article class="card p-6 space-y-2">
          <h3 class="text-lg font-semibold text-white">هندسة البرمجيات وإدارة البيانات</h3>
          <p class="text-sm text-slate-300">دراسة Now in Android لفصل الطبقات وتدفق البيانات، إلى جانب أنظمة Access وVBA لأتمتة المكاتب ومحلل معجمي بلغة C++.</p>
        </article>
      </div>
    </section>

    <!-- Projects -->
    <section id="projects" class="space-y-5">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <h2 class="text-2xl font-bold text-white">المشاريع</h2>
        <div class="flex gap-2 text-xs">
          <span class="chip text-sky-300 border-sky-500/40">Android (5)</span>
          <span class="chip">Flutter (1)</span>
          <span class="chip">Web (1)</span>
        </div>
      </div>
      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-5">
        <article class="card p-5 flex flex-col justify-between gap-4">
          <div class="space-y-2">
            <h3 class="font-semibold text-white">ChatterFlow</h3>
            <p class="text-xs text-slate-300 leading-relaxed">تطبيق محادثة فورية بمعمارية MVVM وFirestore وDataStore مع حالات القراءة، الكتابة، ودعم العربية والإنجليزية والوضعين الداكن والفاتح.</p>
          </div>
          <div class="flex flex-wrap gap-1.5">
            <span class="chip">Kotlin</span><span class="chip">MVVM</span><span class="chip">Firestore</span>
          </div>
        </article>

        <article class="card p-5 flex flex-col justify-between gap-4">
          <div class="space-y-2">
            <h3 class="font-semibold text-white">News Explorer</h3>
            <p class="text-xs text-slate-300 leading-relaxed">تطبيق أخبار حسب الدولة مع بحث تفاعلي (debounce/flatMapLatest)، تخزين مؤقت Offline-first عبر Room، وحالات واجهة منظمة.</p>
          </div>
          <div class="flex flex-wrap gap-1.5">
            <span class="chip">Flow</span><span class="chip">Room</span><span class="chip">REST API</span>
          </div>
        </article>

        <article class="card p-5 flex flex-col justify-between gap-4">
          <div class="space-y-2">
            <h3 class="font-semibold text-white">Arabic-English Translator</h3>
            <p class="text-xs text-slate-300 leading-relaxed">مترجم ثنائي الاتجاه يعمل دون إنترنت عبر Google ML Kit مع نطق صوتي وسجل محلي للترجمات.</p>
          </div>
          <div class="flex flex-wrap gap-1.5">
            <span class="chip">ML Kit</span><span class="chip">TTS</span><span class="chip">Room</span>
          </div>
        </article>

        <article class="card p-5 flex flex-col justify-between gap-4">
          <div class="space-y-2">
            <h3 class="font-semibold text-white">Products & Notes Apps</h3>
            <p class="text-xs text-slate-300 leading-relaxed">تطبيق منتجات بمزامنة يدوية ودعم أوفلاين، وتطبيق ملاحظات CRUD كامل مع غلاف Result وإدارة أخطاء نظيفة.</p>
          </div>
          <div class="flex flex-wrap gap-1.5">
            <span class="chip">Retrofit</span><span class="chip">Room</span><span class="chip">MVVM</span>
          </div>
        </article>

        <article class="card p-5 flex flex-col justify-between gap-4">
          <div class="space-y-2">
            <h3 class="font-semibold text-white">Mobile Store UI (Flutter)</h3>
            <p class="text-xs text-slate-300 leading-relaxed">نموذج متجر إلكتروني متجاوب بـ Dart وMaterial Design يشمل المصادقة، الكتالوج، سلة التسوق، وتأكيد الشراء.</p>
          </div>
          <div class="flex flex-wrap gap-1.5">
            <span class="chip">Flutter</span><span class="chip">Dart</span><span class="chip">Responsive UI</span>
          </div>
        </article>

        <article class="card p-5 flex flex-col justify-between gap-4">
          <div class="space-y-2">
            <h3 class="font-semibold text-white">Shopping Website (Web)</h3>
            <p class="text-xs text-slate-300 leading-relaxed">متجر PHP وMySQL منشور مع لوحة تحكم، استعلامات محضّرة، password_hash، وتجديد معرف الجلسة بعد الدخول.</p>
          </div>
          <div class="flex flex-wrap gap-1.5">
            <span class="chip">PHP</span><span class="chip">MySQL</span><span class="chip">Security</span>
          </div>
        </article>
      </div>
    </section>

    <!-- Skills -->
    <section id="skills" class="space-y-5">
      <h2 class="text-2xl font-bold text-white">المهارات التقنية</h2>
      <div class="card p-6 grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <div>
          <h3 class="text-sm font-semibold text-sky-400 mb-2">Mobile</h3>
          <div class="flex flex-wrap gap-1.5">
            <span class="chip">Kotlin</span><span class="chip">Android SDK</span><span class="chip">Hilt</span><span class="chip">Flutter</span>
          </div>
        </div>
        <div>
          <h3 class="text-sm font-semibold text-sky-400 mb-2">Web & Databases</h3>
          <div class="flex flex-wrap gap-1.5">
            <span class="chip">PHP</span><span class="chip">MySQL</span><span class="chip">Oracle SQL</span><span class="chip">SQLite</span>
          </div>
        </div>
        <div>
          <h3 class="text-sm font-semibold text-sky-400 mb-2">AI & Tools</h3>
          <div class="flex flex-wrap gap-1.5">
            <span class="chip">OpenCV</span><span class="chip">Pandas</span><span class="chip">Git</span><span class="chip">Linux</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Exploring -->
    <section id="exploring" class="space-y-5">
      <h2 class="text-2xl font-bold text-white">الاهتمامات الحالية</h2>
      <div class="grid md:grid-cols-3 gap-5">
        <div class="card p-5">
          <h3 class="font-semibold text-white">System Design</h3>
          <p class="text-xs text-slate-400 mt-1.5">معماريات الإنتاج، أنماط التصميم، وتكامل المكونات.</p>
        </div>
        <div class="card p-5">
          <h3 class="font-semibold text-white">Backend Integration</h3>
          <p class="text-xs text-slate-400 mt-1.5">REST APIs، المصادقة، وربط التطبيقات بالخوادم.</p>
        </div>
        <div class="card p-5">
          <h3 class="font-semibold text-white">LLMs & RAG</h3>
          <p class="text-xs text-slate-400 mt-1.5">واجهات الذكاء الاصطناعي، التضمينات، والبحث الدلالي.</p>
        </div>
      </div>
    </section>
  </main>

  <!-- Contact -->
  <footer id="contact" class="border-t border-slate-800/80 py-8">
    <div class="max-w-6xl mx-auto px-5 flex flex-col sm:flex-row items-center justify-between gap-4 text-sm text-slate-400">
      <span>منفتح على فرص التعلّم والتعاون وبناء الأنظمة.</span>
      <div class="flex items-center gap-5 text-slate-300">
        <a href="#" class="hover:text-sky-400">GitHub</a>
        <a href="#" class="hover:text-sky-400">LinkedIn</a>
        <a href="#" class="hover:text-sky-400">Email</a>
      </div>
    </div>
  </footer>
</body>
</html>
