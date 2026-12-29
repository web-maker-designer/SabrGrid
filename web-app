<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>SabrGrid — Salah, Dhikr, Habits &amp; Family</title>
<meta name="description" content="Interactive SabrGrid app with daily prayer habits, Friday Surah Al-Kahf, prayer times, Qibla, adhkār, growing tasbīḥ, family circle, duʿā wall, and home screen widget.">
<meta name="theme-color" content="#131c31">
<link rel="icon" href="https://yt3.ggpht.com/Jqo7-vTbRoA_PXlL7HrroAr8f_l3XEEEqZ7tPCVj6PmNvAwO_w_49HuIh6vh9RxOEQrmpJRyyg=s600-c-k-c0x00ffffff-no-rj-rp-mo">
<link rel="apple-touch-icon" href="https://yt3.ggpht.com/Jqo7-vTbRoA_PXlL7HrroAr8f_l3XEEEqZ7tPCVj6PmNvAwO_w_49HuIh6vh9RxOEQrmpJRyyg=s600-c-k-c0x00ffffff-no-rj-rp-mo">
<script src="https://cdn.tailwindcss.com"></script>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@700;800&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet">
<style>
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  body {
    min-height: 100vh;
    margin: 0;
    background:
      radial-gradient(75% 40% at 50% 0%, rgba(243, 197, 88, 0.16), transparent 70%),
      radial-gradient(110% 70% at 50% 100%, rgba(34, 49, 79, 0.7), transparent 75%),
      linear-gradient(180deg, #131c31 0%, #090e1d 55%, #05070f 100%);
    color: #f4ede0;
    font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  }
  .font-display {
    font-family: 'Baloo 2', 'Plus Jakarta Sans', sans-serif;
  }
  .golden-day-card {
    border-color: rgba(243, 197, 88, 0.65) !important;
    box-shadow: 0 0 0 1px rgba(243, 197, 88, 0.25), 0 18px 40px rgba(217, 164, 65, 0.18);
  }
  .tab-btn[aria-selected="true"] {
    background: linear-gradient(135deg, #fbe3a0, #f3c558 55%, #c9962c);
    color: #1c1303;
    border-color: transparent;
    font-weight: 800;
  }
</style>
</head>
<body class="antialiased selection:bg-[#f3c558]/30 selection:text-white">
  <div class="mx-auto max-w-4xl px-4 py-6 sm:px-6 sm:py-8">
    <!-- Top Brand Header -->
    <header class="flex flex-wrap items-center justify-between gap-4 rounded-3xl border border-white/10 bg-white/5 p-4 sm:p-5 backdrop-blur-md">
      <div class="flex items-center gap-3">
        <img
          src="https://yt3.ggpht.com/Jqo7-vTbRoA_PXlL7HrroAr8f_l3XEEEqZ7tPCVj6PmNvAwO_w_49HuIh6vh9RxOEQrmpJRyyg=s600-c-k-c0x00ffffff-no-rj-rp-mo"
          alt="SabrGrid"
          width="46"
          height="46"
          class="h-11 w-11 rounded-2xl object-cover shadow-lg ring-1 ring-[#f3c558]/35"
          onerror="this.src='https://placehold.co/88x88/131c31/f3c558?text=SG'"
        >
        <div>
          <div class="font-display text-2xl font-extrabold leading-none tracking-tight">
            <span class="text-white">Sabr</span><span class="text-[#f3c558]">Grid</span>
          </div>
          <p class="mt-1 text-xs font-semibold text-[#f4ede0]/70">
            Daily prayers, dhikr, habits &amp; family — free in browser
          </p>
        </div>
      </div>

      <div class="flex items-center gap-2 sm:gap-3">
        <div class="rounded-2xl border border-[#f3c558]/30 bg-[#f3c558]/10 px-3.5 py-2 text-right">
          <div class="text-[11px] font-bold uppercase tracking-wider text-[#f3c558]">Golden Streak</div>
          <div id="headerStreakValue" class="font-display text-lg font-extrabold leading-tight text-white">0 days</div>
        </div>
        <button
          id="resetDemoBtn"
          type="button"
          class="rounded-2xl border border-white/15 bg-white/5 px-3.5 py-2.5 text-xs font-bold text-[#f4ede0]/85 hover:border-[#f3c558]/40 hover:text-white transition cursor-pointer"
        >
          Reset Data
        </button>
      </div>
    </header>

    <!-- Status Banner -->
    <div id="statusBanner" role="status" aria-live="polite" class="mt-3 hidden rounded-2xl border border-[#f3c558]/35 bg-[#f3c558]/10 px-4 py-2.5 text-xs font-semibold text-[#fbe3a0]"></div>

    <!-- Primary Navigation Tabs -->
    <nav aria-label="SabrGrid Sections" class="mt-5 grid grid-cols-2 gap-2 sm:grid-cols-5">
      <button type="button" role="tab" aria-selected="true" data-tab="habits" class="tab-btn rounded-2xl border border-white/10 bg-white/5 px-3 py-2.5 text-xs sm:text-sm font-bold text-[#f4ede0]/80 hover:border-[#f3c558]/35 transition cursor-pointer">
        ✨ Habits
      </button>
      <button type="button" role="tab" aria-selected="false" data-tab="prayer" class="tab-btn rounded-2xl border border-white/10 bg-white/5 px-3 py-2.5 text-xs sm:text-sm font-bold text-[#f4ede0]/80 hover:border-[#f3c558]/35 transition cursor-pointer">
        🕌 Prayer &amp; Qibla
      </button>
      <button type="button" role="tab" aria-selected="false" data-tab="dhikr" class="tab-btn rounded-2xl border border-white/10 bg-white/5 px-3 py-2.5 text-xs sm:text-sm font-bold text-[#f4ede0]/80 hover:border-[#f3c558]/35 transition cursor-pointer">
        📿 Dhikr &amp; Tasbīḥ
      </button>
      <button type="button" role="tab" aria-selected="false" data-tab="family" class="tab-btn rounded-2xl border border-white/10 bg-white/5 px-3 py-2.5 text-xs sm:text-sm font-bold text-[#f4ede0]/80 hover:border-[#f3c558]/35 transition cursor-pointer">
        👨‍👩‍👧 Family &amp; Duʿā
      </button>
      <button type="button" role="tab" aria-selected="false" data-tab="widget" class="tab-btn col-span-2 sm:col-span-1 rounded-2xl border border-white/10 bg-white/5 px-3 py-2.5 text-xs sm:text-sm font-bold text-[#f4ede0]/80 hover:border-[#f3c558]/35 transition cursor-pointer">
        📱 Widget
      </button>
    </nav>

    <!-- 1. HABITS & GOLDEN DAYS -->
    <section id="panel-habits" class="tab-panel mt-5 space-y-5">
      <!-- Day Selector Strip -->
      <div class="rounded-3xl border border-white/10 bg-white/5 p-4">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="font-display text-lg font-extrabold text-white">7-Day Grid</h2>
            <p class="text-xs text-[#f4ede0]/65">Complete every active habit on a day to turn it golden. Surah Al-Kahf appears automatically on Fridays.</p>
          </div>
          <span id="selectedDayBadge" class="rounded-full border border-[#f3c558]/30 bg-[#f3c558]/10 px-3 py-1 text-xs font-bold text-[#fbe3a0]">Today</span>
        </div>
        <div id="dayStrip" class="grid grid-cols-7 gap-1.5 sm:gap-2"></div>
      </div>

      <!-- Selected Day Habit Checklist -->
      <div id="habitMainCard" class="rounded-3xl border border-white/10 bg-white/5 p-5 transition">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <div class="flex items-center gap-2">
              <h3 id="habitDayTitle" class="font-display text-xl font-extrabold text-white">Today</h3>
              <span id="goldenDayPill" class="hidden rounded-full bg-gradient-to-r from-[#fbe3a0] to-[#d9a441] px-2.5 py-0.5 text-[11px] font-extrabold text-[#1c1303]">
                ★ Golden Day
              </span>
            </div>
            <p id="habitProgressLabel" class="mt-0.5 text-xs font-semibold text-[#f4ede0]/70">0 of 5 habits completed</p>
          </div>
          <div class="text-right">
            <div id="habitPercentLabel" class="font-display text-2xl font-extrabold text-[#f3c558]">0%</div>
            <div class="text-[11px] font-semibold text-[#f4ede0]/60">Day Completion</div>
          </div>
        </div>

        <div class="mt-3 h-2.5 w-full overflow-hidden rounded-full bg-white/10">
          <div id="habitProgressBar" class="h-full rounded-full bg-gradient-to-r from-emerald-400 via-[#f3c558] to-[#fbe3a0] transition-all duration-300" style="width: 0%"></div>
        </div>

        <div id="habitList" class="mt-4 space-y-2.5"></div>

        <!-- Add Custom Habit -->
        <form id="addHabitForm" class="mt-5 flex flex-col gap-2 sm:flex-row">
          <select
            id="newHabitEmoji"
            aria-label="Habit emoji"
            class="rounded-2xl border border-white/15 bg-[#0b1224] px-3 py-2.5 text-sm font-bold text-white focus:border-[#f3c558] focus:outline-none"
          >
            <option value="📖">📖</option>
            <option value="📿">📿</option>
            <option value="🤲">🤲</option>
            <option value="🌙">🌙</option>
            <option value="💪">💪</option>
            <option value="✨">✨</option>
          </select>
          <input
            id="newHabitTitle"
            type="text"
            maxlength="48"
            placeholder="Add a habit (e.g., Morning Adhkār, 10 Pages Qurʾān)"
            class="flex-1 rounded-2xl border border-white/15 bg-[#0b1224] px-3.5 py-2.5 text-sm font-medium text-white placeholder:text-[#f4ede0]/40 focus:border-[#f3c558] focus:outline-none"
          >
          <select
            id="newHabitSchedule"
            aria-label="Habit schedule"
            class="rounded-2xl border border-white/15 bg-[#0b1224] px-3 py-2.5 text-xs font-bold text-[#f4ede0] focus:border-[#f3c558] focus:outline-none"
          >
            <option value="daily">Every Day</option>
            <option value="friday">Fridays Only</option>
          </select>
          <button
            type="submit"
            class="rounded-2xl bg-gradient-to-r from-[#fbe3a0] to-[#d9a441] px-4 py-2.5 text-sm font-extrabold text-[#1c1303] hover:brightness-105 transition cursor-pointer"
          >
            Add Habit
          </button>
        </form>
      </div>

      <!-- Weekly Habit Matrix -->
      <div class="rounded-3xl border border-white/10 bg-white/5 p-5">
        <div class="flex items-center justify-between gap-2 mb-3">
          <h3 class="font-display text-lg font-extrabold text-white">Weekly Matrix</h3>
          <div class="flex items-center gap-3 text-[11px] font-semibold text-[#f4ede0]/70">
            <span class="inline-flex items-center gap-1"><span class="h-3 w-3 rounded bg-emerald-500/85 inline-block"></span> Done</span>
            <span class="inline-flex items-center gap-1"><span class="h-3 w-3 rounded bg-[#f3c558] inline-block"></span> Golden Day</span>
          </div>
        </div>
        <div id="weeklyMatrix" class="space-y-2.5"></div>
      </div>
    </section>

    <!-- 2. PRAYER TIMES, QIBLA & ADHKAR -->
    <section id="panel-prayer" class="tab-panel hidden mt-5 space-y-5">
      <div class="grid gap-5 md:grid-cols-2">
        <!-- Prayer Times -->
        <div class="rounded-3xl border border-white/10 bg-white/5 p-5">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <div>
              <h2 class="font-display text-xl font-extrabold text-white">Prayer Times</h2>
              <p id="prayerCitySubtitle" class="text-xs text-[#f4ede0]/65">Makkah al-Mukarramah</p>
            </div>
            <select
              id="citySelect"
              aria-label="Choose city for prayer times"
              class="rounded-xl border border-white/15 bg-[#0b1224] px-3 py-1.5 text-xs font-bold text-white focus:border-[#f3c558] focus:outline-none"
            >
              <option value="makkah">Makkah (21.42° N, 39.83° E)</option>
              <option value="madinah">Madinah (24.47° N, 39.61° E)</option>
              <option value="london">London (51.51° N, 0.13° W)</option>
              <option value="berlin">Berlin (52.52° N, 13.41° E)</option>
              <option value="toronto">Toronto (43.65° N, 79.38° W)</option>
              <option value="jakarta">Jakarta (6.21° S, 106.85° E)</option>
            </select>
          </div>
          <div id="prayerTimesList" class="space-y-2"></div>
        </div>

        <!-- Qibla Compass -->
        <div class="rounded-3xl border border-white/10 bg-white/5 p-5 flex flex-col items-center justify-between text-center">
          <div>
            <h2 class="font-display text-xl font-extrabold text-white">Qibla Direction</h2>
            <p id="qiblaBearingText" class="mt-0.5 text-xs font-semibold text-[#f3c558]">Bearing to Kaʿbah: 0°</p>
          </div>

          <div class="my-4 relative flex h-44 w-44 items-center justify-center rounded-full border-2 border-[#f3c558]/35 bg-[#090e1d] shadow-inner">
            <span class="absolute top-2 text-[11px] font-extrabold text-[#f4ede0]/60">N</span>
            <span class="absolute bottom-2 text-[11px] font-extrabold text-[#f4ede0]/60">S</span>
            <span class="absolute left-2.5 text-[11px] font-extrabold text-[#f4ede0]/60">W</span>
            <span class="absolute right-2.5 text-[11px] font-extrabold text-[#f4ede0]/60">E</span>
            <div id="qiblaPointer" class="h-32 w-1.5 origin-center transition-transform duration-500 flex flex-col items-center">
              <div class="h-3 w-3 rounded-full bg-[#f3c558] shadow-[0_0_12px_#f3c558]"></div>
              <div class="flex-1 w-0.5 bg-gradient-to-b from-[#f3c558] to-transparent"></div>
            </div>
          </div>

          <div class="w-full space-y-2">
            <label for="headingSlider" class="block text-xs font-semibold text-[#f4ede0]/70">
              Simulate Device Heading: <span id="headingValue" class="font-bold text-white">0°</span>
            </label>
            <input id="headingSlider" type="range" min="0" max="359" value="0" class="w-full accent-[#f3c558] cursor-pointer">
            <button
              id="deviceCompassBtn"
              type="button"
              class="w-full rounded-2xl border border-[#f3c558]/35 bg-[#f3c558]/10 px-3.5 py-2 text-xs font-extrabold text-[#fbe3a0] hover:bg-[#f3c558]/20 transition cursor-pointer"
            >
              Use Device Compass (if supported)
            </button>
          </div>
        </div>
      </div>

      <!-- Post-Prayer Adhkar -->
      <div class="rounded-3xl border border-white/10 bg-white/5 p-5">
        <h3 class="font-display text-lg font-extrabold text-white mb-3">Post-Prayer Adhkār</h3>
        <div id="adhkarList" class="grid gap-3 sm:grid-cols-3"></div>
      </div>
    </section>

    <!-- 3. GROWING TASBIH & SHARED DHIKR -->
    <section id="panel-dhikr" class="tab-panel hidden mt-5 space-y-5">
      <div class="grid gap-5 md:grid-cols-2">
        <!-- Personal Tasbih with Weekly Growth -->
        <div class="rounded-3xl border border-white/10 bg-white/5 p-5">
          <div class="flex items-center justify-between gap-2">
            <div>
              <h2 class="font-display text-xl font-extrabold text-white">Growing Tasbīḥ</h2>
              <p class="text-xs text-[#f4ede0]/65">Goal grows gently as you stay consistent.</p>
            </div>
            <span id="tasbihGrowthBadge" class="rounded-full border border-emerald-400/35 bg-emerald-500/15 px-3 py-1 text-xs font-bold text-emerald-300">
              Week +0 goal
            </span>
          </div>

          <div class="mt-4 flex flex-wrap gap-2" id="phraseTabs">
            <button type="button" data-phrase="subhanallah" class="phrase-btn rounded-xl border border-[#f3c558]/40 bg-[#f3c558]/15 px-3 py-1.5 text-xs font-extrabold text-[#fbe3a0] cursor-pointer">SubḥānAllāh</button>
            <button type="button" data-phrase="alhamdulillah" class="phrase-btn rounded-xl border border-white/15 bg-white/5 px-3 py-1.5 text-xs font-bold text-[#f4ede0]/80 cursor-pointer">Alḥamdulillāh</button>
            <button type="button" data-phrase="allahuakbar" class="phrase-btn rounded-xl border border-white/15 bg-white/5 px-3 py-1.5 text-xs font-bold text-[#f4ede0]/80 cursor-pointer">Allāhu Akbar</button>
          </div>

          <div class="mt-5 rounded-2xl border border-white/10 bg-[#090e1d] p-5 text-center">
            <div id="tasbihArabic" class="text-2xl font-bold text-[#fbe3a0]" dir="rtl">سُبْحَانَ اللَّهِ</div>
            <div id="tasbihCountDisplay" class="mt-2 font-display text-4xl font-extrabold text-white">0 / 33</div>
            <div class="mt-3 h-2.5 w-full overflow-hidden rounded-full bg-white/10">
              <div id="tasbihBar" class="h-full rounded-full bg-gradient-to-r from-[#d9a441] to-[#fbe3a0] transition-all duration-200" style="width: 0%"></div>
            </div>

            <div class="mt-5 flex items-center justify-center gap-3">
              <button
                id="tasbihTapBtn"
                type="button"
                class="flex-1 rounded-2xl bg-gradient-to-r from-[#fbe3a0] via-[#f3c558] to-[#c9962c] px-5 py-3.5 font-display text-lg font-extrabold text-[#1c1303] shadow-lg hover:brightness-105 active:scale-[0.98] transition cursor-pointer"
              >
                Tap Tasbīḥ (+1)
              </button>
              <button
                id="tasbihResetBtn"
                type="button"
                class="rounded-2xl border border-white/15 bg-white/5 px-4 py-3.5 text-xs font-bold text-[#f4ede0]/80 hover:text-white transition cursor-pointer"
              >
                Reset
              </button>
            </div>
          </div>

          <div class="mt-4 flex items-center justify-between gap-2 rounded-2xl border border-white/10 bg-white/5 px-3.5 py-2.5">
            <span class="text-xs font-semibold text-[#f4ede0]/75">Simulate new week (+11 goal)</span>
            <button
              id="advanceWeekBtn"
              type="button"
              class="rounded-xl border border-[#f3c558]/35 bg-[#f3c558]/10 px-3 py-1 text-xs font-extrabold text-[#fbe3a0] hover:bg-[#f3c558]/20 transition cursor-pointer"
            >
              Grow Goal
            </button>
          </div>
        </div>

        <!-- Shared Community Dhikr -->
        <div class="rounded-3xl border border-white/10 bg-white/5 p-5 flex flex-col justify-between">
          <div>
            <h2 class="font-display text-xl font-extrabold text-white">Shared Dhikr Counter</h2>
            <p class="text-xs text-[#f4ede0]/65">Add your counts together with everyone on SabrGrid.</p>

            <div class="mt-5 rounded-2xl border border-[#f3c558]/25 bg-gradient-to-b from-[#f3c558]/12 to-transparent p-5 text-center">
              <div class="text-xs font-bold uppercase tracking-wider text-[#f3c558]">Collective Total</div>
              <div id="sharedDhikrTotal" class="mt-1 font-display text-4xl font-extrabold text-white">12,450</div>
              <p id="sharedDhikrContribution" class="mt-1 text-xs font-semibold text-[#f4ede0]/70">Your contribution: 0</p>
            </div>
          </div>

          <div class="mt-4 grid grid-cols-3 gap-2">
            <button type="button" data-shared="10" class="shared-add-btn rounded-2xl border border-white/15 bg-white/5 py-3 text-sm font-extrabold text-white hover:border-[#f3c558]/45 transition cursor-pointer">+10</button>
            <button type="button" data-shared="33" class="shared-add-btn rounded-2xl border border-white/15 bg-white/5 py-3 text-sm font-extrabold text-white hover:border-[#f3c558]/45 transition cursor-pointer">+33</button>
            <button type="button" data-shared="100" class="shared-add-btn rounded-2xl bg-gradient-to-r from-[#fbe3a0] to-[#d9a441] py-3 text-sm font-extrabold text-[#1c1303] hover:brightness-105 transition cursor-pointer">+100</button>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. FAMILY CIRCLE & DUA WALL -->
    <section id="panel-family" class="tab-panel hidden mt-5 space-y-5">
      <div class="rounded-3xl border border-white/10 bg-white/5 p-5">
        <h2 class="font-display text-xl font-extrabold text-white">Family Circle</h2>
        <p class="text-xs text-[#f4ede0]/65">Check in on daily prayers and send a gentle reminder.</p>
        <div id="familyList" class="mt-4 grid gap-3 sm:grid-cols-3"></div>
      </div>

      <div class="rounded-3xl border border-white/10 bg-white/5 p-5">
        <h3 class="font-display text-lg font-extrabold text-white">Duʿā Wall</h3>
        <p class="text-xs text-[#f4ede0]/65">Share a duʿā request and tap “Āmīn” to support one another.</p>

        <form id="duaForm" class="mt-3 flex flex-col gap-2 sm:flex-row">
          <input
            id="duaAuthor"
            type="text"
            maxlength="24"
            placeholder="Your name (optional)"
            class="rounded-2xl border border-white/15 bg-[#0b1224] px-3.5 py-2.5 text-sm text-white placeholder:text-[#f4ede0]/40 focus:border-[#f3c558] focus:outline-none sm:w-44"
          >
          <input
            id="duaText"
            type="text"
            maxlength="140"
            placeholder="Write a duʿā request..."
            class="flex-1 rounded-2xl border border-white/15 bg-[#0b1224] px-3.5 py-2.5 text-sm text-white placeholder:text-[#f4ede0]/40 focus:border-[#f3c558] focus:outline-none"
          >
          <button
            type="submit"
            class="rounded-2xl bg-gradient-to-r from-[#fbe3a0] to-[#d9a441] px-4 py-2.5 text-sm font-extrabold text-[#1c1303] hover:brightness-105 transition cursor-pointer"
          >
            Post Duʿā
          </button>
        </form>

        <div id="duaList" class="mt-4 space-y-2.5"></div>
      </div>
    </section>

    <!-- 5. CUSTOMIZABLE HOME SCREEN WIDGET -->
    <section id="panel-widget" class="tab-panel hidden mt-5">
      <div class="rounded-3xl border border-white/10 bg-white/5 p-5">
        <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
          <div>
            <h2 class="font-display text-xl font-extrabold text-white">Home Screen Widget</h2>
            <p class="text-xs text-[#f4ede0]/65">Live preview synced with your habits, streak, and prayer times.</p>
          </div>
          <div class="flex gap-2">
            <button type="button" data-widget-size="small" class="widget-size-btn rounded-xl border border-[#f3c558]/40 bg-[#f3c558]/15 px-3 py-1.5 text-xs font-extrabold text-[#fbe3a0] cursor-pointer">Small</button>
            <button type="button" data-widget-size="medium" class="widget-size-btn rounded-xl border border-white/15 bg-white/5 px-3 py-1.5 text-xs font-bold text-[#f4ede0]/80 cursor-pointer">Medium</button>
          </div>
        </div>

        <div class="flex justify-center py-4">
          <div id="widgetPreviewBox" class="w-full max-w-xs rounded-3xl border border-[#f3c558]/40 bg-gradient-to-b from-[#17233f] to-[#090e1d] p-4 shadow-2xl transition-all">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-2">
                <img src="https://yt3.ggpht.com/Jqo7-vTbRoA_PXlL7HrroAr8f_l3XEEEqZ7tPCVj6PmNvAwO_w_49HuIh6vh9RxOEQrmpJRyyg=s600-c-k-c0x00ffffff-no-rj-rp-mo" alt="SabrGrid" width="22" height="22" class="h-5 w-5 rounded-md object-cover" onerror="this.src='https://placehold.co/44x44/131c31/f3c558?text=S'">
                <span class="font-display text-sm font-extrabold text-white">Sabr<span class="text-[#f3c558]">Grid</span></span>
              </div>
              <span id="widgetStreakBadge" class="rounded-full bg-[#f3c558]/20 px-2.5 py-0.5 text-[11px] font-extrabold text-[#fbe3a0]">🔥 0d</span>
            </div>

            <div class="mt-3">
              <div id="widgetTodayStatus" class="text-xs font-bold text-white">0 of 5 today</div>
              <div id="widgetNextPrayer" class="mt-0.5 text-[11px] text-[#f4ede0]/65">Next prayer: Fajr</div>
            </div>

            <div id="widgetExtraRow" class="hidden mt-3 pt-3 border-t border-white/10 flex items-center justify-between text-[11px] font-semibold text-[#f4ede0]/80">
              <span id="widgetSharedLabel">Shared Dhikr: 12,450</span>
              <span id="widgetGoldenLabel" class="text-[#f3c558]">Keep going</span>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>

  <script>
    (function () {
      const STORAGE_KEY = 'sabrgrid_web_app_v2';

      const CITIES = {
        makkah: { label: 'Makkah', lat: 21.4225, lon: 39.8262, times: { Fajr: '05:18', Sunrise: '06:38', Dhuhr: '12:24', Asr: '15:36', Maghrib: '17:46', Isha: '19:16' } },
        madinah: { label: 'Madinah', lat: 24.4672, lon: 39.6111, times: { Fajr: '05:26', Sunrise: '06:48', Dhuhr: '12:28', Asr: '15:35', Maghrib: '17:42', Isha: '19:12' } },
        london: { label: 'London', lat: 51.5074, lon: -0.1278, times: { Fajr: '06:24', Sunrise: '08:06', Dhuhr: '12:08', Asr: '14:15', Maghrib: '16:02', Isha: '17:40' } },
        berlin: { label: 'Berlin', lat: 52.52, lon: 13.405, times: { Fajr: '06:08', Sunrise: '08:16', Dhuhr: '12:06', Asr: '13:58', Maghrib: '16:04', Isha: '17:48' } },
        toronto: { label: 'Toronto', lat: 43.6532, lon: -79.3832, times: { Fajr: '06:12', Sunrise: '07:52', Dhuhr: '12:22', Asr: '14:42', Maghrib: '16:54', Isha: '18:22' } },
        jakarta: { label: 'Jakarta', lat: -6.2088, lon: 106.8456, times: { Fajr: '04:28', Sunrise: '05:52', Dhuhr: '12:04', Asr: '15:28', Maghrib: '18:16', Isha: '19:30' } }
      };

      const ADHKAR_ITEMS = [
        { id: 'ad1', arabic: 'أَسْتَغْفِرُ اللَّهَ', transliteration: 'Astaghfirullāh (3×)', meaning: 'I seek forgiveness from Allah.' },
        { id: 'ad2', arabic: 'اللَّهُمَّ أَنْتَ السَّلَامُ وَمِنْكَ السَّلَامُ', transliteration: 'Allāhumma anta as-salām wa minka as-salām', meaning: 'O Allah, You are Peace and from You comes peace.' },
        { id: 'ad3', arabic: 'لَا إِلَهَ إِلَّا اللَّهُ وَحْدَهُ لَا شَرِيكَ لَهُ', transliteration: 'Lā ilāha illā Allāh waḥdahu lā sharīka lah', meaning: 'None has the right to be worshipped except Allah alone.' }
      ];

      const TASBIH_PHRASES = {
        subhanallah: { arabic: 'سُبْحَانَ اللَّهِ', label: 'SubḥānAllāh' },
        alhamdulillah: { arabic: 'الْحَمْدُ لِلَّهِ', label: 'Alḥamdulillāh' },
        allahuakbar: { arabic: 'اللَّهُ أَكْبَرُ', label: 'Allāhu Akbar' }
      };

      function toDayKey(dateObj) {
        const y = dateObj.getFullYear();
        const m = String(dateObj.getMonth() + 1).padStart(2, '0');
        const d = String(dateObj.getDate()).padStart(2, '0');
        return `${y}-${m}-${d}`;
      }

      function getLast7DayKeys() {
        const now = new Date();
        const keys = [];
        for (let i = -6; i <= 0; i++) {
          const d = new Date(now.getFullYear(), now.getMonth(), now.getDate() + i);
          keys.push(toDayKey(d));
        }
        return keys;
      }

      function formatWeekdayShort(dayKey) {
        const parts = dayKey.split('-').map(Number);
        const date = new Date(parts[0], (parts[1] || 1) - 1, parts[2] || 1);
        return date.toLocaleDateString(undefined, { weekday: 'short' });
      }

      function formatShortDate(dayKey) {
        const parts = dayKey.split('-').map(Number);
        const date = new Date(parts[0], (parts[1] || 1) - 1, parts[2] || 1);
        return date.toLocaleDateString(undefined, { weekday: 'long', month: 'short', day: 'numeric' });
      }

      // Helper to check if a given YYYY-MM-DD day key falls on a Friday (JS getDay() === 5)
      function isFridayKey(dayKey) {
        const parts = dayKey.split('-').map(Number);
        const date = new Date(parts[0], (parts[1] || 1) - 1, parts[2] || 1);
        return date.getDay() === 5;
      }

      // Returns habits active on a specific day (Surah Al-Kahf is included only on Fridays)
      function getHabitsForDay(dayKey, currentState = state) {
        const isFri = isFridayKey(dayKey);
        return (currentState.habits || []).filter(h => !h.fridayOnly || isFri);
      }

      function isGoldenDay(dayKey, currentState = state) {
        const dayHabits = getHabitsForDay(dayKey, currentState);
        const totalHabits = dayHabits.length;
        if (!totalHabits) return false;
        const checked = Array.isArray(currentState.checksByDay[dayKey]) ? currentState.checksByDay[dayKey] : [];
        const uniqueValid = new Set(checked.filter(id => dayHabits.some(h => h.id === id)));
        return uniqueValid.size >= totalHabits;
      }

      function computeStreak(currentState = state) {
        const keys = getLast7DayKeys();
        let streak = 0;
        for (let i = keys.length - 1; i >= 0; i--) {
          if (isGoldenDay(keys[i], currentState)) {
            streak += 1;
          } else {
            break;
          }
        }
        return streak;
      }

      function createDefaultState() {
        const habits = [
          { id: 'h-fajr', emoji: '🌅', title: 'Fajr on Time' },
          { id: 'h-zuhr', emoji: '☀️', title: 'Zuhr on Time' },
          { id: 'h-asr', emoji: '🌤️', title: 'Asr on Time' },
          { id: 'h-maghrib', emoji: '🌇', title: 'Maghrib on Time' },
          { id: 'h-isha', emoji: '🌙', title: 'Isha on Time' },
          { id: 'h-kahf', emoji: '📖', title: 'Surah Al-Kahf', fridayOnly: true }
        ];

        const dayKeys = getLast7DayKeys();
        const checksByDay = {};
        dayKeys.forEach((key, idx) => {
          const dayHabits = getHabitsForDay(key, { habits });
          if (idx === dayKeys.length - 2) {
            checksByDay[key] = dayHabits.map(h => h.id);
          } else {
            checksByDay[key] = [];
          }
        });

        const todayKey = dayKeys[dayKeys.length - 1];
        return {
          activeTab: 'habits',
          selectedDayKey: todayKey,
          habits,
          checksByDay,
          city: 'makkah',
          heading: 0,
          tasbihPhrase: 'subhanallah',
          tasbihCounts: { subhanallah: 0, alhamdulillah: 0, allahuakbar: 0 },
          weekGrowth: 0,
          sharedDhikrBase: 12450,
          sharedDhikrUserAdded: 0,
          widgetSize: 'small',
          family: [
            { id: 'fm-1', name: 'Amina', role: 'Mother', prayersDone: 4, totalPrayers: 5, lastPoke: '' },
            { id: 'fm-2', name: 'Yusuf', role: 'Brother', prayersDone: 5, totalPrayers: 5, lastPoke: '' },
            { id: 'fm-3', name: 'Layla', role: 'Sister', prayersDone: 3, totalPrayers: 5, lastPoke: '' }
          ],
          duas: [
            { id: 'dua-1', author: 'Amina', text: 'May Allah grant our family barakah, health, and steadfastness in prayer.', aminCount: 7 },
            { id: 'dua-2', author: 'Yusuf', text: 'Praying for ease in upcoming exams and guidance for all.', aminCount: 5 }
          ]
        };
      }

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return createDefaultState();
          const parsed = JSON.parse(raw);
          const fallback = createDefaultState();
          return Object.assign({}, fallback, parsed, {
            habits: Array.isArray(parsed.habits) && parsed.habits.length ? parsed.habits : fallback.habits,
            checksByDay: parsed.checksByDay && typeof parsed.checksByDay === 'object' ? parsed.checksByDay : fallback.checksByDay,
            tasbihCounts: Object.assign({}, fallback.tasbihCounts, parsed.tasbihCounts || {}),
            family: Array.isArray(parsed.family) && parsed.family.length ? parsed.family : fallback.family,
            duas: Array.isArray(parsed.duas) && parsed.duas.length ? parsed.duas : fallback.duas
          });
        } catch (err) {
          return createDefaultState();
        }
      }

      let state = loadState();

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (err) {
          // Ignore storage quota errors in restricted preview frames
        }
      }

      function showStatus(msg) {
        const banner = document.getElementById('statusBanner');
        banner.textContent = msg;
        banner.classList.remove('hidden');
        clearTimeout(showStatus._timer);
        showStatus._timer = setTimeout(() => {
          banner.classList.add('hidden');
        }, 2800);
      }

      function setActiveTab(tabName) {
        state.activeTab = tabName;
        saveState();
        document.querySelectorAll('.tab-btn').forEach(btn => {
          btn.setAttribute('aria-selected', btn.dataset.tab === tabName ? 'true' : 'false');
        });
        document.querySelectorAll('.tab-panel').forEach(panel => {
          panel.classList.toggle('hidden', panel.id !== `panel-${tabName}`);
        });
      }

      function renderHabitsSection() {
        const keys = getLast7DayKeys();
        if (!keys.includes(state.selectedDayKey)) {
          state.selectedDayKey = keys[keys.length - 1];
        }

        const dayStrip = document.getElementById('dayStrip');
        dayStrip.innerHTML = '';
        keys.forEach((key, idx) => {
          const isSelected = key === state.selectedDayKey;
          const isToday = idx === keys.length - 1;
          const isFri = isFridayKey(key);
          const golden = isGoldenDay(key, state);
          const dayHabits = getHabitsForDay(key, state);
          const checked = Array.isArray(state.checksByDay[key]) ? state.checksByDay[key] : [];
          const doneCount = dayHabits.filter(h => checked.includes(h.id)).length;

          const btn = document.createElement('button');
          btn.type = 'button';
          btn.className = [
            'flex flex-col items-center rounded-2xl border p-2 text-center transition cursor-pointer',
            isSelected ? 'ring-2 ring-[#f3c558] border-[#f3c558]' : 'border-white/10 hover:border-white/25',
            golden ? 'bg-[#f3c558]/20' : 'bg-[#090e1d]/75'
          ].join(' ');
          btn.innerHTML = `
            <span class="text-[11px] font-bold ${golden ? 'text-[#fbe3a0]' : 'text-[#f4ede0]/65'}">${isToday ? 'Today' : formatWeekdayShort(key)}</span>
            <span class="mt-1 font-display text-sm font-extrabold ${golden ? 'text-[#f3c558]' : 'text-white'}">${doneCount}/${dayHabits.length}</span>
            <span class="mt-0.5 text-[10px] font-semibold ${isFri ? 'text-emerald-300' : 'text-[#f4ede0]/45'}">${isFri ? 'Kahf' : (golden ? 'Golden' : '•')}</span>
          `;
          btn.addEventListener('click', () => {
            state.selectedDayKey = key;
            saveState();
            renderAll();
          });
          dayStrip.appendChild(btn);
        });

        const selectedKey = state.selectedDayKey;
        const selectedIdx = keys.indexOf(selectedKey);
        const isTodaySelected = selectedIdx === keys.length - 1;
        const goldenSelected = isGoldenDay(selectedKey, state);
        const activeHabits = getHabitsForDay(selectedKey, state);

        document.getElementById('selectedDayBadge').textContent = isTodaySelected ? 'Today' : formatShortDate(selectedKey);
        document.getElementById('habitDayTitle').textContent = isTodaySelected ? 'Today’s Habits' : formatShortDate(selectedKey);
        document.getElementById('goldenDayPill').classList.toggle('hidden', !goldenSelected);
        document.getElementById('habitMainCard').classList.toggle('golden-day-card', goldenSelected);

        const checkedIds = Array.isArray(state.checksByDay[selectedKey]) ? state.checksByDay[selectedKey] : [];
        const completedCount = activeHabits.filter(h => checkedIds.includes(h.id)).length;
        const totalCount = activeHabits.length;
        const pct = totalCount ? Math.round((completedCount / totalCount) * 100) : 0;

        document.getElementById('habitProgressLabel').textContent = `${completedCount} of ${totalCount} habits completed`;
        document.getElementById('habitPercentLabel').textContent = `${pct}%`;
        document.getElementById('habitProgressBar').style.width = `${pct}%`;

        const habitList = document.getElementById('habitList');
        habitList.innerHTML = '';
        activeHabits.forEach(habit => {
          const isDone = checkedIds.includes(habit.id);
          const row = document.createElement('div');
          row.className = 'flex items-center justify-between gap-2 rounded-2xl border border-white/10 bg-[#090e1d]/75 p-3 hover:border-[#f3c558]/35 transition';

          const left = document.createElement('button');
          left.type = 'button';
          left.className = 'flex flex-1 items-center gap-3 text-left cursor-pointer';
          left.innerHTML = `
            <span class="flex h-7 w-7 shrink-0 items-center justify-center rounded-xl border ${isDone ? 'border-emerald-300 bg-emerald-500 text-white' : 'border-white/20 bg-white/5 text-transparent'} font-extrabold text-sm transition">✓</span>
            <span class="text-lg leading-none">${habit.emoji}</span>
            <span class="text-sm font-bold ${isDone ? 'line-through text-[#f4ede0]/55' : 'text-white'}">${habit.title}</span>
            ${habit.fridayOnly ? '<span class="rounded-full bg-emerald-500/15 border border-emerald-400/30 px-2 py-0.5 text-[10px] font-bold text-emerald-300">Friday</span>' : ''}
          `;
          left.addEventListener('click', () => {
            const current = Array.isArray(state.checksByDay[selectedKey]) ? state.checksByDay[selectedKey].slice() : [];
            const idx = current.indexOf(habit.id);
            if (idx >= 0) current.splice(idx, 1);
            else current.push(habit.id);
            state.checksByDay[selectedKey] = current;
            saveState();
            renderAll();
          });

          const delBtn = document.createElement('button');
          delBtn.type = 'button';
          delBtn.setAttribute('aria-label', `Remove ${habit.title}`);
          delBtn.className = 'rounded-xl px-2.5 py-1 text-xs font-bold text-[#f4ede0]/45 hover:bg-white/10 hover:text-white transition cursor-pointer';
          delBtn.textContent = '×';
          delBtn.addEventListener('click', () => {
            state.habits = state.habits.filter(h => h.id !== habit.id);
            saveState();
            renderAll();
            showStatus(`Removed "${habit.title}"`);
          });

          row.appendChild(left);
          row.appendChild(delBtn);
          habitList.appendChild(row);
        });

        const matrix = document.getElementById('weeklyMatrix');
        matrix.innerHTML = '';
        state.habits.forEach(habit => {
          const line = document.createElement('div');
          line.className = 'flex items-center justify-between gap-3 rounded-2xl border border-white/5 bg-[#090e1d]/60 px-3 py-2';

          const label = document.createElement('div');
          label.className = 'flex items-center gap-2 min-w-0';
          label.innerHTML = `<span class="text-base">${habit.emoji}</span><span class="truncate text-xs font-bold text-[#f4ede0]/90">${habit.title}</span>`;

          const cells = document.createElement('div');
          cells.className = 'flex items-center gap-1.5 shrink-0';
          keys.forEach(k => {
            const isApplicable = !habit.fridayOnly || isFridayKey(k);
            const done = isApplicable && (state.checksByDay[k] || []).includes(habit.id);
            const gold = isApplicable && isGoldenDay(k, state);
            const box = document.createElement('span');
            box.className = [
              'h-4 w-4 rounded-md border inline-block',
              !isApplicable ? 'bg-white/[0.02] border-white/5 opacity-35' :
              done && gold ? 'bg-[#f3c558] border-[#fbe3a0]' :
              done ? 'bg-emerald-500/85 border-emerald-300/70' :
              'bg-white/5 border-white/15'
            ].join(' ');
            box.title = !isApplicable ? 'Fridays only' : `${formatWeekdayShort(k)}: ${done ? 'Completed' : 'Pending'}`;
            cells.appendChild(box);
          });

          line.appendChild(label);
          line.appendChild(cells);
          matrix.appendChild(line);
        });
      }

      function computeQiblaBearing(lat, lon) {
        const kaabahLat = 21.4225 * Math.PI / 180;
        const kaabahLon = 39.8262 * Math.PI / 180;
        const phi1 = lat * Math.PI / 180;
        const deltaLambda = kaabahLon - (lon * Math.PI / 180);
        const y = Math.sin(deltaLambda);
        const x = Math.cos(phi1) * Math.tan(kaabahLat) - Math.sin(phi1) * Math.cos(deltaLambda);
        const deg = (Math.atan2(y, x) * 180 / Math.PI + 360) % 360;
        return Math.round(deg);
      }

      function renderPrayerSection() {
        const city = CITIES[state.city] || CITIES.makkah;
        document.getElementById('citySelect').value = state.city;
        document.getElementById('prayerCitySubtitle').textContent = `${city.label} · Daily Schedule`;

        const list = document.getElementById('prayerTimesList');
        list.innerHTML = '';
        Object.entries(city.times).forEach(([name, time]) => {
          const row = document.createElement('div');
          row.className = 'flex items-center justify-between rounded-2xl border border-white/10 bg-[#090e1d]/75 px-3.5 py-2.5';
          row.innerHTML = `<span class="text-sm font-bold text-white">${name}</span><span class="font-display text-base font-extrabold text-[#f3c558]">${time}</span>`;
          list.appendChild(row);
        });

        const bearing = computeQiblaBearing(city.lat, city.lon);
        const relativeAngle = (bearing - state.heading + 360) % 360;
        document.getElementById('qiblaBearingText').textContent = `Qibla from ${city.label}: ${bearing}°`;
        document.getElementById('headingSlider').value = state.heading;
        document.getElementById('headingValue').textContent = `${state.heading}°`;
        document.getElementById('qiblaPointer').style.transform = `rotate(${relativeAngle}deg)`;

        const adhkarList = document.getElementById('adhkarList');
        adhkarList.innerHTML = '';
        ADHKAR_ITEMS.forEach(item => {
          const card = document.createElement('div');
          card.className = 'rounded-2xl border border-white/10 bg-[#090e1d]/75 p-4 text-left';
          card.innerHTML = `
            <div class="text-lg font-bold text-[#fbe3a0]" dir="rtl">${item.arabic}</div>
            <div class="mt-1.5 text-xs font-extrabold text-white">${item.transliteration}</div>
            <p class="mt-1 text-xs text-[#f4ede0]/65">${item.meaning}</p>
          `;
          adhkarList.appendChild(card);
        });
      }

      function getCurrentTasbihGoal() {
        return 33 + (state.weekGrowth || 0) * 11;
      }

      function renderDhikrSection() {
        const phraseKey = TASBIH_PHRASES[state.tasbihPhrase] ? state.tasbihPhrase : 'subhanallah';
        const phrase = TASBIH_PHRASES[phraseKey];
        const count = Number(state.tasbihCounts[phraseKey] || 0);
        const goal = getCurrentTasbihGoal();
        const pct = Math.min(100, Math.round((count / goal) * 100));

        document.querySelectorAll('.phrase-btn').forEach(btn => {
          const active = btn.dataset.phrase === phraseKey;
          btn.className = active
            ? 'phrase-btn rounded-xl border border-[#f3c558]/50 bg-[#f3c558]/20 px-3 py-1.5 text-xs font-extrabold text-[#fbe3a0] cursor-pointer'
            : 'phrase-btn rounded-xl border border-white/15 bg-white/5 px-3 py-1.5 text-xs font-bold text-[#f4ede0]/80 cursor-pointer';
        });

        document.getElementById('tasbihArabic').textContent = phrase.arabic;
        document.getElementById('tasbihCountDisplay').textContent = `${count} / ${goal}`;
        document.getElementById('tasbihBar').style.width = `${pct}%`;
        document.getElementById('tasbihGrowthBadge').textContent = `Week +${state.weekGrowth} goal`;

        const sharedTotal = state.sharedDhikrBase + state.sharedDhikrUserAdded;
        document.getElementById('sharedDhikrTotal').textContent = sharedTotal.toLocaleString();
        document.getElementById('sharedDhikrContribution').textContent = `Your contribution: ${state.sharedDhikrUserAdded.toLocaleString()}`;
      }

      function renderFamilySection() {
        const familyList = document.getElementById('familyList');
        familyList.innerHTML = '';
        state.family.forEach(member => {
          const card = document.createElement('div');
          card.className = 'rounded-2xl border border-white/10 bg-[#090e1d]/75 p-4';
          card.innerHTML = `
            <div class="flex items-center justify-between">
              <div class="font-extrabold text-sm text-white">${member.name}</div>
              <span class="rounded-full bg-white/10 px-2 py-0.5 text-[10px] font-bold text-[#f4ede0]/70">${member.role}</span>
            </div>
            <div class="mt-2 font-display text-lg font-extrabold text-[#f3c558]">${member.prayersDone}/${member.totalPrayers} prayers today</div>
            <button type="button" class="mt-3 w-full rounded-xl border border-[#f3c558]/30 bg-[#f3c558]/10 py-1.5 text-xs font-extrabold text-[#fbe3a0] hover:bg-[#f3c558]/20 transition cursor-pointer">
              Send Gentle Reminder
            </button>
          `;
          card.querySelector('button').addEventListener('click', () => {
            showStatus(`Gentle reminder sent to ${member.name}`);
          });
          familyList.appendChild(card);
        });

        const duaList = document.getElementById('duaList');
        duaList.innerHTML = '';
        state.duas.forEach(item => {
          const row = document.createElement('div');
          row.className = 'flex items-center justify-between gap-3 rounded-2xl border border-white/10 bg-[#090e1d]/75 p-3.5';
          row.innerHTML = `
            <div>
              <div class="text-xs font-extrabold text-[#fbe3a0]">${item.author || 'Anonymous'}</div>
              <p class="mt-0.5 text-sm text-[#f4ede0]/90">${item.text}</p>
            </div>
            <button type="button" class="shrink-0 rounded-xl border border-[#f3c558]/35 bg-[#f3c558]/10 px-3 py-1.5 text-xs font-extrabold text-[#fbe3a0] hover:bg-[#f3c558]/20 transition cursor-pointer">
              Āmīn (${item.aminCount})
            </button>
          `;
          row.querySelector('button').addEventListener('click', () => {
            item.aminCount += 1;
            saveState();
            renderFamilySection();
          });
          duaList.appendChild(row);
        });
      }

      function renderWidgetSection() {
        const keys = getLast7DayKeys();
        const todayKey = keys[keys.length - 1];
        const todayHabits = getHabitsForDay(todayKey, state);
        const checkedToday = Array.isArray(state.checksByDay[todayKey]) ? state.checksByDay[todayKey] : [];
        const doneToday = todayHabits.filter(h => checkedToday.includes(h.id)).length;
        const golden = isGoldenDay(todayKey, state);
        const streak = computeStreak(state);
        const city = CITIES[state.city] || CITIES.makkah;

        document.querySelectorAll('.widget-size-btn').forEach(btn => {
          const active = btn.dataset.widgetSize === state.widgetSize;
          btn.className = active
            ? 'widget-size-btn rounded-xl border border-[#f3c558]/50 bg-[#f3c558]/20 px-3 py-1.5 text-xs font-extrabold text-[#fbe3a0] cursor-pointer'
            : 'widget-size-btn rounded-xl border border-white/15 bg-white/5 px-3 py-1.5 text-xs font-bold text-[#f4ede0]/80 cursor-pointer';
        });

        const box = document.getElementById('widgetPreviewBox');
        box.classList.toggle('max-w-md', state.widgetSize === 'medium');
        box.classList.toggle('max-w-xs', state.widgetSize !== 'medium');

        document.getElementById('widgetStreakBadge').textContent = `🔥 ${streak}d`;
        document.getElementById('widgetTodayStatus').textContent = `${doneToday} of ${todayHabits.length} habits today`;
        document.getElementById('widgetNextPrayer').textContent = `${city.label} Fajr: ${city.times.Fajr}`;

        const extra = document.getElementById('widgetExtraRow');
        extra.classList.toggle('hidden', state.widgetSize !== 'medium');
        document.getElementById('widgetSharedLabel').textContent = `Shared Dhikr: ${(state.sharedDhikrBase + state.sharedDhikrUserAdded).toLocaleString()}`;
        document.getElementById('widgetGoldenLabel').textContent = golden ? '★ Golden Day!' : 'In progress';
      }

      function renderAll() {
        const streak = computeStreak(state);
        document.getElementById('headerStreakValue').textContent = `${streak} ${streak === 1 ? 'day' : 'days'}`;
        renderHabitsSection();
        renderPrayerSection();
        renderDhikrSection();
        renderFamilySection();
        renderWidgetSection();
      }

      // Event Bindings
      document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.addEventListener('click', () => setActiveTab(btn.dataset.tab));
      });

      document.getElementById('addHabitForm').addEventListener('submit', e => {
        e.preventDefault();
        const input = document.getElementById('newHabitTitle');
        const title = input.value.trim();
        if (!title) return;
        const emoji = document.getElementById('newHabitEmoji').value;
        const fridayOnly = document.getElementById('newHabitSchedule').value === 'friday';
        state.habits.push({
          id: `h-${Date.now()}`,
          emoji,
          title,
          fridayOnly
        });
        input.value = '';
        saveState();
        renderAll();
        showStatus(`Added "${title}"`);
      });

      document.getElementById('citySelect').addEventListener('change', e => {
        state.city = e.target.value;
        saveState();
        renderPrayerSection();
        renderWidgetSection();
      });

      document.getElementById('headingSlider').addEventListener('input', e => {
        state.heading = Number(e.target.value) || 0;
        saveState();
        renderPrayerSection();
      });

      document.getElementById('deviceCompassBtn').addEventListener('click', () => {
        if (typeof DeviceOrientationEvent !== 'undefined' && typeof DeviceOrientationEvent.requestPermission === 'function') {
          DeviceOrientationEvent.requestPermission().then(res => {
            if (res === 'granted') {
              window.addEventListener('deviceorientation', ev => {
                if (typeof ev.webkitCompassHeading === 'number') {
                  state.heading = Math.round(ev.webkitCompassHeading);
                  renderPrayerSection();
                }
              }, { once: true });
              showStatus('Compass listener enabled');
            } else {
              showStatus('Compass permission not granted; use slider');
            }
          }).catch(() => showStatus('Use the heading slider to test Qibla'));
        } else {
          showStatus('Use the heading slider to test Qibla');
        }
      });

      document.querySelectorAll('.phrase-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.tasbihPhrase = btn.dataset.phrase;
          saveState();
          renderDhikrSection();
        });
      });

      document.getElementById('tasbihTapBtn').addEventListener('click', () => {
        const k = state.tasbihPhrase || 'subhanallah';
        state.tasbihCounts[k] = (Number(state.tasbihCounts[k]) || 0) + 1;
        saveState();
        renderDhikrSection();
      });

      document.getElementById('tasbihResetBtn').addEventListener('click', () => {
        const k = state.tasbihPhrase || 'subhanallah';
        state.tasbihCounts[k] = 0;
        saveState();
        renderDhikrSection();
      });

      document.getElementById('advanceWeekBtn').addEventListener('click', () => {
        state.weekGrowth = (state.weekGrowth || 0) + 1;
        saveState();
        renderDhikrSection();
        showStatus(`Tasbīḥ target grew to ${getCurrentTasbihGoal()}`);
      });

      document.querySelectorAll('.shared-add-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const amt = Number(btn.dataset.shared) || 0;
          state.sharedDhikrUserAdded += amt;
          saveState();
          renderDhikrSection();
          renderWidgetSection();
          showStatus(`Added +${amt} to Shared Dhikr`);
        });
      });

      document.getElementById('duaForm').addEventListener('submit', e => {
        e.preventDefault();
        const authorInput = document.getElementById('duaAuthor');
        const textInput = document.getElementById('duaText');
        const text = textInput.value.trim();
        if (!text) return;
        state.duas.unshift({
          id: `dua-${Date.now()}`,
          author: authorInput.value.trim() || 'Anonymous',
          text,
          aminCount: 1
        });
        textInput.value = '';
        saveState();
        renderFamilySection();
        showStatus('Duʿā posted');
      });

      document.querySelectorAll('.widget-size-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.widgetSize = btn.dataset.widgetSize;
          saveState();
          renderWidgetSection();
        });
      });

      document.getElementById('resetDemoBtn').addEventListener('click', () => {
        state = createDefaultState();
        saveState();
        setActiveTab('habits');
        renderAll();
        showStatus('Reset SabrGrid data to defaults');
      });

      setActiveTab(state.activeTab || 'habits');
      renderAll();
    })();
  </script>
</body>
</html>
