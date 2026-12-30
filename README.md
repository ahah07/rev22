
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
            <div class="pb-3.5 border-b border-stone-100 dark:border-slate-800 flex flex-col lg:flex-row lg:items-center justify-between
```
