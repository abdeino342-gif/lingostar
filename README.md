```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>لينجو استار</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@600;700;800;900&family=Nunito:wght@700;800;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-app: #eef4fb;
      --surface: #ffffff;
      --primary: #2563eb;
      --primary-dark: #1d4ed8;
      --accent-green: #16a34a;
      --accent-amber: #d97706;
      --text-main: #0f172a;
      --text-muted: #64748b;
    }

    body {
      font-family: 'Cairo', system-ui, -apple-system, sans-serif;
      background-color: var(--bg-app);
      color: var(--text-main);
      margin: 0;
      min-height: 100vh;
      overflow-x: hidden;
      -webkit-tap-highlight-color: transparent;
    }

    .en-font {
      font-family: 'Nunito', system-ui, -apple-system, sans-serif;
    }

    .duo-btn {
      transition: transform 0.09s ease, filter 0.12s ease, box-shadow 0.12s ease;
    }

    .duo-btn:active:not(:disabled) {
      transform: translateY(3px);
      border-bottom-width: 1px !important;
    }

    @keyframes popIn {
      0% { transform: scale(0.95); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }

    .animate-pop {
      animation: popIn 0.22s ease-out forwards;
    }

    @keyframes shakeHorizontal {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-7px); }
      40% { transform: translateX(7px); }
      60% { transform: translateX(-4px); }
      80% { transform: translateX(4px); }
    }

    .animate-shake {
      animation: shakeHorizontal 0.34s ease-in-out;
    }

    @keyframes pulseAudio {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.06); }
    }

    .audio-pulse {
      animation: pulseAudio 0.9s infinite ease-in-out;
    }

    .option-speaking {
      border-color: #2563eb !important;
      background-color: #eff6ff !important;
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.22);
    }
  </style>
</head>
<body class="p-3 sm:p-5 md:p-7">
  <div id="app" class="max-w-4xl mx-auto space-y-4">

    <!-- Top Gamification & Brand Header -->
    <header class="bg-gradient-to-l from-blue-900 via-blue-800 to-blue-600 text-white rounded-3xl p-4 sm:p-5 shadow-lg flex flex-col md:flex-row md:items-center md:justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-white/15 border border-white/25 flex items-center justify-center text-2xl sm:text-3xl shrink-0">
          🦉
        </div>
        <div>
          <h1 class="text-xl sm:text-2xl font-black tracking-tight">لينجو استار</h1>
          <p class="text-xs sm:text-sm text-blue-100 font-semibold">
            تعلّم الإنجليزية بالاستماع والنطق • مستويات ودروس لا نهائية
          </p>
        </div>
      </div>

      <div class="flex items-center justify-between md:justify-end gap-2 sm:gap-2.5 flex-wrap">
        <div class="bg-indigo-400/25 border border-indigo-200/40 text-indigo-50 px-3 py-1.5 rounded-2xl font-black text-xs sm:text-sm flex items-center gap-1.5">
          <span>🏅</span>
          <span id="topLevelLabel">المستوى 1</span>
        </div>

        <div class="bg-orange-400/25 border border-orange-200/40 text-orange-50 px-3 py-1.5 rounded-2xl font-black text-xs sm:text-sm flex items-center gap-1.5">
          <span>🔥</span>
          <span id="streakValue">1 يوم</span>
        </div>

        <div class="bg-amber-400/20 border border-amber-300/40 text-amber-100 px-3 py-1.5 rounded-2xl font-black text-xs sm:text-sm flex items-center gap-1.5">
          <span>⚡</span>
          <span id="xpValue">0 XP</span>
        </div>

        <button type="button" id="heartsBadgeBtn" onclick="handleHeartsBadgeClick()"
          class="bg-rose-500/25 hover:bg-rose-500/35 border border-rose-300/40 text-rose-100 px-3 py-1.5 rounded-2xl font-black text-xs sm:text-sm flex items-center gap-1.5 cursor-pointer transition">
          <span>❤️</span>
          <span id="heartsValue">5</span>
          <span id="refillHeartsTag" class="hidden text-[11px] bg-white/20 px-1.5 py-0.5 rounded-lg">شحن مجاني</span>
        </button>
      </div>
    </header>

    <!-- Audio Control & Speech Check Bar -->
    <section aria-label="التحكم الصوتي" class="bg-white border-2 border-slate-200 rounded-2xl p-3 sm:px-4 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2.5 shadow-xs">
      <div class="flex items-center gap-2 flex-wrap">
        <button type="button" id="testAudioBtn" onclick="runAudioTest()"
          class="duo-btn bg-emerald-600 hover:bg-emerald-700 border-b-4 border-emerald-800 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-xl cursor-pointer flex items-center gap-1.5">
          <span>🔊 اختبار الصوت الآن</span>
        </button>

        <button type="button" id="autoVoiceToggleBtn" onclick="toggleAutoVoice()"
          class="duo-btn bg-slate-100 hover:bg-slate-200 border-b-4 border-slate-300 text-slate-800 font-extrabold text-xs sm:text-sm px-3.5 py-2.5 rounded-xl cursor-pointer">
          🗣️ نطق تلقائي: يعمل
        </button>
      </div>

      <div id="audioStatusIndicator" class="text-xs sm:text-sm font-extrabold text-slate-600 bg-slate-50 border border-slate-200 px-3 py-2 rounded-xl">
        حالة الصوت: جاهز — اضغط «اختبار الصوت الآن» لسماع النطق الإنجليزي
      </div>
    </section>

    <!-- Grade Selection Bar (6th Primary -> 1st Secondary) -->
    <section aria-label="اختيار الصف الدراسي" class="bg-white border-2 border-slate-200 rounded-2xl p-3 sm:p-4 shadow-xs">
      <div class="flex items-center gap-2 flex-wrap">
        <span class="text-xs sm:text-sm font-black text-slate-500 ml-1">الصف الدراسي:</span>
        <button type="button" data-grade="g6" onclick="selectGrade('g6')"
          class="grade-btn duo-btn px-3.5 py-2 rounded-xl border-2 border-b-4 font-extrabold text-xs sm:text-sm cursor-pointer">
          6 ابتدائي
        </button>
        <button type="button" data-grade="prep1" onclick="selectGrade('prep1')"
          class="grade-btn duo-btn px-3.5 py-2 rounded-xl border-2 border-b-4 font-extrabold text-xs sm:text-sm cursor-pointer">
          1 إعدادي
        </button>
        <button type="button" data-grade="prep2" onclick="selectGrade('prep2')"
          class="grade-btn duo-btn px-3.5 py-2 rounded-xl border-2 border-b-4 font-extrabold text-xs sm:text-sm cursor-pointer">
          2 إعدادي
        </button>
        <button type="button" data-grade="prep3" onclick="selectGrade('prep3')"
          class="grade-btn duo-btn px-3.5 py-2 rounded-xl border-2 border-b-4 font-extrabold text-xs sm:text-sm cursor-pointer">
          3 إعدادي
        </button>
        <button type="button" data-grade="sec1" onclick="selectGrade('sec1')"
          class="grade-btn duo-btn px-3.5 py-2 rounded-xl border-2 border-b-4 font-extrabold text-xs sm:text-sm cursor-pointer">
          1 ثانوي
        </button>
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- Levels & Infinite Procedural Lessons Hub -->
    <!-- ===================================================== -->
    <main id="homeScreen" class="bg-white border-2 border-slate-200 rounded-3xl p-4 sm:p-6 shadow-sm space-y-5">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3 border-b border-slate-100 pb-4">
        <div>
          <span id="gradeTag" class="inline-block bg-blue-50 text-blue-700 border border-blue-200 text-xs font-black px-3 py-1 rounded-full mb-1">
            الصف السادس الابتدائي
          </span>
          <h2 id="gradeHeadline" class="text-lg sm:text-xl font-black text-slate-800">
            مستويات متدرجة ودروس لا نهائية بالصوت
          </h2>
          <p class="text-xs sm:text-sm text-slate-500 font-semibold">
            دروس متجددة بلا حدود وصعوبة تتصاعد مع كل مستوى؛ استمع وأجب دون إظهار الإجابة قبل التحقق.
          </p>
        </div>

        <div class="flex items-center gap-2 flex-wrap">
          <button type="button" onclick="stepLevel(-1)"
            class="duo-btn bg-slate-100 hover:bg-slate-200 border-b-4 border-slate-300 text-slate-700 font-black text-xs sm:text-sm px-3 py-2 rounded-xl cursor-pointer">
            − مستوى سابق
          </button>
          <div id="activeLevelPill" class="bg-indigo-50 border-2 border-indigo-200 text-indigo-800 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-black">
            المستوى 1
          </div>
          <button type="button" onclick="stepLevel(1)"
            class="duo-btn bg-indigo-600 hover:bg-indigo-700 border-b-4 border-indigo-800 text-white font-black text-xs sm:text-sm px-3 py-2 rounded-xl cursor-pointer">
            + مستوى أعلى
          </button>
        </div>
      </div>

      <!-- Level Selector Strip -->
      <div id="levelsStrip" class="flex items-center gap-2 overflow-x-auto pb-1"></div>

      <!-- Infinite Lesson Cards Grid -->
      <div id="lessonsGrid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>

      <div class="pt-2 flex items-center justify-between gap-3 flex-wrap border-t border-slate-100">
        <div id="infiniteCounterLabel" class="text-xs sm:text-sm font-extrabold text-slate-500">
          الدروس المنجزة في هذا الصف: 0 • مستويات ودروس لا نهائية
        </div>
        <button type="button" onclick="generateMoreLessonBatch()"
          class="duo-btn bg-blue-600 hover:bg-blue-700 border-b-4 border-blue-800 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-xl cursor-pointer">
          ♾️ توليد دروس جديدة
        </button>
      </div>
    </main>

    <!-- ===================================================== -->
    <!-- Audio-First Lesson Player (Strictly Spoiler-Free) -->
    <!-- ===================================================== -->
    <section id="lessonPlayerScreen" class="hidden bg-white border-2 border-slate-200 rounded-3xl p-4 sm:p-6 shadow-md space-y-5 animate-pop">
      <div class="flex items-center gap-3">
        <button type="button" onclick="exitToHome()"
          class="duo-btn bg-slate-100 hover:bg-slate-200 border-b-4 border-slate-300 text-slate-700 font-black text-xs sm:text-sm px-3 py-2 rounded-xl cursor-pointer shrink-0">
          ✕ خروج
        </button>

        <div class="flex-1 h-3.5 bg-slate-200 rounded-full overflow-hidden">
          <div id="lessonProgressFill" class="h-full bg-emerald-500 transition-all duration-300 rounded-full" style="width: 0%;"></div>
        </div>

        <button type="button" onclick="handleHeartsBadgeClick()"
          class="bg-rose-50 hover:bg-rose-100 border border-rose-200 text-rose-600 px-2.5 py-1 rounded-xl font-black text-xs sm:text-sm shrink-0 cursor-pointer">
          ❤️ <span id="playerHearts">5</span>
        </button>
      </div>

      <div class="flex items-center justify-between gap-2 flex-wrap">
        <span id="currentLessonBadge" class="bg-indigo-50 text-indigo-700 border border-indigo-200 text-xs font-black px-3 py-1 rounded-full"></span>
        <span id="questionCounter" class="text-xs sm:text-sm font-black text-slate-500">سؤال 1 من 4</span>
      </div>

      <div class="space-y-2">
        <span id="questionTypePill" class="inline-block bg-amber-100 text-amber-800 text-xs font-black px-3 py-1 rounded-full"></span>
        <h2 id="questionPromptText" class="text-lg sm:text-2xl font-black text-slate-800 leading-snug"></h2>
      </div>

      <!-- Spoken Prompt Stage: No answers or target words/sentences displayed before submission -->
      <div id="questionAudioStage" class="bg-gradient-to-br from-blue-50 to-slate-50 border-2 border-blue-200 rounded-2xl p-5 text-center space-y-2">
        <div id="audioWaveIcon" class="text-4xl sm:text-5xl select-none">🎧</div>
        <div id="questionStageCaption" class="text-sm sm:text-base font-black text-blue-900"></div>
      </div>

      <!-- Speech Playback Controls -->
      <div class="flex items-center gap-2 flex-wrap">
        <button type="button" id="speakQuestionNormalBtn" onclick="speakCurrentQuestion(1.0)"
          class="duo-btn bg-blue-600 hover:bg-blue-700 border-b-4 border-blue-800 text-white font-black text-xs sm:text-sm px-4 py-2.5 rounded-xl cursor-pointer">
          🔊 اسمع السؤال
        </button>

        <button type="button" id="speakQuestionSlowBtn" onclick="speakCurrentQuestion(0.72)"
          class="duo-btn bg-sky-100 hover:bg-sky-200 border-b-4 border-sky-300 text-sky-900 font-extrabold text-xs sm:text-sm px-3.5 py-2.5 rounded-xl cursor-pointer">
          🐢 نطق بطيء
        </button>

        <button type="button" id="readAllOptionsBtn" onclick="readAllOptionsSequentially()"
          class="duo-btn bg-purple-100 hover:bg-purple-200 border-b-4 border-purple-300 text-purple-900 font-extrabold text-xs sm:text-sm px-3.5 py-2.5 rounded-xl cursor-pointer">
          📢 اسمع كل الخيارات
        </button>
      </div>

      <!-- Multiple Choice & Listening Options -->
      <div id="mcqOptionsContainer" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>

      <!-- Word Bank Sentence Builder -->
      <div id="sentenceBuilderContainer" class="hidden space-y-3">
        <div class="text-xs font-extrabold text-slate-500">الجملة المكوّنة (اضغط على الكلمة لإزالتها):</div>
        <div id="builtSentenceBox" dir="ltr" class="en-font min-h-[60px] bg-slate-50 border-2 border-dashed border-slate-300 rounded-2xl p-3 flex flex-wrap items-center gap-2"></div>

        <div class="text-xs font-extrabold text-slate-500">بنك الكلمات (اضغط على الكلمة لسماع نطقها وإضافتها):</div>
        <div id="wordBankBox" dir="ltr" class="en-font min-h-[60px] bg-blue-50/60 border-2 border-blue-100 rounded-2xl p-3 flex flex-wrap items-center justify-center gap-2"></div>

        <button type="button" onclick="resetSentenceChips()"
          class="duo-btn bg-slate-100 hover:bg-slate-200 border-b-4 border-slate-300 text-slate-700 font-extrabold text-xs sm:text-sm px-3.5 py-2 rounded-xl cursor-pointer">
          ↺ إعادة ترتيب الكلمات
        </button>
      </div>

      <!-- Post-Submission Feedback -->
      <div id="feedbackBanner" class="hidden rounded-2xl p-4 border-2 font-extrabold text-sm sm:text-base"></div>

      <div class="pt-2 flex items-center justify-between gap-3 flex-wrap border-t border-slate-100">
        <button type="button" id="checkAnswerBtn" onclick="verifyCurrentAnswer()"
          class="duo-btn bg-emerald-600 hover:bg-emerald-700 border-b-4 border-emerald-800 text-white font-black text-sm sm:text-base px-6 py-3 rounded-2xl cursor-pointer">
          ✓ تحقق من الإجابة
        </button>

        <button type="button" id="nextQuestionBtn" onclick="advanceToNextQuestion()"
          class="hidden duo-btn bg-blue-600 hover:bg-blue-700 border-b-4 border-blue-800 text-white font-black text-sm sm:text-base px-6 py-3 rounded-2xl cursor-pointer">
          السؤال التالي ←
        </button>
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- Lesson Completion & Progression Screen -->
    <!-- ===================================================== -->
    <section id="celebrationScreen" class="hidden bg-white border-2 border-emerald-200 rounded-3xl p-6 sm:p-8 text-center shadow-md space-y-5 animate-pop">
      <div class="text-5xl sm:text-6xl">🎉🦉🏆</div>
      <h2 id="celebrationTitle" class="text-2xl sm:text-3xl font-black text-emerald-700">أحسنت! أتممت الدرس</h2>
      <p id="celebrationSummaryText" class="text-sm sm:text-base text-slate-600 font-bold max-w-lg mx-auto"></p>

      <div class="grid grid-cols-3 gap-3 max-w-md mx-auto">
        <div class="bg-amber-50 border-2 border-amber-200 rounded-2xl p-3">
          <div class="text-xs font-extrabold text-amber-700">نقاط الدرس</div>
          <div id="earnedXpDisplay" class="text-lg sm:text-xl font-black text-amber-600 mt-0.5">+25 XP</div>
        </div>
        <div class="bg-emerald-50 border-2 border-emerald-200 rounded-2xl p-3">
          <div class="text-xs font-extrabold text-emerald-700">إجمالي XP</div>
          <div id="totalXpDisplay" class="text-lg sm:text-xl font-black text-emerald-600 mt-0.5">25 XP</div>
        </div>
        <div class="bg-indigo-50 border-2 border-indigo-200 rounded-2xl p-3">
          <div class="text-xs font-extrabold text-indigo-700">المستوى</div>
          <div id="celebrationLevelDisplay" class="text-lg sm:text-xl font-black text-indigo-600 mt-0.5">المستوى 1</div>
        </div>
      </div>

      <div class="flex items-center justify-center gap-3 flex-wrap">
        <button type="button" onclick="startNextInfiniteLesson()"
          class="duo-btn bg-blue-600 hover:bg-blue-700 border-b-4 border-blue-800 text-white font-black text-sm sm:text-base px-6 py-3.5 rounded-2xl cursor-pointer">
          ♾️ درس جديد الآن
        </button>

        <button type="button" onclick="returnFromCelebration()"
          class="duo-btn bg-emerald-600 hover:bg-emerald-700 border-b-4 border-emerald-800 text-white font-black text-sm sm:text-base px-6 py-3.5 rounded-2xl cursor-pointer">
          العودة إلى المستويات
        </button>
      </div>
    </section>

  </div>

  <script>
    // =========================================================================
    // 1. Grade Curriculum Banks (6th Primary -> 1st Secondary)
    // =========================================================================
    const GRADE_BANKS = {
      g6: {
        label: "الصف السادس الابتدائي",
        headline: "مستويات متدرجة ودروس لا نهائية — 6 ابتدائي",
        vocab: [
          { en: "Healthy", ar: "صحي", tier: 1 },
          { en: "Delicious", ar: "لذيذ الطعم", tier: 1 },
          { en: "Explore", ar: "يستكشف", tier: 1 },
          { en: "Ancient", ar: "قديم جدًا", tier: 1 },
          { en: "Celebrate", ar: "يحتفل", tier: 1 },
          { en: "Habit", ar: "عادة", tier: 1 },
          { en: "Friendly", ar: "ودود", tier: 2 },
          { en: "Journey", ar: "رحلة", tier: 2 },
          { en: "Museum", ar: "متحف", tier: 2 },
          { en: "Exercise", ar: "تمرين رياضي", tier: 2 },
          { en: "Clever", ar: "ذكي", tier: 3 },
          { en: "Tradition", ar: "تقليد", tier: 3 },
          { en: "Festival", ar: "مهرجان", tier: 3 },
          { en: "Discover", ar: "يكتشف", tier: 3 }
        ],
        sentences: [
          { en: "Eating fruit is healthy for you.", ar: "تناول الفاكهة صحي لك.", words: ["Eating", "fruit", "is", "healthy", "for", "you."], tier: 1 },
          { en: "We love to explore new places.", ar: "نحن نحب استكشاف الأماكن الجديدة.", words: ["We", "love", "to", "explore", "new", "places."], tier: 1 },
          { en: "She reads a good book daily.", ar: "هي تقرأ كتابًا جيدًا يوميًا.", words: ["She", "reads", "a", "good", "book", "daily."], tier: 2 },
          { en: "Egypt has many ancient monuments.", ar: "مصر بها آثار قديمة كثيرة.", words: ["Egypt", "has", "many", "ancient", "monuments."], tier: 2 },
          { en: "They celebrate the festival together.", ar: "هم يحتفلون بالمهرجان معًا.", words: ["They", "celebrate", "the", "festival", "together."], tier: 3 }
        ]
      },

      prep1: {
        label: "الصف الأول الإعدادي",
        headline: "مستويات متدرجة ودروس لا نهائية — 1 إعدادي",
        vocab: [
          { en: "Environment", ar: "البيئة", tier: 1 },
          { en: "Adventure", ar: "مغامرة", tier: 1 },
          { en: "Proud", ar: "فخور", tier: 1 },
          { en: "Protect", ar: "يحمي", tier: 1 },
          { en: "Culture", ar: "ثقافة", tier: 1 },
          { en: "Desert", ar: "صحراء", tier: 1 },
          { en: "Traditional", ar: "تقليدي", tier: 2 },
          { en: "Community", ar: "مجتمع", tier: 2 },
          { en: "Nature", ar: "الطبيعة", tier: 2 },
          { en: "Helpful", ar: "متعاون", tier: 2 },
          { en: "Wildlife", ar: "الحياة البرية", tier: 3 },
          { en: "Preserve", ar: "يحافظ على", tier: 3 },
          { en: "Heritage", ar: "تراث", tier: 3 },
          { en: "Valuable", ar: "قيّم", tier: 3 }
        ],
        sentences: [
          { en: "We must protect our environment.", ar: "يجب علينا حماية بيئتنا.", words: ["We", "must", "protect", "our", "environment."], tier: 1 },
          { en: "I am proud of my country.", ar: "أنا فخور ببلدي.", words: ["I", "am", "proud", "of", "my", "country."], tier: 1 },
          { en: "Our trip was an exciting adventure.", ar: "كانت رحلتنا مغامرة مثيرة.", words: ["Our", "trip", "was", "an", "exciting", "adventure."], tier: 2 },
          { en: "People should help their local community.", ar: "يجب أن يساعد الناس مجتمعهم المحلي.", words: ["People", "should", "help", "their", "local", "community."], tier: 2 },
          { en: "We must preserve our cultural heritage.", ar: "يجب أن نحافظ على تراثنا الثقافي.", words: ["We", "must", "preserve", "our", "cultural", "heritage."], tier: 3 }
        ]
      },

      prep2: {
        label: "الصف الثاني الإعدادي",
        headline: "مستويات متدرجة ودروس لا نهائية — 2 إعدادي",
        vocab: [
          { en: "Volunteer", ar: "متطوع / يتطوع", tier: 1 },
          { en: "Suggest", ar: "يقترح", tier: 1 },
          { en: "Pollution", ar: "التلوث", tier: 1 },
          { en: "Charity", ar: "جمعية خيرية", tier: 1 },
          { en: "Advice", ar: "نصيحة", tier: 1 },
          { en: "Recycle", ar: "يعيد تدوير", tier: 1 },
          { en: "Equipment", ar: "معدات", tier: 2 },
          { en: "Solution", ar: "حل", tier: 2 },
          { en: "Campaign", ar: "حملة", tier: 2 },
          { en: "Harmful", ar: "ضار", tier: 2 },
          { en: "Awareness", ar: "وعي", tier: 3 },
          { en: "Responsibility", ar: "مسؤولية", tier: 3 },
          { en: "Alternative", ar: "بديل", tier: 3 },
          { en: "Improve", ar: "يحسّن", tier: 3 }
        ],
        sentences: [
          { en: "I suggest visiting the science museum.", ar: "أقترح زيارة متحف العلوم.", words: ["I", "suggest", "visiting", "the", "science", "museum."], tier: 1 },
          { en: "Air pollution harms human health.", ar: "تلوث الهواء يضر بصحة الإنسان.", words: ["Air", "pollution", "harms", "human", "health."], tier: 1 },
          { en: "Many students volunteer to plant trees.", ar: "يتطوع كثير من الطلاب لزراعة الأشجار.", words: ["Many", "students", "volunteer", "to", "plant", "trees."], tier: 2 },
          { en: "Recycling helps reduce daily waste.", ar: "إعادة التدوير تساعد على تقليل النفايات اليومية.", words: ["Recycling", "helps", "reduce", "daily", "waste."], tier: 2 },
          { en: "Raising awareness is our shared responsibility.", ar: "نشر الوعي مسؤوليتنا المشتركة.", words: ["Raising", "awareness", "is", "our", "shared", "responsibility."], tier: 3 }
        ]
      },

      prep3: {
        label: "الصف الثالث الإعدادي",
        headline: "مستويات متدرجة ودروس لا نهائية — 3 إعدادي",
        vocab: [
          { en: "Renewable", ar: "متجدد", tier: 1 },
          { en: "Initiative", ar: "مبادرة", tier: 1 },
          { en: "Encourage", ar: "يشجع", tier: 1 },
          { en: "Achievement", ar: "إنجاز", tier: 1 },
          { en: "Solar", ar: "شمسي", tier: 1 },
          { en: "Goal", ar: "هدف", tier: 1 },
          { en: "Technology", ar: "تكنولوجيا", tier: 2 },
          { en: "Project", ar: "مشروع", tier: 2 },
          { en: "Success", ar: "نجاح", tier: 2 },
          { en: "Support", ar: "يدعم", tier: 2 },
          { en: "Innovation", ar: "ابتكار", tier: 3 },
          { en: "Challenge", ar: "تحدٍ", tier: 3 },
          { en: "Develop", ar: "يطوّر", tier: 3 },
          { en: "Opportunity", ar: "فرصة", tier: 3 }
        ],
        sentences: [
          { en: "Solar energy is clean and renewable.", ar: "الطاقة الشمسية نظيفة ومتجددة.", words: ["Solar", "energy", "is", "clean", "and", "renewable."], tier: 1 },
          { en: "Teachers encourage students to read more.", ar: "يشجع المعلمون الطلاب على القراءة أكثر.", words: ["Teachers", "encourage", "students", "to", "read", "more."], tier: 1 },
          { en: "Hard work leads to great achievement.", ar: "العمل الجاد يؤدي إلى إنجاز عظيم.", words: ["Hard", "work", "leads", "to", "great", "achievement."], tier: 2 },
          { en: "Youth initiatives can solve local problems.", ar: "يمكن للمبادرات الشبابية حل المشكلات المحلية.", words: ["Youth", "initiatives", "can", "solve", "local", "problems."], tier: 2 },
          { en: "Modern technology creates new learning opportunities.", ar: "تخلق التكنولوجيا الحديثة فرص تعلم جديدة.", words: ["Modern", "technology", "creates", "new", "learning", "opportunities."], tier: 3 }
        ]
      },

      sec1: {
        label: "الصف الأول الثانوي",
        headline: "مستويات متدرجة ودروس لا نهائية — 1 ثانوي",
        vocab: [
          { en: "Sustainable", ar: "مستدام", tier: 1 },
          { en: "Generosity", ar: "الكرم", tier: 1 },
          { en: "Inspire", ar: "يُلهم", tier: 1 },
          { en: "Economy", ar: "الاقتصاد", tier: 1 },
          { en: "Society", ar: "المجتمع", tier: 1 },
          { en: "Respect", ar: "احترام", tier: 1 },
          { en: "Tourism", ar: "السياحة", tier: 2 },
          { en: "Digital", ar: "رقمي", tier: 2 },
          { en: "Citizenship", ar: "المواطنة", tier: 2 },
          { en: "Progress", ar: "تقدم", tier: 2 },
          { en: "Sustainability", ar: "الاستدامة", tier: 3 },
          { en: "Ethics", ar: "الأخلاقيات", tier: 3 },
          { en: "Global", ar: "عالمي", tier: 3 },
          { en: "Leadership", ar: "القيادة", tier: 3 }
        ],
        sentences: [
          { en: "Sustainable tourism supports the national economy.", ar: "السياحة المستدامة تدعم الاقتصاد الوطني.", words: ["Sustainable", "tourism", "supports", "the", "national", "economy."], tier: 1 },
          { en: "Good leaders inspire young people.", ar: "القادة الجيدون يلهمون الشباب.", words: ["Good", "leaders", "inspire", "young", "people."], tier: 1 },
          { en: "Digital citizenship requires online responsibility.", ar: "المواطنة الرقمية تتطلب مسؤولية عبر الإنترنت.", words: ["Digital", "citizenship", "requires", "online", "responsibility."], tier: 2 },
          { en: "Generosity is a noble human value.", ar: "الكرم قيمة إنسانية نبيلة.", words: ["Generosity", "is", "a", "noble", "human", "value."], tier: 2 },
          { en: "Global progress depends on education and ethics.", ar: "يعتمد التقدم العالمي على التعليم والأخلاق.", words: ["Global", "progress", "depends", "on", "education", "and", "ethics."], tier: 3 }
        ]
      }
    };

    // =========================================================================
    // 2. Audio Engine: speechSynthesis + HTMLAudioElement TTS Fallback
    //    No background musical tones during listening or speech playback.
    // =========================================================================
    const SpeechEngine = {
      autoSpeak: true,
      speechAvailable: typeof window !== "undefined" && "speechSynthesis" in window,
      audioEl: null,
      fallbackTimer: null,
      feedbackCtx: null,

      getAudioElement() {
        if (!this.audioEl) {
          this.audioEl = new Audio();
          this.audioEl.preload = "auto";
        }
        return this.audioEl;
      },

      buildTtsStreamUrl(text, lang = "en") {
        const cleanLang = lang.startsWith("ar") ? "ar" : "en";
        const encoded = encodeURIComponent(String(text || "").trim());
        return `https://translate.google.com/translate_tts?ie=UTF-8&client=tw-ob&tl=${cleanLang}&q=${encoded}`;
      },

      stopAll() {
        if (this.fallbackTimer) {
          clearTimeout(this.fallbackTimer);
          this.fallbackTimer = null;
        }
        if (this.speechAvailable) {
          try {
            window.speechSynthesis.cancel();
          } catch (e) {}
        }
        if (this.audioEl) {
          try {
            this.audioEl.pause();
            this.audioEl.currentTime = 0;
          } catch (e) {}
        }
      },

      playStreamFallback(text, lang = "en-US", rate = 1.0, onDone = null) {
        const player = this.getAudioElement();
        let finished = false;

        const finishOnce = (statusText = null) => {
          if (finished) return;
          finished = true;
          if (this.fallbackTimer) {
            clearTimeout(this.fallbackTimer);
            this.fallbackTimer = null;
          }
          if (statusText) {
            updateAudioStatus(statusText, true);
          }
          if (typeof onDone === "function") onDone();
        };

        try {
          player.pause();
          player.src = this.buildTtsStreamUrl(text, lang);
          player.playbackRate = Math.min(1.35, Math.max(0.65, rate));

          player.onended = () => {
            finishOnce("حالة الصوت: تم النطق الصوتي بنجاح ✓");
          };

          player.onerror = () => {
            finishOnce("تعذر تشغيل الصوت الخارجي؛ تأكد من اتصال الإنترنت أو إعدادات الصوت");
          };

          const playPromise = player.play();
          if (playPromise && typeof playPromise.then === "function") {
            playPromise
              .then(() => {
                updateAudioStatus("حالة الصوت: جاري النطق الصوتي...", true);
              })
              .catch(() => {
                finishOnce("تعذر تشغيل الصوت تلقائيًا؛ اضغط «اسمع السؤال» للمحاولة");
              });
          }

          this.fallbackTimer = setTimeout(() => {
            if (!finished) {
              finishOnce("حالة الصوت: جاهز");
            }
          }, 6500);
        } catch (e) {
          finishOnce("تعذر تشغيل الصوت في هذا المتصفح");
        }
      },

      speak(text, lang = "en-US", rate = 1.0, onDone = null) {
        const cleanText = String(text || "").trim();
        if (!cleanText) {
          if (typeof onDone === "function") onDone();
          return;
        }

        this.stopAll();

        if (this.speechAvailable) {
          try {
            const utterance = new SpeechSynthesisUtterance(cleanText);
            utterance.lang = lang;
            utterance.rate = rate;

            let handedOff = false;
            let completed = false;

            const completeOnce = () => {
              if (completed) return;
              completed = true;
              if (this.fallbackTimer) {
                clearTimeout(this.fallbackTimer);
                this.fallbackTimer = null;
              }
              if (typeof onDone === "function") onDone();
            };

            utterance.onstart = () => {
              if (this.fallbackTimer) {
                clearTimeout(this.fallbackTimer);
                this.fallbackTimer = null;
              }
              updateAudioStatus("حالة الصوت: جاري نطق الكلمة/الجملة...", true);
            };

            utterance.onend = () => {
              updateAudioStatus("حالة الصوت: تم النطق بنجاح ✓", true);
              completeOnce();
            };

            utterance.onerror = () => {
              if (!handedOff && !completed) {
                handedOff = true;
                this.playStreamFallback(cleanText, lang, rate, completeOnce);
              }
            };

            window.speechSynthesis.speak(utterance);

            this.fallbackTimer = setTimeout(() => {
              if (!completed && !handedOff && !window.speechSynthesis.speaking) {
                handedOff = true;
                try {
                  window.speechSynthesis.cancel();
                } catch (e) {}
                this.playStreamFallback(cleanText, lang, rate, completeOnce);
              }
            }, 450);

            return;
          } catch (e) {
            this.playStreamFallback(cleanText, lang, rate, onDone);
            return;
          }
        }

        this.playStreamFallback(cleanText, lang, rate, onDone);
      },

      playAnswerChime(isCorrect) {
        try {
          const AC = window.AudioContext || window.webkitAudioContext;
          if (!AC) return;
          if (!this.feedbackCtx) {
            this.feedbackCtx = new AC();
          }
          if (this.feedbackCtx.state === "suspended") {
            this.feedbackCtx.resume();
          }

          const now = this.feedbackCtx.currentTime;
          const osc = this.feedbackCtx.createOscillator();
          const gain = this.feedbackCtx.createGain();

          osc.type = "sine";
          if (isCorrect) {
            osc.frequency.setValueAtTime(587.33, now);
            osc.frequency.setValueAtTime(880, now + 0.09);
            gain.gain.setValueAtTime(0.08, now);
            gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.24);
            osc.connect(gain);
            gain.connect(this.feedbackCtx.destination);
            osc.start(now);
            osc.stop(now + 0.25);
          } else {
            osc.frequency.setValueAtTime(260, now);
            osc.frequency.setValueAtTime(195, now + 0.1);
            gain.gain.setValueAtTime(0.08, now);
            gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.25);
            osc.connect(gain);
            gain.connect(this.feedbackCtx.destination);
            osc.start(now);
            osc.stop(now + 0.26);
          }
        } catch (e) {}
      }
    };

    // =========================================================================
    // 3. Infinite Procedural Level & Lesson Generator
    // =========================================================================
    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function pickVocabForLevel(gradeKey, level) {
      const bank = GRADE_BANKS[gradeKey].vocab;
      const maxTier = level >= 5 ? 3 : level >= 3 ? 2 : 1;
      const filtered = bank.filter((item) => item.tier <= maxTier);
      return filtered.length > 0 ? filtered : bank;
    }

    function pickSentencesForLevel(gradeKey, level) {
      const bank = GRADE_BANKS[gradeKey].sentences;
      const maxTier = level >= 5 ? 3 : level >= 3 ? 2 : 1;
      const filtered = bank.filter((item) => item.tier <= maxTier);
      return filtered.length > 0 ? filtered : bank;
    }

    function generateInfiniteLesson(gradeKey, level, lessonNumber) {
      const vocabPool = pickVocabForLevel(gradeKey, level);
      const sentencePool = pickSentencesForLevel(gradeKey, level);
      const questionCount = level >= 4 ? 5 : 4;
      const questions = [];

      for (let q = 0; q < questionCount; q++) {
        const mode = (lessonNumber + q + level) % 3;

        if (mode === 0) {
          const target = vocabPool[(lessonNumber * 3 + q) % vocabPool.length];
          const distractors = shuffleArray(vocabPool.filter((v) => v.en !== target.en)).slice(0, 3);
          const options = shuffleArray([target.ar, ...distractors.map((d) => d.ar)]);

          questions.push({
            kind: "listen",
            typeLabel: `استماع صوتي • المستوى ${level}`,
            arIntro: "استمع جيدًا للكلمة الإنجليزية ثم اختر معناها الصحيح:",
            stageCaption: "اضغط «اسمع السؤال» أو «نطق بطيء» لسماع الكلمة الإنجليزية",
            spokenText: target.en,
            enText: target.en,
            options,
            correctAnswer: target.ar,
            arFeedbackOk: `أحسنت! الكلمة كانت (${target.en}) ومعناها: ${target.ar}.`,
            arFeedbackErr: `الكلمة كانت (${target.en}) ومعناها الصحيح: ${target.ar}.`
          });
        } else if (mode === 1) {
          const target = vocabPool[(lessonNumber * 5 + q + 1) % vocabPool.length];
          const distractors = shuffleArray(vocabPool.filter((v) => v.en !== target.en)).slice(0, 3);
          const options = shuffleArray([target.ar, ...distractors.map((d) => d.ar)]);

          questions.push({
            kind: "mcq",
            typeLabel: `اختيار المعنى • المستوى ${level}`,
            arIntro: "استمع للكلمة الإنجليزية واختر معناها الصحيح بالعربية:",
            stageCaption: "استمع للنطق الإنجليزي ثم اختر المعنى المناسب من الخيارات",
            spokenText: target.en,
            enText: target.en,
            options,
            correctAnswer: target.ar,
            arFeedbackOk: `ممتاز! (${target.en}) تعني: ${target.ar}.`,
            arFeedbackErr: `الإجابة الصحيحة لكلمة (${target.en}) هي: ${target.ar}.`
          });
        } else {
          const sent = sentencePool[(lessonNumber + q) % sentencePool.length];
          const shuffledWords = shuffleArray([...sent.words]);

          questions.push({
            kind: "build",
            typeLabel: `تكوين الجملة • المستوى ${level}`,
            arIntro: "استمع للجملة الإنجليزية ورتّب الكلمات لتكوينها بشكل صحيح:",
            stageCaption: "استمع للجملة عبر «اسمع السؤال» ورتّب كلماتها من بنك الكلمات",
            spokenText: sent.en,
            targetSentence: sent.en,
            arMeaning: sent.ar,
            words: shuffledWords,
            arFeedbackOk: `رائع! الجملة الصحيحة هي: ${sent.en} (${sent.ar}).`,
            arFeedbackErr: `الجملة الصحيحة هي: ${sent.en} (${sent.ar}).`
          });
        }
      }

      return {
        id: `${gradeKey}_lv${level}_ls${lessonNumber}`,
        level,
        lessonNumber,
        title: `المستوى ${level} — درس ${lessonNumber}`,
        subtitle: `${questionCount} أسئلة صوتية لا نهائية`,
        xpReward: 20 + level * 5,
        questions
      };
    }

    // =========================================================================
    // 4. Persistent State & Gamification (XP, Hearts + Free Refill, Streak)
    // =========================================================================
    const STORAGE_KEY = "lingostar_app_state_v1";

    const state = {
      grade: "g6",
      level: 1,
      xp: 0,
      hearts: 5,
      streak: 1,
      completedCountByGrade: { g6: 0, prep1: 0, prep2: 0, prep3: 0, sec1: 0 },
      batchSeedByGrade: { g6: 1, prep1: 1, prep2: 1, prep3: 1, sec1: 1 },
      generatedLessons: [],
      activeLesson: null,
      questionIdx: 0,
      selectedOption: null,
      builtChips: [],
      bankChips: [],
      isChecked: false,
      lastCorrectCount: 0,
      lastEarnedXp: 0
    };

    function loadSavedState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return;
        const parsed = JSON.parse(raw);
        if (parsed.grade && GRADE_BANKS[parsed.grade]) state.grade = parsed.grade;
        if (typeof parsed.level === "number" && parsed.level >= 1) state.level = parsed.level;
        if (typeof parsed.xp === "number") state.xp = parsed.xp;
        if (typeof parsed.hearts === "number") state.hearts = Math.max(0, Math.min(5, parsed.hearts));
        if (typeof parsed.streak === "number" && parsed.streak >= 1) state.streak = parsed.streak;
        if (parsed.completedCountByGrade && typeof parsed.completedCountByGrade === "object") {
          state.completedCountByGrade = { ...state.completedCountByGrade, ...parsed.completedCountByGrade };
        }
        if (parsed.batchSeedByGrade && typeof parsed.batchSeedByGrade === "object") {
          state.batchSeedByGrade = { ...state.batchSeedByGrade, ...parsed.batchSeedByGrade };
        }
      } catch (e) {}
    }

    function persistState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
          grade: state.grade,
          level: state.level,
          xp: state.xp,
          hearts: state.hearts,
          streak: state.streak,
          completedCountByGrade: state.completedCountByGrade,
          batchSeedByGrade: state.batchSeedByGrade
        }));
      } catch (e) {}
    }

    function buildLessonBatchForView() {
      const startNum = state.batchSeedByGrade[state.grade] || 1;
      state.generatedLessons = [1, 2, 3, 4].map((offset) =>
        generateInfiniteLesson(state.grade, state.level, startNum + offset - 1)
      );
    }

    // =========================================================================
    // 5. UI Controls, Audio Actions, Grade & Level Navigation
    // =========================================================================
    function refreshTopHud() {
      document.getElementById("topLevelLabel").textContent = `المستوى ${state.level}`;
      document.getElementById("streakValue").textContent = `${state.streak} يوم`;
      document.getElementById("xpValue").textContent = `${state.xp} XP`;
      document.getElementById("heartsValue").textContent = `${state.hearts}`;
      document.getElementById("playerHearts").textContent = `${state.hearts}`;

      const refillTag = document.getElementById("refillHeartsTag");
      refillTag.classList.toggle("hidden", state.hearts >= 5);

      const toggleBtn = document.getElementById("autoVoiceToggleBtn");
      toggleBtn.textContent = SpeechEngine.autoSpeak
        ? "🗣️ نطق تلقائي: يعمل"
        : "🔇 نطق تلقائي: متوقف";

      document.querySelectorAll(".grade-btn").forEach((btn) => {
        const active = btn.dataset.grade === state.grade;
        if (active) {
          btn.className = "grade-btn duo-btn px-3.5 py-2 rounded-xl border-2 border-b-4 border-amber-700 bg-amber-500 text-white font-black text-xs sm:text-sm cursor-pointer";
        } else {
          btn.className = "grade-btn duo-btn px-3.5 py-2 rounded-xl border-2 border-b-4 border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-700 font-extrabold text-xs sm:text-sm cursor-pointer";
        }
      });
    }

    function updateAudioStatus(msg, ok = false) {
      const el = document.getElementById("audioStatusIndicator");
      el.textContent = msg;
      el.className = ok
        ? "text-xs sm:text-sm font-extrabold text-emerald-700 bg-emerald-50 border border-emerald-200 px-3 py-2 rounded-xl"
        : "text-xs sm:text-sm font-extrabold text-slate-600 bg-slate-50 border border-slate-200 px-3 py-2 rounded-xl";
    }

    function runAudioTest() {
      updateAudioStatus("حالة الصوت: جاري اختبار النطق الإنجليزي...", true);
      SpeechEngine.speak("Hello! Listen carefully to the English pronunciation.", "en-US", 0.95);
    }

    function toggleAutoVoice() {
      SpeechEngine.autoSpeak = !SpeechEngine.autoSpeak;
      if (!SpeechEngine.autoSpeak) SpeechEngine.stopAll();
      refreshTopHud();
      updateAudioStatus(
        SpeechEngine.autoSpeak ? "تم تفعيل النطق التلقائي لكل سؤال" : "تم إيقاف النطق التلقائي",
        SpeechEngine.autoSpeak
      );
    }

    function handleHeartsBadgeClick() {
      if (state.hearts < 5) {
        state.hearts = 5;
        persistState();
        refreshTopHud();
        updateAudioStatus("تم شحن القلوب مجانًا إلى 5 ❤️", true);
        if (SpeechEngine.autoSpeak) {
          SpeechEngine.speak("Your hearts are full now.", "en-US", 1.0);
        }
      } else {
        updateAudioStatus("قلوبك ممتلئة بالفعل (5 ❤️)", true);
      }
    }

    function selectGrade(gradeKey) {
      if (!GRADE_BANKS[gradeKey]) return;
      SpeechEngine.stopAll();
      state.grade = gradeKey;
      persistState();
      buildLessonBatchForView();
      refreshTopHud();
      renderHomeScreen();
    }

    function setLevel(newLevel) {
      const targetLevel = Math.max(1, newLevel);
      SpeechEngine.stopAll();
      state.level = targetLevel;
      persistState();
      buildLessonBatchForView();
      refreshTopHud();
      renderHomeScreen();
    }

    function stepLevel(delta) {
      setLevel(state.level + delta);
    }

    function generateMoreLessonBatch() {
      SpeechEngine.stopAll();
      state.batchSeedByGrade[state.grade] = (state.batchSeedByGrade[state.grade] || 1) + 4;
      persistState();
      buildLessonBatchForView();
      renderHomeScreen();
    }

    function renderLevelsStrip() {
      const strip = document.getElementById("levelsStrip");
      strip.innerHTML = "";
      const maxShown = Math.max(8, state.level + 2);
      for (let lv = 1; lv <= maxShown; lv++) {
        const btn = document.createElement("button");
        btn.type = "button";
        const isCurrent = lv === state.level;
        btn.className = isCurrent
          ? "duo-btn shrink-0 px-3.5 py-2 rounded-xl border-2 border-b-4 border-indigo-800 bg-indigo-600 text-white font-black text-xs cursor-pointer"
          : "duo-btn shrink-0 px-3.5 py-2 rounded-xl border-2 border-b-4 border-slate-200 bg-slate-50 hover:bg-indigo-50 text-slate-700 font-extrabold text-xs cursor-pointer";
        btn.textContent = `المستوى ${lv}`;
        btn.onclick = () => setLevel(lv);
        strip.appendChild(btn);
      }
    }

    function renderHomeScreen() {
      const gBank = GRADE_BANKS[state.grade];
      document.getElementById("gradeTag").textContent = gBank.label;
      document.getElementById("gradeHeadline").textContent = gBank.headline;
      document.getElementById("activeLevelPill").textContent = `المستوى ${state.level}`;

      const doneCount = state.completedCountByGrade[state.grade] || 0;
      document.getElementById("infiniteCounterLabel").textContent =
        `الدروس المنجزة في هذا الصف: ${doneCount} • مستويات ودروس لا نهائية`;

      renderLevelsStrip();

      const grid = document.getElementById("lessonsGrid");
      grid.innerHTML = "";

      state.generatedLessons.forEach((lesson) => {
        const card = document.createElement("div");
        card.className = "border-2 border-slate-200 hover:border-blue-300 bg-slate-50/70 rounded-2xl p-4 flex flex-col justify-between gap-3 transition";

        card.innerHTML = `
          <div class="space-y-1.5">
            <div class="flex items-center justify-between gap-2">
              <span class="text-xs font-black px-2.5 py-0.5 rounded-full bg-indigo-100 text-indigo-800">
                المستوى ${lesson.level}
              </span>
              <span class="text-xs font-black text-amber-700 bg-amber-100 px-2.5 py-0.5 rounded-full">
                +${lesson.xpReward} XP
              </span>
            </div>
            <h3 class="text-base sm:text-lg font-black text-slate-800">${lesson.title}</h3>
            <p class="text-xs sm:text-sm text-slate-500 font-semibold">${lesson.subtitle}</p>
          </div>

          <button type="button" onclick="startLessonById('${lesson.id}')"
            class="duo-btn w-full py-2.5 px-4 rounded-xl bg-blue-600 hover:bg-blue-700 border-b-4 border-blue-800 text-white font-black text-xs sm:text-sm cursor-pointer">
            🔊 ابدأ الدرس الصوتي
          </button>
        `;

        grid.appendChild(card);
      });
    }

    function showScreen(screenId) {
      ["homeScreen", "lessonPlayerScreen", "celebrationScreen"].forEach((id) => {
        document.getElementById(id).classList.toggle("hidden", id !== screenId);
      });
    }

    // =========================================================================
    // 6. Lesson Player & Answer Verification (Strictly Spoiler-Free)
    // =========================================================================
    function startLessonById(lessonId) {
      const found = state.generatedLessons.find((l) => l.id === lessonId);
      if (found) launchLesson(found);
    }

    function launchLesson(lessonObj) {
      SpeechEngine.stopAll();

      if (state.hearts <= 0) {
        state.hearts = 5;
        persistState();
        refreshTopHud();
      }

      state.activeLesson = lessonObj;
      state.questionIdx = 0;
      state.lastCorrectCount = 0;
      state.lastEarnedXp = 0;

      showScreen("lessonPlayerScreen");
      renderCurrentQuestion();
    }

    function exitToHome() {
      SpeechEngine.stopAll();
      state.activeLesson = null;
      showScreen("homeScreen");
      renderHomeScreen();
    }

    function getCurrentQuestion() {
      if (!state.activeLesson) return null;
      return state.activeLesson.questions[state.questionIdx] || null;
    }

    function renderCurrentQuestion() {
      const q = getCurrentQuestion();
      if (!q) return;

      state.isChecked = false;
      state.selectedOption = null;
      state.builtChips = [];

      const totalQ = state.activeLesson.questions.length;
      const pct = Math.round((state.questionIdx / totalQ) * 100);
      document.getElementById("lessonProgressFill").style.width = `${pct}%`;
      document.getElementById("currentLessonBadge").textContent = state.activeLesson.title;
      document.getElementById("questionCounter").textContent = `سؤال ${state.questionIdx + 1} من ${totalQ}`;
      document.getElementById("questionTypePill").textContent = q.typeLabel;
      document.getElementById("questionPromptText").textContent = q.arIntro;
      document.getElementById("playerHearts").textContent = `${state.hearts}`;

      const fbEl = document.getElementById("feedbackBanner");
      fbEl.className = "hidden rounded-2xl p-4 border-2 font-extrabold text-sm sm:text-base";
      fbEl.textContent = "";

      document.getElementById("checkAnswerBtn").classList.remove("hidden");
      document.getElementById("nextQuestionBtn").classList.add("hidden");

      const waveIcon = document.getElementById("audioWaveIcon");
      const captionEl = document.getElementById("questionStageCaption");
      waveIcon.textContent = q.kind === "build" ? "🗣️" : "🎧";
      waveIcon.classList.add("audio-pulse");
      captionEl.textContent = q.stageCaption;

      const mcqBox = document.getElementById("mcqOptionsContainer");
      const builderBox = document.getElementById("sentenceBuilderContainer");
      const readAllBtn = document.getElementById("readAllOptionsBtn");

      if (q.kind === "build") {
        mcqBox.classList.add("hidden");
        builderBox.classList.remove("hidden");
        readAllBtn.classList.add("hidden");
        state.bankChips = q.words.map((word, idx) => ({ id: `${idx}_${word}`, word }));
        renderSentenceChips();
      } else {
        mcqBox.classList.remove("hidden");
        builderBox.classList.add("hidden");
        readAllBtn.classList.remove("hidden");

        mcqBox.innerHTML = "";
        q.options.forEach((opt) => {
          const btn =
