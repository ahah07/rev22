```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>요한계시록 암송 학습 아카이브</title>

    <!-- 공유 시 미리보기를 위한 메타태그 (사용자 제공 기준 유지) -->
    <meta property="og:type" content="website">
    <meta property="og:title" content="요한계시록 암송 학습 & 아케이드 게임">
    <meta property="og:description" content="계 1장~22장 목차 및 빈칸 채우기 암송 학습 · 타임어택 아케이드 게임">
    <meta name="twitter:card" content="summary">
    <meta name="twitter:title" content="요한계시록 암송 학습">
    <meta name="twitter:description" content="계 1장~22장 목차 및 빈칸 채우기 암송 학습 홈페이지">

    <!-- Tailwind CSS 로드 -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Noto Sans KR"', 'Inter', 'sans-serif'],
                        serif: ['"Noto Serif KR"', 'Georgia', 'serif'],
                    },
                    colors: {
                        paper: '#FAF8F5',
                        ink: '#292524',
                    }
                }
            }
        };
    </script>

    <!-- Google Fonts 로드 -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+KR:wght@400;500;600;700;900&family=Noto+Serif+KR:wght@400;600;700&display=swap" rel="stylesheet">

    <style>
        .blank-input {
            transition: background-color 0.2s ease, border-color 0.2s ease, color 0.2s ease;
            font-size: max(1rem, 1em);
        }
        .blank-input:focus {
            outline: none;
            box-shadow: 0 0 0 3px rgba(79, 70, 229, 0.25);
        }

        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
        .dark ::-webkit-scrollbar-thumb { background: #475569; }

        @keyframes slideUp {
            from { transform: translate(-50%, 100%); opacity: 0; }
            to { transform: translate(-50%, 0); opacity: 1; }
        }
        @keyframes fadeOut {
            from { opacity: 1; }
            to { opacity: 0; }
        }
        .toast-enter { animation: slideUp 0.25s ease-out forwards; }
        .toast-exit { animation: fadeOut 0.25s ease-in forwards; }

        @keyframes screenShake {
            0%, 100% { transform: translateX(0); }
            15%, 55% { transform: translateX(-10px); }
            35%, 75% { transform: translateX(10px); }
        }
        @keyframes redFlash {
            0% { background-color: rgba(244, 63, 94, 0.38); }
            100% { background-color: rgba(244, 63, 94, 0); }
        }
        @keyframes popHit {
            0% { transform: scale(1); }
            30% { transform: scale(1.04); }
            100% { transform: scale(1); }
        }
        .arcade-shake { animation: screenShake 0.4s cubic-bezier(.36,.07,.19,.97) both; }
        .arcade-pop { animation: popHit 0.3s ease-out; }
        .arcade-flash-overlay {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 60;
            opacity: 0;
        }
        .arcade-flash-overlay.active {
            opacity: 1;
            animation: redFlash 0.55s ease-out forwards;
        }
        .shatter-particle {
            position: fixed;
            pointer-events: none;
            z-index: 70;
            border-radius: 3px;
        }

        @keyframes sadDroop {
            0% { transform: translateY(-6px) rotate(0deg) scale(1); }
            25% { transform: translateY(0) rotate(-10deg) scale(0.98); }
            50% { transform: translateY(3px) rotate(8deg) scale(0.94); }
            100% { transform: translateY(8px) rotate(-6deg) scale(0.92); opacity: 0.9; }
        }
        @keyframes victoryBounce {
            0%, 100% { transform: translateY(0) scale(1); }
            30% { transform: translateY(-18px) scale(1.18) rotate(-6deg); }
            60% { transform: translateY(-8px) scale(1.1) rotate(6deg); }
        }
        .arcade-sad-droop { animation: sadDroop 1.4s ease-in-out forwards; }
        .arcade-victory-bounce { animation: victoryBounce 0.9s ease-in-out 2; }
    </style>
</head>
<body class="bg-paper text-ink dark:bg-slate-950 dark:text-slate-100 font-sans min-h-screen flex flex-col overflow-x-hidden transition-colors duration-200 selection:bg-indigo-200 dark:selection:bg-indigo-900">

    <!-- ================= 상단 고정 헤더 ================= -->
    <header class="sticky top-0 z-30 bg-white/90 dark:bg-slate-900/90 backdrop-blur-md border-b border-stone-200 dark:border-slate-800 shadow-sm">
        <div class="max-w-6xl mx-auto px-4 py-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
                <!-- 좌측: 홈 이동 버튼(학습 화면일 때) + 사이트/장 타이틀 -->
                <div class="flex items-center gap-2.5 min-w-0">
                    <button id="backHomeBtn" type="button" class="hidden shrink-0 inline-flex items-center gap-1 px-2.5 py-2 rounded-xl border border-stone-200 dark:border-slate-700 bg-stone-50 dark:bg-slate-800 hover:bg-stone-100 dark:hover:bg-slate-700 text-xs font-semibold text-stone-700 dark:text-slate-200 transition active:scale-95">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
                        </svg>
                        <span>목차</span>
                    </button>

                    <button id="logoHomeBtn" type="button" class="flex items-center gap-2.5 text-left min-w-0 group focus:outline-none">
                        <div class="w-9 h-9 rounded-xl bg-indigo-600 dark:bg-indigo-500 text-white flex items-center justify-center shadow-sm shrink-0 group-hover:scale-105 transition">
                            <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
                            </svg>
                        </div>
                        <div class="min-w-0">
                            <h1 id="headerTitle" class="text-sm sm:text-lg font-bold tracking-tight text-stone-900 dark:text-white leading-tight truncate">
                                요한계시록 암송 학습
                            </h1>
                            <p id="headerSubtitle" class="text-[11px] sm:text-xs text-stone-500 dark:text-slate-400 truncate">
                                계 1장 ~ 22장 목차 및 빈칸 채우기
                            </p>
                        </div>
                    </button>
                </div>

                <!-- 우측 유틸리티 버튼 -->
                <div class="flex items-center gap-1.5 shrink-0">
                    <div id="headerTimerBox" class="hidden items-center gap-1 px-2.5 py-1.5 rounded-lg bg-stone-100 dark:bg-slate-800 text-xs font-mono text-stone-600 dark:text-slate-300" title="학습 시간">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                        </svg>
                        <span id="timerDisplay">00:00</span>
                    </div>

                    <button id="toggleFontBtn" type="button" class="px-2.5 py-2 rounded-lg border border-stone-200 dark:border-slate-700 bg-white dark:bg-slate-800 hover:bg-stone-100 dark:hover:bg-slate-700 text-xs font-medium text-stone-700 dark:text-slate-200 transition active:scale-95">
                        명조체
                    </button>

                    <div id="fontSizeGroup" class="hidden items-center rounded-lg border border-stone-200 dark:border-slate-700 bg-white dark:bg-slate-800 overflow-hidden">
                        <button id="fontMinusBtn" type="button" class="px-2.5 py-2 hover:bg-stone-100 dark:hover:bg-slate-700 text-xs font-bold text-stone-600 dark:text-slate-300">가-</button>
                        <button id="fontPlusBtn" type="button" class="px-2.5 py-2 border-l border-stone-200 dark:border-slate-700 hover:bg-stone-100 dark:hover:bg-slate-700 text-xs font-bold text-stone-600 dark:text-slate-300">가+</button>
                    </div>

                    <button id="themeToggleBtn" type="button" class="p-2 rounded-lg border border-stone-200 dark:border-slate-700 bg-white dark:bg-slate-800 hover:bg-stone-100 dark:hover:bg-slate-700 text-stone-600 dark:text-amber-400 transition active:scale-95" title="화면 테마 전환" aria-label="화면 테마 전환">
                        <svg id="sunIcon" xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 hidden" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
                        </svg>
                        <svg id="moonIcon" xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
                        </svg>
                    </button>
                </div>
            </div>

            <!-- 실시간 현황 및 진행률 바 (시험보기 화면 전용) -->
            <div id="studyProgressRow" class="hidden mt-2.5 flex-wrap items-center gap-x-3 gap-y-1 text-xs">
                <div class="flex-1 min-w-[120px] h-2 bg-stone-200 dark:bg-slate-800 rounded-full overflow-hidden">
                    <div id="progressBar" class="h-full bg-indigo-500 transition-all duration-300 rounded-full" style="width: 0%;"></div>
                </div>
                <div class="flex items-center flex-wrap gap-x-2.5 gap-y-1 shrink-0 font-medium">
                    <span class="text-stone-600 dark:text-slate-300">입력 <strong id="filledCount" class="text-indigo-600 dark:text-indigo-400">0</strong>/<span id="totalBlankCount">25</span></span>
                    <span class="text-emerald-600 dark:text-emerald-400">정답 <strong id="correctCount">0</strong></span>
                    <span class="text-rose-600 dark:text-rose-400">오답 <strong id="wrongCount">0</strong></span>
                    <span class="text-amber-600 dark:text-amber-400">힌트 <strong id="hintUsedCount">0</strong></span>
                    <span class="text-sky-600 dark:text-sky-400">정답확인 <strong id="revealUsedCount">0</strong></span>
                </div>
            </div>
        </div>
    </header>

    <!-- ================= 홈 화면 (1~22장 목차 및 대시보드) ================= -->
    <main id="homeView" class="flex-1 max-w-6xl w-full mx-auto px-4 pt-6 pb-16 space-y-6">
        <!-- 히어로 섹션 -->
        <section class="relative overflow-hidden rounded-3xl border border-stone-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-6 sm:p-8 shadow-sm">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                <div class="lg:col-span-7 space-y-4">
                    <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-indigo-50 dark:bg-indigo-950/60 text-indigo-700 dark:text-indigo-300 border border-indigo-200/80 dark:border-indigo-800/70">
                        <span class="w-1.5 h-1.5 rounded-full bg-indigo-500"></span>
                        1~4분기 · 계 1장 ~ 22장 학습 홈페이지
                    </span>

                    <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight text-stone-900 dark:text-white leading-snug break-keep">
                        요한계시록 장별 빈칸 채우기 &amp; 아케이드 학습
                    </h2>

                    <p class="text-sm sm:text-base text-stone-600 dark:text-slate-300 leading-relaxed break-keep">
                        계 22장 빈칸 채우기와 제한시간 아케이드 게임을 기준으로 1년의 4개 분기(1분기~4분기)로 나눈 1~22장을 한곳에서 관리할 수 있습니다. 각 장의 제목은 입력해 주신 그대로 적용되어 있으며, 시험보기에서 <strong>쉬움 · 보통 · 어려움 · 서술</strong> 4단계 난이도와 랜덤 출제를 지원합니다.
                    </p>

                    <div class="flex flex-wrap items-center gap-2.5 pt-1">
                        <button id="heroStartRev22Btn" type="button" class="px-5 py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-700 dark:bg-indigo-500 dark:hover:bg-indigo-600 text-white text-sm font-bold shadow-md shadow-indigo-500/20 transition active:scale-95">
                            계 22장 학습하기
                        </button>
                        <button id="heroExamRev22Btn" type="button" class="px-5 py-3 rounded-2xl border border-indigo-200 dark:border-indigo-800 bg-indigo-50 dark:bg-indigo-950/60 hover:bg-indigo-100 dark:hover:bg-indigo-900/50 text-indigo-700 dark:text-indigo-300 text-sm font-bold transition active:scale-95">
                            계 22장 시험보기
                        </button>
                        <button id="heroArcadeRev22Btn" type="button" class="px-5 py-3 rounded-2xl border border-stone-200 dark:border-slate-700 bg-stone-50 dark:bg-slate-800 hover:bg-stone-100 dark:hover:bg-slate-700 text-stone-800 dark:text-slate-100 text-sm font-bold transition active:scale-95">
                            🎮 아케이드
                        </button>
                    </div>
                </div>

                <!-- 우측: 계 22장 실시간 진행률 요약 카드 -->
                <div class="lg:col-span-5">
                    <div class="rounded-2xl border border-stone-200 dark:border-slate-800 bg-paper dark:bg-slate-950/60 p-5 space-y-4">
                        <div class="flex items-start justify-between gap-3">
                            <div>
                                <span class="text-xs font-bold text-indigo-600 dark:text-indigo-400">4분기 · 계 22장 · 학습 가능</span>
                                <h3 class="mt-0.5 text-lg font-extrabold text-stone-900 dark:text-white leading-snug break-keep">
                                    생명나무가 있는 거룩한 성
                                </h3>
                            </div>
                            <span id="heroRev22Pct" class="px-2.5 py-1 rounded-xl bg-indigo-600 text-white text-xs font-black font-mono shrink-0">0%</span>
                        </div>

                        <div class="h-2.5 bg-stone-200 dark:bg-slate-800 rounded-full overflow-hidden">
                            <div id="heroRev22Bar" class="h-full bg-indigo-500 transition-all duration-300 rounded-full" style="width: 0%;"></div>
                        </div>

                        <div class="grid grid-cols-3 gap-2 text-center">
                            <div class="rounded-xl bg-white dark:bg-slate-900 border border-stone-200/80 dark:border-slate-800 py-2.5 px-2">
                                <span class="text-[11px] text-stone-500 dark:text-slate-400 block">입력 (쉬움)</span>
                                <strong id="heroRev22Filled" class="text-sm font-extrabold text-stone-900 dark:text-white font-mono">0/25</strong>
                            </div>
                            <div class="rounded-xl bg-white dark:bg-slate-900 border border-stone-200/80 dark:border-slate-800 py-2.5 px-2">
                                <span class="text-[11px] text-stone-500 dark:text-slate-400 block">정답 (쉬움)</span>
                                <strong id="heroRev22Correct" class="text-sm font-extrabold text-emerald-600 dark:text-emerald-400 font-mono">0</strong>
                            </div>
                            <div class="rounded-xl bg-white dark:bg-slate-900 border border-stone-200/80 dark:border-slate-800 py-2.5 px-2">
                                <span class="text-[11px] text-stone-500 dark:text-slate-400 block">최고점</span>
                                <strong id="heroRev22Best" class="text-sm font-extrabold text-amber-600 dark:text-amber-400 font-mono">-</strong>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 요약 지표 스트립 -->
        <section class="grid grid-cols-2 lg:grid-cols-4 gap-3">
            <div class="rounded-2xl border border-stone-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-4 shadow-sm">
                <span class="text-xs font-medium text-stone-500 dark:text-slate-400">전체 장 수</span>
                <p id="statTotalChapters" class="mt-1 text-xl font-black text-stone-900 dark:text-white font-mono">22장</p>
            </div>
            <div class="rounded-2xl border border-stone-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-4 shadow-sm">
                <span class="text-xs font-medium text-stone-500 dark:text-slate-400">학습 가능</span>
                <p id="statReadyChapters" class="mt-1 text-xl font-black text-indigo-600 dark:text-indigo-400 font-mono">7장</p>
            </div>
            <div class="rounded-2xl border border-stone-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-4 shadow-sm">
                <span class="text-xs font-medium text-stone-500 dark:text-slate-400">다음 제작 찜</span>
                <p id="statBookmarkedCount" class="mt-1 text-xl font-black text-amber-600 dark:text-amber-400 font-mono">0장</p>
            </div>
            <div class="rounded-2xl border border-stone-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-4 shadow-sm">
                <span class="text-xs font-medium text-stone-500 dark:text-slate-400">아케이드 최고점</span>
                <p id="statBestScore" class="mt-1 text-xl font-black text-emerald-600 dark:text-emerald-400 font-mono">-</p>
            </div>
        </section>

        <!-- 장별 목차 컨트롤 및 카드 그리드 -->
        <section class="space-y-4">
            <div class="rounded-2xl border border-stone-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-4 shadow-sm space-y-3">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div>
                        <h2 class="text-lg font-extrabold text-stone-900 dark:text-white">요한계시록 1장 ~ 22장 목차</h2>
                        <p class="text-xs text-stone-500 dark:text-slate-400 mt-0.5">
                            1년의 4개 분기별로 나눈 목차입니다. 계 1장은 두 제목을 한 카드에 합쳤고, 계 2장과 계 3장은 별도로 유지했습니다.
                        </p>
                    </div>
                    <div class="flex items-center gap-2">
                        <button id="copyAllTitlesBtn" type="button" class="px-3.5 py-2 rounded-xl border border-stone-200 dark:border-slate-700 bg-stone-50 dark:bg-slate-800 hover:bg-stone-100 dark:hover:bg-slate-700 text-xs font-semibold text-stone-700 dark:text-slate-200 transition active:scale-95 shrink-0">
                            전체 제목 복사
                        </button>
                    </div>
                </div>

                <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 pt-2 border-t border-stone-100 dark:border-slate-800">
                    <!-- 검색 입력 -->
                    <div class="relative w-full md:w-72">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-stone-400 absolute left-3 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.65a7 7 0 11-14 0 7 7 0 0114 0z" />
                        </svg>
                        <input id="chapterSearchInput" type="search" placeholder="장 번호 또는 제목 검색..." class="w-full pl-9 pr-3 py-2 rounded-xl border border-stone-200 dark:border-slate-700 bg-stone-50 dark:bg-slate-800 text-sm text-stone-800 dark:text-slate-100 placeholder:text-stone-400 focus:outline-none focus:ring-2 focus:ring-indigo-500/30 focus:border-indigo-500 transition">
                    </div>

                    <!-- 1년 분기별 필터 버튼 -->
                    <div id="chapterFilterRow" class="flex items-center gap-1.5 flex-wrap text-xs">
                        <button type="button" data-ch-filter="all" class="ch-filter-btn px-3 py-1.5 rounded-full font-semibold transition">전체 (22)</button>
                        <button type="button" data-ch-filter="ready" class="ch-filter-btn px-3 py-1.5 rounded-full font-semibold transition">학습 가능</button>
                        <button type="button" data-ch-filter="q1" class="ch-filter-btn px-3 py-1.5 rounded-full font-semibold transition">1분기(계 1~6장)</button>
                        <button type="button" data-ch-filter="q2" class="ch-filter-btn px-3 py-1.5 rounded-full font-semibold transition">2분기(계 7~12장)</button>
                        <button type="button" data-ch-filter="q3" class="ch-filter-btn px-3 py-1.5 rounded-full font-semibold transition">3분기(계 13~17장)</button>
                        <button type="button" data-ch-filter="q4" class="ch-filter-btn px-3 py-1.5 rounded-full font-semibold transition">4분기(계 18~22장)</button>
                        <button type="button" data-ch-filter="bookmark" class="ch-filter-btn px-3 py-1.5 rounded-full font-semibold transition">찜한 장</button>
                    </div>
                </div>
            </div>

            <!-- 분기별(1~4분기) 22장 카드 컨테이너 -->
            <div id="chapterGrid" class="space-y-6"></div>

            <!-- 검색 결과 없음 상태 -->
            <div id="chapterEmptyState" class="hidden text-center py-14 px-4 bg-white dark:bg-slate-900 rounded-2xl border border-dashed border-stone-300 dark:border-slate-700">
                <p class="text-sm font-semibold text-stone-700 dark:text-slate-200">조건에 맞는 장이 없습니다.</p>
                <button id="resetChapterFilterBtn" type="button" class="mt-3 px-4 py-2 rounded-xl bg-indigo-600 text-white text-xs font-semibold hover:bg-indigo-700 transition">
                    전체 목차 보기
                </button>
            </div>
        </section>

        <!-- 푸터 -->
        <footer class="pt-4 border-t border-stone-200/80 dark:border-slate-800 text-center text-xs text-stone-500 dark:text-slate-400 space-y-1">
            <p>각 장의 제목과 본문은 사용자가 직접 지정한 문구 그대로 표시됩니다.</p>
            <p>학습 기록, 찜한 장, 아케이드 최고점은 현재 브라우저(localStorage)에만 저장됩니다.</p>
        </footer>
    </main>

    <!-- ================= 학습/시험 화면 (장별 공통 엔진) ================= -->
    <main id="studyView" class="hidden flex-1 max-w-6xl w-full mx-auto px-4 pt-5 pb-28">
        <!-- 현재 장 헤더 바 -->
        <div class="mb-4 px-1 flex flex-wrap items-start sm:items-center justify-between gap-2">
            <div class="flex items-start sm:items-center gap-2 min-w-0">
                <span id="studyChapterBadge" class="px-2.5 py-1 rounded-lg bg-indigo-100 dark:bg-indigo-900/60 text-indigo-700 dark:text-indigo-300 text-xs font-extrabold shrink-0">4분기 · 계 22장</span>
                <h2 id="studyChapterTitle" class="text-base sm:text-lg font-extrabold text-stone-900 dark:text-white break-keep">생명나무가 있는 거룩한 성</h2>
            </div>
            <span id="studyBestBadge" class="hidden px-2.5 py-1 rounded-full bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800/70 text-amber-700 dark:text-amber-300 text-xs font-bold shrink-0">
                최고점 0
            </span>
        </div>

        <!-- 학습하기 / 시험보기 상단 전환 탭 -->
        <div role="tablist" aria-label="학습 및 시험 전환" class="mb-4 inline-flex w-full sm:w-auto p-1 rounded-2xl bg-stone-200/70 dark:bg-slate-800/90 border border-stone-200/90 dark:border-slate-700/80 gap-1">
            <button id="tabStudyBtn" type="button" role="tab" aria-selected="true" class="flex-1 sm:flex-none px-5 py-2.5 rounded-xl text-sm font-bold transition active:scale-95 inline-flex items-center justify-center gap-1.5">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
                </svg>
                <span>학습하기</span>
            </button>
            <button id="tabExamBtn" type="button" role="tab" aria-selected="false" class="flex-1 sm:flex-none px-5 py-2.5 rounded-xl text-sm font-bold transition active:scale-95 inline-flex items-center justify-center gap-1.5">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4" />
                </svg>
                <span>시험보기</span>
            </button>
        </div>

        <!-- 학습하기 전용 영역 (빈칸 없는 전체 구절) -->
        <section id="studyReadingSection" class="hidden space-y-4">
            <div class="bg-white dark:bg-slate-900 rounded-2xl border border-stone-200 dark:border-slate-800 p-4 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div class="inline-flex p-1 rounded-xl bg-stone-100 dark:bg-slate-800 self-start gap-1">
                    <button id="readingModeCardBtn" type="button" class="px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition">
                        절별 카드 보기
                    </button>
                    <button id="readingModeFlowBtn" type="button" class="px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition">
                        이어서 읽기
                    </button>
                </div>

                <div class="flex flex-wrap items-center gap-3 text-xs sm:text-sm">
                    <label class="inline-flex items-center gap-2 cursor-pointer select-none">
                        <input id="readingHighlightToggle" type="checkbox" checked class="w-4 h-4 rounded text-indigo-600 border-stone-300 accent-indigo-600">
                        <span class="text-stone-700 dark:text-slate-300 font-medium">핵심 구절 강조</span>
                    </label>
                    <button id="readingCopyAllBtn" type="button" class="px-3 py-1.5 rounded-lg border border-stone-200 dark:border-slate-700 bg-stone-50 dark:bg-slate-800 hover:bg-stone-100 dark:hover:bg-slate-700 text-xs font-semibold text-stone-700 dark:text-slate-200 transition active:scale-95">
                        전체 본문 복사
                    </button>
                </div>
            </div>

            <!-- 전체 구절 렌더링 컨테이너 -->
            <div id="readingContentContainer" class="space-y-4"></div>

            <!-- 학습 완료 후 시험보기 이동 유도 카드 -->
            <div class="rounded-2xl border border-indigo-200/80 dark:border-indigo-800/70 bg-indigo-50/70 dark:bg-indigo-950/30 p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div>
                    <p class="text-sm font-extrabold text-indigo-900 dark:text-indigo-200">전체 구절 학습을 마치셨나요?</p>
                    <p class="text-xs text-indigo-700/90 dark:text-indigo-300/80 mt-0.5">시험보기 창에서 4단계 난이도(쉬움·보통·어려움·서술)와 아케이드 게임으로 바로 점검해 보세요.</p>
                </div>
                <button id="goToExamFromStudyBtn" type="button" class="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-bold shadow-sm transition active:scale-95 shrink-0">
                    시험보기로 이동 →
                </button>
            </div>
        </section>

        <!-- 시험보기 컨트롤 패널 (난이도 4단계 + 기존 모드 전환, 옵션, 필터) -->
        <section id="examControlPanel" class="bg-white dark:bg-slate-900 rounded-2xl border border-stone-200 dark:border-slate-800 p-4 mb-5 shadow-sm space-y-3.5">
            <!-- 난이도 선택 바 (쉬움 / 보통 / 어려움 / 서술 + 랜덤 다시 뽑기 & 순서 섞기) -->
            <div class="pb-3.5 border-b border-stone-100 dark:border-slate-800 flex flex-col lg:flex-row lg:items-center justify-between gap-3">
                <div class="flex flex-col sm:flex-row sm:items-center gap-2.5 min-w-0">
                    <span class="text-xs font-extrabold text-stone-500 dark:text-slate-400 shrink-0">시험 난이도</span>
                    <div id="difficultySelector" role="group" aria-label="시험 난이도 선택" class="grid grid-cols-2 sm:inline-flex gap-1 p-1 rounded-xl bg-stone-100 dark:bg-slate-800">
                        <button type="button" data-difficulty="easy" class="diff-btn px-3 py-2 rounded-lg text-xs font-bold transition active:scale-95 text-center whitespace-nowrap">
                            <span>쉬움</span>
                            <span class="ml-1 text-[10px] font-medium opacity-75">기존</span>
                        </button>
                        <button type="button" data-difficulty="normal" class="diff-btn px-3 py-2 rounded-lg text-xs font-bold transition active:scale-95 text-center whitespace-nowrap">
                            <span>보통</span>
                            <span class="ml-1 text-[10px] font-medium opacity-75">2~3개</span>
                        </button>
                        <button type="button" data-difficulty="hard" class="diff-btn px-3 py-2 rounded-lg text-xs font-bold transition active:scale-95 text-center whitespace-nowrap">
                            <span>어려움</span>
                            <span class="ml-1 text-[10px] font-medium opacity-75">4개</span>
                        </button>
                        <button type="button" data-difficulty="essay" class="diff-btn px-3 py-2 rounded-lg text-xs font-bold transition active:scale-95 text-center whitespace-nowrap">
                            <span>서술</span>
                            <span class="ml-1 text-[10px] font-medium opacity-75">전체</span>
                        </button>
                    </div>
                </div>

                <!-- 랜덤 배치 제어 버튼들 -->
                <div class="flex flex-wrap items-center gap-2">
                    <button id="rerollBlanksBtn" type="button" class="hidden inline-flex items-center gap-1.5 px-3 py-2 rounded-xl border border-indigo-200 dark:border-indigo-800 bg-indigo-50 dark:bg-indigo-950/60 hover:bg-indigo-100 dark:hover:bg-indigo-900/50 text-indigo-700 dark:text-indigo-300 text-xs font-bold transition active:scale-95">
                        <span>🎲 빈칸 다시 뽑기</span>
                    </button>
                    <button id="reshuffleOrderBtn" type="button" class="hidden inline-flex items-center gap-1 px-2.5 py-2 rounded-xl border border-stone-200 dark:border-slate-700 bg-stone-50 dark:bg-slate-800 hover:bg-stone-100 dark:hover:bg-slate-700 text-stone-700 dark:text-slate-200 text-xs font-semibold transition active:scale-95">
                        <span>🔀 다시 섞기</span>
                    </button>
                    <label class="inline-flex items-center gap-2 px-3 py-2 rounded-xl border border-stone-200 dark:border-slate-700 bg-stone-50 dark:bg-slate-800 cursor-pointer select-none text-xs">
                        <input id="randomOrderToggle" type="checkbox" class="w-3.5 h-3.5 rounded text-indigo-600 border-stone-300 accent-indigo-600">
                        <span class="text-stone-700 dark:text-slate-200 font-semibold">구절 순서 랜덤</span>
                    </label>
                </div>
            </div>

            <!-- 기존 보기 모드 전환 및 채점 옵션 -->
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
                <!-- 보기 모드 전환 탭 -->
                <div class="inline-flex p-1 rounded-xl bg-stone-100 dark:bg-slate-800 self-start flex-wrap gap-1">
                    <button id="modeAllBtn" type="button" class="px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition bg-white dark:bg-slate-700 text-indigo-600 dark:text-indigo-300 shadow-sm">
                        전체 목록 보기
                    </button>
                    <button id="modeSingleBtn" type="button" class="px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition text-stone-600 dark:text-slate-400 hover:text-stone-900 dark:hover:text-white">
                        한 구절씩 집중 보기
                    </button>
                    <button id="modeArcadeBtn" type="button" class="px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition text-stone-600 dark:text-slate-400 hover:text-stone-900 dark:hover:text-white">
                        🎮 아케이드 게임
                    </button>
                </div>

                <!-- 채점 옵션 토글 -->
                <div class="flex flex-wrap items-center gap-x-5 gap-y-2 text-xs sm:text-sm">
                    <label class="inline-flex items-center gap-2 cursor-pointer select-none">
                        <input id="ignoreSpacesToggle" type="checkbox" checked class="w-4 h-4 rounded text-indigo-600 border-stone-300 accent-indigo-600">
                        <span class="text-stone-700 dark:text-slate-300 font-medium">띄어쓰기 무시 채점</span>
                    </label>
                    <label class="inline-flex items-center gap-2 cursor-pointer select-none">
                        <input id="instantCheckToggle" type="checkbox" checked class="w-4 h-4 rounded text-indigo-600 border-stone-300 accent-indigo-600">
                        <span class="text-stone-700 dark:text-slate-300 font-medium">정답 시 자동 이동</span>
                    </label>
                    <label class="inline-flex items-center gap-2 cursor-pointer select-none">
                        <input id="showHintAllToggle" type="checkbox" class="w-4 h-4 rounded text-amber-500 border-stone-300 accent-amber-500">
                        <span class="text-stone-700 dark:text-slate-300 font-medium">전체 초성 힌트 보기</span>
                    </label>
                </div>
            </div>

            <!-- 전체 목록 모드일 때만 보이는 필터 & 도움말 -->
            <div id="filterRow" class="pt-3.5 border-t border-stone-100 dark:border-slate-800 flex flex-wrap items-center justify-between gap-2 text-xs">
                <div class="flex items-center gap-1.5 flex-wrap">
                    <span class="text-stone-400 mr-1">필터:</span>
                    <button type="button" data-filter="all" class="filter-btn px-2.5 py-1 rounded-full font-medium bg-indigo-50 dark:bg-indigo-950/60 text-indigo-700 dark:text-indigo-300 border border-indigo-200 dark:border-indigo-800 transition">전체 (21)</button>
                    <button type="button" data-filter="unsolved" class="filter-btn px-2.5 py-1 rounded-full font-medium bg-stone-50 dark:bg-slate-800 text-stone-600 dark:text-slate-400 border border-stone-200 dark:border-slate-700 transition">미완성</button>
                    <button type="button" data-filter="wrong" class="filter-btn px-2.5 py-1 rounded-full font-medium bg-stone-50 dark:bg-slate-800 text-stone-600 dark:text-slate-400 border border-stone-200 dark:border-slate-700 transition">오답 포함</button>
                </div>
                <p id="examDifficultyTip" class="text-stone-400 dark:text-slate-500">
                    Tip: 정답을 입력하면 자동으로 다음 빈칸으로 이동합니다.
                </p>
            </div>
        </section>

        <!-- 채점 결과 요약 배너 -->
        <div id="resultBanner" class="hidden mb-5 rounded-2xl p-4 sm:p-5 border shadow-sm transition-all">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div>
                    <h2 id="bannerTitle" class="text-lg font-bold"></h2>
                    <p id="bannerDesc" class="text-sm mt-0.5 opacity-90"></p>
                    <p id="bannerUsageLog" class="text-xs mt-1.5 opacity-80"></p>
                </div>
                <div class="flex flex-wrap items-center gap-2">
                    <button id="bannerRerollBtn" type="button" class="hidden px-3.5 py-2 rounded-xl bg-indigo-600 text-white text-xs sm:text-sm font-semibold hover:bg-indigo-700 transition shadow-sm">
                        🎲 새 랜덤으로 풀기
                    </button>
                    <button id="retryWrongBtn" type="button" class="px-3.5 py-2 rounded-xl bg-white/90 dark:bg-slate-900/90 text-stone-800 dark:text-slate-100 border border-black/10 dark:border-white/10 text-xs sm:text-sm font-semibold hover:bg-white dark:hover:bg-slate-800 transition shadow-sm">
                        오답·빈칸만 다시 풀기
                    </button>
                    <button id="copyResultBtn" type="button" class="px-3.5 py-2 rounded-xl bg-white/90 dark:bg-slate-900/90 text-stone-800 dark:text-slate-100 border border-black/10 dark:border-white/10 text-xs sm:text-sm font-semibold hover:bg-white dark:hover:bg-slate-800 transition shadow-sm">
                        결과 복사
                    </button>
                </div>
            </div>
        </div>

        <!-- 문제 목록 컨테이너 -->
        <div id="quizContainer" class="space-y-4"></div>

        <!-- 아케이드 게임 전용 컨테이너 -->
        <section id="arcadeContainer" class="hidden">
            <!-- 시작 화면 -->
            <div id="arcadeStartScreen" class="bg-white dark:bg-slate-900 rounded-3xl border border-stone-200 dark:border-slate-800 p-8 sm:p-12 text-center shadow-lg">
                <div class="w-16 h-16 mx-auto mb-4 rounded-2xl bg-gradient-to-br from-indigo-500 to-purple-600 text-white flex items-center justify-center text-3xl shadow-lg">
                    🎮
                </div>
                <span id="arcadeDiffBadge" class="inline-block mb-2 px-3 py-1 rounded-full text-xs font-extrabold bg-emerald-100 dark:bg-emerald-900/60 text-emerald-700 dark:text-emerald-300">쉬움 · 기존 빈칸</span>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-stone-900 dark:text-white tracking-tight">아케이드 타임어택</h2>
                <p id="arcadeStartDesc" class="mt-2 text-sm sm:text-base text-stone-600 dark:text-slate-400 max-w-md mx-auto">
                    랜덤으로 나오는 구절의 빈칸을 제한 시간 안에 채워 부숴버리세요!<br>
                    연속 정답 시 <strong>콤보 보너스</strong>가 쌓입니다.
                </p>

                <div id="arcadeTimeBtnGroup" class="mt-6 flex items-center justify-center gap-2 flex-wrap">
                    <span class="text-xs font-semibold text-stone-500 dark:text-slate-400 mr-1">제한 시간:</span>
                    <button type="button" data-arcade-time="20" class="arcade-time-btn px-3.5 py-1.5 rounded-full text-xs font-bold border border-stone-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-stone-700 dark:text-slate-300 transition">여유 (20초)</button>
                    <button type="button" data-arcade-time="15" class="arcade-time-btn px-3.5 py-1.5 rounded-full text-xs font-bold border border-indigo-500 bg-indigo-600 text-white transition">보통 (15초)</button>
                    <button type="button" data-arcade-time="10" class="arcade-time-btn px-3.5 py-1.5 rounded-full text-xs font-bold border border-stone-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-stone-700 dark:text-slate-300 transition">스피드 (10초)</button>
                </div>

                <button id="arcadeStartBtn" type="button" class="mt-8 px-10 py-4 rounded-2xl bg-gradient-to-r from-indigo-600 to-purple-600 hover:from-indigo-500 hover:to-purple-500 text-white text-lg font-extrabold shadow-xl shadow-indigo-500/25 transition active:scale-95">
                    게임 시작하기 🔥
                </button>
            </div>

            <!-- 플레이 화면 -->
            <div id="arcadePlayScreen" class="hidden space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-3 bg-white dark:bg-slate-900 rounded-2xl border border-stone-200 dark:border-slate-800 px-5 py-3 shadow-sm">
                    <div class="flex items-center gap-4">
                        <div>
                            <span class="text-[11px] font-semibold text-stone-400 uppercase block">SCORE</span>
                            <span id="arcadeScore" class="text-xl font-black text-indigo-600 dark:text-indigo-400 font-mono">0</span>
                        </div>
                        <div class="h-8 w-px bg-stone-200 dark:bg-slate-800"></div>
                        <div>
                            <span class="text-[11px] font-semibold text-stone-400 uppercase block">COMBO</span>
                            <span id="arcadeCombo" class="text-xl font-black text-amber-500 font-mono">0</span>
                        </div>
                        <div class="h-8 w-px bg-stone-200 dark:bg-slate-800"></div>
                        <div>
                            <span class="text-[11px] font-semibold text-stone-400 uppercase block">STAGE</span>
                            <span id="arcadeStage" class="text-base font-bold text-stone-700 dark:text-slate-200 font-mono">1 / 21</span>
                        </div>
                    </div>
                    <div class="flex items-center gap-1" id="arcadeLives" title="남은 기회">
                        <span class="text-xl">❤️</span>
                        <span class="text-xl">❤️</span>
                        <span class="text-xl">❤️</span>
                    </div>
                </div>

                <!-- 타이머 바 -->
                <div class="relative h-4 bg-stone-200 dark:bg-slate-800 rounded-full overflow-hidden shadow-inner">
                    <div id="arcadeTimerBar" class="h-full bg-gradient-to-r from-emerald-400 via-amber-400 to-rose-500 transition-all duration-100 rounded-full" style="width: 100%;"></div>
                    <span id="arcadeTimerText" class="absolute inset-0 flex items-center justify-center text-[11px] font-black text-stone-900 dark:text-white drop-shadow">15.0s</span>
                </div>

                <!-- 문제 카드 -->
                <div id="arcadeCard" class="relative bg-white dark:bg-slate-900 rounded-3xl border-2 border-stone-200 dark:border-slate-700 p-6 sm:p-10 shadow-xl transition-colors duration-200">
                    <div class="flex items-center justify-between mb-5">
                        <div class="flex items-center gap-2">
                            <span id="arcadeRef" class="px-3 py-1 rounded-xl bg-indigo-100 dark:bg-indigo-900/60 text-indigo-700 dark:text-indigo-300 font-extrabold text-sm sm:text-base">계 22:1</span>
                            <span id="arcadePlayDiffBadge" class="px-2 py-0.5 rounded-full text-[11px] font-bold bg-stone-100 dark:bg-slate-800 text-stone-600 dark:text-slate-300">쉬움</span>
                        </div>
                        <span id="arcadeFeedbackBadge" class="hidden px-3 py-1 rounded-full text-sm font-black"></span>
                    </div>

                    <div id="arcadeVerseBody" class="text-xl sm:text-2xl leading-[2.4] font-medium text-stone-900 dark:text-white break-keep"></div>

                    <div class="mt-8 flex items-center justify-between gap-3">
                        <button id="arcadeQuitBtn" type="button" class="px-4 py-2 rounded-xl border border-stone-300 dark:border-slate-700 text-xs font-semibold text-stone-500 hover:bg-stone-100 dark:hover:bg-slate-800 transition">
                            그만두기
                        </button>
                        <button id="arcadeSubmitBtn" type="button" class="px-6 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-bold shadow-md transition active:scale-95">
                            제출 (Enter)
                        </button>
                    </div>
                </div>
            </div>

            <!-- 게임 종료 화면 -->
            <div id="arcadeResultScreen" class="hidden bg-white dark:bg-slate-900 rounded-3xl border border-stone-200 dark:border-slate-800 p-8 sm:p-12 text-center shadow-xl">
                <div id="arcadeResultEmoji" class="text-5xl mb-3">🏆</div>
                <h2 id="arcadeResultTitle" class="text-2xl sm:text-3xl font-black text-stone-900 dark:text-white">게임 종료!</h2>
                <p id="arcadeResultSub" class="mt-1 text-sm text-stone-500 dark:text-slate-400">수고하셨습니다!</p>
                <p id="arcadeNewRecordBadge" class="hidden mt-2 inline-block px-3 py-1 rounded-full text-xs font-extrabold bg-amber-100 dark:bg-amber-900/60 text-amber-700 dark:text-amber-300">
                    🏆 최고 기록 갱신!
                </p>

                <div class="mt-6 grid grid-cols-3 gap-3 max-w-md mx-auto">
                    <div class="p-3 rounded-2xl bg-stone-50 dark:bg-slate-800">
                        <span class="text-[11px] text-stone-400 font-semibold block">최종 점수</span>
                        <span id="arcadeFinalScore" class="text-2xl font-black text-indigo-600 dark:text-indigo-400 font-mono">0</span>
                    </div>
                    <div class="p-3 rounded-2xl bg-stone-50 dark:bg-slate-800">
                        <span class="text-[11px] text-stone-400 font-semibold block">최고 콤보</span>
                        <span id="arcadeFinalCombo" class="text-2xl font-black text-amber-500 font-mono">0</span>
                    </div>
                    <div class="p-3 rounded-2xl bg-stone-50 dark:bg-slate-800">
                        <span class="text-[11px] text-stone-400 font-semibold block">정답 구절</span>
                        <span id="arcadeFinalCleared" class="text-2xl font-black text-emerald-500 font-mono">0</span>
                    </div>
                </div>

                <!-- 틀린 문제 복습 목록 -->
                <div id="arcadeWrongSummary" class="hidden mt-6 max-w-lg mx-auto text-left bg-rose-50 dark:bg-rose-950/30 border border-rose-200 dark:border-rose-800/70 rounded-2xl p-4">
                    <h3 class="text-sm font-extrabold text-rose-700 dark:text-rose-300 mb-2">❌ 틀린 구절 복습</h3>
                    <div id="arcadeWrongList" class="space-y-2 max-h-60 overflow-y-auto pr-1 text-xs sm:text-sm"></div>
                </div>

                <button id="arcadeRetryBtn" type="button" class="mt-8 px-8 py-3.5 rounded-2xl bg-gradient-to-r from-indigo-600 to-purple-600 hover:from-indigo-500 hover:to-purple-500 text-white text-base font-extrabold shadow-lg transition active:scale-95">
                    다시 도전하기 🔄
                </button>
            </div>
        </section>

        <!-- 빈 상태 -->
        <div id="emptyState" class="hidden text-center py-16 px-4 bg-white dark:bg-slate-900 rounded-2xl border border-dashed border-stone-300 dark:border-slate-700">
            <div class="text-4xl mb-3">✨</div>
            <p class="text-base font-semibold text-stone-700 dark:text-slate-200">해당 조건의 문제가 없습니다.</p>
            <button id="resetFilterBtn" type="button" class="mt-4 px-4 py-2 rounded-xl bg-indigo-600 text-white text-sm font-semibold hover:bg-indigo-700 transition">
                전체 문제 보기
            </button>
        </div>

        <!-- 한 구절씩 집중 보기 하단 네비게이션 -->
        <div id="singleNav" class="hidden mt-5 flex items-center justify-between gap-3 bg-white dark:bg-slate-900 p-3 rounded-2xl border border-stone-200 dark:border-slate-800 shadow-sm">
            <button id="prevVerseBtn" type="button" class="flex-1 sm:flex-none px-4 py-2.5 rounded-xl border border-stone-200 dark:border-slate-700 text-stone-700 dark:text-slate-200 font-semibold text-sm hover:bg-stone-100 dark:hover:bg-slate-800 disabled:opacity-40 transition">
                ← 이전 구절
            </button>
            <div class="text-center">
                <span id="singleCounter" class="text-sm font-bold text-indigo-600 dark:text-indigo-400">1 / 21</span>
            </div>
            <button id="nextVerseBtn" type="button" class="flex-1 sm:flex-none px-4 py-2.5 rounded-xl bg-indigo-600 text-white font-semibold text-sm hover:bg-indigo-700 disabled:opacity-40 transition">
                다음 구절 →
            </button>
        </div>
    </main>

    <!-- ================= 하단 고정 액션 바 (시험보기 화면 전용) ================= -->
    <div id="bottomActionBar" class="hidden fixed bottom-0 inset-x-0 z-30 bg-white/95 dark:bg-slate-900/95 backdrop-blur-md border-t border-stone-200 dark:border-slate-800 shadow-[0_-4px_20px_-4px_rgba(0,0,0,0.08)]">
        <div class="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2">
                <button id="resetAllBtn" type="button" class="px-3 py-2.5 rounded-xl border border-stone-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-stone-700 dark:text-slate-300 hover:bg-stone-100 dark:hover:bg-slate-700 text-xs sm:text-sm font-semibold transition active:scale-95">
                    초기화
                </button>
                <button id="revealAllBtn" type="button" class="px-3 py-2.5 rounded-xl border border-amber-300 dark:border-amber-700/70 bg-amber-50 dark:bg-amber-950/40 text-amber-800 dark:text-amber-300 hover:bg-amber-100 dark:hover:bg-amber-900/50 text-xs sm:text-sm font-semibold transition active:scale-95">
                    전체 정답 보기
                </button>
            </div>
            <button id="gradeAllBtn" type="button" class="px-5 sm:px-7 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 dark:bg-indigo-500 dark:hover:bg-indigo-600 text-white text-sm font-bold shadow-md transition active:scale-95 flex items-center gap-1.5">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
                </svg>
                <span>전체 채점하기</span>
            </button>
        </div>
    </div>

    <!-- ================= 준비 중인 장 상세 모달 ================= -->
    <div id="pendingChapterModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/50 backdrop-blur-sm">
        <div class="bg-white dark:bg-slate-900 rounded-3xl border border-stone-200 dark:border-slate-700 max-w-md w-full p-6 shadow-2xl space-y-4">
            <div class="flex items-start justify-between gap-3">
                <div class="min-w-0">
                    <span id="pendingModalBadge" class="inline-block px-2.5 py-0.5 rounded-lg bg-stone-100 dark:bg-slate-800 text-stone-700 dark:text-slate-300 text-xs font-extrabold">2분기 · 계 7장</span>
                    <div id="pendingModalTitle" class="mt-2 text-base sm:text-lg font-extrabold text-stone-900 dark:text-white leading-snug break-keep space-y-1"></div>
                </div>
                <button id="pendingModalCloseX" type="button" class="p-1.5 rounded-lg text-stone-400 hover:text-stone-700 dark:hover:text-white hover:bg-stone-100 dark:hover:bg-slate-800 transition" aria-label="닫기">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                    </svg>
                </button>
            </div>

            <div class="rounded-2xl bg-paper dark:bg-slate-950/60 border border-stone-200/80 dark:border-slate-800 p-4 text-xs sm:text-sm text-stone-600 dark:text-slate-300 leading-relaxed break-keep">
                아직 본문과 빈칸 데이터가 등록되지 않은 장입니다. 해당 장의 본문과 빈칸 구절을 준비하시면 아래 템플릿 형식에 맞춰 바로 추가할 수 있습니다.
            </div>

            <div class="flex flex-wrap items-center gap-2 pt-1">
                <button id="pendingBookmarkBtn" type="button" class="flex-1 min-w-[140px] px-4 py-2.5 rounded-xl border border-amber-300 dark:border-amber-700/70 bg-amber-50 dark:bg-amber-950/40 text-amber-800 dark:text-amber-300 text-xs sm:text-sm font-bold transition active:scale-95">
                    다음 제작 찜하기
                </button>
                <button id="pendingCopyTemplateBtn" type="button" class="flex-1 min-w-[140px] px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs sm:text-sm font-bold transition active:scale-95">
                    데이터 템플릿 복사
                </button>
            </div>
        </div>
    </div>

    <!-- ================= 커스텀 확인 모달 (alert/confirm 대체) ================= -->
    <div id="customModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/50 backdrop-blur-sm">
        <div class="bg-white dark:bg-slate-900 rounded-2xl border border-stone-200 dark:border-slate-700 max-w-sm w-full p-6 shadow-2xl">
            <h3 id="modalTitle" class="text-lg font-bold text-stone-900 dark:text-white">알림</h3>
            <p id="modalMessage" class="mt-2 text-sm text-stone-600 dark:text-slate-300 leading-relaxed whitespace-pre-line"></p>
            <div class="mt-6 flex items-center justify-end gap-2">
                <button id="modalCancelBtn" type="button" class="px-4 py-2 rounded-xl border border-stone-300 dark:border-slate-700 text-sm font-semibold text-stone-700 dark:text-slate-300">취소</button>
                <button id="modalConfirmBtn" type="button" class="px-4 py-2 rounded-xl bg-indigo-600 text-white text-sm font-semibold">확인</button>
            </div>
        </div>
    </div>

    <!-- 토스트 메시지 -->
    <div id="toast" class="fixed bottom-20 left-1/2 -translate-x-1/2 z-50 hidden px-4 py-2.5 rounded-full bg-stone-900/95 dark:bg-white/95 text-white dark:text-stone-900 text-xs sm:text-sm font-medium shadow-lg whitespace-nowrap pointer-events-none"></div>

    <!-- 아케이드 오답 붉은 플래시 오버레이 -->
    <div id="arcadeFlashOverlay" class="arcade-flash-overlay"></div>

    <script>
        /* =====================================================================
         * 1. 사용자 지정 요한계시록 1장 ~ 22장 제목 데이터
         *    - 토씨 하나 수정하지 않고 원문 그대로 적용
         *    - 계 1장은 두 제목을 한 카드(chapter: 1) 안에 합쳐서 유지
         *    - 계 2장과 계 3장은 동일 제목이라도 합치지 않고 별도 유지
         *    - 외부 성경 지식이나 추가 해설 문구 미포함
         * ===================================================================== */
        const CHAPTER_LIST = [
            {
                chapter: 1,
                label: "계 1장",
                titleParts: [
                    "계 1:1~8 계시록 전장의 요약과 결론",
                    "계 1:9~20 계시록 사건의 시작과 일곱 별과 일곱 금 촛대의 비밀"
                ],
                rawLines: [
                    "계 1:1~8 계시록 전장의 요약과 결론",
                    "계 1:9~20 계시록 사건의 시작과 일곱 별과 일곱 금 촛대의 비밀"
                ]
            },
            { chapter: 2,  label: "계 2장",  title: "일곱 교회 사자에게 보낸 편지",         rawLines: ["계 2장 일곱 교회 사자에게 보낸 편지"] },
            { chapter: 3,  label: "계 3장",  title: "일곱 교회 사자에게 보낸 편지",         rawLines: ["계 3장 일곱 교회 사자에게 보낸 편지"] },
            { chapter: 4,  label: "계 4장",  title: "영계 하나님의 보좌와 계열",            rawLines: ["계 4장 영계 하나님의 보좌와 계열"] },
            { chapter: 5,  label: "계 5장",  title: "일곱 인으로 봉한 책",                 rawLines: ["계 5장 일곱 인으로 봉한 책"] },
            { chapter: 6,  label: "계 6장",  title: "배도한 선천 해 • 달 • 별에 대한 심판", rawLines: ["계 6장 배도한 선천 해 • 달 • 별에 대한 심판"] },
            { chapter: 7,  label: "계 7장",  title: "새 창조된 영적 새 이스라엘 열두 지파",  rawLines: ["계 7장 새 창조된 영적 새 이스라엘 열두 지파"] },
            { chapter: 8,  label: "계 8장",  title: "마지막 인과 일곱 나팔",               rawLines: ["계 8장 마지막 인과 일곱 나팔"] },
            { chapter: 9,  label: "계 9장",  title: "무저갱의 황충과 배도한 천사",         rawLines: ["계 9장 무저갱의 황충과 배도한 천사"] },
            { chapter: 10, label: "계 10장", title: "하늘에서 온 계시 책과 약속의 목자",    rawLines: ["계 10장 하늘에서 온 계시 책과 약속의 목자"] },
            { chapter: 11, label: "계 11장", title: "두증인과 일곱째 나팔",                rawLines: ["계 11장 두증인과 일곱째 나팔"] },
            { chapter: 12, label: "계 12장", title: "용과 하나님과의 전쟁",                rawLines: ["계 12장 용과 하나님과의 전쟁"] },
            { chapter: 13, label: "계 13장", title: "짐승에게 표 받고 배도한 선민",        rawLines: ["계 13장 짐승에게 표 받고 배도한 선민"] },
            { chapter: 14, label: "계 14장", title: "처음 익은 열매 시온산 십사만 사천",   rawLines: ["계 14장 처음 익은 열매 시온산 십사만 사천"] },
            { chapter: 15, label: "계 15장", title: "만국이 와서 경배할 증거장막 성전",    rawLines: ["계 15장 만국이 와서 경배할 증거장막 성전"] },
            { chapter: 16, label: "계 16장", title: "진노의 일곱 대접",                    rawLines: ["계 16장 진노의 일곱 대접"] },
            { chapter: 17, label: "계 17장", title: "마귀의 양식 음행의 포도주",           rawLines: ["계 17장 마귀의 양식 음행의 포도주"] },
            { chapter: 18, label: "계 18장", title: "만국을 무너뜨린 사단과의 결혼",       rawLines: ["계 18장 만국을 무너뜨린 사단과의 결혼"] },
            { chapter: 19, label: "계 19장", title: "영육 어린양의 혼인 잔치",             rawLines: ["계 19장 영육 어린양의 혼인 잔치"] },
            { chapter: 20, label: "계 20장", title: "순교의 영과 산 자의 첫째 부활",       rawLines: ["계 20장 순교의 영과 산 자의 첫째 부활"] },
            { chapter: 21, label: "계 21장", title: "약속한 새 하늘 새 땅 신천지",         rawLines: ["계 21장 약속한 새 하늘 새 땅 신천지"] },
            { chapter: 22, label: "계 22장", title: "생명나무가 있는 거룩한 성",           rawLines: ["계 22장 생명나무가 있는 거룩한 성"] }
        ];

        /* =====================================================================
         * 1-1. 1년 분기별 구간 설정 (사용자 지정 범위 그대로 적용)
         * ===================================================================== */
        const QUARTERS = [
            {
                id: 'q1',
                quarter: 1,
                label: '1분기',
                rangeLabel: '계 1~6장',
                fullTitle: '1분기(계 1~6장)',
                start: 1,
                end: 6,
                badgeCls: 'bg-sky-100 dark:bg-sky-900/50 text-sky-700 dark:text-sky-300 border border-sky-200/80 dark:border-sky-800/70',
                barCls: 'bg-sky-500'
            },
            {
                id: 'q2',
                quarter: 2,
                label: '2분기',
                rangeLabel: '계 7~12장',
                fullTitle: '2분기(계 7~12장)',
                start: 7,
                end: 12,
                badgeCls: 'bg-teal-100 dark:bg-teal-900/50 text-teal-700 dark:text-teal-300 border border-teal-200/80 dark:border-teal-800/70',
                barCls: 'bg-teal-500'
            },
            {
                id: 'q3',
                quarter: 3,
                label: '3분기',
                rangeLabel: '계 13~17장',
                fullTitle: '3분기(계 13~17장)',
                start: 13,
                end: 17,
                badgeCls: 'bg-amber-100 dark:bg-amber-900/50 text-amber-700 dark:text-amber-300 border border-amber-200/80 dark:border-amber-800/70',
                barCls: 'bg-amber-500'
            },
            {
                id: 'q4',
                quarter: 4,
                label: '4분기',
                rangeLabel: '계 18~22장',
                fullTitle: '4분기(계 18~22장)',
                start: 18,
                end: 22,
                badgeCls: 'bg-indigo-100 dark:bg-indigo-900/50 text-indigo-700 dark:text-indigo-300 border border-indigo-200/80 dark:border-indigo-800/70',
                barCls: 'bg-indigo-500'
            }
        ];

        /* =====================================================================
         * 1-2. 시험 난이도 설정 (4단계: 쉬움 / 보통 / 어려움 / 서술)
         * ===================================================================== */
        const DIFFICULTIES = [
            {
                id: 'easy',
                label: '쉬움',
                shortDesc: '기존 빈칸',
                tip: 'Tip: 기존 빈칸 문제입니다. 정답을 입력하면 자동으로 다음 빈칸으로 이동합니다.',
                arcadeDesc: '기존 빈칸 구절을 랜덤 순서로 제한 시간 안에 채워 부숴버리세요!',
                badgeCls: 'bg-emerald-100 dark:bg-emerald-900/60 text-emerald-700 dark:text-emerald-300'
            },
            {
                id: 'normal',
                label: '보통',
                shortDesc: '2~3개 랜덤',
                tip: 'Tip: 어절 단위로 구절마다 2~3개 빈칸이 랜덤 생성됩니다. (조사 포함 입력 · 다시 뽑기로 새로 출제)',
                arcadeDesc: '매 게임마다 2~3개 빈칸이 랜덤으로 새로 출제됩니다!',
                badgeCls: 'bg-sky-100 dark:bg-sky-900/60 text-sky-700 dark:text-sky-300'
            },
            {
                id: 'hard',
                label: '어려움',
                shortDesc: '4개 랜덤',
                tip: 'Tip: 어절 단위로 구절마다 4개 빈칸이 랜덤 생성됩니다. (조사 포함 입력 · 다시 뽑기로 새로 출제)',
                arcadeDesc: '매 게임마다 최대 4개 빈칸이 랜덤으로 새로 출제됩니다!',
                badgeCls: 'bg-rose-100 dark:bg-rose-900/60 text-rose-700 dark:text-rose-300'
            },
            {
                id: 'essay',
                label: '서술',
                shortDesc: '전체 쓰기',
                tip: 'Tip: 구절 전체를 직접 입력합니다. (Enter 확인 · Shift+Enter 줄바꿈 · 틀리면 글자별 비교 표시)',
                arcadeDesc: '구절 전체를 제한 시간 안에 직접 써서 격파하세요! (Enter 제출)',
                badgeCls: 'bg-purple-100 dark:bg-purple-900/60 text-purple-700 dark:text-purple-300'
            }
        ];

        function getDifficultyMeta(diff) {
            return DIFFICULTIES.find(d => d.id === diff) || DIFFICULTIES[0];
        }

        function getQuarterForChapter(ch) {
            const num = Number(ch);
            return QUARTERS.find(q => num >= q.start && num <= q.end) || QUARTERS[0];
        }

        /* =====================================================================
         * 1-3. 본문 + [[빈칸]] 표기 문자열을 학습/시험 겸용 items 배열로 변환
         * ===================================================================== */
        function toCircledNum(n) {
            if (n >= 1 && n <= 20) return String.fromCharCode(0x2460 + n - 1);
            if (n >= 21 && n <= 35) return String.fromCharCode(0x3251 + n - 21);
            if (n >= 36 && n <= 50) return String.fromCharCode(0x32B1 + n - 36);
            return String(n);
        }

        function buildQuizItems(ch, verseLines) {
            let blankId = 1;
            return verseLines.map((line, idx) => {
                const segments = [];
                const regex = /\[\[([^\]]+)\]\]/g;
                let lastIndex = 0;
                let match;
                while ((match = regex.exec(line)) !== null) {
                    if (match.index > lastIndex) {
                        segments.push(line.slice(lastIndex, match.index));
                    }
                    const curId = blankId++;
                    segments.push({ id: curId, num: toCircledNum(curId), answer: match[1] });
                    lastIndex = match.index + match[0].length;
                }
                if (lastIndex < line.length) {
                    segments.push(line.slice(lastIndex));
                }
                return {
                    id: idx + 1,
                    ref: `계 ${ch}:${idx + 1}`,
                    segments
                };
            });
        }

        /* =====================================================================
         * 2. 장별 본문 및 빈칸 문제 데이터 저장소 (CHAPTER_QUIZZES)
         *    - 1분기(계 1~6장) 및 계 22장 원문 그대로 유지 (쉬움 난이도 기준)
         *    - 보통(2~3개 랜덤), 어려움(4개 랜덤), 서술(전체 쓰기)은 본문에서 자동 생성
         * ===================================================================== */
        const CHAPTER_QUIZZES = {
            1: {
                storageKey: 'rev_1_quiz_state_v2',
                editionNote: '개역한글 기준',
                items: buildQuizItems(1, [
                    "예수 그리스도의 계시라 이는 하나님이 그에게 주사 [[반드시 속히 될 일]]을 그 종들에게 보이시려고 그 천사를 그 종 요한에게 보내어 지시하신 것이라",
                    "요한은 하나님의 말씀과 예수 그리스도의 증거 곧 [[자기의 본 것]]을 다 증거하였느니라",
                    "이 예언의 말씀을 읽는 자와 듣는 자들과 그 가운데 기록한 것을 지키는 자들이 복이 있나니 [[때가 가까움이라]]",
                    "요한은 아시아에 있는 일곱 교회에 편지하노니 이제도 계시고 전에도 계시고 장차 오실 이와 그 보좌 앞에 [[일곱 영]]과",
                    "또 [[충성된 증인]]으로 죽은 자들 가운데서 먼저 나시고 땅의 임금들의 머리가 되신 예수 그리스도로 말미암아 은혜와 평강이 너희에게 있기를 원하노라 우리를 사랑하사 [[그의 피로 우리 죄]]에서 우리를 해방하시고",
                    "그 아버지 하나님을 위하여 우리를 [[나라와 제사장]]으로 삼으신 그에게 영광과 능력이 세세토록 있기를 원하노라 아멘",
                    "볼찌어다 [[구름을 타고]] 오시리라 각인의 눈이 그를 보겠고 그를 찌른 자들도 볼터이요 땅에 있는 모든 족속이 그를 인하여 애곡하리니 그러하리라 아멘",
                    "주 하나님이 가라사대 나는 [[알파와 오메가]]라 이제도 있고 전에도 있었고 장차 올 자요 전능한 자라 하시더라",
                    "나 요한은 너희 형제요 예수의 환난과 나라와 참음에 동참하는 자라 하나님의 말씀과 예수의 증거를 인하여 [[밧모라 하는 섬]]에 있었더니",
                    "주의 날에 내가 성령에 감동하여 내 뒤에서 나는 [[나팔 소리 같은 큰 음성]]을 들으니",
                    "가로되 너 보는 것을 책에 써서 에베소, 서머나, 버가모, 두아디라, 사데, 빌라델비아, 라오디게아 [[일곱 교회]]에 보내라 하시기로",
                    "몸을 돌이켜 나더러 말한 음성을 알아 보려고 하여 돌이킬 때에 [[일곱 금 촛대]]를 보았는데",
                    "촛대 사이에 [[인자 같은 이]]가 발에 끌리는 옷을 입고 가슴에 금띠를 띠고",
                    "그 머리와 털의 희기가 [[흰 양털 같고 눈 같으며]] 그의 눈은 불꽃 같고",
                    "그의 발은 풀무에 단련한 [[빛난 주석]] 같고 그의 음성은 많은 물 소리와 같으며",
                    "그 오른손에 [[일곱 별]]이 있고 그 입에서 [[좌우에 날선 검]]이 나오고 그 얼굴은 해가 힘있게 비취는것 같더라",
                    "내가 볼때에 그 발앞에 엎드러져 죽은 자 같이 되매 그가 오른손을 내게 얹고 가라사대 두려워 말라 나는 [[처음이요 나중]]이니",
                    "곧 산 자라 내가 전에 죽었었노라 볼찌어다 이제 세세토록 살아 있어 [[사망과 음부의 열쇠]]를 가졌노니",
                    "그러므로 네 본 것과 [[이제 있는 일과 장차 될 일]]을 기록하라",
                    "네 본 것은 내 오른손에 일곱 별의 비밀과 일곱 금 촛대라 일곱 별은 [[일곱 교회의 사자]]요 일곱 촛대는 [[일곱 교회]]니라"
                ])
            },
            2: {
                storageKey: 'rev_2_quiz_state_v2',
                editionNote: '개역한글 기준',
                items: buildQuizItems(2, [
                    "[[에베소 교회]]의 사자에게 편지하기를 오른손에 일곱 별을 붙잡고 일곱 금 촛대 사이에 다니시는 이가 가라사대",
                    "내가 네 행위와 수고와 네 인내를 알고 또 악한 자들을 용납지 아니한 것과 [[자칭 사도라 하되 아닌 자들]]을 시험하여 그 거짓된 것을 네가 드러낸 것과",
                    "또 네가 참고 [[내 이름을 위하여 견디고]] 게으르지 아니한 것을 아노라",
                    "그러나 너를 책망할 것이 있나니 너의 [[처음 사랑]]을 버렸느니라",
                    "그러므로 어디서 떨어진 것을 생각하고 회개하여 [[처음 행위]]를 가지라 만일 그리하지 아니하고 회개치 아니하면 내가 네게 임하여 네 촛대를 그 자리에서 옮기리라",
                    "오직 네게 이것이 있으니 네가 [[니골라당의 행위]]를 미워하는도다 나도 이것을 미워하노라",
                    "귀 있는 자는 성령이 교회들에게 하시는 말씀을 들을찌어다 이기는 그에게는 내가 하나님의 낙원에 있는 [[생명나무의 과실]]을 주어 먹게 하리라",
                    "[[서머나 교회]]의 사자에게 편지하기를 처음이요 나중이요 죽었다가 살아나신 이가 가라사대",
                    "내가 네 환난과 궁핍을 아노니 실상은 네가 부요한 자니라 자칭 유대인이라 하는 자들의 훼방도 아노니 실상은 유대인이 아니요 [[사단의 회]]라",
                    "네가 장차 받을 고난을 두려워 말라 볼찌어다 마귀가 장차 너희 가운데서 몇 사람을 옥에 던져 시험을 받게 하리니 너희가 [[십일 동안 환난]]을 받으리라 네가 죽도록 충성하라 그리하면 내가 [[생명의 면류관]]을 네게 주리라",
                    "귀 있는 자는 성령이 교회들에게 하시는 말씀을 들을찌어다 이기는 자는 [[둘째 사망의 해]]를 받지 아니하리라",
                    "[[버가모 교회]]의 사자에게 편지하기를 좌우에 날선 검을 가진 이가 가라사대",
                    "네가 어디 사는 것을 내가 아노니 거기는 사단의 위가 있는 데라 네가 내 이름을 굳게 잡아서 내 [[충성된 증인 안디바]]가 너희 가운데 곧 사단의 거하는 곳에서 죽임을 당할 때에도 나를 믿는 믿음을 저버리지 아니하였도다",
                    "그러나 네게 두어가지 책망할 것이 있나니 거기 네게 [[발람의 교훈]]을 지키는 자들이 있도다 발람이 발락을 가르쳐 이스라엘 앞에 올무를 놓아 우상의 제물을 먹게 하였고 또 행음하게 하였느니라",
                    "이와 같이 네게도 [[니골라당의 교훈]]을 지키는 자들이 있도다",
                    "그러므로 회개하라 그리하지 아니하면 내가 네게 속히 임하여 [[내 입의 검]]으로 그들과 싸우리라",
                    "귀 있는 자는 성령이 교회들에게 하시는 말씀을 들을찌어다 이기는 그에게는 내가 [[감추었던 만나]]를 주고 또 [[흰 돌]]을 줄터인데 그 돌 위에 새 이름을 기록한 것이 있나니 받는 자 밖에는 그 이름을 알 사람이 없느니라",
                    "[[두아디라 교회]]의 사자에게 편지하기를 그 눈이 불꽃 같고 그 발이 빛난 주석과 같은 하나님의 아들이 가라사대",
                    "내가 네 사업과 사랑과 믿음과 섬김과 인내를 아노니 네 [[나중 행위]]가 처음것보다 많도다",
                    "그러나 네게 책망할 일이 있노라 자칭 선지자라 하는 [[여자 이세벨]]을 네가 용납함이니 그가 내 종들을 가르쳐 꾀어 행음하게 하고 우상의 제물을 먹게 하는도다",
                    "또 내가 그에게 [[회개할 기회]]를 주었으되 그 음행을 회개하고자 아니하는도다",
                    "볼찌어다 내가 그를 침상에 던질터이요 또 그로 더불어 간음하는 자들도 만일 그의 행위를 회개치 아니하면 [[큰 환난 가운데]] 던지고",
                    "또 내가 사망으로 그의 자녀를 죽이리니 모든 교회가 나는 사람의 뜻과 마음을 살피는 자인줄 알찌라 내가 너희 각 사람의 [[행위대로 갚아]] 주리라",
                    "두아디라에 남아 있어 이 교훈을 받지 아니하고 소위 [[사단의 깊은 것]]을 알지 못하는 너희에게 말하노니 다른 짐으로 너희에게 지울 것이 없노라",
                    "다만 너희에게 있는 것을 [[내가 올 때까지]] 굳게 잡으라",
                    "이기는 자와 끝까지 내 일을 지키는 그에게 [[만국을 다스리는 권세]]를 주리니",
                    "그가 [[철장을 가지고]] 저희를 다스려 질그릇 깨뜨리는 것과 같이 하리라 나도 내 아버지께 받은 것이 그러하니라",
                    "내가 또 그에게 [[새벽 별]]을 주리라",
                    "귀 있는 자는 [[성령이 교회들에게 하시는 말씀]]을 들을찌어다"
                ])
            },
            3: {
                storageKey: 'rev_3_quiz_state_v2',
                editionNote: '개역한글 기준',
                items: buildQuizItems(3, [
                    "[[사데 교회]]의 사자에게 편지하기를 하나님의 일곱 영과 일곱 별을 가진이가 가라사대 내가 네 행위를 아노니 네가 살았다 하는 이름은 가졌으나 죽은 자로다",
                    "너는 일깨워 그 남은바 죽게 된 것을 굳게 하라 내 하나님 앞에 [[네 행위의 온전한 것]]을 찾지 못하였노니",
                    "그러므로 네가 어떻게 받았으며 어떻게 들었는지 생각하고 지키어 회개하라 만일 일깨지 아니하면 내가 [[도적 같이]] 이르리니 어느 시에 네게 임할는지 네가 알지 못하리라",
                    "그러나 사데에 그 옷을 더럽히지 아니한 자 몇명이 네게 있어 [[흰 옷]]을 입고 나와 함께 다니리니 그들은 합당한 자인 연고라",
                    "이기는 자는 이와 같이 흰 옷을 입을 것이요 내가 그 이름을 [[생명책]]에서 반드시 흐리지 아니하고 그 이름을 내 아버지 앞과 그 천사들 앞에서 시인하리라",
                    "귀 있는 자는 [[성령이 교회들에게 하시는 말씀]]을 들을찌어다",
                    "[[빌라델비아 교회]]의 사자에게 편지하기를 거룩하고 진실하사 [[다윗의 열쇠]]를 가지신 이 곧 열면 닫을 사람이 없고 닫으면 열 사람이 없는 그이가 가라사대",
                    "볼찌어다 내가 네 앞에 [[열린 문]]을 두었으되 능히 닫을 사람이 없으리라 내가 네 행위를 아노니 네가 적은 능력을 가지고도 내 말을 지키며 내 이름을 배반치 아니하였도다",
                    "보라 [[사단의 회]] 곧 자칭 유대인이라 하나 그렇지 않고 거짓말 하는 자들 중에서 몇을 네게 주어 저희로 와서 네 발앞에 절하게 하고 내가 너를 사랑하는 줄을 알게 하리라",
                    "네가 나의 [[인내의 말씀]]을 지켰은즉 내가 또한 너를 지키어 시험의 때를 면하게 하리니 이는 장차 온 세상에 임하여 땅에 거하는 자들을 시험할 때라",
                    "내가 속히 임하리니 네가 가진 것을 굳게 잡아 아무나 [[네 면류관]]을 빼앗지 못하게 하라",
                    "이기는 자는 내 [[하나님 성전에 기둥]]이 되게 하리니 그가 결코 다시 나가지 아니하리라 내가 하나님의 이름과 하나님의 성 곧 하늘에서 내 하나님께로부터 내려 오는 [[새 예루살렘]]의 이름과 나의 새 이름을 그이 위에 기록하리라",
                    "귀 있는 자는 [[성령이 교회들에게 하시는 말씀]]을 들을찌어다",
                    "[[라오디게아 교회]]의 사자에게 편지하기를 아멘이시요 충성되고 참된 증인이시요 하나님의 창조의 근본이신 이가 가라사대",
                    "내가 네 행위를 아노니 네가 [[차지도 아니하고 더웁지도 아니하도다]] 네가 차든지 더웁든지 하기를 원하노라",
                    "네가 이같이 미지근하여 더웁지도 아니하고 차지도 아니하니 내 입에서 너를 [[토하여 내치리라]]",
                    "네가 말하기를 나는 부자라 부요하여 부족한 것이 없다 하나 네 [[곤고한 것과 가련한 것]]과 가난한 것과 눈 먼것과 벌거벗은 것을 알지 못하도다",
                    "내가 너를 권하노니 내게서 [[불로 연단한 금]]을 사서 부요하게 하고 흰 옷을 사서 입어 벌거벗은 수치를 보이지 않게 하고 [[안약]]을 사서 눈에 발라 보게 하라",
                    "무릇 내가 사랑하는 자를 책망하여 징계하노니 그러므로 네가 [[열심을 내라 회개하라]]",
                    "볼찌어다 내가 [[문밖에 서서 두드리노니]] 누구든지 내 음성을 듣고 문을 열면 내가 그에게로 들어가 그로 더불어 먹고 그는 나로 더불어 먹으리라",
                    "이기는 그에게는 내가 [[내 보좌에 함께 앉게]] 하여주기를 내가 이기고 아버지 보좌에 함께 앉은 것과 같이 하리라",
                    "귀 있는 자는 [[성령이 교회들에게 하시는 말씀]]을 들을찌어다"
                ])
            },
            4: {
                storageKey: 'rev_4_quiz_state_v2',
                editionNote: '개역한글 기준',
                items: buildQuizItems(4, [
                    "이 일 후에 내가 보니 [[하늘에 열린 문]]이 있는데 내가 들은바 처음에 내게 말하던 나팔소리 같은 그 음성이 가로되 이리로 올라오라 이 후에 마땅히 될 일을 내가 네게 보이리라 하시더라",
                    "내가 곧 성령에 감동하였더니 보라 [[하늘에 보좌]]를 베풀었고 그 보좌 위에 앉으신 이가 있는데",
                    "앉으신 이의 모양이 [[벽옥과 홍보석]] 같고 또 무지개가 있어 보좌에 둘렸는데 그 모양이 [[녹보석]] 같더라",
                    "또 보좌에 둘려 이십 사 보좌들이 있고 그 보좌들 위에 [[이십 사 장로들]]이 흰 옷을 입고 머리에 금 면류관을 쓰고 앉았더라",
                    "보좌로부터 번개와 음성과 뇌성이 나고 보좌 앞에 일곱 등불 켠것이 있으니 이는 [[하나님의 일곱 영]]이라",
                    "보좌 앞에 수정과 같은 [[유리 바다]]가 있고 보좌 가운데와 보좌 주위에 [[네 생물]]이 있는데 앞뒤에 눈이 가득하더라",
                    "그 첫째 생물은 [[사자]] 같고 그 둘째 생물은 [[송아지]] 같고 그 세째 생물은 얼굴이 사람 같고 그 네째 생물은 날아가는 [[독수리]] 같은데",
                    "네 생물이 각각 여섯 날개가 있고 그 안과 주위에 눈이 가득하더라 그들이 밤낮 쉬지 않고 이르기를 [[거룩하다 거룩하다 거룩하다]] 주 하나님 곧 전능하신이여 전에도 계셨고 이제도 계시고 장차 오실 자라 하고",
                    "그 생물들이 [[영광과 존귀와 감사]]를 보좌에 앉으사 세세토록 사시는 이에게 돌릴 때에",
                    "이십 사 장로들이 보좌에 앉으신 이 앞에 엎드려 세세토록 사시는 이에게 경배하고 [[자기의 면류관]]을 보좌 앞에 던지며 가로되",
                    "우리 주 하나님이여 영광과 존귀와 능력을 받으시는 것이 합당하오니 주께서 만물을 지으신지라 만물이 [[주의 뜻대로]] 있었고 또 지으심을 받았나이다 하더라"
                ])
            },
            5: {
                storageKey: 'rev_5_quiz_state_v2',
                editionNote: '개역한글 기준',
                items: buildQuizItems(5, [
                    "내가 보매 보좌에 앉으신 이의 오른손에 책이 있으니 안팎으로 썼고 [[일곱 인으로 봉하였더라]]",
                    "또 보매 힘 있는 천사가 큰 음성으로 외치기를 누가 책을 펴며 [[그 인을 떼기에 합당하냐]] 하니",
                    "하늘 위에나 땅 위에나 땅 아래에 능히 [[책을 펴거나 보거나]] 할 이가 없더라",
                    "이 책을 펴거나 보거나 하기에 합당한 자가 보이지 않기로 내가 [[크게 울었더니]]",
                    "장로 중에 하나가 내게 말하되 울지 말라 [[유대 지파의 사자]] [[다윗의 뿌리]]가 이기었으니 이 책과 그 일곱 인을 떼시리라 하더라",
                    "내가 또 보니 보좌와 네 생물과 장로들 사이에 어린 양이 섰는데 일찍 죽임을 당한것 같더라 [[일곱 뿔과 일곱 눈]]이 있으니 이 눈은 온 땅에 보내심을 입은 하나님의 일곱 영이더라",
                    "어린 양이 나아와서 보좌에 앉으신 이의 오른손에서 [[책을 취하시니라]]",
                    "책을 취하시매 네 생물과 이십 사 장로들이 어린 양 앞에 엎드려 각각 거문고와 향이 가득한 금 대접을 가졌으니 이 향은 [[성도의 기도들]]이라",
                    "[[새 노래]]를 노래하여 가로되 책을 가지시고 그 인봉을 떼기에 합당하시도다 일찍 죽임을 당하사 각 족속과 방언과 백성과 나라 가운데서 사람들을 피로 사서 하나님께 드리시고",
                    "저희로 우리 하나님 앞에서 [[나라와 제사장]]을 삼으셨으니 저희가 땅에서 왕노릇하리로다 하더라",
                    "내가 또 보고 들으매 보좌와 생물들과 장로들을 둘러 선 많은 천사의 음성이 있으니 그 수가 [[만만이요 천천]]이라",
                    "큰 음성으로 가로되 [[죽임을 당하신 어린 양]]이 능력과 부와 지혜와 힘과 존귀와 영광과 찬송을 받으시기에 합당하도다 하더라",
                    "내가 또 들으니 하늘 위에와 땅 위에와 땅 아래와 바다 위에와 또 그 가운데 모든 만물이 가로되 [[보좌에 앉으신 이와 어린 양]]에게 찬송과 존귀와 영광과 능력을 세세토록 돌릴찌어다 하니",
                    "네 생물이 가로되 [[아멘]] 하고 장로들은 엎드려 경배하더라"
                ])
            },
            6: {
                storageKey: 'rev_6_quiz_state_v2',
                editionNote: '개역한글 기준',
                items: buildQuizItems(6, [
                    "내가 보매 어린 양이 [[일곱 인 중에 하나]]를 떼시는 그 때에 내가 들으니 네 생물 중에 하나가 우뢰소리 같이 말하되 오라 하기로",
                    "내가 이에 보니 [[흰 말]]이 있는데 그 탄 자가 활을 가졌고 면류관을 받고 나가서 이기고 또 이기려고 하더라",
                    "[[둘째 인]]을 떼실 때에 내가 들으니 둘째 생물이 말하되 오라 하더니",
                    "이에 [[붉은 다른 말]]이 나오더라 그 탄 자가 허락을 받아 땅에서 화평을 제하여 버리며 서로 죽이게 하고 또 큰 칼을 받았더라",
                    "세째 인을 떼실 때에 내가 들으니 세째 생물이 말하되 오라 하기로 내가 보니 [[검은 말]]이 나오는데 그 탄 자가 손에 저울을 가졌더라",
                    "내가 네 생물 사이로서 나는듯하는 음성을 들으니 가로되 한 데나리온에 밀 한되요 한 데나리온에 보리 석되로다 또 [[감람유와 포도주]]는 해치 말라 하더라",
                    "[[네째 인]]을 떼실 때에 내가 네째 생물의 음성을 들으니 가로되 오라 하기로",
                    "내가 보매 [[청황색 말]]이 나오는데 그 탄 자의 이름은 사망이니 음부가 그 뒤를 따르더라 저희가 땅 사분 일의 권세를 얻어 검과 흉년과 사망과 땅의 짐승으로써 죽이더라",
                    "다섯째 인을 떼실 때에 내가 보니 하나님의 말씀과 저희의 가진 증거를 인하여 죽임을 당한 영혼들이 [[제단 아래]] 있어",
                    "큰 소리로 불러 가로되 거룩하고 참되신 대주재여 땅에 거하는 자들을 심판하여 [[우리 피를 신원]]하여 주지 아니하시기를 어느 때까지 하시려나이까 하니",
                    "각각 저희에게 [[흰 두루마기]]를 주시며 가라사대 아직 잠시 동안 쉬되 저희 동무 종들과 형제들도 자기처럼 죽임을 받아 그 수가 차기까지 하라 하시더라",
                    "내가 보니 [[여섯째 인]]을 떼실 때에 큰 지진이 나며 해가 총담 같이 검어지고 온 달이 피 같이 되며",
                    "하늘의 별들이 [[무화과나무]]가 대풍에 흔들려 선 과실이 떨어지는것 같이 땅에 떨어지며",
                    "하늘은 [[종이 축]]이 말리는것 같이 떠나가고 각 산과 섬이 제 자리에서 옮기우매",
                    "땅의 임금들과 왕족들과 장군들과 부자들과 강한 자들과 각 종과 자주자가 [[굴과 산 바위틈]]에 숨어",
                    "산과 바위에게 이르되 우리 위에 떨어져 보좌에 앉으신 이의 낯에서와 [[어린 양의 진노]]에서 우리를 가리우라",
                    "그들의 [[진노의 큰 날]]이 이르렀으니 누가 능히 서리요 하더라"
                ])
            },
            22: {
                storageKey: 'rev22_quiz_state_v2',
                editionNote: '개역한글 기준',
                items: [
                    { id: 1, ref: "계 22:1", segments: ["또 저가 수정같이 맑은 ", { id: 1, num: "①", answer: "생명수의 강" }, "을 내게 보이니 하나님과 및 어린양의 보좌로부터 나서"] },
                    { id: 2, ref: "계 22:2", segments: ["길 가운데로 흐르더라 강 좌우에 생명나무가 있어 ", { id: 2, num: "②", answer: "열두 가지 실과" }, "를 맺히되 달마다 그 실과를 맺히고 그 나무 잎사귀들은 ", { id: 3, num: "③", answer: "만국을 소성" }, "하기 위하여 있더라"] },
                    { id: 3, ref: "계 22:3", segments: ["다시 ", { id: 4, num: "④", answer: "저주가 없으며" }, " 하나님과 그 어린양의 보좌가 그 가운데 있으리니 그의 종들이 그를 섬기며"] },
                    { id: 4, ref: "계 22:4", segments: [{ id: 5, num: "⑤", answer: "그의 얼굴" }, "을 볼 터이요 그의 이름도 저희 이마에 있으리라"] },
                    { id: 5, ref: "계 22:5", segments: ["다시 밤이 없겠고 ", { id: 6, num: "⑥", answer: "등불과 햇빛" }, "이 쓸데없으니 이는 주 하나님이 저희에게 비취심이라 저희가 ", { id: 7, num: "⑦", answer: "세세토록 왕노릇" }, " 하리로다"] },
                    { id: 6, ref: "계 22:6", segments: ["또 그가 내게 말하기를 이 말은 신실하고 참된지라 주 곧 선지자들의 영의 하나님이 그의 종들에게 ", { id: 8, num: "⑧", answer: "결코 속히 될 일" }, "을 보이시려고 그의 천사를 보내셨도다"] },
                    { id: 7, ref: "계 22:7", segments: ["보라 내가 속히 오리니 이 책의 예언의 말씀을 ", { id: 9, num: "⑨", answer: "지키는 자가 복" }, "이 있으리라 하더라"] },
                    { id: 8, ref: "계 22:8", segments: ["이것들을 ", { id: 10, num: "⑩", answer: "보고 들은 자" }, "는 나 요한이니 내가 듣고 볼 때에 이 일을 내게 보이던 천사의 발 앞에 경배하려고 엎드렸더니"] },
                    { id: 9, ref: "계 22:9", segments: ["저가 내게 말하기를 나는 너와 네 형제 선지자들과 또 이 책의 말을 지키는 자들과 함께 된 종이니 그리하지 말고 오직 ", { id: 11, num: "⑪", answer: "하나님께 경배" }, "하라 하더라"] },
                    { id: 10, ref: "계 22:10", segments: ["또 내게 말하되 이 책의 예언의 말씀을 인봉하지 말라 ", { id: 12, num: "⑫", answer: "때가 가까우니라" }] },
                    { id: 11, ref: "계 22:11", segments: ["불의를 하는 자는 ", { id: 13, num: "⑬", answer: "그대로 불의" }, "를 하고 더러운 자는 그대로 더럽고 의로운 자는 그대로 의를 행하고 거룩한 자는 그대로 거룩되게 하라"] },
                    { id: 12, ref: "계 22:12", segments: ["보라 내가 속히 오리니 내가 줄 상이 내게 있어 각 사람에게 그의 ", { id: 14, num: "⑭", answer: "일한 대로 갚아" }, " 주리라"] },
                    { id: 13, ref: "계 22:13", segments: ["나는 알파와 오메가요 ", { id: 15, num: "⑮", answer: "처음과 나중" }, "이요 시작과 끝이라"] },
                    { id: 14, ref: "계 22:14", segments: ["그 두루마기를 빠는 자들은 복이 있으니 이는 저희가 생명나무에 나아가며 문들을 통하여 ", { id: 16, num: "⑯", answer: "성에 들어갈 권세" }, "를 얻으려 함이로다"] },
                    { id: 15, ref: "계 22:15", segments: ["개들과 술객들과 ", { id: 17, num: "⑰", answer: "행음자들과 살인자들" }, "과 우상 숭배자들과 및 거짓말을 좋아하며 지어내는 자마다 성 밖에 있으리라"] },
                    { id: 16, ref: "계 22:16", segments: ["나 ", { id: 18, num: "⑱", answer: "예수는 교회들" }, "을 위하여 내 사자를 보내어 이것들을 너희에게 증거하게 하였노라 나는 다윗의 뿌리요 자손이니 곧 ", { id: 19, num: "⑲", answer: "광명한 새벽별" }, "이라 하시더라"] },
                    { id: 17, ref: "계 22:17", segments: ["성령과 신부가 말씀하시기를 오라 하시는도다 듣는 자도 오라 할 것이요 목마른 자도 올 것이요 또 원하는 자는 ", { id: 20, num: "⑳", answer: "값없이 생명수" }, "를 받으라 하시더라"] },
                    { id: 18, ref: "계 22:18", segments: ["내가 이 책의 예언의 말씀을 듣는 각인에게 증거하노니 만일 누구든지 이것들 외에 더하면 하나님이 이 책에 ", { id: 21, num: "㉑", answer: "기록된 재앙들" }, "을 그에게 더하실 터이요"] },
                    { id: 19, ref: "계 22:19", segments: ["만일 누구든지 이 책의 ", { id: 22, num: "㉒", answer: "예언의 말씀" }, "에서 제하여 버리면 하나님이 이 책에 기록된 생명나무와 및 ", { id: 23, num: "㉓", answer: "거룩한 성에 참예함" }, "을 제하여 버리시리라"] },
                    { id: 20, ref: "계 22:20", segments: ["이것들을 증거하신 이가 가라사대 내가 ", { id: 24, num: "㉔", answer: "진실로 속히" }, " 오리라 하시거늘 아멘 주 예수여 오시옵소서"] },
                    { id: 21, ref: "계 22:21", segments: ["주 ", { id: 25, num: "㉕", answer: "예수의 은혜" }, "가 모든 자들에게 있을찌어다 아멘"] }
                ]
            }
        };

        /* =====================================================================
         * 3. 전역 상태 및 메타 저장소
         * ===================================================================== */
        const SITE_META_KEY = 'rev_site_meta_v1';

        let siteMeta = {
            darkMode: false,
            fontFamily: 'sans',
            fontSizeStep: 0,
            studyReadingMode: 'cards', // 'cards' | 'flow'
            studyHighlightKey: true,   // 학습하기 창에서 핵심 구절 강조 표시 여부
            examDifficulty: 'easy',    // 'easy' | 'normal' | 'hard' | 'essay'
            examRandomOrder: false,    // 구절 순서 랜덤 여부
            bookmarks: {},             // { [chapter]: true }
            arcadeBestScores: {},      // { [chapter]: number } (장 전체 최고점)
            arcadeBestByDiff: {}       // { [`${chapter}_${diff}`]: number } (난이도별 최고점)
        };

        let currentRoute = 'home'; // 'home' | 'study'
        let studyTab = 'study';    // 'study' | 'exam'
        let activeChapter = 22;
        let activeDifficulty = 'easy';
        let QUIZ_DATA = [];
        let ALL_BLANKS = [];
        let TOTAL_BLANKS = 0;

        let chapterFilter = 'all';
        let chapterSearchQuery = '';
        let pendingModalChapter = null;

        function createDefaultQuizState() {
            return {
                answers: {},
                results: {},
                revealedVerses: {},
                hintedVerses: {},
                hintUsedVerses: {},
                revealUsedVerses: {},
                generatedItems: null,
                generatedDifficulty: null,
                orderIds: null,
                ignoreSpaces: true,
                instantCheck: true,
                showHintAll: false,
                viewMode: 'all',
                currentIndex: 0,
                filter: 'all',
                fontFamily: siteMeta.fontFamily,
                fontSizeStep: siteMeta.fontSizeStep,
                darkMode: siteMeta.darkMode,
                elapsedSeconds: 0,
                gradedOnce: false
            };
        }

        let state = createDefaultQuizState();

        let arcade = {
            timeLimit: 15,
            timeLeft: 15,
            timerId: null,
            queue: [],
            index: 0,
            score: 0,
            combo: 0,
            maxCombo: 0,
            cleared: 0,
            lives: 3,
            locked: false,
            wrongItems: []
        };

        let timerInterval = null;
        let toastTimeout = null;
        let modalConfirmHandler = null;
        let audioCtx = null;

        // DOM 요소 참조 캐시
        const els = {
            // 공통 헤더
            backHomeBtn: document.getElementById('backHomeBtn'),
            logoHomeBtn: document.getElementById('logoHomeBtn'),
            headerTitle: document.getElementById('headerTitle'),
            headerSubtitle: document.getElementById('headerSubtitle'),
            headerTimerBox: document.getElementById('headerTimerBox'),
            timerDisplay: document.getElementById('timerDisplay'),
            toggleFontBtn: document.getElementById('toggleFontBtn'),
            fontSizeGroup: document.getElementById('fontSizeGroup'),
            fontMinusBtn: document.getElementById('fontMinusBtn'),
            fontPlusBtn: document.getElementById('fontPlusBtn'),
            themeToggleBtn: document.getElementById('themeToggleBtn'),
            sunIcon: document.getElementById('sunIcon'),
            moonIcon: document.getElementById('moonIcon'),
            studyProgressRow: document.getElementById('studyProgressRow'),
            progressBar: document.getElementById('progressBar'),
            filledCount: document.getElementById('filledCount'),
            totalBlankCount: document.getElementById('totalBlankCount'),
            correctCount: document.getElementById('correctCount'),
            wrongCount: document.getElementById('wrongCount'),
            hintUsedCount: document.getElementById('hintUsedCount'),
            revealUsedCount: document.getElementById('revealUsedCount'),

            // 홈 화면
            homeView: document.getElementById('homeView'),
            heroStartRev22Btn: document.getElementById('heroStartRev22Btn'),
            heroExamRev22Btn: document.getElementById('heroExamRev22Btn'),
            heroArcadeRev22Btn: document.getElementById('heroArcadeRev22Btn'),
            heroRev22Pct: document.getElementById('heroRev22Pct'),
            heroRev22Bar: document.getElementById('heroRev22Bar'),
            heroRev22Filled: document.getElementById('heroRev22Filled'),
            heroRev22Correct: document.getElementById('heroRev22Correct'),
            heroRev22Best: document.getElementById('heroRev22Best'),
            statTotalChapters: document.getElementById('statTotalChapters'),
            statReadyChapters: document.getElementById('statReadyChapters'),
            statBookmarkedCount: document.getElementById('statBookmarkedCount'),
            statBestScore: document.getElementById('statBestScore'),
            copyAllTitlesBtn: document.getElementById('copyAllTitlesBtn'),
            chapterSearchInput: document.getElementById('chapterSearchInput'),
            chapterFilterRow: document.getElementById('chapterFilterRow'),
            chapterGrid: document.getElementById('chapterGrid'),
            chapterEmptyState: document.getElementById('chapterEmptyState'),
            resetChapterFilterBtn: document.getElementById('resetChapterFilterBtn'),

            // 학습/시험 화면
            studyView: document.getElementById('studyView'),
            studyChapterBadge: document.getElementById('studyChapterBadge'),
            studyChapterTitle: document.getElementById('studyChapterTitle'),
            studyBestBadge: document.getElementById('studyBestBadge'),
            tabStudyBtn: document.getElementById('tabStudyBtn'),
            tabExamBtn: document.getElementById('tabExamBtn'),
            studyReadingSection: document.getElementById('studyReadingSection'),
            readingModeCardBtn: document.getElementById('readingModeCardBtn'),
            readingModeFlowBtn: document.getElementById('readingModeFlowBtn'),
            readingHighlightToggle: document.getElementById('readingHighlightToggle'),
            readingCopyAllBtn: document.getElementById('readingCopyAllBtn'),
            readingContentContainer: document.getElementById('readingContentContainer'),
            goToExamFromStudyBtn: document.getElementById('goToExamFromStudyBtn'),
            examControlPanel: document.getElementById('examControlPanel'),
            difficultySelector: document.getElementById('difficultySelector'),
            rerollBlanksBtn: document.getElementById('rerollBlanksBtn'),
            reshuffleOrderBtn: document.getElementById('reshuffleOrderBtn'),
            randomOrderToggle: document.getElementById('randomOrderToggle'),
            examDifficultyTip: document.getElementById('examDifficultyTip'),
            quizContainer: document.getElementById('quizContainer'),
            emptyState: document.getElementById('emptyState'),
            resultBanner: document.getElementById('resultBanner'),
            bannerTitle: document.getElementById('bannerTitle'),
            bannerDesc: document.getElementById('bannerDesc'),
            bannerUsageLog: document.getElementById('bannerUsageLog'),
            bannerRerollBtn: document.getElementById('bannerRerollBtn'),
            filterRow: document.getElementById('filterRow'),
            singleNav: document.getElementById('singleNav'),
            bottomActionBar: document.getElementById('bottomActionBar'),
            singleCounter: document.getElementById('singleCounter'),
            prevVerseBtn: document.getElementById('prevVerseBtn'),
            nextVerseBtn: document.getElementById('nextVerseBtn'),
            modeAllBtn: document.getElementById('modeAllBtn'),
            modeSingleBtn: document.getElementById('modeSingleBtn'),
            modeArcadeBtn: document.getElementById('modeArcadeBtn'),
            ignoreSpacesToggle: document.getElementById('ignoreSpacesToggle'),
            instantCheckToggle: document.getElementById('instantCheckToggle'),
            showHintAllToggle: document.getElementById('showHintAllToggle'),
            revealAllBtn: document.getElementById('revealAllBtn'),
            gradeAllBtn: document.getElementById('gradeAllBtn'),
            resetAllBtn: document.getElementById('resetAllBtn'),
            retryWrongBtn: document.getElementById('retryWrongBtn'),
            copyResultBtn: document.getElementById('copyResultBtn'),
            resetFilterBtn: document.getElementById('resetFilterBtn'),

            // 아케이드 화면
            arcadeContainer: document.getElementById('arcadeContainer'),
            arcadeStartScreen: document.getElementById('arcadeStartScreen'),
            arcadeDiffBadge: document.getElementById('arcadeDiffBadge'),
            arcadeStartDesc: document.getElementById('arcadeStartDesc'),
            arcadeTimeBtnGroup: document.getElementById('arcadeTimeBtnGroup'),
            arcadePlayScreen: document.getElementById('arcadePlayScreen'),
            arcadePlayDiffBadge: document.getElementById('arcadePlayDiffBadge'),
            arcadeResultScreen: document.getElementById('arcadeResultScreen'),
            arcadeStartBtn: document.getElementById('arcadeStartBtn'),
            arcadeQuitBtn: document.getElementById('arcadeQuitBtn'),
            arcadeRetryBtn: document.getElementById('arcadeRetryBtn'),
            arcadeSubmitBtn: document.getElementById('arcadeSubmitBtn'),
            arcadeScore: document.getElementById('arcadeScore'),
            arcadeCombo: document.getElementById('arcadeCombo'),
            arcadeStage: document.getElementById('arcadeStage'),
            arcadeLives: document.getElementById('arcadeLives'),
            arcadeTimerBar: document.getElementById('arcadeTimerBar'),
            arcadeTimerText: document.getElementById('arcadeTimerText'),
            arcadeCard: document.getElementById('arcadeCard'),
            arcadeRef: document.getElementById('arcadeRef'),
            arcadeFeedbackBadge: document.getElementById('arcadeFeedbackBadge'),
            arcadeVerseBody: document.getElementById('arcadeVerseBody'),
            arcadeFlashOverlay: document.getElementById('arcadeFlashOverlay'),
            arcadeFinalScore: document.getElementById('arcadeFinalScore'),
            arcadeFinalCombo: document.getElementById('arcadeFinalCombo'),
            arcadeFinalCleared: document.getElementById('arcadeFinalCleared'),
            arcadeNewRecordBadge: document.getElementById('arcadeNewRecordBadge'),
            arcadeWrongSummary: document.getElementById('arcadeWrongSummary'),
            arcadeWrongList: document.getElementById('arcadeWrongList'),
            arcadeResultEmoji: document.getElementById('arcadeResultEmoji'),
            arcadeResultTitle: document.getElementById('arcadeResultTitle'),
            arcadeResultSub: document.getElementById('arcadeResultSub'),

            // 준비 중 모달
            pendingChapterModal: document.getElementById('pendingChapterModal'),
            pendingModalBadge: document.getElementById('pendingModalBadge'),
            pendingModalTitle: document.getElementById('pendingModalTitle'),
            pendingModalCloseX: document.getElementById('pendingModalCloseX'),
            pendingBookmarkBtn: document.getElementById('pendingBookmarkBtn'),
            pendingCopyTemplateBtn: document.getElementById('pendingCopyTemplateBtn'),

            // 공통 확인 모달 & 토스트
            customModal: document.getElementById('customModal'),
            modalTitle: document.getElementById('modalTitle'),
            modalMessage: document.getElementById('modalMessage'),
            modalCancelBtn: document.getElementById('modalCancelBtn'),
            modalConfirmBtn: document.getElementById('modalConfirmBtn'),
            toast: document.getElementById('toast')
        };

        /* =====================================================================
         * 4. 공통 유틸리티 (이스케이프, 복사, 초성, 토크나이저, 랜덤 생성, 비교)
         * ===================================================================== */
        function escapeHtml(str) {
            return String(str ?? '')
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#39;');
        }

        function safeReplaceHash(hash) {
            try {
                history.replaceState(null, '', hash);
            } catch (_) {}
        }

        function copyToClipboard(text, successMsg) {
            const ta = document.createElement('textarea');
            ta.value = text;
            ta.style.position = 'fixed';
            ta.style.left = '-9999px';
            ta.style.opacity = '0';
            document.body.appendChild(ta);
            ta.select();
            try {
                const ok = document.execCommand('copy');
                showToast(ok ? successMsg : '복사에 실패했습니다.');
            } catch (_) {
                showToast('복사에 실패했습니다.');
            }
            document.body.removeChild(ta);
        }

        function getChapterInfo(ch) {
            return CHAPTER_LIST.find(item => item.chapter === Number(ch));
        }

        function getBaseItems(ch) {
            const quiz = CHAPTER_QUIZZES[Number(ch)];
            return quiz ? quiz.items : [];
        }

        function getChapterDisplayTitle(info) {
            if (!info) return '';
            if (Array.isArray(info.titleParts)) {
                return info.titleParts.join(' / ');
            }
            return info.title || '';
        }

        function getPlainVerseText(q) {
            return q.segments.map(seg => typeof seg === 'string' ? seg : seg.answer).join('');
        }

        function getStorageKeyForChapter(ch, diff = 'easy') {
            if (diff === 'easy') {
                const quiz = CHAPTER_QUIZZES[ch];
                if (quiz && quiz.storageKey) return quiz.storageKey;
                return `rev_${ch}_quiz_state_v2`;
            }
            return `rev_${ch}_quiz_state_${diff}_v1`;
        }

        function hasAnyFilledAnswer(obj) {
            if (!obj || !obj.answers) return false;
            return Object.values(obj.answers).some(v => String(v || '').trim().length > 0);
        }

        function shuffleArray(arr) {
            const copy = [...arr];
            for (let i = copy.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [copy[i], copy[j]] = [copy[j], copy[i]];
            }
            return copy;
        }

        function tokenizeVerse(text) {
            const tokens = [];
            const re = /(\s*)(\S+)/g;
            let m;
            while ((m = re.exec(text)) !== null) {
                const sepBefore = m[1];
                const raw = m[2];
                const pm = raw.match(/^([.,;:!?"'()\[\]]*)(.*?)([.,;:!?"'()\[\]]*)$/);
                let leading = '', core = raw, trailing = '';
                if (pm && pm[2]) {
                    leading = pm[1];
                    core = pm[2];
                    trailing = pm[3];
                }
                if (!core) {
                    if (tokens.length > 0) {
                        tokens[tokens.length - 1].trailing += sepBefore + raw;
                        tokens[tokens.length - 1].raw += sepBefore + raw;
                    }
                    continue;
                }
                tokens.push({ sepBefore, raw, leading, core, trailing });
            }
            return tokens;
        }

        /* 난이도별 문제 생성기
         * - easy: 기존 수동 선정 빈칸 그대로 반환
         * - normal: 구절당 2~3개 랜덤 빈칸 (짧은 절은 자동 보정)
         * - hard: 구절당 4개 랜덤 빈칸 (짧은 절은 자동 보정)
         * - essay: 구절 전체를 단일 서술형 빈칸으로 반환
         */
        function generateRandomQuizItems(ch, baseItems, difficulty) {
            if (difficulty === 'easy') {
                return baseItems.map(q => ({
                    id: q.id,
                    ref: q.ref,
                    segments: q.segments.map(s => (typeof s === 'string' ? s : { ...s }))
                }));
            }

            let blankId = 1;
            if (difficulty === 'essay') {
                return baseItems.map(q => {
                    const plain = getPlainVerseText(q).trim();
                    const id = blankId++;
                    return {
                        id: q.id,
                        ref: q.ref,
                        isEssay: true,
                        segments: [{ id, num: toCircledNum(id), answer: plain }]
                    };
                });
            }

            return baseItems.map(q => {
                const plain = getPlainVerseText(q).trim();
                const tokens = tokenizeVerse(plain);
                const n = tokens.length;

                if (n === 0) {
                    return { id: q.id, ref: q.ref, segments: [plain] };
                }

                let targetCount;
                if (difficulty === 'normal') {
                    if (n <= 3) targetCount = 1;
                    else if (n <= 7) targetCount = 2;
                    else targetCount = Math.random() < 0.5 ? 2 : 3;
                } else {
                    if (n <= 2) targetCount = 1;
                    else if (n <= 4) targetCount = Math.max(2, n - 1);
                    else targetCount = 4;
                }

                const minContextWords = difficulty === 'hard'
                    ? (n <= 6 ? 1 : n <= 10 ? 2 : Math.max(3, Math.floor(n * 0.35)))
                    : (n <= 5 ? 1 : n <= 9 ? 2 : Math.max(3, Math.floor(n * 0.5)));
                const maxTotalBlankWords = Math.max(targetCount, n - minContextWords);

                const anchors = [];
                const available = new Set(Array.from({ length: n }, (_, i) => i));

                const pickWeighted = (candidates) => {
                    const weights = candidates.map(idx => {
                        let w = tokens[idx].core.length >= 2 ? 3.0 : 0.7;
                        if (anchors.length > 0) {
                            const minDist = Math.min(...anchors.map(a => Math.abs(idx - a)));
                            if (minDist === 1) w *= 0.15;
                            else if (minDist >= 3) w *= 1.5;
                        }
                        return w;
                    });
                    const sum = weights.reduce((a, b) => a + b, 0);
                    let r = Math.random() * sum;
                    for (let k = 0; k < candidates.length; k++) {
                        r -= weights[k];
                        if (r <= 0) return candidates[k];
                    }
                    return candidates[candidates.length - 1];
                };

                for (let t = 0; t < targetCount && available.size > 0; t++) {
                    const allAvail = Array.from(available);
                    const nonAdj = allAvail.filter(idx => anchors.every(a => Math.abs(idx - a) >= 2));
                    const pool = nonAdj.length > 0 ? nonAdj : allAvail;
                    const picked = pickWeighted(pool);
                    anchors.push(picked);
                    available.delete(picked);
                }

                anchors.sort((a, b) => a - b);

                const spans = anchors.map(idx => ({ start: idx, end: idx }));
                let usedWords = spans.length;
                const maxSpanLen = difficulty === 'hard'
                    ? (n >= 16 ? 3 : n >= 9 ? 2 : 1)
                    : (n >= 18 ? 3 : n >= 10 ? 2 : 1);

                const expandOrder = shuffleArray(spans.map((_, i) => i));
                const requireGap = n >= spans.length * 2 + 1;
                const gap = requireGap ? 1 : 0;

                for (let round = 0; round < maxSpanLen - 1 && usedWords < maxTotalBlankWords; round++) {
                    for (const si of expandOrder) {
                        if (usedWords >= maxTotalBlankWords) break;
                        const sp = spans[si];
                        const curLen = sp.end - sp.start + 1;
                        if (curLen >= maxSpanLen) continue;
                        if (round > 0 && Math.random() > (difficulty === 'hard' ? 0.55 : 0.45)) continue;

                        const prevEnd = si > 0 ? spans[si - 1].end : -1 - gap;
                        const nextStart = si < spans.length - 1 ? spans[si + 1].start : n + gap;
                        const canLeft = (sp.start - 1) > (prevEnd + gap) && (sp.start - 1) >= 0;
                        const canRight = (sp.end + 1) < (nextStart - gap) && (sp.end + 1) < n;

                        if (canLeft && canRight) {
                            if (Math.random() < 0.5) sp.start--;
                            else sp.end++;
                            usedWords++;
                        } else if (canRight) {
                            sp.end++;
                            usedWords++;
                        } else if (canLeft) {
                            sp.start--;
                            usedWords++;
                        }
                    }
                }

                const segments = [];
                let buffer = '';
                let spanPtr = 0;
                let tokIdx = 0;

                while (tokIdx < n) {
                    const sp = spans[spanPtr];
                    if (sp && tokIdx === sp.start) {
                        if (sp.start > 0) buffer += tokens[sp.start].sepBefore;
                        buffer += tokens[sp.start].leading;

                        if (buffer.length > 0) {
                            segments.push(buffer);
                            buffer = '';
                        }

                        let phrase = '';
                        for (let k = sp.start; k <= sp.end; k++) {
                            if (k > sp.start) {
                                phrase += tokens[k - 1].trailing + tokens[k].sepBefore + tokens[k].leading;
                            }
                            phrase += tokens[k].core;
                        }
                        const id = blankId++;
                        segments.push({ id, num: toCircledNum(id), answer: phrase });

                        buffer = tokens[sp.end].trailing;
                        tokIdx = sp.end + 1;
                        spanPtr++;
                    } else {
                        if (tokIdx > 0) buffer += tokens[tokIdx].sepBefore;
                        buffer += tokens[tokIdx].raw;
                        tokIdx++;
                    }
                }
                if (buffer.length > 0) segments.push(buffer);

                return { id: q.id, ref: q.ref, segments };
            });
        }

        /* 서술형 오답 비교(LCS) — 띄어쓰기 무시 시에도 원문 띄어쓰기를 유지해 가독성 확보 */
        function renderEssayDiffHtml(expected, actual, ignoreSpaces) {
            const rawExp = String(expected || '').trim();
            const rawAct = String(actual || '').trim();
            if (!rawAct) return '';

            if (ignoreSpaces) {
                const expUnits = [];
                const spaceAfter = [];
                for (let i = 0; i < rawExp.length; i++) {
                    const ch = rawExp[i];
                    if (/\s/.test(ch)) {
                        if (expUnits.length > 0) spaceAfter[expUnits.length - 1] = true;
                    } else {
                        expUnits.push(ch);
                        spaceAfter.push(false);
                    }
                }
                const actUnits = rawAct.replace(/\s+/g, '').split('');
                const n = expUnits.length;
                const m = actUnits.length;
                if (n * m > 40000) {
                    return `<span class="text-stone-700 dark:text-slate-200">${escapeHtml(rawExp)}</span>`;
                }
                const dp = Array.from({ length: n + 1 }, () => new Uint16Array(m + 1));
                for (let i = n - 1; i >= 0; i--) {
                    for (let j = m - 1; j >= 0; j--) {
                        dp[i][j] = expUnits[i] === actUnits[j] ? dp[i + 1][j + 1] + 1 : Math.max(dp[i + 1][j], dp[i][j + 1]);
                    }
                }
                const ops = [];
                let i = 0, j = 0;
                while (i < n && j < m) {
                    if (expUnits[i] === actUnits[j]) {
                        ops.push({ type: 'eq', text: expUnits[i] + (spaceAfter[i] ? ' ' : '') });
                        i++; j++;
                    } else if (dp[i + 1][j] >= dp[i][j + 1]) {
                        ops.push({ type: 'miss', text: expUnits[i] + (spaceAfter[i] ? ' ' : '') });
                        i++;
                    } else {
                        ops.push({ type: 'extra', text: actUnits[j] });
                        j++;
                    }
                }
                while (i < n) {
                    ops.push({ type: 'miss', text: expUnits[i] + (spaceAfter[i] ? ' ' : '') });
                    i++;
                }
                while (j < m) {
                    ops.push({ type: 'extra', text: actUnits[j++] });
                }
                return mergeDiffOpsToHtml(ops);
            } else {
                const expStr = rawExp.replace(/\s+/g, ' ');
                const actStr = rawAct.replace(/\s+/g, ' ');
                const n = expStr.length;
                const m = actStr.length;
                if (n * m > 40000) {
                    return `<span class="text-stone-700 dark:text-slate-200">${escapeHtml(expStr)}</span>`;
                }
                const dp = Array.from({ length: n + 1 }, () => new Uint16Array(m + 1));
                for (let i = n - 1; i >= 0; i--) {
                    for (let j = m - 1; j >= 0; j--) {
                        dp[i][j] = expStr[i] === actStr[j] ? dp[i + 1][j + 1] + 1 : Math.max(dp[i + 1][j], dp[i][j + 1]);
                    }
                }
                const ops = [];
                let i = 0, j = 0;
                while (i < n && j < m) {
                    if (expStr[i] === actStr[j]) {
                        ops.push({ type: 'eq', text: expStr[i] });
                        i++; j++;
                    } else if (dp[i + 1][j] >= dp[i][j + 1]) {
                        ops.push({ type: 'miss', text: expStr[i] === ' ' ? '␣' : expStr[i] });
                        i++;
                    } else {
                        ops.push({ type: 'extra', text: actStr[j] === ' ' ? '␣' : actStr[j] });
                        j++;
                    }
                }
                while (i < n) {
                    const ch = expStr[i++];
                    ops.push({ type: 'miss', text: ch === ' ' ? '␣' : ch });
                }
                while (j < m) {
                    const ch = actStr[j++];
                    ops.push({ type: 'extra', text: ch === ' ' ? '␣' : ch });
                }
                return mergeDiffOpsToHtml(ops);
            }
        }

        function mergeDiffOpsToHtml(ops) {
            const merged = [];
            for (const op of ops) {
                if (merged.length && merged[merged.length - 1].type === op.type) {
                    merged[merged.length - 1].text += op.text;
                } else {
                    merged.push({ type: op.type, text: op.text });
                }
            }
            return merged.map(seg => {
                if (seg.type === 'eq') {
                    return `<span class="text-emerald-700 dark:text-emerald-300">${escapeHtml(seg.text)}</span>`;
                }
                if (seg.type === 'miss') {
                    return `<span class="bg-amber-200/80 dark:bg-amber-900/60 text-amber-950 dark:text-amber-100 font-bold underline decoration-amber-500 px-0.5 rounded">${escapeHtml(seg.text)}</span>`;
                }
                return `<span class="bg-rose-200/80 dark:bg-rose-900/60 text-rose-900 dark:text-rose-200 line-through px-0.5 rounded">${escapeHtml(seg.text)}</span>`;
            }).join('');
        }

        function autoResizeTextarea(el) {
            if (!el || el.tagName !== 'TEXTAREA') return;
            el.style.height = 'auto';
            el.style.height = `${Math.max(el.scrollHeight, 72)}px`;
        }

        function extractInitials(str) {
            const CHOSUNG = ['ㄱ','ㄲ','ㄴ','ㄷ','ㄸ','ㄹ','ㅁ','ㅂ','ㅃ','ㅅ','ㅆ','ㅇ','ㅈ','ㅉ','ㅊ','ㅋ','ㅌ','ㅍ','ㅎ'];
            let res = '';
            for (const ch of String(str || '')) {
                const code = ch.charCodeAt(0);
                res += (code >= 0xAC00 && code <= 0xD7A3) ? CHOSUNG[Math.floor((code - 0xAC00) / 588)] : ch;
            }
            return res;
        }

        function normalizeText(text, ignoreSpaces) {
            const safe = (text || '').trim();
            return ignoreSpaces ? safe.replace(/\s+/g, '') : safe.replace(/\s+/g, ' ');
        }

        function evaluateBlank(blank, userInput) {
            const raw = (userInput || '').trim();
            if (!raw) return 'empty';
            return normalizeText(raw, state.ignoreSpaces) === normalizeText(blank.answer, state.ignoreSpaces) ? 'correct' : 'wrong';
        }

        function calcInputWidth(answerText, currentValue) {
            const len = Math.max((currentValue || '').length, Math.min(answerText.length, 4));
            const px = Math.max(len * 18 + 26, 76);
            return `${px}px`;
        }

        function formatTime(sec) {
            const s = Math.max(0, Math.floor(sec || 0));
            return `${String(Math.floor(s / 60)).padStart(2, '0')}:${String(s % 60).padStart(2, '0')}`;
        }

        function showToast(msg) {
            if (toastTimeout) clearTimeout(toastTimeout);
            els.toast.textContent = msg;
            els.toast.classList.remove('hidden', 'toast-exit');
            els.toast.classList.add('toast-enter');
            toastTimeout = setTimeout(() => {
                els.toast.classList.remove('toast-enter');
                els.toast.classList.add('toast-exit');
                setTimeout(() => els.toast.classList.add('hidden'), 250);
            }, 1900);
        }

        function openModal({ title, message, confirmText = '확인', isDanger = false, onConfirm }) {
            els.modalTitle.textContent = title;
            els.modalMessage.textContent = message;
            els.modalConfirmBtn.textContent = confirmText;
            els.modalConfirmBtn.className = isDanger
                ? 'px-4 py-2 rounded-xl bg-rose-600 text-white text-sm font-semibold hover:bg-rose-700 transition'
                : 'px-4 py-2 rounded-xl bg-indigo-600 text-white text-sm font-semibold hover:bg-indigo-700 transition';
            modalConfirmHandler = onConfirm;
            els.customModal.classList.remove('hidden');
            els.customModal.classList.add('flex');
        }

        function closeModal() {
            els.customModal.classList.add('hidden');
            els.customModal.classList.remove('flex');
            modalConfirmHandler = null;
        }

        function loadSiteMeta() {
            try {
                const raw = localStorage.getItem(SITE_META_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    const validDiffs = ['easy', 'normal', 'hard', 'essay'];
                    siteMeta = {
                        darkMode: !!parsed.darkMode,
                        fontFamily: parsed.fontFamily === 'serif' ? 'serif' : 'sans',
                        fontSizeStep: Number.isFinite(parsed.fontSizeStep) ? parsed.fontSizeStep : 0,
                        studyReadingMode: parsed.studyReadingMode === 'flow' ? 'flow' : 'cards',
                        studyHighlightKey: typeof parsed.studyHighlightKey === 'boolean' ? parsed.studyHighlightKey : true,
                        examDifficulty: validDiffs.includes(parsed.examDifficulty) ? parsed.examDifficulty : 'easy',
                        examRandomOrder: !!parsed.examRandomOrder,
                        bookmarks: parsed.bookmarks && typeof parsed.bookmarks === 'object' ? parsed.bookmarks : {},
                        arcadeBestScores: parsed.arcadeBestScores && typeof parsed.arcadeBestScores === 'object' ? parsed.arcadeBestScores : {},
                        arcadeBestByDiff: parsed.arcadeBestByDiff && typeof parsed.arcadeBestByDiff === 'object' ? parsed.arcadeBestByDiff : {}
                    };
                    activeDifficulty = siteMeta.examDifficulty;
                    return;
                }

                const legacyRev22 = localStorage.getItem('rev22_quiz_state_v2');
                if (legacyRev22) {
                    const parsed = JSON.parse(legacyRev22);
                    if (typeof parsed.darkMode === 'boolean') siteMeta.darkMode = parsed.darkMode;
                    if (parsed.fontFamily === 'serif' || parsed.fontFamily === 'sans') siteMeta.fontFamily = parsed.fontFamily;
                    if (Number.isFinite(parsed.fontSizeStep)) siteMeta.fontSizeStep = parsed.fontSizeStep;
                } else if (window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches) {
                    siteMeta.darkMode = true;
                }
            } catch (_) {}
        }

        function saveSiteMeta() {
            try {
                localStorage.setItem(SITE_META_KEY, JSON.stringify(siteMeta));
            } catch (_) {}
        }

        function getChapterProgress(ch) {
            const quiz = CHAPTER_QUIZZES[ch];
            if (!quiz) return { ready: false, filled: 0, correct: 0, total: 0, pct: 0, best: 0 };

            const blanks = quiz.items.flatMap(q => q.segments.filter(seg => typeof seg === 'object'));
            const total = blanks.length;
            let filled = 0;
            let correct = 0;

            try {
                const raw = localStorage.getItem(getStorageKeyForChapter(ch, 'easy'));
                if (raw) {
                    const saved = JSON.parse(raw);
                    const answers = saved.answers || {};
                    const results = saved.results || {};
                    blanks.forEach(b => {
                        if ((answers[b.id] || '').trim().length > 0) filled++;
                        if (results[b.id] === 'correct') correct++;
                    });
                }
            } catch (_) {}

            const pct = total > 0 ? Math.round((filled / total) * 100) : 0;
            const best = Number(siteMeta.arcadeBestScores[ch] || 0);
            return { ready: true, filled, correct, total, pct, best };
        }

        function loadChapterState(ch, diff = activeDifficulty) {
            const defaults = createDefaultQuizState();
            try {
                const saved = localStorage.getItem(getStorageKeyForChapter(ch, diff));
                if (saved) {
                    state = { ...defaults, ...JSON.parse(saved) };
                } else {
                    state = defaults;
                }
            } catch (_) {
                state = defaults;
            }
            state.darkMode = siteMeta.darkMode;
            state.fontFamily = siteMeta.fontFamily;
            state.fontSizeStep = siteMeta.fontSizeStep;
        }

        function saveState() {
            if (!CHAPTER_QUIZZES[activeChapter]) return;
            try {
                const payload = {
                    answers: state.answers,
                    results: state.results,
                    hintUsedVerses: state.hintUsedVerses,
                    revealUsedVerses: state.revealUsedVerses,
                    ignoreSpaces: state.ignoreSpaces,
                    instantCheck: state.instantCheck,
                    fontFamily: siteMeta.fontFamily,
                    fontSizeStep: siteMeta.fontSizeStep,
                    darkMode: siteMeta.darkMode,
                    elapsedSeconds: state.elapsedSeconds,
                    gradedOnce: state.gradedOnce,
                    orderIds: state.orderIds
                };
                if (activeDifficulty === 'normal' || activeDifficulty === 'hard') {
                    payload.generatedItems = state.generatedItems;
                    payload.generatedDifficulty = state.generatedDifficulty;
                }
                localStorage.setItem(getStorageKeyForChapter(activeChapter, activeDifficulty), JSON.stringify(payload));
            } catch (_) {}
        }

        function prepareExamDataset(ch, diff, options = {}) {
            const { forceReroll = false, preserveOrder = true } = options;
            const baseItems = getBaseItems(ch);
            let workingItems;

            if (diff === 'easy' || diff === 'essay') {
                workingItems = generateRandomQuizItems(ch, baseItems, diff);
                state.generatedItems = null;
                state.generatedDifficulty = diff;
            } else {
                const hasSavedGenerated = Array.isArray(state.generatedItems)
                    && state.generatedItems.length === baseItems.length
                    && state.generatedDifficulty === diff;
                if (!forceReroll && hasSavedGenerated) {
                    workingItems = state.generatedItems;
                } else {
                    workingItems = generateRandomQuizItems(ch, baseItems, diff);
                    state.generatedItems = workingItems;
                    state.generatedDifficulty = diff;
                }
            }

            if (siteMeta.examRandomOrder) {
                const canReuseOrder = !forceReroll
                    && preserveOrder
                    && Array.isArray(state.orderIds)
                    && state.orderIds.length === workingItems.length;
                if (canReuseOrder) {
                    const map = new Map(workingItems.map(item => [item.id, item]));
                    const ordered = state.orderIds.map(id => map.get(id)).filter(Boolean);
                    workingItems = ordered.length === workingItems.length ? ordered : shuffleArray(workingItems);
                } else {
                    workingItems = shuffleArray(workingItems);
                }
                state.orderIds = workingItems.map(q => q.id);
            } else {
                state.orderIds = null;
            }

            QUIZ_DATA = workingItems;
            ALL_BLANKS = QUIZ_DATA.flatMap(q =>
                q.segments.filter(seg => typeof seg === 'object').map(blank => ({ ...blank, questionId: q.id, ref: q.ref }))
            );
            TOTAL_BLANKS = ALL_BLANKS.length;
            if (state.currentIndex >= QUIZ_DATA.length) state.currentIndex = 0;
        }

        function resetStateFields() {
            state.answers = {};
            state.results = {};
            state.revealedVerses = {};
            state.hintedVerses = {};
            state.hintUsedVerses = {};
            state.revealUsedVerses = {};
            state.gradedOnce = false;
            state.elapsedSeconds = 0;
            state.filter = 'all';
            state.currentIndex = 0;
        }

        function rerollExamBlanks(skipConfirmIfEmpty = true) {
            const doReroll = () => {
                resetStateFields();
                prepareExamDataset(activeChapter, activeDifficulty, { forceReroll: true, preserveOrder: false });
                updateTimerDisplay();
                saveState();
                applyStudyTab();
                window.scrollTo({ top: 0, behavior: 'smooth' });
                if (activeDifficulty === 'normal' || activeDifficulty === 'hard') {
                    showToast(`🎲 새 랜덤 빈칸 (${TOTAL_BLANKS}개)이 출제되었습니다!`);
                } else if (siteMeta.examRandomOrder) {
                    showToast('🔀 구절 순서가 새로 섞였습니다!');
                } else {
                    showToast('새로 초기화되었습니다.');
                }
            };

            if (!skipConfirmIfEmpty || hasAnyFilledAnswer(state)) {
                openModal({
                    title: activeDifficulty === 'essay' ? '구절 순서 다시 섞기' : '새 랜덤 빈칸 뽑기',
                    message: '현재 입력한 답안과 기록이 초기화되고 새 문제 배치로 바뀝니다. 계속할까요?',
                    confirmText: '새로 뽑기',
                    isDanger: true,
                    onConfirm: doReroll
                });
            } else {
                doReroll();
            }
        }

        function switchExamDifficulty(newDiff) {
            const validDiffs = ['easy', 'normal', 'hard', 'essay'];
            if (!validDiffs.includes(newDiff)) return;

            stopArcadeTimer();

            // 이미 선택된 보통/어려움 버튼을 다시 누른 경우: 새 랜덤 빈칸 뽑기
            if (newDiff === activeDifficulty && (newDiff === 'normal' || newDiff === 'hard')) {
                rerollExamBlanks(true);
                return;
            }
            if (newDiff === activeDifficulty) return;

            saveState(); // 전환 전 기존 난이도 상태 저장

            activeDifficulty = newDiff;
            siteMeta.examDifficulty = newDiff;
            saveSiteMeta();

            loadChapterState(activeChapter, activeDifficulty);

            // 새로 진입한 보통/어려움 난이도에 진행 중인 답안이 없으면 매번 새 랜덤 빈칸 생성
            const shouldFreshRandom = (newDiff === 'normal' || newDiff === 'hard') && !hasAnyFilledAnswer(state);
            const shouldFreshOrder = siteMeta.examRandomOrder && !hasAnyFilledAnswer(state);
            if (shouldFreshRandom) {
                resetStateFields();
            }
            prepareExamDataset(activeChapter, activeDifficulty, {
                forceReroll: shouldFreshRandom,
                preserveOrder: !shouldFreshOrder
            });
            saveState();

            els.arcadeStartScreen.classList.remove('hidden');
            els.arcadePlayScreen.classList.add('hidden');
            els.arcadeResultScreen.classList.add('hidden');

            updateTimerDisplay();
            applyStudyTab();

            const meta = getDifficultyMeta(activeDifficulty);
            if (shouldFreshRandom) {
                showToast(`🎲 ${meta.label} 난이도 · 빈칸 ${TOTAL_BLANKS}개가 랜덤 출제되었습니다!`);
            } else if (newDiff === 'essay') {
                showToast('✍️ 서술 난이도 · 구절 전체 쓰기 모드입니다.');
            } else {
                showToast(`${meta.label} 난이도로 전환했습니다.`);
            }
        }

        /* =====================================================================
         * 5. 공통 테마/서체 및 화면 라우팅 (홈 <-> 학습하기 / 시험보기)
         * ===================================================================== */
        function applyThemeAndFont() {
            document.documentElement.classList.toggle('dark', siteMeta.darkMode);
            els.sunIcon.classList.toggle('hidden', !siteMeta.darkMode);
            els.moonIcon.classList.toggle('hidden', siteMeta.darkMode);
            els.toggleFontBtn.textContent = siteMeta.fontFamily === 'serif' ? '고딕체' : '명조체';
        }

        function updateStudyBestBadge() {
            const diffKey = `${activeChapter}_${activeDifficulty}`;
            const diffBest = Number(siteMeta.arcadeBestByDiff[diffKey] || 0);
            const legacyBest = activeDifficulty === 'easy' ? Number(siteMeta.arcadeBestScores[activeChapter] || 0) : 0;
            const best = Math.max(diffBest, legacyBest);
            if (best > 0 && currentRoute === 'study' && studyTab === 'exam') {
                const meta = getDifficultyMeta(activeDifficulty);
                els.studyBestBadge.textContent = `${meta.label} 최고점 ${best.toLocaleString()}점`;
                els.studyBestBadge.classList.remove('hidden');
            } else {
                els.studyBestBadge.classList.add('hidden');
            }
        }

        function openHomeView(updateHash = true) {
            stopArcadeTimer();
            if (timerInterval) {
                clearInterval(timerInterval);
                timerInterval = null;
            }
            currentRoute = 'home';
            if (updateHash) {
                safeReplaceHash('#home');
            }

            els.homeView.classList.remove('hidden');
            els.studyView.classList.add('hidden');
            els.backHomeBtn.classList.add('hidden');
            els.fontSizeGroup.classList.add('hidden');
            els.fontSizeGroup.classList.remove('flex');
            els.headerTimerBox.classList.add('hidden');
            els.headerTimerBox.classList.remove('flex', 'sm:flex');
            els.studyProgressRow.classList.add('hidden');
            els.studyProgressRow.classList.remove('flex');
            els.bottomActionBar.classList.add('hidden');

            els.headerTitle.textContent = '요한계시록 암송 학습';
            els.headerSubtitle.textContent = '계 1장 ~ 22장 목차 및 빈칸 채우기';

            applyThemeAndFont();
            renderHome();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function openPendingChapterModal(ch) {
            const info = getChapterInfo(ch);
            if (!info) return;
            const quarter = getQuarterForChapter(info.chapter);
            pendingModalChapter = info.chapter;

            els.pendingModalBadge.textContent = `${quarter.label} · ${info.label}`;
            if (Array.isArray(info.titleParts)) {
                els.pendingModalTitle.innerHTML = info.titleParts
                    .map(part => `<p class="text-sm sm:text-base font-bold leading-snug">${escapeHtml(part)}</p>`)
                    .join('');
            } else {
                els.pendingModalTitle.innerHTML = `<p>${escapeHtml(info.title)}</p>`;
            }
            syncPendingBookmarkButton();
            els.pendingChapterModal.classList.remove('hidden');
            els.pendingChapterModal.classList.add('flex');
        }

        function closePendingChapterModal() {
            els.pendingChapterModal.classList.add('hidden');
            els.pendingChapterModal.classList.remove('flex');
            pendingModalChapter = null;
        }

        function syncPendingBookmarkButton() {
            if (!pendingModalChapter) return;
            const isBookmarked = !!siteMeta.bookmarks[pendingModalChapter];
            els.pendingBookmarkBtn.textContent = isBookmarked ? '★ 찜 해제하기' : '☆ 다음 제작 찜하기';
        }

        function buildChapterTemplate(ch) {
            const info = getChapterInfo(ch);
            const titleLine = info ? info.rawLines.join(' / ') : `계 ${ch}장`;
            return `${ch}: {\n`
                + `    // ${titleLine}\n`
                + `    storageKey: 'rev_${ch}_quiz_state_v2',\n`
                + `    editionNote: '개역한글 기준',\n`
                + `    items: buildQuizItems(${ch}, [\n`
                + `        "앞부분 문장 [[정답 단어]] 뒷부분 문장"\n`
                + `    ])\n`
                + `},`;
        }

        function openChapterStudy(ch, startTarget = 'study', updateHash = true) {
            const quiz = CHAPTER_QUIZZES[ch];
            const info = getChapterInfo(ch);
            if (!quiz || !info) {
                openPendingChapterModal(ch);
                return;
            }

            stopArcadeTimer();
            activeChapter = Number(ch);
            activeDifficulty = siteMeta.examDifficulty || 'easy';
            currentRoute = 'study';
            if (updateHash) {
                safeReplaceHash(`#chapter-${activeChapter}`);
            }

            loadChapterState(activeChapter, activeDifficulty);

            // 장을 새로 열 때 보통/어려움에 입력 중인 답안이 없으면 항상 랜덤 새로 뽑기
            const shouldFreshRandom = (activeDifficulty === 'normal' || activeDifficulty === 'hard') && !hasAnyFilledAnswer(state);
            const shouldFreshOrder = siteMeta.examRandomOrder && !hasAnyFilledAnswer(state);
            prepareExamDataset(activeChapter, activeDifficulty, {
                forceReroll: shouldFreshRandom,
                preserveOrder: !shouldFreshOrder
            });
            if (shouldFreshRandom || shouldFreshOrder) saveState();

            if (startTarget === 'study') {
                studyTab = 'study';
                state.viewMode = 'all';
            } else {
                studyTab = 'exam';
                state.viewMode = startTarget === 'exam' ? 'all' : startTarget;
            }

            els.homeView.classList.add('hidden');
            els.studyView.classList.remove('hidden');
            els.backHomeBtn.classList.remove('hidden');
            els.fontSizeGroup.classList.remove('hidden');
            els.fontSizeGroup.classList.add('flex');

            const activeQuarter = getQuarterForChapter(activeChapter);
            els.studyChapterBadge.textContent = `${activeQuarter.label} · ${info.label}`;

            if (Array.isArray(info.titleParts)) {
                els.studyChapterTitle.innerHTML = info.titleParts
                    .map(part => `<span class="block leading-snug text-sm sm:text-base">${escapeHtml(part)}</span>`)
                    .join('');
            } else {
                els.studyChapterTitle.textContent = getChapterDisplayTitle(info);
            }

            els.arcadeStartScreen.classList.remove('hidden');
            els.arcadePlayScreen.classList.add('hidden');
            els.arcadeResultScreen.classList.add('hidden');

            applyThemeAndFont();
            updateTimerDisplay();
            applyStudyTab();
            startTimer();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function switchStudyTab(tab) {
            if (currentRoute !== 'study') return;
            stopArcadeTimer();
            studyTab = tab === 'exam' ? 'exam' : 'study';
            if (studyTab === 'exam' && state.viewMode === 'arcade') {
                els.arcadeStartScreen.classList.remove('hidden');
                els.arcadePlayScreen.classList.add('hidden');
                els.arcadeResultScreen.classList.add('hidden');
            }
            applyStudyTab();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function updateArcadeDifficultyUI() {
            const info = getChapterInfo(activeChapter);
            const meta = getDifficultyMeta(activeDifficulty);
            els.arcadeDiffBadge.textContent = `${meta.label} · ${meta.shortDesc}`;
            els.arcadeDiffBadge.className = `inline-block mb-2 px-3 py-1 rounded-full text-xs font-extrabold ${meta.badgeCls}`;
            els.arcadePlayDiffBadge.textContent = meta.label;
            els.arcadePlayDiffBadge.className = `px-2 py-0.5 rounded-full text-[11px] font-bold ${meta.badgeCls}`;
            els.arcadeStartDesc.innerHTML = `${escapeHtml(info ? info.label : `계 ${activeChapter}장`)} · ${escapeHtml(meta.arcadeDesc)}<br>연속 정답 시 <strong>콤보 보너스</strong>가 쌓입니다.`;

            const isEssay = activeDifficulty === 'essay';
            const presets = isEssay
                ? [{ t: 60, label: '여유 (60초)' }, { t: 45, label: '보통 (45초)' }, { t: 30, label: '스피드 (30초)' }]
                : [{ t: 20, label: '여유 (20초)' }, { t: 15, label: '보통 (15초)' }, { t: 10, label: '스피드 (10초)' }];

            if (!presets.some(p => p.t === arcade.timeLimit)) {
                arcade.timeLimit = presets[1].t;
            }

            els.arcadeTimeBtnGroup.innerHTML = `<span class="text-xs font-semibold text-stone-500 dark:text-slate-400 mr-1">제한 시간:</span>`
                + presets.map(p => {
                    const active = arcade.timeLimit === p.t;
                    return `<button type="button" data-arcade-time="${p.t}" class="arcade-time-btn px-3.5 py-1.5 rounded-full text-xs font-bold border transition ${
                        active
                            ? 'border-indigo-500 bg-indigo-600 text-white'
                            : 'border-stone-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-stone-700 dark:text-slate-300'
                    }">${p.label}</button>`;
                }).join('');
        }

        function applyDifficultyBarUI() {
            const meta = getDifficultyMeta(activeDifficulty);
            document.querySelectorAll('.diff-btn').forEach(btn => {
                const isActive = btn.dataset.difficulty === activeDifficulty;
                btn.className = isActive
                    ? 'diff-btn px-3 py-2 rounded-lg text-xs font-extrabold transition active:scale-95 text-center whitespace-nowrap bg-white dark:bg-slate-700 text-indigo-600 dark:text-indigo-300 shadow-sm'
                    : 'diff-btn px-3 py-2 rounded-lg text-xs font-bold transition active:scale-95 text-center whitespace-nowrap text-stone-600 dark:text-slate-400 hover:text-stone-900 dark:hover:text-white';
            });

            const showReroll = activeDifficulty === 'normal' || activeDifficulty === 'hard';
            els.rerollBlanksBtn.classList.toggle('hidden', !showReroll);
            els.reshuffleOrderBtn.classList.toggle('hidden', !siteMeta.examRandomOrder);
            els.randomOrderToggle.checked = !!siteMeta.examRandomOrder;
            els.examDifficultyTip.textContent = meta.tip;
            els.bannerRerollBtn.classList.toggle('hidden', !(activeDifficulty === 'normal' || activeDifficulty === 'hard'));

            // 서술 모드에서는 '전체 초성 힌트' 안내 문구 그대로 잘 동작
            const allFilterBtn = els.filterRow.querySelector('button[data-filter="all"]');
            if (allFilterBtn) allFilterBtn.textContent = `전체 (${QUIZ_DATA.length})`;
            els.totalBlankCount.textContent = TOTAL_BLANKS;

            updateArcadeDifficultyUI();
        }

        function applyStudyTab() {
            if (currentRoute !== 'study') return;
            const info = getChapterInfo(activeChapter);
            const quiz = CHAPTER_QUIZZES[activeChapter];
            if (!info || !quiz) return;
            const baseItems = getBaseItems(activeChapter);

            const activeTabCls = ['bg-indigo-600', 'dark:bg-indigo-500', 'text-white', 'shadow-sm'];
            const inactiveTabCls = ['text-stone-600', 'dark:text-slate-300', 'hover:text-stone-900', 'dark:hover:text-white', 'hover:bg-white/60', 'dark:hover:bg-slate-700/60'];

            const isStudy = studyTab === 'study';
            els.tabStudyBtn.setAttribute('aria-selected', String(isStudy));
            els.tabExamBtn.setAttribute('aria-selected', String(!isStudy));
            els.tabStudyBtn.classList.remove(...activeTabCls, ...inactiveTabCls);
            els.tabExamBtn.classList.remove(...activeTabCls, ...inactiveTabCls);
            els.tabStudyBtn.classList.add(...(isStudy ? activeTabCls : inactiveTabCls));
            els.tabExamBtn.classList.add(...(!isStudy ? activeTabCls : inactiveTabCls));

            if (isStudy) {
                els.headerTitle.textContent = `${info.label} 학습하기`;
                els.headerSubtitle.textContent = `전체 ${baseItems.length}절 · 빈칸 없는 전체 구절 · ${quiz.editionNote}`;
                els.headerTimerBox.classList.add('hidden');
                els.headerTimerBox.classList.remove('flex', 'sm:flex');
                els.studyProgressRow.classList.add('hidden');
                els.studyProgressRow.classList.remove('flex');
                els.studyBestBadge.classList.add('hidden');

                els.studyReadingSection.classList.remove('hidden');
                els.examControlPanel.classList.add('hidden');
                els.resultBanner.classList.add('hidden');
                els.quizContainer.classList.add('hidden');
                els.arcadeContainer.classList.add('hidden');
                els.emptyState.classList.add('hidden');
                els.singleNav.classList.add('hidden');
                els.bottomActionBar.classList.add('hidden');

                renderStudyReading();
            } else {
                const meta = getDifficultyMeta(activeDifficulty);
                els.headerTitle.textContent = `${info.label} 시험보기`;
                els.headerSubtitle.textContent = activeDifficulty === 'essay'
                    ? `${meta.label} · 총 ${QUIZ_DATA.length}절 · 전체 구절 쓰기 · ${quiz.editionNote}`
                    : `${meta.label} · 총 ${QUIZ_DATA.length}문항 · ${TOTAL_BLANKS}개 괄호${activeDifficulty !== 'easy' ? ' (랜덤)' : ''} · ${quiz.editionNote}`;
                els.headerTimerBox.classList.remove('flex');
                els.headerTimerBox.classList.add('hidden', 'sm:flex');
                els.studyProgressRow.classList.remove('hidden');
                els.studyProgressRow.classList.add('flex');
                updateStudyBestBadge();

                els.studyReadingSection.classList.add('hidden');
                els.examControlPanel.classList.remove('hidden');

                applyDifficultyBarUI();
                applyAppearance();
                if (state.viewMode !== 'arcade') {
                    renderQuiz();
                } else {
                    updateStats();
                }
            }
        }

        function getReadingFontSizeClass() {
            const map = {
                '-3': 'text-[14px] leading-[1.85]',
                '-2': 'text-[15px] leading-[1.9]',
                '-1': 'text-base leading-[1.95]',
                '0': 'text-[17px] sm:text-lg leading-[2.05]',
                '1': 'text-lg sm:text-xl leading-[2.1]',
                '2': 'text-xl sm:text-2xl leading-[2.15]'
            };
            return map[String(siteMeta.fontSizeStep)] || map['0'];
        }

        function renderStudyReading() {
            if (currentRoute !== 'study' || studyTab !== 'study') return;

            const baseItems = getBaseItems(activeChapter);
            const activeCls = ['bg-white', 'dark:bg-slate-700', 'text-indigo-600', 'dark:text-indigo-300', 'shadow-sm'];
            const inactiveCls = ['text-stone-600', 'dark:text-slate-400', 'hover:text-stone-900', 'dark:hover:text-white'];
            const isCardMode = siteMeta.studyReadingMode !== 'flow';

            els.readingModeCardBtn.classList.remove(...activeCls, ...inactiveCls);
            els.readingModeFlowBtn.classList.remove(...activeCls, ...inactiveCls);
            els.readingModeCardBtn.classList.add(...(isCardMode ? activeCls : inactiveCls));
            els.readingModeFlowBtn.classList.add(...(!isCardMode ? activeCls : inactiveCls));
            els.readingHighlightToggle.checked = !!siteMeta.studyHighlightKey;

            const fontClass = siteMeta.fontFamily === 'serif' ? 'font-serif' : 'font-sans';
            const sizeClass = getReadingFontSizeClass();

            const formatSegmentsHtml = (q) => q.segments.map(seg => {
                if (typeof seg === 'string') return escapeHtml(seg);
                if (siteMeta.studyHighlightKey) {
                    return `<mark class="bg-indigo-100/90 dark:bg-indigo-900/50 text-indigo-900 dark:text-indigo-200 font-semibold px-1.5 py-0.5 rounded-md underline decoration-indigo-400/60 underline-offset-4">${escapeHtml(seg.answer)}</mark>`;
                }
                return escapeHtml(seg.answer);
            }).join('');

            els.readingContentContainer.innerHTML = '';

            if (isCardMode) {
                baseItems.forEach(q => {
                    const card = document.createElement('article');
                    card.className = 'bg-white dark:bg-slate-900 rounded-2xl border border-stone-200 dark:border-slate-800 p-4 sm:p-6 shadow-sm transition-colors';
                    card.innerHTML = `
                        <div class="flex items-center justify-between gap-2 pb-2.5 mb-3 border-b border-stone-100 dark:border-slate-800">
                            <div class="flex items-center gap-2">
                                <span class="px-2.5 py-0.5 rounded-lg bg-stone-100 dark:bg-slate-800 text-stone-700 dark:text-slate-200 font-bold text-xs sm:text-sm">${String(q.id).padStart(2, '0')}</span>
                                <span class="font-bold text-indigo-700 dark:text-indigo-400 text-sm sm:text-base">${escapeHtml(q.ref)}</span>
                            </div>
                            <button type="button" data-copy-verse-id="${q.id}" class="px-2.5 py-1 rounded-lg text-xs font-medium border border-stone-200 dark:border-slate-700 bg-stone-50 dark:bg-slate-800 hover:bg-stone-100 dark:hover:bg-slate-700 text-stone-600 dark:text-slate-300 transition active:scale-95">
                                구절 복사
                            </button>
                        </div>
                        <p class="${fontClass} ${sizeClass} text-stone-800 dark:text-slate-100 break-keep">${formatSegmentsHtml(q)}</p>
                    `;
                    els.readingContentContainer.appendChild(card);
                });
            } else {
                const sheet = document.createElement('article');
                sheet.className = 'bg-white dark:bg-slate-900 rounded-2xl border border-stone-200 dark:border-slate-800 p-5 sm:p-8 shadow-sm space-y-3.5';
                sheet.innerHTML = baseItems.map(q => {
                    const verseNum = q.ref && q.ref.includes(':') ? q.ref.split(':')[1] : q.id;
                    return `<p class="${fontClass} ${sizeClass} text-stone-800 dark:text-slate-100 break-keep"><span class="inline-flex items-center justify-center min-w-[1.5rem] px-1.5 py-0.5 mr-2 rounded-md bg-indigo-50 dark:bg-indigo-950/60 text-indigo-700 dark:text-indigo-300 font-sans text-xs font-extrabold align-baseline select-none">${escapeHtml(verseNum)}</span>${formatSegmentsHtml(q)}</p>`;
                }).join('');
                els.readingContentContainer.appendChild(sheet);
            }
        }

        /* =====================================================================
         * 6. 홈 화면 렌더링 (계 22장 진행률 요약 + 지표 스트립 + 분기별 목차)
         * ===================================================================== */
        function renderHome() {
            const rev22 = getChapterProgress(22);
            els.heroRev22Pct.textContent = `${rev22.pct}%`;
            els.heroRev22Bar.style.width = `${rev22.pct}%`;
            els.heroRev22Bar.classList.toggle('bg-emerald-500', rev22.total > 0 && rev22.correct === rev22.total);
            els.heroRev22Bar.classList.toggle('bg-indigo-500', !(rev22.total > 0 && rev22.correct === rev22.total));
            els.heroRev22Filled.textContent = `${rev22.filled}/${rev22.total}`;
            els.heroRev22Correct.textContent = `${rev22.correct}`;
            els.heroRev22Best.textContent = rev22.best > 0 ? rev22.best.toLocaleString() : '-';

            const readyCount = CHAPTER_LIST.filter(item => !!CHAPTER_QUIZZES[item.chapter]).length;
            const bookmarkedCount = CHAPTER_LIST.filter(item => !CHAPTER_QUIZZES[item.chapter] && !!siteMeta.bookmarks[item.chapter]).length;
            const bestValues = Object.values(siteMeta.arcadeBestScores || {}).map(Number).filter(n => n > 0);
            const overallBest = bestValues.length > 0 ? Math.max(...bestValues) : 0;

            els.statTotalChapters.textContent = `${CHAPTER_LIST.length}장`;
            els.statReadyChapters.textContent = `${readyCount}장`;
            els.statBookmarkedCount.textContent = `${bookmarkedCount}장`;
            els.statBestScore.textContent = overallBest > 0 ? `${overallBest.toLocaleString()}점` : '-';

            document.querySelectorAll('.ch-filter-btn').forEach(btn => {
                const active = btn.dataset.chFilter === chapterFilter;
                btn.className = active
                    ? 'ch-filter-btn px-3 py-1.5 rounded-full font-semibold transition bg-indigo-600 text-white shadow-sm'
                    : 'ch-filter-btn px-3 py-1.5 rounded-full font-semibold transition bg-stone-100 dark:bg-slate-800 text-stone-600 dark:text-slate-300 hover:bg-stone-200 dark:hover:bg-slate-700';
            });

            const q = chapterSearchQuery.trim().toLowerCase();
            const filtered = CHAPTER_LIST.filter(item => {
                const isReady = !!CHAPTER_QUIZZES[item.chapter];
                const isBookmarked = !!siteMeta.bookmarks[item.chapter];
                const itemQuarter = getQuarterForChapter(item.chapter);

                if (chapterFilter === 'ready' && !isReady) return false;
                if (['q1', 'q2', 'q3', 'q4'].includes(chapterFilter) && itemQuarter.id !== chapterFilter) return false;
                if (chapterFilter === 'bookmark' && !isBookmarked) return false;

                if (!q) return true;
                const searchHaystack = [
                    String(item.chapter),
                    item.label,
                    itemQuarter.label,
                    itemQuarter.fullTitle,
                    ...(item.rawLines || [])
                ].join(' ').toLowerCase();
                return searchHaystack.includes(q);
            });

            els.chapterGrid.innerHTML = '';
            if (filtered.length === 0) {
                els.chapterEmptyState.classList.remove('hidden');
                return;
            }
            els.chapterEmptyState.classList.add('hidden');

            QUARTERS.forEach(quarter => {
                const quarterItems = filtered.filter(item => item.chapter >= quarter.start && item.chapter <= quarter.end);
                if (quarterItems.length === 0) return;

                const fullQuarterChapters = CHAPTER_LIST.filter(item => item.chapter >= quarter.start && item.chapter <= quarter.end);
                const readyInQuarter = fullQuarterChapters.filter(item => !!CHAPTER_QUIZZES[item.chapter]).length;
                const readyPct = fullQuarterChapters.length > 0
                    ? Math.round((readyInQuarter / fullQuarterChapters.length) * 100)
                    : 0;

                const sectionEl = document.createElement('section');
                sectionEl.className = 'space-y-3';

                let quickFilterBtnHtml = '';
                if (chapterFilter === 'all') {
                    quickFilterBtnHtml = `<button type="button" data-set-ch-filter="${quarter.id}" class="px-2.5 py-1 rounded-lg border border-stone-200 dark:border-slate-700 bg-stone-50 dark:bg-slate-800 hover:bg-stone-100 dark:hover:bg-slate-700 text-[11px] font-semibold text-stone-600 dark:text-slate-300 transition active:scale-95 shrink-0">이 분기만 보기</button>`;
                } else if (chapterFilter === quarter.id) {
                    quickFilterBtnHtml = `<button type="button" data-set-ch-filter="all" class="px-2.5 py-1 rounded-lg border border-indigo-200 dark:border-indigo-800 bg-indigo-50 dark:bg-indigo-950/60 hover:bg-indigo-100 dark:hover:bg-indigo-900/50 text-[11px] font-semibold text-indigo-700 dark:text-indigo-300 transition active:scale-95 shrink-0">전체 분기 보기</button>`;
                }

                sectionEl.innerHTML = `
                    <div class="rounded-2xl border border-stone-200 dark:border-slate-800 bg-white dark:bg-slate-900 px-4 py-3 shadow-sm">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2.5">
                            <div class="flex items-center flex-wrap gap-2">
                                <span class="px-2.5 py-0.5 rounded-full text-xs font-extrabold ${quarter.badgeCls}">${escapeHtml(quarter.label)}</span>
                                <h3 class="text-sm sm:text-base font-extrabold text-stone-900 dark:text-white">${escapeHtml(quarter.fullTitle)}</h3>
                                <span class="text-xs font-medium text-stone-500 dark:text-slate-400">총 ${fullQuarterChapters.length}장</span>
                            </div>
                            <div class="flex items-center justify-between sm:justify-end gap-3">
                                <div class="flex items-center gap-2 min-w-[140px]">
                                    <span class="text-[11px] font-semibold text-stone-500 dark:text-slate-400 shrink-0">학습 가능 <strong class="text-stone-800 dark:text-slate-200 font-mono">${readyInQuarter}/${fullQuarterChapters.length}</strong></span>
                                    <div class="flex-1 h-1.5 min-w-[52px] bg-stone-200 dark:bg-slate-800 rounded-full overflow-hidden">
                                        <div class="h-full ${quarter.barCls} rounded-full transition-all duration-300" style="width: ${readyPct}%;"></div>
                                    </div>
                                </div>
                                ${quickFilterBtnHtml}
                            </div>
                        </div>
                    </div>
                `;

                const gridEl = document.createElement('div');
                gridEl.className = 'grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4';

                quarterItems.forEach(item => {
                    const prog = getChapterProgress(item.chapter);
                    const isBookmarked = !!siteMeta.bookmarks[item.chapter];
                    const card = document.createElement('article');

                    const titleHtml = Array.isArray(item.titleParts)
                        ? `<div class="space-y-1.5 mt-2">
                            ${item.titleParts.map(part => `
                                <p class="text-[13px] sm:text-sm font-bold text-stone-900 dark:text-white leading-snug break-keep rounded-xl bg-stone-50 dark:bg-slate-800/70 border border-stone-200/70 dark:border-slate-700/70 px-3 py-2">${escapeHtml(part)}</p>
                            `).join('')}
                           </div>`
                        : `<h3 class="mt-2.5 text-base font-bold text-stone-900 dark:text-white leading-snug break-keep">${escapeHtml(item.title)}</h3>`;

                    if (prog.ready) {
                        card.className = 'group flex flex-col justify-between rounded-2xl border-2 border-indigo-300 dark:border-indigo-700/80 bg-white dark:bg-slate-900 p-5 shadow-sm hover:shadow-md transition-all';
                        card.innerHTML = `
                            <div>
                                <div class="flex items-center justify-between gap-2">
                                    <div class="flex items-center gap-1.5">
                                        <span class="px-2.5 py-1 rounded-lg bg-indigo-600 text-white text-xs font-extrabold">${escapeHtml(item.label)}</span>
                                        <span class="px-2 py-0.5 rounded-full text-[10px] font-bold ${quarter.badgeCls}">${escapeHtml(quarter.label)}</span>
                                    </div>
                                    <span class="px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-emerald-100 dark:bg-emerald-900/50 text-emerald-700 dark:text-emerald-300">학습 가능</span>
                                </div>
                                ${titleHtml}
                                <div class="mt-4 space-y-1.5">
                                    <div class="flex items-center justify-between text-xs text-stone-500 dark:text-slate-400">
                                        <span>진행률(쉬움) <strong class="text-indigo-600 dark:text-indigo-400 font-mono">${prog.filled}/${prog.total}</strong></span>
                                        <span class="font-mono font-bold text-stone-700 dark:text-slate-200">${prog.pct}%</span>
                                    </div>
                                    <div class="h-2 bg-stone-200 dark:bg-slate-800 rounded-full overflow-hidden">
                                        <div class="h-full bg-indigo-500 rounded-full transition-all duration-300" style="width: ${prog.pct}%;"></div>
                                    </div>
                                    <div class="flex items-center justify-between text-[11px] text-stone-500 dark:text-slate-400 pt-0.5">
                                        <span>정답 ${prog.correct}개</span>
                                        <span>${prog.best > 0 ? `최고점 ${prog.best.toLocaleString()}점` : '아케이드 미도전'}</span>
                                    </div>
                                </div>
                            </div>
                            <div class="mt-4 pt-3 border-t border-stone-100 dark:border-slate-800 flex items-center gap-2">
                                <button type="button" data-open-ch="${item.chapter}" data-open-mode="study" class="flex-1 py-2.5 px-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold transition active:scale-95">
                                    학습하기
                                </button>
                                <button type="button" data-open-ch="${item.chapter}" data-open-mode="exam" class="flex-1 py-2.5 px-2.5 rounded-xl border border-indigo-200 dark:border-indigo-800 bg-indigo-50 dark:bg-indigo-950/60 hover:bg-indigo-100 dark:hover:bg-indigo-900/50 text-indigo-700 dark:text-indigo-300 text-xs font-bold transition active:scale-95">
                                    시험보기
                                </button>
                                <button type="button" data-open-ch="${item.chapter}" data-open-mode="arcade" class="py-2.5 px-3 rounded-xl border border-stone-200 dark:border-slate-700 bg-stone-50 dark:bg-slate-800 hover:bg-stone-100 dark:hover:bg-slate-700 text-stone-700 dark:text-slate-200 text-xs font-bold transition active:scale-95" title="아케이드 게임" aria-label="아케이드 게임">
                                    🎮
                                </button>
                            </div>
                        `;
                    } else {
                        card.className = 'flex flex-col justify-between rounded-2xl border border-stone-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-5 shadow-sm hover:border-stone-300 dark:hover:border-slate-700 transition-all';
                        card.innerHTML = `
                            <div>
                                <div class="flex items-center justify-between gap-2">
                                    <div class="flex items-center gap-1.5">
                                        <span class="px-2.5 py-1 rounded-lg bg-stone-100 dark:bg-slate-800 text-stone-700 dark:text-slate-200 text-xs font-extrabold">${escapeHtml(item.label)}</span>
                                        <span class="px-2 py-0.5 rounded-full text-[10px] font-bold ${quarter.badgeCls}">${escapeHtml(quarter.label)}</span>
                                    </div>
                                    <button type="button" data-toggle-bookmark="${item.chapter}" class="px-2 py-1 rounded-lg text-[11px] font-bold border transition active:scale-95 ${
                                        isBookmarked
                                            ? 'bg-amber-50 dark:bg-amber-950/50 border-amber-300 dark:border-amber-700 text-amber-700 dark:text-amber-300'
                                            : 'bg-stone-50 dark:bg-slate-800 border-stone-200 dark:border-slate-700 text-stone-500 dark:text-slate-400 hover:text-amber-600'
                                    }" title="다음 제작 찜하기">
                                        ${isBookmarked ? '★ 찜함' : '☆ 찜'}
                                    </button>
                                </div>
                                ${titleHtml}
                            </div>
                            <div class="mt-4 pt-3 border-t border-stone-100 dark:border-slate-800 flex items-center justify-between gap-2">
                                <span class="text-[11px] font-semibold text-stone-400 dark:text-slate-500">준비 중</span>
                                <button type="button" data-pending-ch="${item.chapter}" class="px-3 py-1.5 rounded-xl border border-stone-200 dark:border-slate-700 bg-stone-50 dark:bg-slate-800 hover:bg-stone-100 dark:hover:bg-slate-700 text-xs font-semibold text-stone-700 dark:text-slate-200 transition active:scale-95">
                                    상세 / 템플릿
                                </button>
                            </div>
                        `;
                    }

                    gridEl.appendChild(card);
                });

                sectionEl.appendChild(gridEl);
                els.chapterGrid.appendChild(sectionEl);
            });
        }

        /* =====================================================================
         * 7. 시험보기(쉬움·보통·어려움·서술) 렌더링 & 채점
         * ===================================================================== */
        function applyAppearance() {
            if (currentRoute !== 'study' || studyTab !== 'exam') return;

            document.documentElement.classList.toggle('dark', siteMeta.darkMode);
            els.sunIcon.classList.toggle('hidden', !siteMeta.darkMode);
            els.moonIcon.classList.toggle('hidden', siteMeta.darkMode);
            els.toggleFontBtn.textContent = siteMeta.fontFamily === 'serif' ? '고딕체' : '명조체';
            els.ignoreSpacesToggle.checked = state.ignoreSpaces;
            els.instantCheckToggle.checked = state.instantCheck;
            els.showHintAllToggle.checked = state.showHintAll;

            const activeCls = ['bg-white', 'dark:bg-slate-700', 'text-indigo-600', 'dark:text-indigo-300', 'shadow-sm'];
            const inactiveCls = ['text-stone-600', 'dark:text-slate-400'];
            [els.modeAllBtn, els.modeSingleBtn, els.modeArcadeBtn].forEach(b => {
                b.classList.remove(...activeCls);
                b.classList.add(...inactiveCls);
            });

            if (state.viewMode === 'all') {
                els.modeAllBtn.classList.add(...activeCls);
                els.modeAllBtn.classList.remove(...inactiveCls);
                els.filterRow.classList.remove('hidden');
                els.singleNav.classList.add('hidden');
                els.quizContainer.classList.remove('hidden');
                els.arcadeContainer.classList.add('hidden');
                els.bottomActionBar.classList.remove('hidden');
            } else if (state.viewMode === 'single') {
                els.modeSingleBtn.classList.add(...activeCls);
                els.modeSingleBtn.classList.remove(...inactiveCls);
                els.filterRow.classList.add('hidden');
                els.singleNav.classList.remove('hidden');
                els.quizContainer.classList.remove('hidden');
                els.arcadeContainer.classList.add('hidden');
                els.bottomActionBar.classList.remove('hidden');
            } else {
                els.modeArcadeBtn.classList.add(...activeCls);
                els.modeArcadeBtn.classList.remove(...inactiveCls);
                els.filterRow.classList.add('hidden');
                els.singleNav.classList.add('hidden');
                els.quizContainer.classList.add('hidden');
                els.emptyState.classList.add('hidden');
                els.resultBanner.classList.add('hidden');
                els.arcadeContainer.classList.remove('hidden');
                els.bottomActionBar.classList.add('hidden');
            }

            els.revealAllBtn.textContent = QUIZ_DATA.length > 0 && QUIZ_DATA.every(q => state.revealedVerses[q.id])
                ? '전체 정답 숨기기'
                : '전체 정답 보기';
        }

        function getFontSizeClass() {
            const map = {
                '-3': 'text-[13px] leading-[1.9]',
                '-2': 'text-sm leading-[2.0]',
                '-1': 'text-[15px] sm:text-base leading-[2.1]',
                '0': 'text-[17px] sm:text-lg leading-[2.3]',
                '1': 'text-lg sm:text-xl leading-[2.35]',
                '2': 'text-xl sm:text-2xl leading-[2.4]'
            };
            return map[String(siteMeta.fontSizeStep)] || map['0'];
        }

        function getUsageRefs(mapObj) {
            return QUIZ_DATA.filter(q => mapObj[q.id]).map(q => q.ref);
        }

        function updateStats() {
            if (currentRoute !== 'study' || studyTab !== 'exam') return;
            let filled = 0, correct = 0, wrong = 0;
            ALL_BLANKS.forEach(b => {
                if ((state.answers[b.id] || '').trim().length > 0) filled++;
                if (state.results[b.id] === 'correct') correct++;
                if (state.results[b.id] === 'wrong') wrong++;
            });

            els.filledCount.textContent = filled;
            els.totalBlankCount.textContent = TOTAL_BLANKS;
            els.correctCount.textContent = correct;
            els.wrongCount.textContent = wrong;
            const hintRefs = getUsageRefs(state.hintUsedVerses);
            const revealRefs = getUsageRefs(state.revealUsedVerses);
            els.hintUsedCount.textContent = hintRefs.length;
            els.revealUsedCount.textContent = revealRefs.length;

            const pct = TOTAL_BLANKS > 0 ? Math.round((filled / TOTAL_BLANKS) * 100) : 0;
            els.progressBar.style.width = `${pct}%`;
            els.progressBar.classList.toggle('bg-emerald-500', TOTAL_BLANKS > 0 && correct === TOTAL_BLANKS);
            els.progressBar.classList.toggle('bg-indigo-500', !(TOTAL_BLANKS > 0 && correct === TOTAL_BLANKS));

            if (state.gradedOnce && state.viewMode !== 'arcade') {
                renderResultBanner(correct, wrong, TOTAL_BLANKS - filled, hintRefs, revealRefs);
            } else {
                els.resultBanner.classList.add('hidden');
            }
        }

        function renderResultBanner(correct, wrong, empty, hintRefs, revealRefs) {
            const meta = getDifficultyMeta(activeDifficulty);
            const score = TOTAL_BLANKS > 0 ? Math.round((correct / TOTAL_BLANKS) * 100) : 0;
            els.resultBanner.className = 'mb-5 rounded-2xl p-4 sm:p-5 border shadow-sm transition-all ' + (
                correct === TOTAL_BLANKS
                    ? 'bg-emerald-50 border-emerald-200 text-emerald-900 dark:bg-emerald-950/40 dark:border-emerald-800 dark:text-emerald-200'
                    : 'bg-indigo-50 border-indigo-200 text-indigo-900 dark:bg-indigo-950/40 dark:border-indigo-800 dark:text-indigo-200'
            );
            els.bannerTitle.textContent = correct === TOTAL_BLANKS
                ? `🎉 [${meta.label}] 완벽합니다! 100점 (${correct}/${TOTAL_BLANKS})`
                : `📝 [${meta.label}] 채점 결과: ${score}점 (정답 ${correct}/${TOTAL_BLANKS})`;
            els.bannerDesc.textContent = `오답 ${wrong}개, 빈칸 ${empty}개 · 소요 시간: ${formatTime(state.elapsedSeconds)}`;
            const logs = [];
            if (hintRefs.length) logs.push(`💡 힌트(${hintRefs.length}): ${hintRefs.join(', ')}`);
            if (revealRefs.length) logs.push(`👀 정답확인(${revealRefs.length}): ${revealRefs.join(', ')}`);
            els.bannerUsageLog.textContent = logs.join('  |  ');
            els.retryWrongBtn.classList.toggle('hidden', correct === TOTAL_BLANKS);
            els.bannerRerollBtn.classList.toggle('hidden', !(activeDifficulty === 'normal' || activeDifficulty === 'hard'));
        }

        function renderQuiz() {
            if (currentRoute !== 'study' || studyTab !== 'exam' || state.viewMode === 'arcade') return;

            const list = state.viewMode === 'single'
                ? [QUIZ_DATA[state.currentIndex]]
                : state.filter === 'unsolved'
                    ? QUIZ_DATA.filter(q => q.segments.filter(s => typeof s === 'object').some(b => state.results[b.id] !== 'correct'))
                    : state.filter === 'wrong'
                        ? QUIZ_DATA.filter(q => q.segments.filter(s => typeof s === 'object').some(b => state.results[b.id] === 'wrong'))
                        : QUIZ_DATA;

            els.quizContainer.innerHTML = '';
            document.querySelectorAll('.filter-btn').forEach(btn => {
                const active = btn.dataset.filter === state.filter;
                btn.className = active
                    ? 'filter-btn px-2.5 py-1 rounded-full font-semibold bg-indigo-50 dark:bg-indigo-950/60 text-indigo-700 dark:text-indigo-300 border border-indigo-200 dark:border-indigo-800 transition'
                    : 'filter-btn px-2.5 py-1 rounded-full font-medium bg-stone-50 dark:bg-slate-800 text-stone-600 dark:text-slate-400 border border-stone-200 dark:border-slate-700 transition';
            });

            if (state.viewMode === 'single') {
                els.singleCounter.textContent = `${state.currentIndex + 1} / ${QUIZ_DATA.length}`;
                els.prevVerseBtn.disabled = state.currentIndex === 0;
                els.nextVerseBtn.disabled = state.currentIndex === QUIZ_DATA.length - 1;
            }

            if (list.length === 0) {
                els.emptyState.classList.remove('hidden');
                updateStats();
                return;
            }
            els.emptyState.classList.add('hidden');

            const fontClass = siteMeta.fontFamily === 'serif' ? 'font-serif' : 'font-sans';
            const sizeClass = getFontSizeClass();
            const isEssayMode = activeDifficulty === 'essay';

            list.forEach((q, renderIdx) => {
                const blanks = q.segments.filter(s => typeof s === 'object');
                const results = blanks.map(b => state.results[b.id]);
                const qStatus = results.every(r => r === 'correct') ? 'correct' : results.some(r => r === 'wrong') ? 'wrong' : 'none';
                const isRevealed = !!state.revealedVerses[q.id];
                const isHinted = state.showHintAll || !!state.hintedVerses[q.id];

                let borderCls = 'border-stone-200 dark:border-slate-800';
                let badge = '';
                if (qStatus === 'correct') {
                    borderCls = 'border-emerald-300 dark:border-emerald-700/80';
                    badge = `<span class="px-2 py-0.5 rounded-full text-[11px] font-bold bg-emerald-100 dark:bg-emerald-900/60 text-emerald-700 dark:text-emerald-300">정답</span>`;
                } else if (qStatus === 'wrong') {
                    borderCls = 'border-rose-300 dark:border-rose-700/80';
                    badge = `<span class="px-2 py-0.5 rounded-full text-[11px] font-bold bg-rose-100 dark:bg-rose-900/60 text-rose-700 dark:text-rose-300">오답</span>`;
                }
                if (state.hintUsedVerses[q.id]) badge += ` <span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-amber-100 dark:bg-amber-900/50 text-amber-700 dark:text-amber-300">힌트</span>`;
                if (state.revealUsedVerses[q.id]) badge += ` <span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-sky-100 dark:bg-sky-900/50 text-sky-700 dark:text-sky-300">정답봄</span>`;

                const displayOrderNum = siteMeta.examRandomOrder
                    ? (state.viewMode === 'single' ? state.currentIndex + 1 : renderIdx + 1)
                    : q.id;

                const card = document.createElement('article');
                card.id = `verse-card-${q.id}`;
                card.className = `bg-white dark:bg-slate-900 rounded-2xl border ${borderCls} p-4 sm:p-6 shadow-sm transition-all`;
                card.innerHTML = `
                    <div class="flex flex-wrap items-center justify-between gap-2 pb-3 mb-3 border-b border-stone-100 dark:border-slate-800">
                        <div class="flex items-center flex-wrap gap-2">
                            <span class="px-2.5 py-0.5 rounded-lg bg-stone-100 dark:bg-slate-800 text-stone-700 dark:text-slate-200 font-bold text-xs sm:text-sm">${String(displayOrderNum).padStart(2, '0')}</span>
                            <span class="font-bold text-indigo-700 dark:text-indigo-400 text-sm sm:text-base">${escapeHtml(q.ref)}</span>
                            ${isEssayMode ? `<span class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-purple-100 dark:bg-purple-900/50 text-purple-700 dark:text-purple-300">서술</span>` : ''}
                            ${badge}
                        </div>
                        <div class="flex items-center gap-1.5">
                            <button type="button" data-action="hint" data-qid="${q.id}" class="px-2.5 py-1.5 rounded-lg text-xs font-medium border bg-stone-50 dark:bg-slate-800 border-stone-200 dark:border-slate-700 text-stone-600 dark:text-slate-300">초성 힌트</button>
                            <button type="button" data-action="reveal" data-qid="${q.id}" class="px-2.5 py-1.5 rounded-lg text-xs font-medium border bg-stone-50 dark:bg-slate-800 border-stone-200 dark:border-slate-700 text-stone-600 dark:text-slate-300">${isRevealed ? '정답 닫기' : '정답 보기'}</button>
                            <button type="button" data-action="check" data-qid="${q.id}" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-indigo-50 dark:bg-indigo-950/60 border border-indigo-200 dark:border-indigo-800 text-indigo-700 dark:text-indigo-300">확인</button>
                        </div>
                    </div>`;

                const body = document.createElement('div');
                body.className = `${fontClass} ${sizeClass} text-stone-800 dark:text-slate-100 break-keep`;

                if (isEssayMode && blanks.length === 1) {
                    const seg = blanks[0];
                    const val = state.answers[seg.id] || '';
                    const res = state.results[seg.id];
                    const areaStyle = res === 'correct'
                        ? 'bg-emerald-50 dark:bg-emerald-950/40 border-emerald-500 text-emerald-900 dark:text-emerald-200 font-semibold'
                        : res === 'wrong'
                            ? 'bg-rose-50 dark:bg-rose-950/40 border-rose-500 text-rose-900 dark:text-rose-200'
                            : 'bg-stone-50 dark:bg-slate-800/80 border-stone-300 dark:border-slate-600 text-stone-900 dark:text-white';

                    const ta = document.createElement('textarea');
                    ta.rows = 2;
                    ta.dataset.blankId = seg.id;
                    ta.dataset.qid = q.id;
                    ta.value = val;
                    ta.autocomplete = 'off';
                    ta.spellcheck = false;
                    ta.placeholder = isHinted
                        ? extractInitials(seg.answer)
                        : `${q.ref} 구절 전체를 입력하세요...`;
                    ta.className = `blank-input w-full px-4 py-3 rounded-xl border-2 resize-none leading-relaxed ${fontClass} ${areaStyle}`;
                    body.appendChild(ta);

                    requestAnimationFrame(() => autoResizeTextarea(ta));

                    if (res === 'wrong' && val.trim().length > 0 && !isRevealed) {
                        const diffBox = document.createElement('div');
                        diffBox.className = 'mt-3 p-3 rounded-xl bg-stone-50 dark:bg-slate-800/60 border border-stone-200 dark:border-slate-700 text-xs sm:text-sm leading-relaxed space-y-1.5 font-sans';
                        diffBox.innerHTML = `
                            <div class="flex flex-wrap items-center justify-between gap-1 text-[11px] text-stone-500 dark:text-slate-400">
                                <span class="font-bold text-rose-600 dark:text-rose-400">오답 비교</span>
                                <span><span class="px-1 rounded bg-amber-200/80 dark:bg-amber-900/60 text-amber-950 dark:text-amber-100">노란색</span> 빠짐·정답 / <span class="px-1 rounded bg-rose-200/80 dark:bg-rose-900/60 text-rose-900 dark:text-rose-200 line-through">취소선</span> 오타</span>
                            </div>
                            <div class="${fontClass} text-sm sm:text-base leading-relaxed break-keep">${renderEssayDiffHtml(seg.answer, val, state.ignoreSpaces)}</div>
                        `;
                        body.appendChild(diffBox);
                    }
                } else {
                    q.segments.forEach(seg => {
                        if (typeof seg === 'string') {
                            const sp = document.createElement('span');
                            sp.textContent = seg;
                            body.appendChild(sp);
                        } else {
                            const val = state.answers[seg.id] || '';
                            const res = state.results[seg.id];
                            const inputStyle = res === 'correct'
                                ? 'bg-emerald-50 dark:bg-emerald-950/40 border-emerald-500 text-emerald-900 dark:text-emerald-200 font-semibold'
                                : res === 'wrong'
                                    ? 'bg-rose-50 dark:bg-rose-950/40 border-rose-500 text-rose-900 dark:text-rose-200'
                                    : 'bg-stone-50 dark:bg-slate-800/80 border-stone-300 dark:border-slate-600 text-stone-900 dark:text-white';

                            const wrapper = document.createElement('span');
                            wrapper.className = 'inline-flex items-baseline flex-nowrap w-fit max-w-full align-baseline mx-0.5 my-1 px-2 py-0.5 rounded-xl bg-stone-100/70 dark:bg-slate-800/50 border border-stone-200/80 dark:border-slate-700/80';
                            wrapper.innerHTML = `<span class="text-stone-400 font-sans select-none mr-1 text-sm">(${escapeHtml(seg.num)}</span>`;

                            const inp = document.createElement('input');
                            inp.type = 'text';
                            inp.dataset.blankId = seg.id;
                            inp.dataset.qid = q.id;
                            inp.value = val;
                            inp.autocomplete = 'off';
                            inp.spellcheck = false;
                            inp.placeholder = isHinted ? extractInitials(seg.answer) : '입력';
                            inp.style.width = calcInputWidth(seg.answer, val);
                            inp.className = `blank-input px-2 py-1 rounded-lg border-b-2 text-center font-sans ${inputStyle}`;

                            wrapper.appendChild(inp);
                            if (res === 'correct') wrapper.insertAdjacentHTML('beforeend', `<span class="text-emerald-600 dark:text-emerald-400 font-bold ml-1 text-sm select-none">✓</span>`);
                            else if (res === 'wrong') wrapper.insertAdjacentHTML('beforeend', `<span class="text-rose-600 dark:text-rose-400 font-bold ml-1 text-sm select-none">✕</span>`);
                            wrapper.insertAdjacentHTML('beforeend', `<span class="text-stone-400 font-sans select-none ml-1 text-sm">)</span>`);
                            body.appendChild(wrapper);
                        }
                    });
                }
                card.appendChild(body);

                const footItems = [];
                if (isRevealed) {
                    if (isEssayMode && blanks.length === 1) {
                        footItems.push(`<div class="text-xs sm:text-sm text-sky-700 dark:text-sky-300 leading-relaxed break-keep"><strong>원문 정답:</strong> ${escapeHtml(blanks[0].answer)}</div>`);
                    } else {
                        blanks.forEach(b => footItems.push(`<div class="text-xs sm:text-sm text-sky-700 dark:text-sky-300"><strong>${escapeHtml(b.num)} 정답:</strong> ${escapeHtml(b.answer)}</div>`));
                    }
                } else if (isHinted) {
                    if (isEssayMode && blanks.length === 1) {
                        footItems.push(`<div class="text-xs sm:text-sm text-amber-700 dark:text-amber-300 leading-relaxed break-keep">💡 초성: ${escapeHtml(extractInitials(blanks[0].answer))}</div>`);
                    } else {
                        footItems.push(`<div class="text-xs sm:text-sm text-amber-700 dark:text-amber-300">💡 초성: ${blanks.map(b => `${escapeHtml(b.num)} ${escapeHtml(extractInitials(b.answer))}`).join(' · ')}</div>`);
                    }
                }
                if (footItems.length) {
                    const ft = document.createElement('div');
                    ft.className = 'mt-3 pt-3 border-t border-dashed border-stone-200 dark:border-slate-700 space-y-1';
                    ft.innerHTML = footItems.join('');
                    card.appendChild(ft);
                }
                els.quizContainer.appendChild(card);
            });
            updateStats();
        }

        function focusNextBlank(currentBlankId) {
            const inputs = Array.from(document.querySelectorAll('#quizContainer .blank-input'));
            const idx = inputs.findIndex(el => Number(el.dataset.blankId) === Number(currentBlankId));
            if (idx >= 0 && idx < inputs.length - 1) {
                const nextEl = inputs[idx + 1];
                nextEl.focus();
                nextEl.scrollIntoView({ behavior: 'smooth', block: 'center' });
            } else if (state.viewMode === 'single' && state.currentIndex < QUIZ_DATA.length - 1) {
                state.currentIndex++;
                renderQuiz();
                const first = document.querySelector('#quizContainer .blank-input');
                if (first) {
                    first.focus();
                    first.scrollIntoView({ behavior: 'smooth', block: 'center' });
                }
            }
        }

        function applyInlineInputStatus(inputEl, status) {
            inputEl.classList.remove(
                'bg-stone-50','dark:bg-slate-800/80','border-stone-300','dark:border-slate-600','text-stone-900','dark:text-white',
                'bg-emerald-50','dark:bg-emerald-950/40','border-emerald-500','text-emerald-900','dark:text-emerald-200','font-semibold',
                'bg-rose-50','dark:bg-rose-950/40','border-rose-500','text-rose-900','dark:text-rose-200'
            );
            if (status === 'correct') inputEl.classList.add('bg-emerald-50','dark:bg-emerald-950/40','border-emerald-500','text-emerald-900','dark:text-emerald-200','font-semibold');
            else if (status === 'wrong') inputEl.classList.add('bg-rose-50','dark:bg-rose-950/40','border-rose-500','text-rose-900','dark:text-rose-200');
            else inputEl.classList.add('bg-stone-50','dark:bg-slate-800/80','border-stone-300','dark:border-slate-600','text-stone-900','dark:text-white');
        }

        function checkSingleVerse(qid) {
            const q = QUIZ_DATA.find(item => item.id === Number(qid));
            if (!q) return;
            const blanks = q.segments.filter(s => typeof s === 'object');
            let ok = 0;
            blanks.forEach(b => {
                const res = evaluateBlank(b, state.answers[b.id]);
                state.results[b.id] = res;
                if (res === 'correct') ok++;
            });
            saveState();
            renderQuiz();
            showToast(ok === blanks.length ? `✅ ${q.ref} 정답입니다!` : `📝 ${q.ref} 확인 완료 (${ok}/${blanks.length})`);
        }

        function gradeAll() {
            let ok = 0;
            ALL_BLANKS.forEach(b => {
                const res = evaluateBlank(b, state.answers[b.id]);
                state.results[b.id] = res;
                if (res === 'correct') ok++;
            });
            state.gradedOnce = true;
            if (state.viewMode === 'all') state.filter = 'all';
            saveState();
            renderQuiz();
            window.scrollTo({ top: 0, behavior: 'smooth' });
            showToast(`채점 완료: ${ok}/${TOTAL_BLANKS} 정답`);
        }

        function retryWrongOnly() {
            ALL_BLANKS.forEach(b => {
                if (state.results[b.id] !== 'correct') {
                    state.answers[b.id] = '';
                    delete state.results[b.id];
                }
            });
            state.revealedVerses = {};
            state.gradedOnce = false;
            if (state.viewMode === 'all') state.filter = 'unsolved';
            saveState();
            renderQuiz();
        }

        function resetAllConfirmed() {
            resetStateFields();
            const isRandomDiff = activeDifficulty === 'normal' || activeDifficulty === 'hard';
            prepareExamDataset(activeChapter, activeDifficulty, {
                forceReroll: isRandomDiff || siteMeta.examRandomOrder,
                preserveOrder: false
            });
            updateTimerDisplay();
            saveState();
            applyStudyTab();
            window.scrollTo({ top: 0, behavior: 'smooth' });
            showToast(isRandomDiff
                ? `초기화 및 새 랜덤 빈칸 (${TOTAL_BLANKS}개)으로 배치했습니다.`
                : siteMeta.examRandomOrder
                    ? '초기화 및 구절 순서를 새로 섞었습니다.'
                    : '초기화되었습니다.');
        }

        function copyResults() {
            const info = getChapterInfo(activeChapter);
            const meta = getDifficultyMeta(activeDifficulty);
            const correct = ALL_BLANKS.filter(b => state.results[b.id] === 'correct').length;
            const score = TOTAL_BLANKS > 0 ? Math.round((correct / TOTAL_BLANKS) * 100) : 0;
            const text = `[${info ? info.label : `계 ${activeChapter}장`} · ${meta.label} 결과]\n점수: ${score}점 (${correct}/${TOTAL_BLANKS})\n소요 시간: ${formatTime(state.elapsedSeconds)}`;
            copyToClipboard(text, '결과를 복사했습니다!');
        }

        function updateTimerDisplay() {
            els.timerDisplay.textContent = formatTime(state.elapsedSeconds);
        }

        function startTimer() {
            if (timerInterval) clearInterval(timerInterval);
            updateTimerDisplay();
            timerInterval = setInterval(() => {
                if (currentRoute === 'study' && studyTab === 'exam' && !document.hidden && !state.gradedOnce && state.viewMode !== 'arcade') {
                    state.elapsedSeconds++;
                    updateTimerDisplay();
                }
            }, 1000);
        }

        /* =====================================================================
         * 8. 아케이드 게임 엔진 (난이도 연동 · 매회 랜덤 생성 · 사운드 · 폭죽)
         * ===================================================================== */
        function getAudioContext() {
            try {
                if (!audioCtx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (!AudioCtx) return null;
                    audioCtx = new AudioCtx();
                }
                if (audioCtx.state === 'suspended') {
                    audioCtx.resume().catch(() => {});
                }
                return audioCtx;
            } catch (_) {
                return null;
            }
        }

        function playArcadeSound(type) {
            try {
                const ctx = getAudioContext();
                if (!ctx) return;
                const now = ctx.currentTime;

                if (type === 'hit') {
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(520, now);
                    osc.frequency.exponentialRampToValueAtTime(980, now + 0.12);
                    gain.gain.setValueAtTime(0.22, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.22);
                    osc.start(now);
                    osc.stop(now + 0.24);
                } else if (type === 'victory') {
                    const melody = [
                        { freq: 523.25, start: 0.00, dur: 0.12 },
                        { freq: 659.25, start: 0.11, dur: 0.12 },
                        { freq: 783.99, start: 0.22, dur: 0.12 },
                        { freq: 1046.50, start: 0.34, dur: 0.26 },
                        { freq: 783.99, start: 0.58, dur: 0.14 }
                    ];
                    melody.forEach(n => {
                        const osc = ctx.createOscillator();
                        const gain = ctx.createGain();
                        const startAt = now + n.start;
                        const endAt = startAt + n.dur;
                        osc.type = 'triangle';
                        osc.frequency.setValueAtTime(n.freq, startAt);
                        gain.gain.setValueAtTime(0.001, startAt);
                        gain.gain.linearRampToValueAtTime(0.22, startAt + 0.015);
                        gain.gain.exponentialRampToValueAtTime(0.001, endAt);
                        osc.connect(gain);
                        gain.connect(ctx.destination);
                        osc.start(startAt);
                        osc.stop(endAt + 0.02);
                    });

                    const chordStart = now + 0.72;
                    const chordEnd = chordStart + 1.0;
                    [523.25, 659.25, 783.99, 1046.50].forEach(freq => {
                        const osc = ctx.createOscillator();
                        const gain = ctx.createGain();
                        osc.type = 'triangle';
                        osc.frequency.setValueAtTime(freq, chordStart);
                        gain.gain.setValueAtTime(0.001, chordStart);
                        gain.gain.linearRampToValueAtTime(0.11, chordStart + 0.03);
                        gain.gain.exponentialRampToValueAtTime(0.001, chordEnd);
                        osc.connect(gain);
                        gain.connect(ctx.destination);
                        osc.start(chordStart);
                        osc.stop(chordEnd + 0.04);
                    });

                    [
                        { freq: 1318.51, start: 0.78 },
                        { freq: 1567.98, start: 0.90 }
                    ].forEach(sp => {
                        const osc = ctx.createOscillator();
                        const gain = ctx.createGain();
                        const startAt = now + sp.start;
                        osc.type = 'sine';
                        osc.frequency.setValueAtTime(sp.freq, startAt);
                        gain.gain.setValueAtTime(0.001, startAt);
                        gain.gain.linearRampToValueAtTime(0.08, startAt + 0.01);
                        gain.gain.exponentialRampToValueAtTime(0.001, startAt + 0.55);
                        osc.connect(gain);
                        gain.connect(ctx.destination);
                        osc.start(startAt);
                        osc.stop(startAt + 0.6);
                    });
                } else if (type === 'gameover') {
                    const notes = [
                        { freq: 293.66, start: 0.00, dur: 0.30, slideTo: null },
                        { freq: 277.18, start: 0.35, dur: 0.30, slideTo: null },
                        { freq: 261.63, start: 0.70, dur: 0.30, slideTo: null },
                        { freq: 246.94, start: 1.06, dur: 1.05, slideTo: 220.0 }
                    ];
                    notes.forEach((n, idx) => {
                        const osc = ctx.createOscillator();
                        const filter = ctx.createBiquadFilter();
                        const gain = ctx.createGain();
                        const startAt = now + n.start;
                        const endAt = startAt + n.dur;

                        osc.type = 'sawtooth';
                        osc.frequency.setValueAtTime(n.freq, startAt);

                        if (n.slideTo !== null) {
                            osc.frequency.exponentialRampToValueAtTime(n.slideTo, endAt - 0.05);
                            const lfo = ctx.createOscillator();
                            const lfoGain = ctx.createGain();
                            lfo.frequency.setValueAtTime(5.5, startAt);
                            lfoGain.gain.setValueAtTime(3.5, startAt);
                            lfo.connect(lfoGain);
                            lfoGain.connect(osc.frequency);
                            lfo.start(startAt);
                            lfo.stop(endAt + 0.05);
                        }

                        filter.type = 'lowpass';
                        filter.frequency.setValueAtTime(950, startAt);
                        if (idx === notes.length - 1) {
                            filter.frequency.exponentialRampToValueAtTime(420, endAt);
                        }

                        gain.gain.setValueAtTime(0.001, startAt);
                        gain.gain.linearRampToValueAtTime(0.20, startAt + 0.03);
                        gain.gain.setValueAtTime(0.18, endAt - 0.10);
                        gain.gain.exponentialRampToValueAtTime(0.001, endAt);

                        osc.connect(filter);
                        filter.connect(gain);
                        gain.connect(ctx.destination);
                        osc.start(startAt);
                        osc.stop(endAt + 0.05);
                    });
                } else {
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(190, now);
                    osc.frequency.linearRampToValueAtTime(110, now + 0.25);
                    gain.gain.setValueAtTime(0.2, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.28);
                    osc.start(now);
                    osc.stop(now + 0.30);
                }
            } catch (_) {}
        }

        function spawnShatterParticles(targetEl) {
            if (!targetEl) return;
            const rect = targetEl.getBoundingClientRect();
            const cx = rect.left + rect.width / 2;
            const cy = rect.top + rect.height / 2;
            const colors = ['#10b981', '#34d399', '#6366f1', '#f59e0b', '#38bdf8', '#fde047'];
            for (let i = 0; i < 18; i++) {
                const p = document.createElement('div');
                p.className = 'shatter-particle';
                const size = 5 + Math.random() * 8;
                p.style.width = `${size}px`;
                p.style.height = `${size}px`;
                p.style.left = `${cx}px`;
                p.style.top = `${cy}px`;
                p.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                document.body.appendChild(p);
                const angle = Math.random() * Math.PI * 2;
                const dist = 55 + Math.random() * 110;
                const tx = Math.cos(angle) * dist;
                const ty = Math.sin(angle) * dist + 25;
                const rot = (Math.random() - 0.5) * 540;
                p.animate([
                    { transform: 'translate(-50%, -50%) scale(1) rotate(0deg)', opacity: 1 },
                    { transform: `translate(calc(-50% + ${tx}px), calc(-50% + ${ty}px)) scale(0.2) rotate(${rot}deg)`, opacity: 0 }
                ], {
                    duration: 500 + Math.random() * 250,
                    easing: 'cubic-bezier(0.16, 1, 0.3, 1)'
                }).onfinish = () => p.remove();
            }
        }

        function spawnVictoryConfetti() {
            const cx = window.innerWidth / 2;
            const cy = window.innerHeight * 0.35;
            const colors = ['#f59e0b', '#10b981', '#6366f1', '#ec4899', '#38bdf8', '#fde047'];
            for (let i = 0; i < 36; i++) {
                const p = document.createElement('div');
                p.className = 'shatter-particle';
                const w = 7 + Math.random() * 8;
                const h = 5 + Math.random() * 10;
                p.style.width = `${w}px`;
                p.style.height = `${h}px`;
                p.style.left = `${cx}px`;
                p.style.top = `${cy}px`;
                p.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                document.body.appendChild(p);
                const angle = Math.random() * Math.PI * 2;
                const vel = 120 + Math.random() * 240;
                const tx = Math.cos(angle) * vel;
                const ty = Math.sin(angle) * vel + 60;
                const rot = (Math.random() - 0.5) * 900;
                p.animate([
                    { transform: 'translate(-50%,-50%) scale(1) rotate(0deg)', opacity: 1 },
                    { transform: `translate(calc(-50% + ${tx}px), calc(-50% + ${ty}px)) scale(0.5) rotate(${rot}deg)`, opacity: 0 }
                ], {
                    duration: 950 + Math.random() * 450,
                    easing: 'cubic-bezier(0.16, 1, 0.3, 1)'
                }).onfinish = () => p.remove();
            }
        }

        function triggerWrongEffect(msg = '틀렸습니다!') {
            playArcadeSound('miss');
            els.arcadeFlashOverlay.classList.remove('active');
            void els.arcadeFlashOverlay.offsetWidth;
            els.arcadeFlashOverlay.classList.add('active');
            els.arcadeCard.classList.remove('arcade-shake');
            void els.arcadeCard.offsetWidth;
            els.arcadeCard.classList.add('arcade-shake', 'border-rose-500', 'bg-rose-50', 'dark:bg-rose-950/40');
            els.arcadeFeedbackBadge.textContent = `❌ ${msg}`;
            els.arcadeFeedbackBadge.className = 'px-3 py-1 rounded-full text-sm font-black bg-rose-500 text-white shadow';
        }

        function stopArcadeTimer() {
            if (arcade.timerId) {
                clearInterval(arcade.timerId);
                arcade.timerId = null;
            }
        }

        function updateArcadeHUD() {
            els.arcadeScore.textContent = arcade.score.toLocaleString();
            els.arcadeCombo.textContent = arcade.combo;
            els.arcadeStage.textContent = `${Math.min(arcade.index + 1, arcade.queue.length)} / ${arcade.queue.length}`;
            els.arcadeLives.innerHTML = '❤️'.repeat(arcade.lives) + '🖤'.repeat(Math.max(0, 3 - arcade.lives));
        }

        function startArcadeGame() {
            getAudioContext();
            stopArcadeTimer();

            // 아케이드 시작 시마다 현재 난이도 기준으로 빈칸 & 구절 순서를 새로 랜덤 생성
            const freshItems = generateRandomQuizItems(activeChapter, getBaseItems(activeChapter), activeDifficulty);
            arcade.queue = shuffleArray(freshItems);
            arcade.index = 0;
            arcade.score = 0;
            arcade.combo = 0;
            arcade.maxCombo = 0;
            arcade.cleared = 0;
            arcade.lives = 3;
            arcade.locked = false;
            arcade.wrongItems = [];

            updateArcadeDifficultyUI();
            els.arcadeStartScreen.classList.add('hidden');
            els.arcadeResultScreen.classList.add('hidden');
            els.arcadePlayScreen.classList.remove('hidden');
            loadArcadeQuestion();
        }

        function loadArcadeQuestion() {
            if (arcade.lives <= 0 || arcade.index >= arcade.queue.length) {
                finishArcadeGame();
                return;
            }
            arcade.locked = false;
            const q = arcade.queue[arcade.index];
            updateArcadeHUD();

            els.arcadeCard.className = 'relative bg-white dark:bg-slate-900 rounded-3xl border-2 border-stone-200 dark:border-slate-700 p-6 sm:p-10 shadow-xl transition-colors duration-200';
            els.arcadeRef.textContent = q.ref;
            els.arcadeFeedbackBadge.className = 'hidden';
            const fontCls = siteMeta.fontFamily === 'serif' ? 'font-serif' : 'font-sans';
            els.arcadeVerseBody.className = `${fontCls} ${getFontSizeClass()} font-medium text-stone-900 dark:text-white break-keep`;
            els.arcadeVerseBody.innerHTML = '';

            const blanks = q.segments.filter(s => typeof s === 'object');
            const isSingleBlank = blanks.length === 1;
            const isEssay = activeDifficulty === 'essay' && isSingleBlank;

            if (isEssay) {
                const seg = blanks[0];
                const ta = document.createElement('textarea');
                ta.rows = 3;
                ta.dataset.blankId = seg.id;
                ta.autocomplete = 'off';
                ta.spellcheck = false;
                ta.placeholder = `${q.ref} 구절 전체를 입력하세요...`;
                ta.className = `arcade-input blank-input w-full px-4 py-3 rounded-2xl bg-stone-50 dark:bg-slate-800 border-2 border-indigo-400 resize-none leading-relaxed ${fontCls} text-stone-900 dark:text-white`;

                ta.addEventListener('input', () => {
                    autoResizeTextarea(ta);
                    if (!arcade.locked && evaluateBlank(seg, ta.value) === 'correct') {
                        submitArcadeVerse();
                    }
                });
                ta.addEventListener('keydown', (e) => {
                    if (e.isComposing || e.key !== 'Enter' || e.shiftKey) return;
                    e.preventDefault();
                    submitArcadeVerse();
                });

                els.arcadeVerseBody.appendChild(ta);
                requestAnimationFrame(() => autoResizeTextarea(ta));
            } else {
                q.segments.forEach(seg => {
                    if (typeof seg === 'string') {
                        const sp = document.createElement('span');
                        sp.textContent = seg;
                        els.arcadeVerseBody.appendChild(sp);
                    } else {
                        const wrapper = document.createElement('span');
                        wrapper.className = 'inline-flex items-baseline flex-nowrap w-fit max-w-full mx-0.5 my-1 px-2 py-0.5 rounded-xl bg-stone-100/80 dark:bg-slate-800 border border-stone-300/80 dark:border-slate-600';
                        const inp = document.createElement('input');
                        inp.type = 'text';
                        inp.dataset.blankId = seg.id;
                        inp.autocomplete = 'off';
                        inp.spellcheck = false;
                        inp.placeholder = '입력';
                        inp.style.width = calcInputWidth(seg.answer, '');
                        inp.className = 'arcade-input blank-input px-2 py-1 rounded-lg bg-white dark:bg-slate-900 border-b-2 border-indigo-400 text-center font-sans text-stone-900 dark:text-white';

                        inp.addEventListener('input', () => {
                            inp.style.width = calcInputWidth(seg.answer, inp.value);
                            if (isSingleBlank && !arcade.locked && evaluateBlank(seg, inp.value) === 'correct') {
                                submitArcadeVerse();
                            }
                        });
                        inp.addEventListener('keydown', (e) => {
                            if (e.isComposing || e.key !== 'Enter') return;
                            e.preventDefault();
                            const allInputs = Array.from(els.arcadeVerseBody.querySelectorAll('.arcade-input'));
                            const curIdx = allInputs.indexOf(inp);
                            if (curIdx >= 0 && curIdx < allInputs.length - 1) {
                                allInputs[curIdx + 1].focus();
                            } else {
                                submitArcadeVerse();
                            }
                        });

                        wrapper.appendChild(inp);
                        els.arcadeVerseBody.appendChild(wrapper);
                    }
                });
            }

            const first = els.arcadeVerseBody.querySelector('.arcade-input');
            if (first) setTimeout(() => first.focus(), 50);

            stopArcadeTimer();
            arcade.timeLeft = arcade.timeLimit;
            updateArcadeTimerUI();
            arcade.timerId = setInterval(() => {
                arcade.timeLeft = Math.max(0, arcade.timeLeft - 0.1);
                updateArcadeTimerUI();
                if (arcade.timeLeft <= 0) {
                    stopArcadeTimer();
                    handleArcadeFail('시간 초과!');
                }
            }, 100);
        }

        function updateArcadeTimerUI() {
            els.arcadeTimerBar.style.width = `${(arcade.timeLeft / arcade.timeLimit) * 100}%`;
            els.arcadeTimerText.textContent = `${arcade.timeLeft.toFixed(1)}s`;
        }

        function submitArcadeVerse() {
            if (arcade.locked) return;
            const q = arcade.queue[arcade.index];
            const blanks = q.segments.filter(s => typeof s === 'object');
            const inputs = Array.from(els.arcadeVerseBody.querySelectorAll('.arcade-input'));
            const allCorrect = blanks.every((b, i) => evaluateBlank(b, inputs[i] ? inputs[i].value : '') === 'correct');

            if (allCorrect) {
                arcade.locked = true;
                stopArcadeTimer();
                playArcadeSound('hit');
                arcade.combo++;
                arcade.maxCombo = Math.max(arcade.maxCombo, arcade.combo);
                arcade.cleared++;
                const diffMult = activeDifficulty === 'essay' ? 2 : activeDifficulty === 'hard' ? 1.5 : activeDifficulty === 'normal' ? 1.2 : 1;
                const gain = Math.round((100 + Math.round(arcade.timeLeft * 10) + arcade.combo * 50) * diffMult);
                arcade.score += gain;
                inputs.forEach(inp => spawnShatterParticles(inp));
                els.arcadeCard.classList.add('arcade-pop', 'border-emerald-500', 'bg-emerald-50', 'dark:bg-emerald-950/30');
                els.arcadeFeedbackBadge.textContent = `💥 격파! +${gain}점`;
                els.arcadeFeedbackBadge.className = 'px-3 py-1 rounded-full text-sm font-black bg-emerald-500 text-white shadow';
                updateArcadeHUD();
                setTimeout(() => {
                    arcade.index++;
                    loadArcadeQuestion();
                }, 650);
            } else {
                handleArcadeFail('틀렸습니다!');
            }
        }

        function handleArcadeFail(reason) {
            if (arcade.locked) return;
            arcade.locked = true;
            stopArcadeTimer();
            const q = arcade.queue[arcade.index];
            const blanks = q.segments.filter(s => typeof s === 'object');
            const inputs = Array.from(els.arcadeVerseBody.querySelectorAll('.arcade-input'));
            arcade.wrongItems.push({
                ref: q.ref,
                reason,
                isEssay: activeDifficulty === 'essay',
                details: blanks.map((b, i) => ({
                    num: b.num,
                    answer: b.answer,
                    userInput: (inputs[i] ? inputs[i].value : '').trim()
                }))
            });
            arcade.combo = 0;
            arcade.lives--;
            updateArcadeHUD();
            triggerWrongEffect(reason);
            setTimeout(() => {
                if (arcade.lives <= 0) finishArcadeGame();
                else {
                    arcade.index++;
                    loadArcadeQuestion();
                }
            }, 900);
        }

        function finishArcadeGame() {
            stopArcadeTimer();
            els.arcadePlayScreen.classList.add('hidden');
            els.arcadeResultScreen.classList.remove('hidden');

            const info = getChapterInfo(activeChapter);
            const meta = getDifficultyMeta(activeDifficulty);
            const isAllClear = arcade.cleared === arcade.queue.length;
            const isFailed = arcade.lives <= 0;

            const diffKey = `${activeChapter}_${activeDifficulty}`;
            const prevDiffBest = Number(siteMeta.arcadeBestByDiff[diffKey] || 0);
            const prevOverallBest = Number(siteMeta.arcadeBestScores[activeChapter] || 0);
            const isNewDiffRecord = arcade.score > prevDiffBest;
            if (isNewDiffRecord) {
                siteMeta.arcadeBestByDiff[diffKey] = arcade.score;
            }
            if (arcade.score > prevOverallBest) {
                siteMeta.arcadeBestScores[activeChapter] = arcade.score;
            }
            if (isNewDiffRecord || arcade.score > prevOverallBest) {
                saveSiteMeta();
                updateStudyBestBadge();
            }
            els.arcadeNewRecordBadge.textContent = `🏆 ${meta.label} 최고 기록 갱신!`;
            els.arcadeNewRecordBadge.classList.toggle('hidden', !isNewDiffRecord || arcade.score === 0);

            els.arcadeResultEmoji.className = 'text-5xl mb-3 inline-block';
            void els.arcadeResultEmoji.offsetWidth;

            if (isAllClear) {
                els.arcadeResultEmoji.textContent = '🏆';
                els.arcadeResultEmoji.classList.add('arcade-victory-bounce');
                els.arcadeResultTitle.textContent = `[${meta.label}] 올 클리어! 완벽합니다!`;
                els.arcadeResultSub.textContent = `${info ? info.label : `계 ${activeChapter}장`}을 모두 격파하셨습니다! 🎉`;
                playArcadeSound('victory');
                spawnVictoryConfetti();
            } else if (!isFailed) {
                els.arcadeResultEmoji.textContent = '🎉';
                els.arcadeResultEmoji.classList.add('arcade-victory-bounce');
                els.arcadeResultTitle.textContent = `[${meta.label}] 완주 성공!`;
                els.arcadeResultSub.textContent = '끝까지 포기하지 않고 완주하셨어요! 틀린 구절만 복습해 보세요.';
                playArcadeSound('victory');
                spawnVictoryConfetti();
            } else {
                els.arcadeResultEmoji.textContent = '😭';
                els.arcadeResultEmoji.classList.add('arcade-sad-droop');
                els.arcadeResultTitle.textContent = '아쉽게 실패...';
                els.arcadeResultSub.textContent = '모든 기회를 소진했습니다! 틀린 구절을 확인하고 다시 도전해 보세요.';
                els.arcadeFlashOverlay.classList.remove('active');
                void els.arcadeFlashOverlay.offsetWidth;
                els.arcadeFlashOverlay.classList.add('active');
                playArcadeSound('gameover');
            }

            els.arcadeFinalScore.textContent = arcade.score.toLocaleString();
            els.arcadeFinalCombo.textContent = arcade.maxCombo;
            els.arcadeFinalCleared.textContent = `${arcade.cleared}/${arcade.queue.length}`;

            if (arcade.wrongItems.length > 0) {
                els.arcadeWrongSummary.classList.remove('hidden');
                els.arcadeWrongList.innerHTML = arcade.wrongItems.map(item => `
                    <div class="p-2.5 rounded-xl bg-white dark:bg-slate-900 border border-rose-200/70 dark:border-rose-900/50">
                        <div class="flex items-center justify-between mb-1">
                            <span class="font-bold text-rose-700 dark:text-rose-300">${escapeHtml(item.ref)}</span>
                            <span class="text-[11px] font-semibold text-rose-500">${escapeHtml(item.reason)}</span>
                        </div>
                        <div class="space-y-1 text-stone-700 dark:text-slate-200 break-keep">
                            ${item.details.map(d => {
                                if (item.isEssay && d.userInput) {
                                    return `<div class="leading-relaxed">${renderEssayDiffHtml(d.answer, d.userInput, state.ignoreSpaces)}</div>`;
                                }
                                return `<div>${escapeHtml(d.num)} 정답: <strong class="text-emerald-600 dark:text-emerald-400">${escapeHtml(d.answer)}</strong> <span class="text-stone-400">(내 입력: ${escapeHtml(d.userInput || '없음')})</span></div>`;
                            }).join('')}
                        </div>
                    </div>
                `).join('');
            } else {
                els.arcadeWrongSummary.classList.add('hidden');
                els.arcadeWrongList.innerHTML = '';
            }
        }

        /* =====================================================================
         * 9. 이벤트 바인딩 (모든 리스너 중복 없이 1회만 등록)
         * ===================================================================== */
        function bindEvents() {
            // 홈 <-> 학습하기 / 시험보기 네비게이션
            els.backHomeBtn.addEventListener('click', () => openHomeView(true));
            els.logoHomeBtn.addEventListener('click', () => {
                if (currentRoute !== 'home') openHomeView(true);
            });
            els.heroStartRev22Btn.addEventListener('click', () => openChapterStudy(22, 'study', true));
            els.heroExamRev22Btn.addEventListener('click', () => openChapterStudy(22, 'exam', true));
            els.heroArcadeRev22Btn.addEventListener('click', () => openChapterStudy(22, 'arcade', true));

            // 학습하기 / 시험보기 상단 탭 전환 및 읽기 도구 이벤트
            els.tabStudyBtn.addEventListener('click', () => switchStudyTab('study'));
            els.tabExamBtn.addEventListener('click', () => switchStudyTab('exam'));
            els.goToExamFromStudyBtn.addEventListener('click', () => switchStudyTab('exam'));
            els.readingModeCardBtn.addEventListener('click', () => {
                siteMeta.studyReadingMode = 'cards';
                saveSiteMeta();
                renderStudyReading();
            });
            els.readingModeFlowBtn.addEventListener('click', () => {
                siteMeta.studyReadingMode = 'flow';
                saveSiteMeta();
                renderStudyReading();
            });
            els.readingHighlightToggle.addEventListener('change', (e) => {
                siteMeta.studyHighlightKey = e.target.checked;
                saveSiteMeta();
                renderStudyReading();
            });
            els.readingCopyAllBtn.addEventListener('click', () => {
                const fullText = getBaseItems(activeChapter).map(q => `${q.ref} ${getPlainVerseText(q)}`).join('\n');
                copyToClipboard(fullText, '전체 본문을 복사했습니다!');
            });
            els.readingContentContainer.addEventListener('click', (e) => {
                const btn = e.target.closest('button[data-copy-verse-id]');
                if (!btn) return;
                const q = getBaseItems(activeChapter).find(item => item.id === Number(btn.dataset.copyVerseId));
                if (q) copyToClipboard(`${q.ref} ${getPlainVerseText(q)}`, `${q.ref} 구절을 복사했습니다!`);
            });

            // 시험 난이도 전환 & 랜덤 뽑기 / 구절 순서 섞기
            els.difficultySelector.addEventListener('click', (e) => {
                const btn = e.target.closest('.diff-btn');
                if (!btn) return;
                switchExamDifficulty(btn.dataset.difficulty);
            });
            els.rerollBlanksBtn.addEventListener('click', () => rerollExamBlanks(true));
            els.bannerRerollBtn.addEventListener('click', () => rerollExamBlanks(false));
            els.reshuffleOrderBtn.addEventListener('click', () => rerollExamBlanks(true));
            els.randomOrderToggle.addEventListener('change', (e) => {
                const nextVal = e.target.checked;
                const applyOrderChange = () => {
                    siteMeta.examRandomOrder = nextVal;
                    saveSiteMeta();
                    prepareExamDataset(activeChapter, activeDifficulty, {
                        forceReroll: false,
                        preserveOrder: false
                    });
                    state.currentIndex = 0;
                    saveState();
                    applyStudyTab();
                    showToast(nextVal ? '🔀 구절 순서가 랜덤으로 섞였습니다!' : '구절을 원래 순서(절 번호순)로 되돌렸습니다.');
                };
                applyOrderChange();
            });

            // 홈 목차 검색 및 분기 필터
            els.chapterSearchInput.addEventListener('input', (e) => {
                chapterSearchQuery = e.target.value;
                renderHome();
            });
            els.chapterFilterRow.addEventListener('click', (e) => {
                const btn = e.target.closest('.ch-filter-btn');
                if (!btn) return;
                chapterFilter = btn.dataset.chFilter;
                renderHome();
            });
            els.resetChapterFilterBtn.addEventListener('click', () => {
                chapterFilter = 'all';
                chapterSearchQuery = '';
                els.chapterSearchInput.value = '';
                renderHome();
            });

            // 전체 제목 복사 (사용자가 준 23줄 원문 그대로)
            els.copyAllTitlesBtn.addEventListener('click', () => {
                const fullLines = CHAPTER_LIST.flatMap(item => item.rawLines || []).join('\n');
                copyToClipboard(fullLines, '전체 장별 제목을 복사했습니다!');
            });

            // 카드 그리드 클릭 위임
            els.chapterGrid.addEventListener('click', (e) => {
                const filterBtn = e.target.closest('button[data-set-ch-filter]');
                if (filterBtn) {
                    chapterFilter = filterBtn.dataset.setChFilter;
                    renderHome();
                    return;
                }
                const openBtn = e.target.closest('button[data-open-ch]');
                if (openBtn) {
                    openChapterStudy(Number(openBtn.dataset.openCh), openBtn.dataset.openMode || 'study', true);
                    return;
                }
                const bmBtn = e.target.closest('button[data-toggle-bookmark]');
                if (bmBtn) {
                    const ch = Number(bmBtn.dataset.toggleBookmark);
                    siteMeta.bookmarks[ch] = !siteMeta.bookmarks[ch];
                    saveSiteMeta();
                    renderHome();
                    showToast(siteMeta.bookmarks[ch] ? `계 ${ch}장을 다음 제작 목록에 찜했습니다.` : `계 ${ch}장 찜을 해제했습니다.`);
                    return;
                }
                const pendingBtn = e.target.closest('button[data-pending-ch]');
                if (pendingBtn) {
                    openPendingChapterModal(Number(pendingBtn.dataset.pendingCh));
                }
            });

            // 준비 중 모달 이벤트
            els.pendingModalCloseX.addEventListener('click', closePendingChapterModal);
            els.pendingChapterModal.addEventListener('click', (e) => {
                if (e.target === els.pendingChapterModal) closePendingChapterModal();
            });
            els.pendingBookmarkBtn.addEventListener('click', () => {
                if (!pendingModalChapter) return;
                siteMeta.bookmarks[pendingModalChapter] = !siteMeta.bookmarks[pendingModalChapter];
                saveSiteMeta();
                syncPendingBookmarkButton();
                renderHome();
                showToast(siteMeta.bookmarks[pendingModalChapter]
                    ? `계 ${pendingModalChapter}장을 찜했습니다.`
                    : `계 ${pendingModalChapter}장 찜을 해제했습니다.`);
            });
            els.pendingCopyTemplateBtn.addEventListener('click', () => {
                if (!pendingModalChapter) return;
                copyToClipboard(buildChapterTemplate(pendingModalChapter), `계 ${pendingModalChapter}장 데이터 템플릿을 복사했습니다!`);
            });

            // 공통 테마/서체/글자 크기 전환
            els.themeToggleBtn.addEventListener('click', () => {
                siteMeta.darkMode = !siteMeta.darkMode;
                state.darkMode = siteMeta.darkMode;
                saveSiteMeta();
                saveState();
                applyThemeAndFont();
                if (currentRoute === 'study' && studyTab === 'exam') applyAppearance();
            });
            els.toggleFontBtn.addEventListener('click', () => {
                siteMeta.fontFamily = siteMeta.fontFamily === 'sans' ? 'serif' : 'sans';
                state.fontFamily = siteMeta.fontFamily;
                saveSiteMeta();
                saveState();
                applyThemeAndFont();
                if (currentRoute === 'study') {
                    if (studyTab === 'study') {
                        renderStudyReading();
                    } else {
                        applyAppearance();
                        renderQuiz();
                        if (state.viewMode === 'arcade') {
                            els.arcadeVerseBody.className = `${siteMeta.fontFamily === 'serif' ? 'font-serif' : 'font-sans'} ${getFontSizeClass()} font-medium text-stone-900 dark:text-white break-keep`;
                        }
                    }
                }
            });
            els.fontPlusBtn.addEventListener('click', () => {
                if (siteMeta.fontSizeStep < 2) {
                    siteMeta.fontSizeStep++;
                    state.fontSizeStep = siteMeta.fontSizeStep;
                    saveSiteMeta();
                    saveState();
                    if (currentRoute === 'study') {
                        if (studyTab === 'study') {
                            renderStudyReading();
                        } else {
                            renderQuiz();
                            if (state.viewMode === 'arcade') {
                                els.arcadeVerseBody.className = `${siteMeta.fontFamily === 'serif' ? 'font-serif' : 'font-sans'} ${getFontSizeClass()} font-medium text-stone-900 dark:text-white break-keep`;
                            }
                        }
                    }
                }
            });
            els.fontMinusBtn.addEventListener('click', () => {
                if (siteMeta.fontSizeStep > -3) {
                    siteMeta.fontSizeStep--;
                    state.fontSizeStep = siteMeta.fontSizeStep;
                    saveSiteMeta();
                    saveState();
                    if (currentRoute === 'study') {
                        if (studyTab === 'study') {
                            renderStudyReading();
                        } else {
                            renderQuiz();
                            if (state.viewMode === 'arcade') {
                                els.arcadeVerseBody.className = `${siteMeta.fontFamily === 'serif' ? 'font-serif' : 'font-sans'} ${getFontSizeClass()} font-medium text-stone-900 dark:text-white break-keep`;
                            }
                        }
                    }
                }
            });

            // 시험보기 입력 및 상호작용
            els.quizContainer.addEventListener('input', (e) => {
                const target = e.target;
                if (!target.classList.contains('blank-input')) return;
                const blankId = Number(target.dataset.blankId);
                const blankObj = ALL_BLANKS.find(b => b.id === blankId);
                if (!blankObj) return;

                state.answers[blankId] = target.value;
                if (target.tagName === 'TEXTAREA') {
                    autoResizeTextarea(target);
                } else {
                    target.style.width = calcInputWidth(blankObj.answer, target.value);
                }

                const res = evaluateBlank(blankObj, target.value);
                if (state.instantCheck && res === 'correct') {
                    state.results[blankId] = 'correct';
                    applyInlineInputStatus(target, 'correct');
                    updateStats();
                    saveState();
                    showToast('✅ 정답입니다!');
                    setTimeout(() => focusNextBlank(blankId), 200);
                    return;
                }
                if (state.results[blankId]) {
                    delete state.results[blankId];
                    applyInlineInputStatus(target, undefined);
                }
                updateStats();
                saveState();
            });

            els.quizContainer.addEventListener('keydown', (e) => {
                if (e.isComposing || e.key !== 'Enter') return;
                const target = e.target;
                if (!target.classList.contains('blank-input')) return;
                if (target.tagName === 'TEXTAREA' && e.shiftKey) return;
                e.preventDefault();
                const blankId = Number(target.dataset.blankId);
                const blankObj = ALL_BLANKS.find(b => b.id === blankId);
                if (!blankObj) return;
                const res = evaluateBlank(blankObj, target.value);
                state.results[blankId] = res;
                saveState();
                if (activeDifficulty === 'essay') {
                    renderQuiz();
                } else {
                    applyInlineInputStatus(target, res);
                    updateStats();
                }
                if (res === 'correct') {
                    showToast('✅ 정답입니다!');
                    focusNextBlank(blankId);
                } else {
                    showToast('❌ 다시 확인해 보세요.');
                }
            });

            els.quizContainer.addEventListener('click', (e) => {
                const btn = e.target.closest('button[data-action]');
                if (!btn) return;
                const action = btn.dataset.action;
                const qid = Number(btn.dataset.qid);
                if (action === 'hint') {
                    state.hintedVerses[qid] = !state.hintedVerses[qid];
                    state.hintUsedVerses[qid] = true;
                    saveState();
                    renderQuiz();
                } else if (action === 'reveal') {
                    state.revealedVerses[qid] = !state.revealedVerses[qid];
                    if (state.revealedVerses[qid]) state.revealUsedVerses[qid] = true;
                    applyAppearance();
                    saveState();
                    renderQuiz();
                } else if (action === 'check') {
                    checkSingleVerse(qid);
                }
            });

            // 시험보기 내부 모드 전환 (전체 / 한 구절 / 아케이드)
            els.modeAllBtn.addEventListener('click', () => {
                stopArcadeTimer();
                state.viewMode = 'all';
                applyAppearance();
                renderQuiz();
            });
            els.modeSingleBtn.addEventListener('click', () => {
                stopArcadeTimer();
                state.viewMode = 'single';
                applyAppearance();
                renderQuiz();
            });
            els.modeArcadeBtn.addEventListener('click', () => {
                state.viewMode = 'arcade';
                updateArcadeDifficultyUI();
                applyAppearance();
                els.arcadeStartScreen.classList.remove('hidden');
                els.arcadePlayScreen.classList.add('hidden');
                els.arcadeResultScreen.classList.add('hidden');
            });

            els.prevVerseBtn.addEventListener('click', () => {
                if (state.currentIndex > 0) {
                    state.currentIndex--;
                    renderQuiz();
                    window.scrollTo({ top: 0, behavior: 'smooth' });
                }
            });
            els.nextVerseBtn.addEventListener('click', () => {
                if (state.currentIndex < QUIZ_DATA.length - 1) {
                    state.currentIndex++;
                    renderQuiz();
                    window.scrollTo({ top: 0, behavior: 'smooth' });
                }
            });

            els.ignoreSpacesToggle.addEventListener('change', (e) => {
                state.ignoreSpaces = e.target.checked;
                ALL_BLANKS.forEach(b => {
                    if (state.results[b.id]) state.results[b.id] = evaluateBlank(b, state.answers[b.id]);
                });
                saveState();
                renderQuiz();
                showToast(state.ignoreSpaces ? '띄어쓰기 무시 모드로 전환했습니다.' : '띄어쓰기까지 정확히 확인합니다.');
            });
            els.instantCheckToggle.addEventListener('change', (e) => {
                state.instantCheck = e.target.checked;
                saveState();
                showToast(state.instantCheck ? '정답 시 자동으로 다음 칸으로 이동합니다.' : '확인 버튼을 누를 때 채점합니다.');
            });
            els.showHintAllToggle.addEventListener('change', (e) => {
                state.showHintAll = e.target.checked;
                renderQuiz();
            });

            els.filterRow.addEventListener('click', (e) => {
                const btn = e.target.closest('.filter-btn');
                if (!btn) return;
                state.filter = btn.dataset.filter;
                renderQuiz();
            });
            els.resetFilterBtn.addEventListener('click', () => {
                state.filter = 'all';
                renderQuiz();
            });

            // 아케이드 제한 시간 버튼 위임 (서술/일반 프리셋 동적 전환 지원)
            els.arcadeTimeBtnGroup.addEventListener('click', (e) => {
                const btn = e.target.closest('.arcade-time-btn');
                if (!btn) return;
                arcade.timeLimit = Number(btn.dataset.arcadeTime);
                els.arcadeTimeBtnGroup.querySelectorAll('.arcade-time-btn').forEach(b => {
                    b.className = 'arcade-time-btn px-3.5 py-1.5 rounded-full text-xs font-bold border border-stone-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-stone-700 dark:text-slate-300 transition';
                });
                btn.className = 'arcade-time-btn px-3.5 py-1.5 rounded-full text-xs font-bold border border-indigo-500 bg-indigo-600 text-white transition';
            });

            els.arcadeStartBtn.addEventListener('click', startArcadeGame);
            els.arcadeRetryBtn.addEventListener('click', startArcadeGame);
            els.arcadeSubmitBtn.addEventListener('click', submitArcadeVerse);
            els.arcadeQuitBtn.addEventListener('click', () => {
                stopArcadeTimer();
                els.arcadePlayScreen.classList.add('hidden');
                els.arcadeStartScreen.classList.remove('hidden');
            });

            // 하단 액션 바 및 공통 확인 모달
            els.gradeAllBtn.addEventListener('click', gradeAll);
            els.retryWrongBtn.addEventListener('click', retryWrongOnly);
            els.copyResultBtn.addEventListener('click', copyResults);
            els.revealAllBtn.addEventListener('click', () => {
                const all = QUIZ_DATA.every(q => state.revealedVerses[q.id]);
                if (all) {
                    state.revealedVerses = {};
                    applyAppearance();
                    renderQuiz();
                } else {
                    openModal({
                        title: '전체 정답 보기',
                        message: `${QUIZ_DATA.length}개 모든 문항의 정답을 표시할까요?`,
                        confirmText: '표시',
                        onConfirm: () => {
                            QUIZ_DATA.forEach(q => {
                                state.revealedVerses[q.id] = true;
                                state.revealUsedVerses[q.id] = true;
                            });
                            applyAppearance();
                            saveState();
                            renderQuiz();
                        }
                    });
                }
            });
            els.resetAllBtn.addEventListener('click', () => openModal({
                title: '초기화',
                message: (activeDifficulty === 'normal' || activeDifficulty === 'hard')
                    ? '현재 장의 답안을 지우고 새 랜덤 빈칸으로 다시 배치할까요?'
                    : '현재 장의 모든 답안과 기록을 지울까요?',
                confirmText: '초기화',
                isDanger: true,
                onConfirm: resetAllConfirmed
            }));
            els.modalCancelBtn.addEventListener('click', closeModal);
            els.modalConfirmBtn.addEventListener('click', () => {
                const fn = modalConfirmHandler;
                closeModal();
                if (fn) fn();
            });
            els.customModal.addEventListener('click', (e) => {
                if (e.target === els.customModal) closeModal();
            });

            // ESC 키로 열려 있는 모달 닫기
            document.addEventListener('keydown', (e) => {
                if (e.key === 'Escape') {
                    if (!els.pendingChapterModal.classList.contains('hidden')) closePendingChapterModal();
                    if (!els.customModal.classList.contains('hidden')) closeModal();
                }
            });

            window.addEventListener('hashchange', () => handleInitialRoute(false));
        }

        function handleInitialRoute(allowDefaultHome = true) {
            const match = (window.location.hash || '').match(/^#chapter-(\d+)$/);
            if (match) {
                const ch = Number(match[1]);
                if (CHAPTER_QUIZZES[ch]) {
                    openChapterStudy(ch, 'study', false);
                    return;
                }
            }
            if (allowDefaultHome || currentRoute !== 'home') {
                openHomeView(false);
            }
        }

        function init() {
            loadSiteMeta();
            applyThemeAndFont();
            bindEvents();
            handleInitialRoute(true);
        }

        if (document.readyState === 'loading') {
            document.addEventListener('DOMContentLoaded', init);
        } else {
            init();
        }
    </script>
</body>
</html>
```
