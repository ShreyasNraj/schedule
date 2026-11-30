<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Everyday Planner — Work, Daily, Travel, Study &amp; Gym</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    }
    .tab-active {
      background-color: #0f172a;
      color: #ffffff;
    }
    .custom-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background-color: #cbd5e1;
      border-radius: 9999px;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    @media (max-width: 1023px) {
      .mobile-panel-hidden {
        display: none !important;
      }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 min-h-screen antialiased">
  <div class="max-w-7xl mx-auto px-3 sm:px-6 lg:px-8 pt-4 pb-24 lg:py-7">
    <!-- Header -->
    <header class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3 sm:gap-4 mb-4 sm:mb-6">
      <div>
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-slate-900 text-white flex items-center justify-center shadow-sm">
            <i data-lucide="calendar-check-2" class="w-5 h-5"></i>
          </div>
          <h1 class="text-2xl font-bold tracking-tight text-slate-900">Everyday Planner</h1>
        </div>
        <p class="text-sm text-slate-500 mt-1">Organize work, daily activities, travel, study sessions, and gym in one place.</p>
      </div>

      <div class="flex flex-wrap items-center gap-2 sm:gap-2.5">
        <!-- Date Navigation -->
        <div class="flex items-center justify-between sm:justify-start w-full sm:w-auto bg-white border border-slate-200 rounded-xl p-1 shadow-sm">
          <button id="prevDayBtn" type="button" class="p-2 sm:p-1.5 rounded-lg hover:bg-slate-100 text-slate-600 transition" title="Previous Day">
            <i data-lucide="chevron-left" class="w-4 h-4"></i>
          </button>
          <input id="datePicker" type="date" class="text-base sm:text-sm font-medium text-slate-700 bg-transparent px-1.5 sm:px-2 py-1 focus:outline-none cursor-pointer min-w-0" />
          <button id="nextDayBtn" type="button" class="p-2 sm:p-1.5 rounded-lg hover:bg-slate-100 text-slate-600 transition" title="Next Day">
            <i data-lucide="chevron-right" class="w-4 h-4"></i>
          </button>
          <button id="todayBtn" type="button" class="ml-1 px-2.5 py-1.5 sm:py-1 text-xs font-semibold rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 transition">
            Today
          </button>
        </div>

        <!-- Template Selector -->
        <div class="flex-1 sm:flex-none flex items-center gap-1.5 bg-white border border-slate-200 rounded-xl px-2.5 py-2 sm:py-1.5 shadow-sm min-w-0">
          <i data-lucide="layout-template" class="w-4 h-4 text-slate-400 shrink-0"></i>
          <select id="templateSelect" class="w-full text-base sm:text-sm font-medium text-slate-700 bg-transparent focus:outline-none cursor-pointer truncate">
            <option value="">Template...</option>
            <option value="workday">Balanced Workday</option>
            <option value="study_gym">Weekend Study &amp; Gym</option>
            <option value="travel_day">Travel &amp; Transit Day</option>
            <option value="empty">Clear Day</option>
          </select>
        </div>

        <!-- Add Block CTA (desktop/tablet) -->
        <button id="openAddModalBtn" type="button" class="hidden sm:inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold shadow-sm transition">
          <i data-lucide="plus" class="w-4 h-4"></i>
          Add Block
        </button>
      </div>
    </header>

    <!-- Summary Strip -->
    <section class="flex overflow-x-auto no-scrollbar snap-x snap-mandatory gap-2.5 pb-1 sm:pb-0 sm:grid sm:grid-cols-3 lg:grid-cols-6 sm:gap-3 mb-4 sm:mb-6" id="summaryCards">
      <!-- Populated by JS -->
    </section>

    <!-- Main Content Grid -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
      <!-- Left/Main: Schedule -->
      <main id="panelSchedule" class="lg:col-span-8 bg-white border border-slate-200 rounded-2xl shadow-sm overflow-hidden">
        <!-- Filter Bar -->
        <div class="p-4 sm:px-6 border-b border-slate-100 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
          <div class="flex items-center gap-1.5 overflow-x-auto custom-scroll pb-1 sm:pb-0" id="categoryTabs">
            <!-- Populated by JS -->
          </div>
          <div class="flex items-center gap-3 text-xs text-slate-500 shrink-0">
            <span id="completionLabel" class="font-medium text-slate-700">0/0 completed</span>
            <button id="clearCompletedBtn" type="button" class="text-slate-400 hover:text-rose-600 font-medium transition">
              Clear done
            </button>
          </div>
        </div>

        <!-- Time Blocks List -->
        <div id="scheduleList" class="divide-y divide-slate-100">
          <!-- Populated by JS -->
        </div>
      </main>

      <!-- Right Sidebar: Timer, Priorities, Breakdown -->
      <aside id="panelSidebar" class="lg:col-span-4 space-y-5">
        <!-- Focus / Study / Gym Timer -->
        <div id="cardTimer" class="mobile-panel-hidden bg-white border border-slate-200 rounded-2xl p-4 sm:p-5 shadow-sm">
          <div class="flex items-center justify-between mb-3">
            <div class="flex items-center gap-2">
              <i data-lucide="timer" class="w-4 h-4 text-slate-600"></i>
              <h2 class="text-sm font-semibold text-slate-900">Session Timer</h2>
            </div>
            <span id="timerModeBadge" class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-violet-50 text-violet-700">Study 25m</span>
          </div>

          <div class="text-center py-3 bg-slate-50 rounded-xl border border-slate-100 mb-3">
            <div id="timerDisplay" class="text-4xl font-bold tracking-tight text-slate-900 tabular-nums">25:00</div>
            <p id="timerStatusText" class="text-xs text-slate-500 mt-1">Ready for focused session</p>
          </div>

          <div class="grid grid-cols-3 gap-1.5 mb-3">
            <button type="button" data-minutes="25" data-label="Study 25m" class="timer-preset px-2 py-1.5 text-xs font-medium rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 transition">Study 25m</button>
            <button type="button" data-minutes="45" data-label="Work 45m" class="timer-preset px-2 py-1.5 text-xs font-medium rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 transition">Work 45m</button>
            <button type="button" data-minutes="60" data-label="Gym 60m" class="timer-preset px-2 py-1.5 text-xs font-medium rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 transition">Gym 60m</button>
          </div>

          <div class="flex items-center gap-2">
            <button id="timerToggleBtn" type="button" class="flex-1 inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold transition">
              <i data-lucide="play" class="w-3.5 h-3.5"></i>
              Start
            </button>
            <button id="timerResetBtn" type="button" class="px-3 py-2 rounded-xl border border-slate-200 hover:bg-slate-50 text-slate-700 text-xs font-semibold transition">
              Reset
            </button>
          </div>
        </div>

        <!-- Top 3 Priorities -->
        <div id="cardPriorities" class="mobile-panel-hidden bg-white border border-slate-200 rounded-2xl p-4 sm:p-5 shadow-sm">
          <div class="flex items-center justify-between mb-3">
            <div class="flex items-center gap-2">
              <i data-lucide="target" class="w-4 h-4 text-slate-600"></i>
              <h2 class="text-sm font-semibold text-slate-900">Top Priorities</h2>
            </div>
            <span class="text-xs text-slate-400">Max 3</span>
          </div>
          <div id="prioritiesList" class="space-y-2 mb-3">
            <!-- Populated by JS -->
          </div>
          <form id="priorityForm" class="flex gap-2">
            <input id="priorityInput" type="text" maxlength="80" placeholder="Add a key priority..." class="flex-1 text-sm px-3 py-1.5 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-slate-900/10" />
            <button type="submit" class="px-3 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-semibold transition">Add</button>
          </form>
        </div>

        <!-- Time Allocation Breakdown -->
        <div id="cardBreakdown" class="mobile-panel-hidden bg-white border border-slate-200 rounded-2xl p-4 sm:p-5 shadow-sm">
          <div class="flex items-center justify-between mb-3">
            <div class="flex items-center gap-2">
              <i data-lucide="pie-chart" class="w-4 h-4 text-slate-600"></i>
              <h2 class="text-sm font-semibold text-slate-900">Time Breakdown</h2>
            </div>
            <span id="totalHoursLabel" class="text-xs font-semibold text-slate-700">0h planned</span>
          </div>
          <div id="allocationBar" class="w-full h-3 rounded-full bg-slate-100 overflow-hidden flex mb-3"></div>
          <div id="allocationLegend" class="space-y-2 text-xs">
            <!-- Populated by JS -->
          </div>
        </div>

        <!-- Daily Notes -->
        <div id="cardNotes" class="mobile-panel-hidden bg-white border border-slate-200 rounded-2xl p-4 sm:p-5 shadow-sm">
          <div class="flex items-center justify-between mb-2">
            <div class="flex items-center gap-2">
              <i data-lucide="notebook-pen" class="w-4 h-4 text-slate-600"></i>
              <h2 class="text-sm font-semibold text-slate-900">Daily Notes</h2>
            </div>
            <span id="notesSavedIndicator" class="text-[11px] text-slate-400">Auto-saved</span>
          </div>
          <textarea id="dailyNotes" rows="3" placeholder="Jot down workout PRs, study takeaways, packing reminders, or work notes..." class="w-full text-sm text-slate-700 bg-slate-50 border border-slate-200 rounded-xl p-3 focus:outline-none focus:ring-2 focus:ring-slate-900/10 resize-none"></textarea>
        </div>
      </aside>
    </div>
  </div>

  <!-- Add / Edit Block Modal -->
  <div id="blockModal" class="fixed inset-0 z-50 hidden items-end sm:items-center justify-center bg-slate-900/40 backdrop-blur-xs sm:p-4">
    <div class="bg-white rounded-t-2xl sm:rounded-2xl border border-slate-200 shadow-xl w-full max-w-md max-h-[90vh] overflow-y-auto">
      <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
        <h3 id="modalTitle" class="text-base font-semibold text-slate-900">Add Time Block</h3>
        <button id="closeModalBtn" type="button" class="p-1 rounded-lg hover:bg-slate-100 text-slate-500">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>
      <form id="blockForm" class="p-5 space-y-4">
        <input type="hidden" id="editBlockId" />
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1.5">Category</label>
          <div class="grid grid-cols-2 sm:grid-cols-3 gap-2" id="modalCategoryGrid">
            <!-- Populated by JS -->
          </div>
        </div>

        <div>
          <label for="blockTitle" class="block text-xs font-semibold text-slate-700 mb-1">Title</label>
          <input id="blockTitle" type="text" required maxlength="90" placeholder="e.g., Deep Work: Project Spec" class="w-full text-base sm:text-sm px-3 py-2.5 sm:py-2 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-slate-900/15" />
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="blockStart" class="block text-xs font-semibold text-slate-700 mb-1">Start Time</label>
            <input id="blockStart" type="time" required class="w-full text-base sm:text-sm px-3 py-2.5 sm:py-2 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-slate-900/15" />
          </div>
          <div>
            <label for="blockEnd" class="block text-xs font-semibold text-slate-700 mb-1">End Time</label>
            <input id="blockEnd" type="time" required class="w-full text-base sm:text-sm px-3 py-2.5 sm:py-2 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-slate-900/15" />
          </div>
        </div>

        <div>
          <label for="blockNotes" class="block text-xs font-semibold text-slate-700 mb-1">Details / Notes <span class="text-slate-400 font-normal">(optional)</span></label>
          <input id="blockNotes" type="text" maxlength="140" placeholder="e.g., Upper body push day, Chapter 4, Metro commute" class="w-full text-base sm:text-sm px-3 py-2.5 sm:py-2 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-slate-900/15" />
        </div>

        <p id="formError" class="text-xs text-rose-600 hidden"></p>

        <div class="flex items-center justify-end gap-2 pt-2">
          <button id="cancelModalBtn" type="button" class="px-4 py-2 rounded-xl border border-slate-200 hover:bg-slate-50 text-slate-700 text-sm font-medium transition">Cancel</button>
          <button type="submit" class="px-4 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold transition">Save Block</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Mobile Floating Add Button -->
  <button id="mobileFabBtn" type="button" class="sm:hidden fixed bottom-20 right-4 z-40 w-13 h-13 px-4 py-3 rounded-full bg-slate-900 hover:bg-slate-800 text-white shadow-lg flex items-center gap-1.5 text-sm font-semibold active:scale-95 transition" aria-label="Add Time Block">
    <i data-lucide="plus" class="w-5 h-5"></i>
    <span>Add</span>
  </button>

  <!-- Mobile Bottom Navigation -->
  <nav id="mobileBottomNav" class="lg:hidden fixed bottom-0 inset-x-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 px-2 py-1.5 flex items-center justify-around">
    <button type="button" data-mview="schedule" class="mnav-btn flex flex-col items-center gap-0.5 px-3 py-1 rounded-xl text-slate-900 font-semibold">
      <i data-lucide="calendar-days" class="w-5 h-5"></i>
      <span class="text-[11px]">Schedule</span>
    </button>
    <button type="button" data-mview="timer" class="mnav-btn flex flex-col items-center gap-0.5 px-3 py-1 rounded-xl text-slate-400 font-medium">
      <i data-lucide="timer" class="w-5 h-5"></i>
      <span class="text-[11px]">Timer</span>
    </button>
    <button type="button" data-mview="focus" class="mnav-btn flex flex-col items-center gap-0.5 px-3 py-1 rounded-xl text-slate-400 font-medium">
      <i data-lucide="target" class="w-5 h-5"></i>
      <span class="text-[11px]">Focus</span>
    </button>
    <button type="button" data-mview="stats" class="mnav-btn flex flex-col items-center gap-0.5 px-3 py-1 rounded-xl text-slate-400 font-medium">
      <i data-lucide="pie-chart" class="w-5 h-5"></i>
      <span class="text-[11px]">Stats</span>
    </button>
  </nav>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-20 lg:bottom-5 left-1/2 -translate-x-1/2 lg:left-auto lg:translate-x-0 lg:right-5 z-50 hidden px-4 py-2.5 rounded-xl bg-slate-900 text-white text-xs font-medium shadow-lg whitespace-nowrap"></div>

  <script>
    const CATEGORIES = {
      work: {
        id: 'work',
        label: 'Work',
        icon: 'briefcase',
        bg: 'bg-blue-50',
        text: 'text-blue-700',
        border: 'border-blue-200',
        bar: 'bg-blue-500',
        dot: 'bg-blue-500'
      },
      daily: {
        id: 'daily',
        label: 'Daily Activities',
        icon: 'sun',
        bg: 'bg-amber-50',
        text: 'text-amber-700',
        border: 'border-amber-200',
        bar: 'bg-amber-500',
        dot: 'bg-amber-500'
      },
      travel: {
        id: 'travel',
        label: 'Travel',
        icon: 'navigation',
        bg: 'bg-teal-50',
        text: 'text-teal-700',
        border: 'border-teal-200',
        bar: 'bg-teal-500',
        dot: 'bg-teal-500'
      },
      study: {
        id: 'study',
        label: 'Study Sessions',
        icon: 'book-open',
        bg: 'bg-violet-50',
        text: 'text-violet-700',
        border: 'border-violet-200',
        bar: 'bg-violet-500',
        dot: 'bg-violet-500'
      },
      gym: {
        id: 'gym',
        label: 'Gym',
        icon: 'dumbbell',
        bg: 'bg-emerald-50',
        text: 'text-emerald-700',
        border: 'border-emerald-200',
        bar: 'bg-emerald-500',
        dot: 'bg-emerald-500'
      }
    };

    const TEMPLATES = {
      workday: {
        blocks: [
          { category: 'daily', start: '06:30', end: '07:30', title: 'Morning Routine & Breakfast', notes: 'Hydrate, stretch, high-protein breakfast' },
          { category: 'gym', start: '07:30', end: '08:30', title: 'Morning Gym Workout', notes: 'Strength training + 15m incline walk' },
          { category: 'travel', start: '08:45', end: '09:30', title: 'Morning Commute', notes: 'Transit to office / podcast' },
          { category: 'work', start: '09:30', end: '12:30', title: 'Deep Work Block', notes: 'Top-priority deliverables & focused execution' },
          { category: 'daily', start: '12:30', end: '13:30', title: 'Lunch & Short Walk', notes: 'Step away from screens' },
          { category: 'work', start: '13:30', end: '17:00', title: 'Meetings, Reviews & Admin', notes: 'Team syncs, emails, wrap up daily tasks' },
          { category: 'travel', start: '17:00', end: '17:45', title: 'Evening Commute Home', notes: 'Decompress on the way back' },
          { category: 'study', start: '18:30', end: '19:45', title: 'Evening Study Session', notes: 'Active recall, notes, and practice problems' },
          { category: 'daily', start: '20:00', end: '22:00', title: 'Dinner, Chores & Wind Down', notes: 'Prep tomorrow’s bag & lights out by 22:30' }
        ],
        priorities: [
          { text: 'Finish primary work deliverable before lunch', done: false },
          { text: 'Complete 45m+ gym session', done: false },
          { text: '75m uninterrupted study session', done: false }
        ]
      },
      study_gym: {
        blocks: [
          { category: 'daily', start: '07:30', end: '08:30', title: 'Slow Morning & Coffee', notes: 'Healthy breakfast & sunlight' },
          { category: 'study', start: '09:00', end: '11:30', title: 'Deep Study Session I', notes: 'Core concepts + practice set' },
          { category: 'travel', start: '11:45', end: '12:15', title: 'Travel to Gym', notes: 'Walk or quick ride' },
          { category: 'gym', start: '12:15', end: '13:30', title: 'Full-Body Gym & Mobility', notes: 'Compound lifts + core' },
          { category: 'daily', start: '14:00', end: '15:30', title: 'Lunch, Groceries & Errands', notes: 'Meal prep for the week' },
          { category: 'study', start: '16:00', end: '18:00', title: 'Deep Study Session II', notes: 'Review flashcards & summary notes' },
          { category: 'work', start: '18:15', end: '19:00', title: 'Weekly Work Planning', notes: 'Inbox zero & set Monday priorities' },
          { category: 'daily', start: '19:30', end: '22:00', title: 'Dinner & Relaxation', notes: 'Reading, family time, early rest' }
        ],
        priorities: [
          { text: 'Complete two focused study blocks', done: false },
          { text: 'Hit full-body gym & mobility session', done: false },
          { text: 'Prep groceries and Monday work list', done: false }
        ]
      },
      travel_day: {
        blocks: [
          { category: 'daily', start: '06:00', end: '07:00', title: 'Final Packing & Breakfast', notes: 'Check ID, chargers, tickets, water' },
          { category: 'travel', start: '07:00', end: '08:30', title: 'Transit to Station / Airport', notes: 'Allow 30m traffic buffer' },
          { category: 'travel', start: '09:00', end: '12:00', title: 'Main Transit Leg', notes: 'Flight / train / drive' },
          { category: 'study', start: '10:00', end: '11:15', title: 'Offline Study on the Go', notes: 'Downloaded readings or flashcards' },
          { category: 'work', start: '13:00', end: '15:00', title: 'Remote Work Check-In', notes: 'Urgent messages & status updates' },
          { category: 'gym', start: '17:30', end: '18:15', title: 'Hotel Gym / Bodyweight Session', notes: 'Shake off travel stiffness' },
          { category: 'daily', start: '19:00', end: '21:30', title: 'Dinner & Settle In', notes: 'Unpack essentials & hydrate' }
        ],
        priorities: [
          { text: 'Arrive at departure gate with 30m buffer', done: false },
          { text: 'Complete offline study reading during transit', done: false },
          { text: 'Quick 45m movement/gym session after arrival', done: false }
        ]
      },
      empty: {
        blocks: [],
        priorities: []
      }
    };

    const STORAGE_PREFIX = 'everyday_planner_v1_';

    function getLocalDateString(date = new Date()) {
      const y = date.getFullYear();
      const m = String(date.getMonth() + 1).padStart(2, '0');
      const d = String(date.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function uid() {
      return 'blk_' + Math.random().toString(36).slice(2, 9);
    }

    function parseMinutes(hhmm) {
      const [h, m] = (hhmm || '00:00').split(':').map(Number);
      return (h || 0) * 60 + (m || 0);
    }

    function formatDuration(mins) {
      if (mins <= 0) return '0m';
      const h = Math.floor(mins / 60);
      const m = mins % 60;
      if (h && m) return `${h}h ${m}m`;
      if (h) return `${h}h`;
      return `${m}m`;
    }

    function formatHours(mins) {
      const h = mins / 60;
      return h === 0 ? '0h' : (Number.isInteger(h) ? `${h}h` : `${h.toFixed(1)}h`);
    }

    // App State
    let currentDate = getLocalDateString();
    let activeFilter = 'all';
    let modalSelectedCategory = 'work';
    let dayData = { blocks: [], priorities: [], notes: '' };

    // Timer State
    let timerSeconds = 25 * 60;
    let timerInitialSeconds = 25 * 60;
    let timerInterval = null;
    let timerRunning = false;

    function loadDay(dateStr) {
      currentDate = dateStr;
      document.getElementById('datePicker').value = dateStr;
      let raw = null;
      try {
        raw = localStorage.getItem(STORAGE_PREFIX + dateStr);
      } catch (e) {
        raw = null;
      }

      if (raw) {
        try {
          dayData = JSON.parse(raw);
        } catch (e) {
          dayData = null;
        }
      }

      if (!raw || !dayData) {
        const tpl = TEMPLATES.workday;
        dayData = {
          blocks: tpl.blocks.map(b => ({ ...b, id: uid(), done: false })),
          priorities: tpl.priorities.map(p => ({ ...p, id: uid() })),
          notes: ''
        };
        saveDay();
      }
      renderAll();
    }

    function saveDay() {
      try {
        localStorage.setItem(STORAGE_PREFIX + currentDate, JSON.stringify(dayData));
      } catch (e) {
        // Ignore storage quota / sandbox errors
      }
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.remove('hidden');
      clearTimeout(el._t);
      el._t = setTimeout(() => el.classList.add('hidden'), 2200);
    }

    function renderSummaryCards() {
      const container = document.getElementById('summaryCards');
      const totalBlocks = dayData.blocks.length;
      const doneBlocks = dayData.blocks.filter(b => b.done).length;
      const totalMins = dayData.blocks.reduce((acc, b) => acc + Math.max(0, parseMinutes(b.end) - parseMinutes(b.start)), 0);

      let html = `
        <div class="min-w-[125px] sm:min-w-0 snap-start shrink-0 bg-white border border-slate-200 rounded-2xl p-3 sm:p-3.5 shadow-sm">
          <div class="flex items-center justify-between text-xs text-slate-500 mb-1">
            <span>Overall</span>
            <i data-lucide="check-circle-2" class="w-4 h-4 text-slate-700"></i>
          </div>
          <div class="text-lg font-bold text-slate-900">${doneBlocks}/${totalBlocks}</div>
          <div class="text-[11px] text-slate-400">${formatHours(totalMins)} planned</div>
        </div>
      `;

      Object.values(CATEGORIES).forEach(cat => {
        const items = dayData.blocks.filter(b => b.category === cat.id);
        const done = items.filter(b => b.done).length;
        const mins = items.reduce((acc, b) => acc + Math.max(0, parseMinutes(b.end) - parseMinutes(b.start)), 0);
        html += `
          <button type="button" data-filter="${cat.id}" class="summary-cat-btn min-w-[130px] sm:min-w-0 snap-start shrink-0 text-left bg-white border ${activeFilter === cat.id ? 'border-slate-900 ring-1 ring-slate-900' : 'border-slate-200'} hover:border-slate-300 rounded-2xl p-3 sm:p-3.5 shadow-sm transition">
            <div class="flex items-center justify-between text-xs text-slate-500 mb-1">
              <span class="truncate font-medium">${cat.label}</span>
              <span class="p-1 rounded-lg ${cat.bg} ${cat.text}">
                <i data-lucide="${cat.icon}" class="w-3.5 h-3.5"></i>
              </span>
            </div>
            <div class="text-lg font-bold text-slate-900">${formatHours(mins)}</div>
            <div class="text-[11px] text-slate-400">${done}/${items.length} blocks</div>
          </button>
        `;
      });

      container.innerHTML = html;
      container.querySelectorAll('.summary-cat-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const f = btn.getAttribute('data-filter');
          activeFilter = activeFilter === f ? 'all' : f;
          renderAll();
        });
      });
    }

    function renderCategoryTabs() {
      const container = document.getElementById('categoryTabs');
      const tabs = [{ id: 'all', label: 'All' }, ...Object.values(CATEGORIES)];
      container.innerHTML = tabs.map(t => {
        const active = activeFilter === t.id;
        return `
          <button type="button" data-tab="${t.id}" class="cat-tab px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition ${active ? 'tab-active' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'}">
            ${t.label}
          </button>
        `;
      }).join('');

      container.querySelectorAll('.cat-tab').forEach(btn => {
        btn.addEventListener('click', () => {
          activeFilter = btn.getAttribute('data-tab');
          renderAll();
        });
      });
    }

    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function renderSchedule() {
      const list = document.getElementById('scheduleList');
      const sorted = [...dayData.blocks].sort((a, b) => parseMinutes(a.start) - parseMinutes(b.start));
      const filtered = activeFilter === 'all' ? sorted : sorted.filter(b => b.category === activeFilter);

      const doneCount = filtered.filter(b => b.done).length;
      document.getElementById('completionLabel').textContent = `${doneCount}/${filtered.length} completed`;

      if (filtered.length === 0) {
        list.innerHTML = `
          <div class="py-14 px-6 text-center">
            <div class="w-11 h-11 rounded-2xl bg-slate-100 text-slate-400 flex items-center justify-center mx-auto mb-3">
              <i data-lucide="calendar-plus" class="w-5 h-5"></i>
            </div>
            <p class="text-sm font-semibold text-slate-700">No blocks in this view</p>
            <p class="text-xs text-slate-400 mt-1">Click "Add Block" or choose a template above to fill your day.</p>
          </div>
        `;
        return;
      }

      list.innerHTML = filtered.map(blk => {
        const cat = CATEGORIES[blk.category] || CATEGORIES.daily;
        const dur = Math.max(0, parseMinutes(blk.end) - parseMinutes(blk.start));
        return `
          <div class="group flex items-start gap-3 sm:gap-3.5 px-3.5 sm:px-6 py-3.5 sm:py-4 hover:bg-slate-50/80 transition ${blk.done ? 'opacity-60' : ''}">
            <button type="button" data-toggle="${blk.id}" class="mt-0.5 w-6 h-6 sm:w-5 sm:h-5 rounded-md border flex items-center justify-center shrink-0 transition ${blk.done ? 'bg-slate-900 border-slate-900 text-white' : 'border-slate-300 bg-white hover:border-slate-500'}" aria-label="Toggle block completion">
              ${blk.done ? '<i data-lucide="check" class="w-3.5 h-3.5"></i>' : ''}
            </button>

            <div class="hidden sm:block w-28 shrink-0">
              <div class="text-xs font-semibold text-slate-800 tabular-nums">${escapeHtml(blk.start)} – ${escapeHtml(blk.end)}</div>
              <div class="text-[11px] text-slate-400 mt-0.5">${formatDuration(dur)}</div>
            </div>

            <div class="flex-1 min-w-0">
              <div class="flex flex-wrap items-center gap-1.5 sm:gap-2 mb-1">
                <span class="sm:hidden text-[11px] font-semibold text-slate-600 tabular-nums">${escapeHtml(blk.start)}–${escapeHtml(blk.end)} · ${formatDuration(dur)}</span>
                <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-lg text-[11px] font-semibold ${cat.bg} ${cat.text}">
                  <i data-lucide="${cat.icon}" class="w-3 h-3"></i>
                  ${cat.label}
                </span>
              </div>
              <h3 class="text-sm font-semibold text-slate-900 leading-snug ${blk.done ? 'line-through text-slate-500' : ''}">${escapeHtml(blk.title)}</h3>
              ${blk.notes ? `<p class="text-xs text-slate-500 leading-relaxed mt-0.5">${escapeHtml(blk.notes)}</p>` : ''}
            </div>

            <div class="flex items-center gap-0.5 sm:gap-1 opacity-100 sm:opacity-0 sm:group-hover:opacity-100 transition shrink-0">
              <button type="button" data-edit="${blk.id}" class="p-2 sm:p-1.5 rounded-lg hover:bg-slate-200/70 text-slate-500 hover:text-slate-800 transition" title="Edit">
                <i data-lucide="pencil" class="w-4 h-4 sm:w-3.5 sm:h-3.5"></i>
              </button>
              <button type="button" data-delete="${blk.id}" class="p-2 sm:p-1.5 rounded-lg hover:bg-rose-50 text-slate-400 hover:text-rose-600 transition" title="Delete">
                <i data-lucide="trash-2" class="w-4 h-4 sm:w-3.5 sm:h-3.5"></i>
              </button>
            </div>
          </div>
        `;
      }).join('');

      list.querySelectorAll('[data-toggle]').forEach(btn => {
        btn.addEventListener('click', () => {
          const id = btn.getAttribute('data-toggle');
          const item = dayData.blocks.find(b => b.id === id);
          if (item) {
            item.done = !item.done;
            saveDay();
            renderAll();
          }
        });
      });

      list.querySelectorAll('[data-edit]').forEach(btn => {
        btn.addEventListener('click', () => {
          openModal(btn.getAttribute('data-edit'));
        });
      });

      list.querySelectorAll('[data-delete]').forEach(btn => {
        btn.addEventListener('click', () => {
          const id = btn.getAttribute('data-delete');
          dayData.blocks = dayData.blocks.filter(b => b.id !== id);
          saveDay();
          renderAll();
          showToast('Block removed');
        });
      });
    }

    function renderPriorities() {
      const container = document.getElementById('prioritiesList');
      if (dayData.priorities.length === 0) {
        container.innerHTML = `<p class="text-xs text-slate-400 italic">No priorities set yet.</p>`;
        return;
      }

      container.innerHTML = dayData.priorities.map(p => `
        <div class="flex items-center gap-2.5 bg-slate-50 border border-slate-100 rounded-xl px-3 py-2">
          <button type="button" data-ptoggle="${p.id}" class="w-4 h-4 rounded border flex items-center justify-center shrink-0 ${p.done ? 'bg-slate-900 border-slate-900 text-white' : 'border-slate-300 bg-white'}">
            ${p.done ? '<i data-lucide="check" class="w-3 h-3"></i>' : ''}
          </button>
          <span class="flex-1 text-xs font-medium ${p.done ? 'line-through text-slate-400' : 'text-slate-700'}">${escapeHtml(p.text)}</span>
          <button type="button" data-pdel="${p.id}" class="text-slate-400 hover:text-rose-600">
            <i data-lucide="x" class="w-3.5 h-3.5"></i>
          </button>
        </div>
      `).join('');

      container.querySelectorAll('[data-ptoggle]').forEach(btn => {
        btn.addEventListener('click', () => {
          const p = dayData.priorities.find(x => x.id === btn.getAttribute('data-ptoggle'));
          if (p) {
            p.done = !p.done;
            saveDay();
            renderPriorities();
            lucide.createIcons();
          }
        });
      });

      container.querySelectorAll('[data-pdel]').forEach(btn => {
        btn.addEventListener('click', () => {
          const id = btn.getAttribute('data-pdel');
          dayData.priorities = dayData.priorities.filter(x => x.id !== id);
          saveDay();
          renderPriorities();
          lucide.createIcons();
        });
      });
    }

    function renderAllocation() {
      const bar = document.getElementById('allocationBar');
      const legend = document.getElementById('allocationLegend');
      const totalMins = dayData.blocks.reduce((acc, b) => acc + Math.max(0, parseMinutes(b.end) - parseMinutes(b.start)), 0);
      document.getElementById('totalHoursLabel').textContent = `${formatHours(totalMins)} planned`;

      if (totalMins === 0) {
        bar.innerHTML = '';
        legend.innerHTML = `<p class="text-xs text-slate-400 italic">Add blocks to see your time split.</p>`;
        return;
      }

      let barHtml = '';
      let legHtml = '';
      Object.values(CATEGORIES).forEach(cat => {
        const mins = dayData.blocks
          .filter(b => b.category === cat.id)
          .reduce((acc, b) => acc + Math.max(0, parseMinutes(b.end) - parseMinutes(b.start)), 0);
        const pct = Math.round((mins / totalMins) * 100);
        if (mins > 0) {
          barHtml += `<div class="${cat.bar} h-full" style="width: ${(mins / totalMins) * 100}%"></div>`;
        }
        legHtml += `
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-2">
              <span class="w-2.5 h-2.5 rounded-full ${cat.dot}"></span>
              <span class="text-slate-600 font-medium">${cat.label}</span>
            </div>
            <span class="text-slate-800 font-semibold tabular-nums">${formatHours(mins)} <span class="text-slate-400 font-normal">(${pct}%)</span></span>
          </div>
        `;
      });

      bar.innerHTML = barHtml;
      legend.innerHTML = legHtml;
    }

    function renderNotes() {
      document.getElementById('dailyNotes').value = dayData.notes || '';
    }

    function renderAll() {
      renderSummaryCards();
      renderCategoryTabs();
      renderSchedule();
      renderPriorities();
      renderAllocation();
      renderNotes();
      lucide.createIcons();
    }

    // Modal Logic
    function renderModalCategories() {
      const grid = document.getElementById('modalCategoryGrid');
      grid.innerHTML = Object.values(CATEGORIES).map(cat => {
        const selected = modalSelectedCategory === cat.id;
        return `
          <button type="button" data-mcat="${cat.id}" class="flex items-center gap-1.5 px-2.5 py-2 rounded-xl border text-xs font-semibold transition ${selected ? `${cat.bg} ${cat.text} ${cat.border} ring-1 ring-current` : 'border-slate-200 text-slate-600 hover:bg-slate-50'}">
            <i data-lucide="${cat.icon}" class="w-3.5 h-3.5 shrink-0"></i>
            <span class="truncate">${cat.label}</span>
          </button>
        `;
      }).join('');

      grid.querySelectorAll('[data-mcat]').forEach(btn => {
        btn.addEventListener('click', () => {
          modalSelectedCategory = btn.getAttribute('data-mcat');
          renderModalCategories();
          lucide.createIcons();
        });
      });
    }

    function openModal(editId = null) {
      const modal = document.getElementById('blockModal');
      const err = document.getElementById('formError');
      err.classList.add('hidden');

      if (editId) {
        const blk = dayData.blocks.find(b => b.id === editId);
        if (!blk) return;
        document.getElementById('modalTitle').textContent = 'Edit Time Block';
        document.getElementById('editBlockId').value = blk.id;
        modalSelectedCategory = blk.category;
        document.getElementById('blockTitle').value = blk.title;
        document.getElementById('blockStart').value = blk.start;
        document.getElementById('blockEnd').value = blk.end;
        document.getElementById('blockNotes').value = blk.notes || '';
      } else {
        document.getElementById('modalTitle').textContent = 'Add Time Block';
        document.getElementById('editBlockId').value = '';
        modalSelectedCategory = activeFilter !== 'all' ? activeFilter : 'work';
        document.getElementById('blockTitle').value = '';
        document.getElementById('blockStart').value = '09:00';
        document.getElementById('blockEnd').value = '10:00';
        document.getElementById('blockNotes').value = '';
      }

      renderModalCategories();
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      lucide.createIcons();
    }

    function closeModal() {
      const modal = document.getElementById('blockModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // Timer Logic
    function updateTimerUI() {
      const m = String(Math.floor(timerSeconds / 60)).padStart(2, '0');
      const s = String(timerSeconds % 60).padStart(2, '0');
      document.getElementById('timerDisplay').textContent = `${m}:${s}`;
      const btn = document.getElementById('timerToggleBtn');
      btn.innerHTML = timerRunning
        ? '<i data-lucide="pause" class="w-3.5 h-3.5"></i> Pause'
        : '<i data-lucide="play" class="w-3.5 h-3.5"></i> Start';
      lucide.createIcons();
    }

    function playChime() {
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(660, ctx.currentTime);
        gain.gain.setValueAtTime(0.12, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.6);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.6);
      } catch (e) {
        // Audio blocked or unsupported
      }
    }

    // Mobile View Switcher
    function setMobileView(view) {
      const schedule = document.getElementById('panelSchedule');
      const timer = document.getElementById('cardTimer');
      const priorities = document.getElementById('cardPriorities');
      const breakdown = document.getElementById('cardBreakdown');
      const notes = document.getElementById('cardNotes');

      schedule.classList.toggle('mobile-panel-hidden', view !== 'schedule');
      timer.classList.toggle('mobile-panel-hidden', view !== 'timer');
      priorities.classList.toggle('mobile-panel-hidden', view !== 'focus');
      notes.classList.toggle('mobile-panel-hidden', view !== 'focus');
      breakdown.classList.toggle('mobile-panel-hidden', view !== 'stats');

      document.querySelectorAll('.mnav-btn').forEach(btn => {
        const active = btn.getAttribute('data-mview') === view;
        btn.classList.toggle('text-slate-900', active);
        btn.classList.toggle('font-semibold', active);
        btn.classList.toggle('text-slate-400', !active);
        btn.classList.toggle('font-medium', !active);
      });
    }

    document.querySelectorAll('.mnav-btn').forEach(btn => {
      btn.addEventListener('click', () => setMobileView(btn.getAttribute('data-mview')));
    });

    // Event Listeners
    document.getElementById('openAddModalBtn').addEventListener('click', () => openModal());
    document.getElementById('mobileFabBtn').addEventListener('click', () => openModal());
    document.getElementById('closeModalBtn').addEventListener('click', closeModal);
    document.getElementById('cancelModalBtn').addEventListener('click', closeModal);

    document.getElementById('blockForm').addEventListener('submit', e => {
      e.preventDefault();
      const editId = document.getElementById('editBlockId').value;
      const title = document.getElementById('blockTitle').value.trim();
      const start = document.getElementById('blockStart').value;
      const end = document.getElementById('blockEnd').value;
      const notes = document.getElementById('blockNotes').value.trim();
      const err = document.getElementById('formError');

      if (!title || parseMinutes(end) <= parseMinutes(start)) {
        err.textContent = 'End time must be after start time.';
        err.classList.remove('hidden');
        return;
      }

      if (editId) {
        const blk = dayData.blocks.find(b => b.id === editId);
        if (blk) {
          blk.category = modalSelectedCategory;
          blk.title = title;
          blk.start = start;
          blk.end = end;
          blk.notes = notes;
        }
        showToast('Block updated');
      } else {
        dayData.blocks.push({
          id: uid(),
          category: modalSelectedCategory,
          title,
          start,
          end,
          notes,
          done: false
        });
        showToast('Block added');
      }

      saveDay();
      closeModal();
      renderAll();
    });

    document.getElementById('priorityForm').addEventListener('submit', e => {
      e.preventDefault();
      const input = document.getElementById('priorityInput');
      const text = input.value.trim();
      if (!text) return;
      if (dayData.priorities.length >= 3) {
        showToast('Max 3 top priorities per day');
        return;
      }
      dayData.priorities.push({ id: uid(), text, done: false });
      input.value = '';
      saveDay();
      renderPriorities();
      lucide.createIcons();
    });

    document.getElementById('dailyNotes').addEventListener('input', e => {
      dayData.notes = e.target.value;
      saveDay();
    });

    document.getElementById('clearCompletedBtn').addEventListener('click', () => {
      const before = dayData.blocks.length;
      dayData.blocks = dayData.blocks.filter(b => !b.done);
      if (dayData.blocks.length !== before) {
        saveDay();
        renderAll();
        showToast('Cleared completed blocks');
      }
    });

    document.getElementById('templateSelect').addEventListener('change', e => {
      const val = e.target.value;
      if (!val || !TEMPLATES[val]) return;
      const tpl = TEMPLATES[val];
      dayData.blocks = tpl.blocks.map(b => ({ ...b, id: uid(), done: false }));
      dayData.priorities = tpl.priorities.map(p => ({ ...p, id: uid() }));
      saveDay();
      renderAll();
      e.target.value = '';
      showToast('Template applied');
    });

    document.getElementById('datePicker').addEventListener('change', e => {
      if (e.target.value) loadDay(e.target.value);
    });

    function shiftDate(days) {
      const [y, m, d] = currentDate.split('-').map(Number);
      const dt = new Date(y, m - 1, d + days);
      loadDay(getLocalDateString(dt));
    }

    document.getElementById('prevDayBtn').addEventListener('click', () => shiftDate(-1));
    document.getElementById('nextDayBtn').addEventListener('click', () => shiftDate(1));
    document.getElementById('todayBtn').addEventListener('click', () => loadDay(getLocalDateString()));

    document.querySelectorAll('.timer-preset').forEach(btn => {
      btn.addEventListener('click', () => {
        clearInterval(timerInterval);
        timerRunning = false;
        const mins = Number(btn.getAttribute('data-minutes'));
        const label = btn.getAttribute('data-label');
        timerInitialSeconds = mins * 60;
        timerSeconds = timerInitialSeconds;
        document.getElementById('timerModeBadge').textContent = label;
        document.getElementById('timerStatusText').textContent = 'Ready for focused session';
        updateTimerUI();
      });
    });

    document.getElementById('timerToggleBtn').addEventListener('click', () => {
      if (timerRunning) {
        clearInterval(timerInterval);
        timerRunning = false;
        document.getElementById('timerStatusText').textContent = 'Paused';
        updateTimerUI();
      } else {
        if (timerSeconds <= 0) timerSeconds = timerInitialSeconds;
        timerRunning = true;
        document.getElementById('timerStatusText').textContent = 'Session in progress...';
        clearInterval(timerInterval);
        timerInterval = setInterval(() => {
          if (timerSeconds > 0) {
            timerSeconds--;
            updateTimerUI();
          } else {
            clearInterval(timerInterval);
            timerRunning = false;
            document.getElementById('timerStatusText').textContent = 'Session complete!';
            playChime();
            showToast('Session timer finished!');
            updateTimerUI();
          }
        }, 1000);
        updateTimerUI();
      }
    });

    document.getElementById('timerResetBtn').addEventListener('click', () => {
      clearInterval(timerInterval);
      timerRunning = false;
      timerSeconds = timerInitialSeconds;
      document.getElementById('timerStatusText').textContent = 'Ready for focused session';
      updateTimerUI();
    });

    // Init
    loadDay(currentDate);
    updateTimerUI();
  </script>
</body>
</html>
