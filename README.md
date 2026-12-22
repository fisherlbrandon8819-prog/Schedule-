```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#0b0e0d">
    <title>All 5 Files — Schedule- Upload Kit</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
                    colors: {
                        obsidian: '#0b0e0d',
                        surface: '#141917',
                        surfaceLight: '#1c2421',
                        borderZen: '#26312d',
                        sage: { 300: '#a7f3d0', 400: '#6ee7b7', 500: '#10b981' },
                        amberZen: { 300: '#fcd34d', 400: '#fbbf24', 500: '#f59e0b' }
                    }
                }
            }
        };
    </script>
    <style>
        html, body {
            background-color: #0b0e0d;
            color: #eef2f0;
            font-family: 'Inter', system-ui, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }
        ::-webkit-scrollbar { width: 5px; height: 5px; }
        ::-webkit-scrollbar-track { background: #0b0e0d; }
        ::-webkit-scrollbar-thumb { background: #26312d; border-radius: 9999px; }
    </style>
</head>
<body class="min-h-screen px-4 py-6">

    <main class="max-w-lg mx-auto space-y-5 pb-12">

        <!-- Header -->
        <header class="space-y-2">
            <div class="flex items-center justify-between gap-2">
                <span class="text-[11px] font-semibold uppercase tracking-widest text-sage-400">All 5 Files In One Place</span>
                <span id="upload-progress-pill" class="px-2.5 py-1 rounded-full text-[11px] font-semibold bg-surfaceLight border border-borderZen text-gray-300 tabular-nums">0 / 5 Done</span>
            </div>
            <h1 class="text-2xl font-semibold text-white tracking-tight">Schedule- Upload Kit</h1>
            <p class="text-xs text-gray-400 leading-relaxed">
                Everything you need to upload to your GitHub repo (<strong class="text-white">fisherlbrandon8819-prog/Schedule-</strong>) is right here. Follow files <strong class="text-sage-300">1 → 5</strong> in order, checking each one off as you go.
            </p>
            <a href="https://github.com/fisherlbrandon8819-prog/Schedule-" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-xs font-semibold text-sage-300 transition-all active:scale-95">
                Open Your GitHub Repo
                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                </svg>
            </a>
        </header>

        <!-- ==================== FILE 1: index.html ==================== -->
        <section class="rounded-2xl bg-surface border border-borderZen p-4 space-y-3">
            <div class="flex items-start justify-between gap-2">
                <div>
                    <span class="text-[10px] font-semibold uppercase tracking-widest text-amberZen-400">File 1 of 5 • Text File</span>
                    <h2 class="text-base font-semibold text-white font-mono mt-0.5">index.html</h2>
                    <p class="text-xs text-gray-400 mt-0.5">Your complete finalized Bunker Mode app.</p>
                </div>
                <label class="flex items-center gap-1.5 text-xs text-gray-300 cursor-pointer shrink-0 pt-1">
                    <input type="checkbox" onchange="updateChecklist()" class="file-check w-4 h-4 accent-emerald-500 rounded">
                    <span>Uploaded</span>
                </label>
            </div>

            <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/70 text-[11px] text-gray-300 leading-relaxed">
                On GitHub: tap <strong class="text-white">Add file → Create new file</strong> → type exact name <code class="text-sage-300">index.html</code> → paste → tap <strong class="text-white">Commit changes</strong>.
            </div>

            <div class="grid grid-cols-2 gap-2">
                <button onclick="copyIndexFile()" class="py-3 px-3 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian text-xs font-semibold transition-all active:scale-95">
                    Copy index.html
                </button>
                <button onclick="downloadTextFile('index.html', getIndexHtml(), 'text/html')" class="py-3 px-3 rounded-xl bg-surfaceLight border border-borderZen text-gray-200 hover:border-sage-400/50 text-xs font-medium transition-all active:scale-95">
                    Download File
                </button>
            </div>

            <button onclick="toggleCodePreview('index-code-wrap', 'index-code-box', getIndexHtml())" class="text-[11px] text-gray-400 hover:text-sage-300 underline underline-offset-2">
                Show / hide full index.html code box
            </button>
            <div id="index-code-wrap" class="hidden space-y-1.5">
                <p class="text-[11px] text-amberZen-300">Tap inside box → Select All → Copy:</p>
                <textarea id="index-code-box" readonly rows="5" onclick="this.select()" class="w-full rounded-xl bg-obsidian border border-borderZen p-2.5 text-[10px] font-mono text-gray-300 focus:outline-none"></textarea>
            </div>
        </section>

        <!-- ==================== FILES 2 & 3: PNG ICONS ==================== -->
        <section class="rounded-2xl bg-surface border border-borderZen p-4 space-y-3.5">
            <div class="flex items-start justify-between gap-2">
                <div>
                    <span class="text-[10px] font-semibold uppercase tracking-widest text-amberZen-400">Files 2 &amp; 3 of 5 • App Icon Images</span>
                    <h2 class="text-base font-semibold text-white font-mono mt-0.5">icon-192.png &amp; icon-512.png</h2>
                    <p class="text-xs text-gray-400 mt-0.5">Pictures can't be pasted as text — save both PNGs to your phone, then upload them.</p>
                </div>
            </div>

            <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/70 text-[11px] text-gray-300 leading-relaxed space-y-1">
                <p>1. Tap <strong class="text-white">Download</strong> under each icon (or <strong class="text-amberZen-300">press &amp; hold the picture → Download image</strong>).</p>
                <p>2. On GitHub: tap <strong class="text-white">Add file → Upload files</strong> → choose both images from Downloads → tap <strong class="text-white">Commit changes</strong>.</p>
                <p class="text-gray-400">Make sure the filenames are exactly <code class="text-sage-300">icon-192.png</code> and <code class="text-sage-300">icon-512.png</code>.</p>
            </div>

            <div class="grid grid-cols-2 gap-3">
                <!-- File 2: icon-192.png -->
                <div class="rounded-xl bg-obsidian border border-borderZen p-3 flex flex-col items-center space-y-2.5">
                    <div class="w-full flex items-center justify-between">
                        <span class="text-[10px] font-semibold text-amberZen-400 uppercase">File 2</span>
                        <label class="flex items-center gap-1 text-[11px] text-gray-300 cursor-pointer">
                            <input type="checkbox" onchange="updateChecklist()" class="file-check w-3.5 h-3.5 accent-emerald-500 rounded">
                            <span>Done</span>
                        </label>
                    </div>
                    <img id="img-192" alt="icon-192.png" class="w-24 h-24 rounded-2xl border border-borderZen shadow-lg">
                    <div class="text-center">
                        <div class="text-xs font-semibold text-white font-mono">icon-192.png</div>
                        <div class="text-[10px] text-gray-400">192 × 192 px</div>
                    </div>
                    <button onclick="downloadIcon(192)" class="w-full py-2 rounded-lg bg-sage-500 hover:bg-sage-400 text-obsidian text-xs font-semibold transition-all active:scale-95">
                        Download 192
                    </button>
                </div>

                <!-- File 3: icon-512.png -->
                <div class="rounded-xl bg-obsidian border border-borderZen p-3 flex flex-col items-center space-y-2.5">
                    <div class="w-full flex items-center justify-between">
                        <span class="text-[10px] font-semibold text-amberZen-400 uppercase">File 3</span>
                        <label class="flex items-center gap-1 text-[11px] text-gray-300 cursor-pointer">
                            <input type="checkbox" onchange="updateChecklist()" class="file-check w-3.5 h-3.5 accent-emerald-500 rounded">
                            <span>Done</span>
                        </label>
                    </div>
                    <img id="img-512" alt="icon-512.png" class="w-24 h-24 rounded-2xl border border-borderZen shadow-lg">
                    <div class="text-center">
                        <div class="text-xs font-semibold text-white font-mono">icon-512.png</div>
                        <div class="text-[10px] text-gray-400">512 × 512 px</div>
                    </div>
                    <button onclick="downloadIcon(512)" class="w-full py-2 rounded-lg bg-sage-500 hover:bg-sage-400 text-obsidian text-xs font-semibold transition-all active:scale-95">
                        Download 512
                    </button>
                </div>
            </div>
        </section>

        <!-- ==================== FILE 4: manifest.json ==================== -->
        <section class="rounded-2xl bg-surface border border-borderZen p-4 space-y-3">
            <div class="flex items-start justify-between gap-2">
                <div>
                    <span class="text-[10px] font-semibold uppercase tracking-widest text-amberZen-400">File 4 of 5 • Text File</span>
                    <h2 class="text-base font-semibold text-white font-mono mt-0.5">manifest.json</h2>
                    <p class="text-xs text-gray-400 mt-0.5">Tells Chrome this is an installable app for your <code class="text-sage-300">Schedule-</code> repo.</p>
                </div>
                <label class="flex items-center gap-1.5 text-xs text-gray-300 cursor-pointer shrink-0 pt-1">
                    <input type="checkbox" onchange="updateChecklist()" class="file-check w-4 h-4 accent-emerald-500 rounded">
                    <span>Uploaded</span>
                </label>
            </div>

            <div class="grid grid-cols-2 gap-2">
                <button onclick="copyString(MANIFEST_JSON, 'manifest.json copied!', 'manifest-code-wrap')" class="py-3 px-3 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian text-xs font-semibold transition-all active:scale-95">
                    Copy manifest.json
                </button>
                <button onclick="downloadTextFile('manifest.json', MANIFEST_JSON, 'application/json')" class="py-3 px-3 rounded-xl bg-surfaceLight border border-borderZen text-gray-200 hover:border-sage-400/50 text-xs font-medium transition-all active:scale-95">
                    Download File
                </button>
            </div>

            <div id="manifest-code-wrap">
                <textarea id="manifest-code" readonly rows="6" onclick="this.select()" class="w-full rounded-xl bg-obsidian border border-borderZen p-2.5 text-[11px] font-mono text-gray-300 focus:outline-none"></textarea>
            </div>
        </section>

        <!-- ==================== FILE 5: sw.js ==================== -->
        <section class="rounded-2xl bg-surface border border-borderZen p-4 space-y-3">
            <div class="flex items-start justify-between gap-2">
                <div>
                    <span class="text-[10px] font-semibold uppercase tracking-widest text-amberZen-400">File 5 of 5 • Text File</span>
                    <h2 class="text-base font-semibold text-white font-mono mt-0.5">sw.js</h2>
                    <p class="text-xs text-gray-400 mt-0.5">Offline service worker required by Chrome for full-screen install.</p>
                </div>
                <label class="flex items-center gap-1.5 text-xs text-gray-300 cursor-pointer shrink-0 pt-1">
                    <input type="checkbox" onchange="updateChecklist()" class="file-check w-4 h-4 accent-emerald-500 rounded">
                    <span>Uploaded</span>
                </label>
            </div>

            <div class="grid grid-cols-2 gap-2">
                <button onclick="copyString(SW_JS, 'sw.js copied!', 'sw-code-wrap')" class="py-3 px-3 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian text-xs font-semibold transition-all active:scale-95">
                    Copy sw.js
                </button>
                <button onclick="downloadTextFile('sw.js', SW_JS, 'application/javascript')" class="py-3 px-3 rounded-xl bg-surfaceLight border border-borderZen text-gray-200 hover:border-sage-400/50 text-xs font-medium transition-all active:scale-95">
                    Download File
                </button>
            </div>

            <div id="sw-code-wrap">
                <textarea id="sw-code" readonly rows="6" onclick="this.select()" class="w-full rounded-xl bg-obsidian border border-borderZen p-2.5 text-[11px] font-mono text-gray-300 focus:outline-none"></textarea>
            </div>
        </section>

        <!-- ==================== FINAL STEP: TURN ON GITHUB PAGES & SHARE ==================== -->
        <section class="rounded-2xl bg-gradient-to-br from-sage-500/15 via-surface to-obsidian border border-sage-400/40 p-4 space-y-3">
            <div>
                <span class="text-[10px] font-semibold uppercase tracking-widest text-sage-300">Final Step • Once All 5 Files Are Uploaded</span>
                <h2 class="text-base font-semibold text-white mt-0.5">Turn On GitHub Pages &amp; Text Your Daughter</h2>
            </div>

            <ol class="list-decimal list-inside space-y-2 text-xs text-gray-200 leading-relaxed">
                <li>In your GitHub repo, tap <strong class="text-white">Settings → Pages</strong>.</li>
                <li>Under <strong class="text-white">Branch</strong>, select <strong class="text-sage-300">main</strong> (leave folder as <code class="text-white">/ (root)</code>) and tap <strong class="text-white">Save</strong>.</li>
                <li>Wait <strong class="text-white">2 minutes</strong>, then open your live link below in <strong class="text-white">Chrome</strong> and tap <strong class="text-sage-300">Install App Now</strong>!</li>
            </ol>

            <div class="p-3 rounded-xl bg-obsidian/80 border border-borderZen space-y-2">
                <div class="text-[10px] uppercase tracking-wider text-gray-400 font-semibold">Your Live App &amp; Daughter Share Link</div>
                <div class="text-xs font-mono text-sage-300 break-all">https://fisherlbrandon8819-prog.github.io/Schedule-/</div>
                <div class="grid grid-cols-2 gap-2 pt-1">
                    <button onclick="copyString('https://fisherlbrandon8819-prog.github.io/Schedule-/', 'Live link copied! Ready to text your daughter')" class="py-2.5 px-2 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian text-xs font-semibold transition-all active:scale-95">
                        Copy Share Link
                    </button>
                    <a href="https://fisherlbrandon8819-prog.github.io/Schedule-/" target="_blank" rel="noopener noreferrer" class="py-2.5 px-2 rounded-xl bg-surfaceLight border border-borderZen text-center text-gray-200 hover:border-sage-400/50 text-xs font-medium transition-all active:scale-95">
                        Open Live App
                    </a>
                </div>
            </div>
        </section>

    </main>

    <!-- Toast -->
    <div id="toast" class="fixed top-5 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 transition-opacity duration-300">
        <div id="toast-inner" class="px-4 py-2.5 rounded-full bg-surfaceLight border border-sage-400/50 text-sage-300 text-xs font-semibold shadow-xl whitespace-nowrap">
            Copied!
        </div>
    </div>

    <!-- ==================== EMBEDDED FULL index.html SOURCE ==================== -->
    <script type="text/plain" id="raw-index-html">
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <!-- Play Store / PWA Metadata -->
    <meta name="theme-color" content="#0b0e0d">
    <meta name="description" content="Bunker Mode — A calm, distraction-free daily mindfulness schedule, 15/30-minute singing bowl bell, breathwork pacer, slow sipping tracker, and intermittent fasting companion.">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Bunker Mode">
    <link rel="manifest" href="./manifest.json">
    <title>Bunker Mode — Daily Practice &amp; Schedule</title>

    <!-- Tailwind CSS CDN -->
    <SCR_START src="https://cdn.tailwindcss.com"></SCR_END>
    <!-- Tone.js for synthesized singing bowl & breath chimes (no external audio URLs) -->
    <SCR_START src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></SCR_END>
    <!-- Inter Font -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <SCR_START>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                    },
                    colors: {
                        obsidian: '#0b0e0d',
                        surface: '#141917',
                        surfaceLight: '#1c2421',
                        borderZen: '#26312d',
                        sage: {
                            300: '#a7f3d0',
                            400: '#6ee7b7',
                            500: '#10b981',
                            600: '#059669',
                            900: '#064e3b',
                        },
                        amberZen: {
                            300: '#fcd34d',
                            400: '#fbbf24',
                            500: '#f59e0b',
                            900: '#78350f',
                        }
                    }
                }
            }
        };
    </SCR_END>

    <style>
        html, body {
            background-color: #0b0e0d;
            color: #eef2f0;
            font-family: 'Inter', system-ui, sans-serif;
            -webkit-tap-highlight-color: transparent;
            overscroll-behavior-y: none;
        }
        ::-webkit-scrollbar { width: 5px; height: 5px; }
        ::-webkit-scrollbar-track { background: #0b0e0d; }
        ::-webkit-scrollbar-thumb { background: #26312d; border-radius: 9999px; }
        #breath-orb, #bell-breath-orb {
            transition-property: transform, background-color, box-shadow, border-color;
            transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
        }
        @keyframes zenRipple {
            0% { transform: scale(0.92); opacity: 0.75; }
            100% { transform: scale(1.7); opacity: 0; }
        }
        .bell-ripple {
            animation: zenRipple 2.2s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }
        .pb-nav { padding-bottom: 5.75rem; }
    </style>
</head>
<body class="min-h-screen overflow-x-hidden selection:bg-sage-500/30 selection:text-sage-300">

    <!-- ==================== STICKY TOP HEADER ==================== -->
    <header class="sticky top-0 z-40 bg-obsidian/95 backdrop-blur-md border-b border-borderZen">
        <div class="max-w-xl mx-auto px-4 py-3">
            <div class="flex items-center justify-between gap-2">
                <div class="min-w-0">
                    <div class="flex items-center gap-2">
                        <span class="inline-block w-2.5 h-2.5 rounded-full bg-sage-400 shadow-[0_0_8px_rgba(110,231,183,0.65)]"></span>
                        <h1 class="text-base sm:text-lg font-semibold tracking-tight text-white truncate">Bunker Mode</h1>
                    </div>
                    <p id="header-date" class="text-xs text-gray-400 mt-0.5 truncate">Loading date...</p>
                </div>

                <div class="flex items-center gap-2 shrink-0">
                    <button id="header-bell-pill" onclick="toggleMindfulnessBell()" class="flex items-center gap-1.5 px-3 py-2 rounded-xl bg-surfaceLight border border-borderZen hover:border-amberZen-400/60 transition-all active:scale-95 text-xs font-medium" title="Start or Pause Mindfulness Bell">
                        <svg class="w-4 h-4 text-amberZen-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9" />
                        </svg>
                        <span id="header-bell-time" class="tabular-nums text-gray-200">15:00</span>
                    </button>

                    <button id="sound-toggle-btn" onclick="toggleSound()" class="p-2 rounded-xl bg-surfaceLight border border-borderZen text-gray-300 hover:text-white active:scale-95 transition-all" aria-label="Toggle Sound" title="Sound On/Off">
                        <svg id="sound-on-icon" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" />
                        </svg>
                        <svg id="sound-off-icon" class="w-4 h-4 hidden text-red-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" />
                            <path stroke-linecap="round" stroke-linejoin="round" d="M17 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2" />
                        </svg>
                    </button>

                    <button onclick="openSettingsModal()" class="p-2 rounded-xl bg-surfaceLight border border-borderZen text-gray-300 hover:text-white active:scale-95 transition-all" aria-label="Settings and Privacy" title="Settings &amp; Privacy">
                        <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                        </svg>
                    </button>
                </div>
            </div>

            <div class="mt-3 flex items-center gap-3">
                <div class="flex-1 h-2 bg-surfaceLight rounded-full overflow-hidden border border-borderZen/70">
                    <div id="daily-progress-bar" class="h-full bg-gradient-to-r from-sage-600 to-sage-400 rounded-full transition-all duration-300" style="width: 0%"></div>
                </div>
                <span id="daily-progress-text" class="text-[11px] font-medium text-sage-300 tabular-nums shrink-0">0% Locked In</span>
            </div>
        </div>
    </header>

    <!-- ==================== MAIN CONTENT CONTAINER ==================== -->
    <main class="max-w-xl mx-auto px-4 pt-4 pb-nav space-y-5">

        <!-- Smart Chrome Install Banner -->
        <div id="chrome-install-banner" class="hidden rounded-2xl bg-gradient-to-r from-sage-900/50 via-surfaceLight to-surface border border-sage-400/40 p-3.5">
            <div class="flex items-start justify-between gap-3">
                <div class="space-y-1 min-w-0">
                    <span id="chrome-install-title" class="text-xs font-semibold text-sage-300 block">Install Bunker Mode on Phone</span>
                    <p id="chrome-install-desc" class="text-[11px] text-gray-300 leading-relaxed">Add Bunker Mode to your home screen for full-screen app mode.</p>
                </div>
                <button onclick="dismissInstallBanner()" class="p-1 rounded-lg text-gray-400 hover:text-white shrink-0" aria-label="Dismiss">
                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                    </svg>
                </button>
            </div>
            <div class="mt-2.5 flex items-center gap-2">
                <button id="chrome-install-action-btn" onclick="handleBannerInstallClick()" class="flex-1 py-2 px-3 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian text-xs font-semibold transition-all active:scale-95">
                    Install to Home Screen
                </button>
            </div>
        </div>

        <!-- TAB 1: DAILY SCHEDULE -->
        <section id="tab-schedule" class="space-y-5">

            <!-- Personal Gatha Anchor Card -->
            <div class="rounded-2xl bg-gradient-to-br from-surfaceLight via-surface to-obsidian border border-borderZen p-4 relative overflow-hidden">
                <div class="flex items-start justify-between gap-3">
                    <div class="space-y-1 min-w-0">
                        <div class="flex items-center gap-2">
                            <span class="text-[10px] font-semibold uppercase tracking-widest text-amberZen-400">Personal Gatha Anchor</span>
                            <button onclick="openSettingsModal()" class="text-[10px] text-gray-500 hover:text-gray-300 underline underline-offset-2">Edit</button>
                        </div>
                        <p id="gatha-display-text" class="text-sm text-gray-100 leading-relaxed font-normal">
                            "Easy, it's just wind. It's all a matter of opinion. Maybe it does matter, maybe it doesn't matter, but who cares."
                        </p>
                    </div>
                    <button onclick="inviteBell(true)" class="shrink-0 p-2.5 rounded-xl bg-amberZen-500/15 border border-amberZen-400/30 text-amberZen-300 hover:bg-amberZen-500/25 active:scale-95 transition-all" title="Invite Bell &amp; 3 Slow Breaths">
                        <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9" />
                        </svg>
                    </button>
                </div>
            </div>

            <!-- Live At-a-Glance Summary Card -->
            <div class="rounded-2xl bg-surface border border-borderZen p-4 space-y-3">
                <div class="flex items-center justify-between gap-3">
                    <div class="min-w-0">
                        <span class="text-[10px] font-semibold uppercase tracking-widest text-sage-400">Next Up</span>
                        <p id="glance-next-title" class="text-sm font-semibold text-white truncate mt-0.5">Loading next block...</p>
                        <p id="glance-next-section" class="text-[11px] text-gray-400 truncate">Waking Up</p>
                    </div>
                    <button id="glance-next-check-btn" onclick="completeNextTask()" class="shrink-0 px-3 py-2 rounded-xl bg-sage-500/15 border border-sage-400/40 text-sage-300 hover:bg-sage-500/25 text-xs font-semibold transition-all active:scale-95">
                        Mark Done
                    </button>
                </div>
                <div class="grid grid-cols-3 gap-2 pt-2 border-t border-borderZen/70">
                    <button onclick="switchTab('rituals')" class="p-2.5 rounded-xl bg-obsidian/70 border border-borderZen/60 text-left hover:border-sky-400/50 transition-all active:scale-95">
                        <div class="text-[10px] uppercase tracking-wider text-sky-400 font-semibold">Water</div>
                        <div id="glance-water" class="text-xs font-semibold text-white tabular-nums mt-0.5">0 / 32 oz</div>
                    </button>
                    <button onclick="switchTab('rituals')" class="p-2.5 rounded-xl bg-obsidian/70 border border-borderZen/60 text-left hover:border-amberZen-400/50 transition-all active:scale-95">
                        <div class="text-[10px] uppercase tracking-wider text-amberZen-400 font-semibold">Cup Space</div>
                        <div id="glance-cup" class="text-xs font-semibold text-white truncate mt-0.5">Clear</div>
                    </button>
                    <button onclick="switchTab('rituals')" class="p-2.5 rounded-xl bg-obsidian/70 border border-borderZen/60 text-left hover:border-purple-400/50 transition-all active:scale-95">
                        <div class="text-[10px] uppercase tracking-wider text-purple-400 font-semibold">Fasting</div>
                        <div id="glance-fast" class="text-xs font-semibold text-white tabular-nums mt-0.5">8:00 PM</div>
                    </button>
                </div>
            </div>

            <!-- Morning Wake-Up Pace Selector -->
            <div class="rounded-2xl bg-surface border border-borderZen p-4 space-y-3">
                <div class="flex items-center justify-between gap-2">
                    <div>
                        <span class="text-[10px] font-semibold uppercase tracking-widest text-amberZen-400">Morning Pace</span>
                        <h2 class="text-sm font-semibold text-white">Wake-Up &amp; Routine Timeline</h2>
                    </div>
                    <span id="morning-pace-coffee-pill" class="px-2.5 py-1 rounded-full text-[11px] font-semibold bg-amberZen-500/15 text-amberZen-300 border border-amberZen-400/40 shrink-0">
                        Coffee 9:00 AM
                    </span>
                </div>

                <div class="grid grid-cols-4 gap-1.5">
                    <button onclick="selectMorningPreset('0h')" data-mpreset="0h" class="morning-preset-btn py-2 px-1.5 rounded-xl border text-center transition-all active:scale-95 bg-surfaceLight border-borderZen text-gray-400">
                        <div class="text-xs font-semibold">At Wake</div>
                        <div class="text-[10px] opacity-80">5:00 AM</div>
                    </button>
                    <button onclick="selectMorningPreset('1h')" data-mpreset="1h" class="morning-preset-btn py-2 px-1.5 rounded-xl border text-center transition-all active:scale-95 bg-surfaceLight border-borderZen text-gray-400">
                        <div class="text-xs font-semibold">1 Hour</div>
                        <div class="text-[10px] opacity-80">5:00 AM</div>
                    </button>
                    <button onclick="selectMorningPreset('2h')" data-mpreset="2h" class="morning-preset-btn py-2 px-1.5 rounded-xl border text-center transition-all active:scale-95 bg-sage-500/20 border-sage-400/60 text-sage-300">
                        <div class="text-xs font-semibold">2 Hours</div>
                        <div class="text-[10px] opacity-80">4:00 AM</div>
                    </button>
                    <button onclick="selectMorningPreset('4h')" data-mpreset="4h" class="morning-preset-btn py-2 px-1.5 rounded-xl border text-center transition-all active:scale-95 bg-surfaceLight border-borderZen text-gray-400">
                        <div class="text-xs font-semibold">4 Hours</div>
                        <div class="text-[10px] opacity-80">4:00 AM</div>
                    </button>
                </div>

                <div class="rounded-xl bg-obsidian/70 border border-borderZen/70 p-3 space-y-2.5">
                    <div class="grid grid-cols-2 gap-2 text-xs">
                        <div>
                            <span class="text-[10px] uppercase tracking-wider text-gray-500 block">Wake Up</span>
                            <span id="morning-pace-wake" class="font-semibold text-white">4:00 AM</span>
                        </div>
                        <div>
                            <span class="text-[10px] uppercase tracking-wider text-gray-500 block">Wake-Up Window</span>
                            <span id="morning-pace-window" class="font-semibold text-sage-300">2 hours wake-up</span>
                        </div>
                        <div>
                            <span class="text-[10px] uppercase tracking-wider text-gray-500 block">Morning Routine</span>
                            <span id="morning-pace-routine" class="font-semibold text-gray-200">2 hrs 30 min routine</span>
                        </div>
                        <div>
                            <span class="text-[10px] uppercase tracking-wider text-gray-500 block">1/2 Cup Coffee</span>
                            <span id="morning-pace-coffee" class="font-semibold text-amberZen-300">9:00 AM</span>
                        </div>
                    </div>
                    <div class="pt-2 border-t border-borderZen/60 flex items-center gap-2">
                        <button id="morning-pace-window-btn" onclick="launchMorningWindowTimer()" class="flex-1 py-2 px-2.5 rounded-lg bg-sage-500/15 border border-sage-400/40 text-sage-300 hover:bg-sage-500/25 text-[11px] font-semibold transition-all active:scale-95">
                            Start 2h Wake-Up Timer
                        </button>
                        <button onclick="launchTimerFromSchedule(150, 'Morning Routine (2h 30m)')" class="flex-1 py-2 px-2.5 rounded-lg bg-surfaceLight border border-borderZen text-gray-200 hover:border-amberZen-400/50 text-[11px] font-medium transition-all active:scale-95">
                            2h 30m Routine Timer
                        </button>
                    </div>
                    <button onclick="openCalendarModal()" class="w-full py-2.5 px-3 rounded-lg bg-sky-500/15 border border-sky-400/40 text-sky-300 hover:bg-sky-500/25 text-xs font-semibold flex items-center justify-center gap-2 transition-all active:scale-95">
                        <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
                        </svg>
                        Add Schedule to Phone Calendar
                    </button>
                </div>
            </div>

            <!-- Sunday Total Rest Day Toggle Card -->
            <div class="rounded-2xl bg-surface border border-borderZen p-4 space-y-3">
                <div class="flex items-center justify-between gap-3">
                    <div>
                        <div class="text-xs font-semibold text-white">Sunday Total Rest Day</div>
                        <p class="text-[11px] text-gray-400 mt-0.5">1 day per week dedicated to complete rest &amp; unhurried presence</p>
                    </div>
                    <button id="sunday-toggle" onclick="toggleSundayMode()" role="switch" aria-checked="false" class="relative inline-flex h-6 w-11 shrink-0 cursor-pointer rounded-full border-2 border-transparent bg-surfaceLight transition-colors duration-200 focus:outline-none">
                        <span id="sunday-toggle-knob" class="pointer-events-none inline-block h-5 w-5 transform rounded-full bg-gray-400 shadow transition duration-200 translate-x-0"></span>
                    </button>
                </div>

                <div id="sunday-rest-banner" class="hidden rounded-xl bg-sage-900/25 border border-sage-500/35 p-3.5 space-y-2.5">
                    <div class="space-y-1">
                        <span class="text-[10px] font-semibold uppercase tracking-widest text-sage-300">Rest Day Active</span>
                        <p class="text-xs text-gray-200 leading-relaxed">
                            Put the checklist away today. Just sit, take a slow walk outside if your body wants to move, sip slowly, and enjoy unhurried time with family.
                        </p>
                    </div>
                    <button id="sunday-peek-btn" onclick="toggleSundaySchedulePreview()" class="px-3 py-1.5 rounded-lg bg-obsidian/70 border border-borderZen text-[11px] font-medium text-sage-300 hover:border-sage-400/50 transition-all">
                        View Schedule Anyway
                    </button>
                </div>
            </div>

            <!-- Collapsible Daily Baseline Reference -->
            <div class="rounded-2xl bg-surface border border-borderZen overflow-hidden">
                <button onclick="toggleAccordion('baseline-body', 'baseline-chevron')" class="w-full px-4 py-3.5 flex items-center justify-between text-left hover:bg-surfaceLight/50 transition-colors">
                    <div>
                        <span class="text-xs font-semibold uppercase tracking-wider text-sage-400">Daily Baseline</span>
                        <p class="text-xs text-gray-400 mt-0.5">Walking, Sitting &amp; "Just Sitting" (Thich Nhat Hanh)</p>
                    </div>
                    <svg id="baseline-chevron" class="w-5 h-5 text-gray-400 transition-transform duration-200" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
                    </svg>
                </button>
                <div id="baseline-body" class="hidden px-4 pb-4 pt-2 border-t border-borderZen/70 space-y-3 text-xs text-gray-300">
                    <p class="leading-relaxed text-gray-300">
                        <span class="text-white font-medium">Every day:</span> Walking meditation and sitting meditation (Thich Nhat Hanh emphasized walking meditation), and <span class="text-sage-300 font-medium">just sitting</span> on the floor or a chair.
                    </p>
                    <div class="space-y-2">
                        <div class="text-[10px] font-semibold uppercase tracking-widest text-gray-400">Practice Block • Core Pairing • Main Attention Drill</div>
                        <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/60 space-y-1">
                            <div class="flex items-center justify-between gap-2">
                                <span class="font-semibold text-sage-300">Open &amp; Settle</span>
                                <span class="text-[10px] px-2 py-0.5 rounded-full bg-sage-500/15 text-sage-300">Daily • Seated Stillness</span>
                            </div>
                            <div class="text-gray-400">Softening tension and dropping into transparency.</div>
                        </div>
                        <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/60 space-y-1">
                            <div class="flex items-center justify-between gap-2">
                                <span class="font-semibold text-sage-300">Slow Walking +</span>
                                <span class="text-[10px] px-2 py-0.5 rounded-full bg-sage-500/15 text-sage-300">Daily • Mindful Movement</span>
                            </div>
                            <div class="text-gray-400">Keeping attention steady and body relaxed under movement.</div>
                        </div>
                        <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/60 space-y-1">
                            <div class="flex items-center justify-between gap-2">
                                <span class="font-semibold text-amberZen-300">Gatha + Mindfulness Bell</span>
                                <span class="text-[10px] px-2 py-0.5 rounded-full bg-amberZen-500/15 text-amberZen-300">30m AM • 15m Day</span>
                            </div>
                            <div class="text-gray-400">Returning to breath &amp; body when ringing — catching the analyzing mind and moving the spotlight back.</div>
                        </div>
                        <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/60">
                            <div class="font-semibold text-gray-200">Optional: Breathwork + Stretching</div>
                            <div class="text-gray-400 mt-0.5">Add breathwork and stretching whenever helpful during the day.</div>
                        </div>
                        <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/60">
                            <div class="font-semibold text-gray-200">Sunday: Total Rest Day</div>
                            <div class="text-gray-400 mt-0.5">Sunday (1 day per week) is a total rest day.</div>
                        </div>
                        <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/60">
                            <div class="font-semibold text-amberZen-300">Hot Drink Spacing &amp; Slow Sipping</div>
                            <div class="text-gray-400 mt-0.5">If having a second cup of hot drink, space it out from the last one 2–3 hours. Half cups only, sipping slowly for 1 hour like Thich Nhat Hanh.</div>
                        </div>
                    </div>
                </div>
            </div>

            <div id="schedule-blocks-wrapper" class="space-y-6"></div>

            <div class="pt-2 flex justify-center">
                <button onclick="openResetModal()" class="px-4 py-2.5 rounded-xl text-xs font-medium text-gray-400 hover:text-gray-200 hover:bg-surfaceLight border border-transparent hover:border-borderZen transition-all">
                    Reset Today's Progress
                </button>
            </div>
        </section>

        <!-- TAB 2: MINDFULNESS BELL & PRACTICE TIMERS -->
        <section id="tab-timers" class="hidden space-y-5">

            <div class="rounded-2xl bg-surface border border-borderZen p-5 space-y-4">
                <div class="flex items-center justify-between">
                    <div>
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-amberZen-400">Repeating Bell</span>
                        <h2 class="text-lg font-semibold text-white">Mindfulness Bell</h2>
                    </div>
                    <span id="bell-status-badge" class="px-2.5 py-1 rounded-full text-[11px] font-medium bg-surfaceLight text-gray-400 border border-borderZen">Paused</span>
                </div>

                <div class="text-center py-4 relative">
                    <div id="bell-ripple-container" class="absolute inset-0 flex items-center justify-center pointer-events-none"></div>
                    <div id="bell-main-display" class="text-5xl font-light tracking-tight text-amberZen-300 tabular-nums">15:00</div>
                    <p class="text-xs text-gray-400 mt-2">Return to breath &amp; body with 3 slow deep breaths</p>
                    <p class="text-[11px] text-amberZen-300/80 mt-1">Suggested rhythm: 30m in the morning • 15m after coffee</p>
                </div>

                <div class="flex items-center justify-center gap-2">
                    <button onclick="setBellInterval(10)" data-bell-min="10" class="bell-min-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-surfaceLight text-gray-400 border border-borderZen">10m</button>
                    <button onclick="setBellInterval(15)" data-bell-min="15" class="bell-min-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-amberZen-500/20 text-amberZen-300 border border-amberZen-400/50">15m</button>
                    <button onclick="setBellInterval(20)" data-bell-min="20" class="bell-min-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-surfaceLight text-gray-400 border border-borderZen">20m</button>
                    <button onclick="setBellInterval(30)" data-bell-min="30" class="bell-min-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-surfaceLight text-gray-400 border border-borderZen">30m</button>
                </div>

                <div class="grid grid-cols-3 gap-2.5 pt-1">
                    <button id="bell-start-btn" onclick="toggleMindfulnessBell()" class="col-span-2 py-3 rounded-xl bg-amberZen-500 hover:bg-amberZen-400 text-obsidian font-semibold text-sm transition-all active:scale-95">
                        Start 15m Bell
                    </button>
                    <button onclick="inviteBell(true)" class="py-3 rounded-xl bg-surfaceLight hover:bg-borderZen text-amberZen-300 border border-borderZen font-medium text-sm transition-all active:scale-95">
                        Ring Now
                    </button>
                </div>

                <div class="pt-2 border-t border-borderZen/70 flex items-center justify-between gap-3">
                    <div>
                        <p class="text-xs font-medium text-gray-200">Keep Screen Awake</p>
                        <p id="wakelock-subtext" class="text-[11px] text-gray-400">Helps the bell ring on time while open</p>
                    </div>
                    <button id="wakelock-toggle" onclick="toggleWakeLock()" role="switch" aria-checked="false" class="relative inline-flex h-6 w-11 shrink-0 cursor-pointer rounded-full border-2 border-transparent bg-surfaceLight transition-colors duration-200 focus:outline-none">
                        <span id="wakelock-knob" class="pointer-events-none inline-block h-5 w-5 transform rounded-full bg-gray-400 shadow transition duration-200 translate-x-0"></span>
                    </button>
                </div>
            </div>

            <div class="rounded-2xl bg-surface border border-borderZen p-5 space-y-5">
                <div class="flex items-center justify-between">
                    <div>
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-sage-400">Single-Task Container</span>
                        <h2 id="practice-timer-label" class="text-lg font-semibold text-white">Practice Timer</h2>
                    </div>
                    <button onclick="resetPracticeTimer()" class="text-xs text-gray-400 hover:text-white px-2.5 py-1.5 rounded-lg bg-surfaceLight border border-borderZen">
                        Reset
                    </button>
                </div>

                <div class="relative w-52 h-52 mx-auto flex items-center justify-center">
                    <svg class="w-full h-full -rotate-90" viewBox="0 0 120 120">
                        <circle cx="60" cy="60" r="52" fill="none" stroke="#1c2421" stroke-width="6"></circle>
                        <circle id="practice-ring" cx="60" cy="60" r="52" fill="none" stroke="#34d399" stroke-width="6" stroke-linecap="round" stroke-dasharray="326.73" stroke-dashoffset="0" class="transition-all duration-300"></circle>
                    </svg>
                    <div class="absolute inset-0 flex flex-col items-center justify-center px-4 text-center">
                        <span id="practice-time-display" class="text-4xl font-light text-white tabular-nums tracking-tight">20:00</span>
                        <span id="practice-sublabel" class="text-xs text-gray-400 mt-1 truncate max-w-full">Seated Meditation</span>
                    </div>
                </div>

                <div class="flex items-center gap-2">
                    <button onclick="adjustPracticeMinutes(-1)" class="px-3.5 py-3.5 rounded-xl bg-surfaceLight border border-borderZen text-gray-300 hover:text-white text-xs font-semibold active:scale-95 transition-all">-1m</button>
                    <button id="practice-start-btn" onclick="togglePracticeTimer()" class="flex-1 py-3.5 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian font-semibold text-sm transition-all active:scale-95">
                        Start Practice Block
                    </button>
                    <button onclick="adjustPracticeMinutes(1)" class="px-3.5 py-3.5 rounded-xl bg-surfaceLight border border-borderZen text-gray-300 hover:text-white text-xs font-semibold active:scale-95 transition-all">+1m</button>
                </div>

                <div>
                    <p class="text-[11px] font-semibold uppercase tracking-wider text-gray-400 mb-2.5">Schedule Presets</p>
                    <div class="grid grid-cols-2 sm:grid-cols-3 gap-2">
                        <button onclick="selectPracticePreset(4, 'Peaceful Warrior Workout')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">4 min</div>
                            <div class="text-[11px] text-gray-400 truncate">Peaceful Warrior</div>
                        </button>
                        <button onclick="selectPracticePreset(5, 'Slow Walking Outside')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">5 min</div>
                            <div class="text-[11px] text-gray-400 truncate">Slow Walk / Breath</div>
                        </button>
                        <button onclick="selectPracticePreset(10, 'Wake-Up Floor Sit')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">10 min</div>
                            <div class="text-[11px] text-gray-400 truncate">Morning Floor Sit</div>
                        </button>
                        <button onclick="selectPracticePreset(15, 'Police Call & Inspection')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">15 min</div>
                            <div class="text-[11px] text-gray-400 truncate">Police Call</div>
                        </button>
                        <button onclick="selectPracticePreset(20, 'Seated Meditation')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">20 min</div>
                            <div class="text-[11px] text-gray-400 truncate">Main Sit (Min)</div>
                        </button>
                        <button onclick="selectPracticePreset(30, 'Seated Meditation')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">30 min</div>
                            <div class="text-[11px] text-gray-400 truncate">Main Sit (Full)</div>
                        </button>
                        <button onclick="selectPracticePreset(60, 'Midday Deep Relaxation')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">60 min</div>
                            <div class="text-[11px] text-gray-400 truncate">Deep Relaxation</div>
                        </button>
                        <button onclick="selectPracticePreset(60, 'Wake-Up Window (1h)')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">1 hr</div>
                            <div class="text-[11px] text-gray-400 truncate">Wake-Up Window</div>
                        </button>
                        <button onclick="selectPracticePreset(120, 'Wake-Up Window (2h)')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">2 hrs</div>
                            <div class="text-[11px] text-gray-400 truncate">Wake-Up Window</div>
                        </button>
                        <button onclick="selectPracticePreset(240, 'Wake-Up Window (4h)')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">4 hrs</div>
                            <div class="text-[11px] text-gray-400 truncate">Wake-Up Window</div>
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- TAB 3: BREATHWORK PACER -->
        <section id="tab-breath" class="hidden space-y-5">
            <div class="rounded-2xl bg-surface border border-borderZen p-5 space-y-5">
                <div class="flex items-center justify-between">
                    <div>
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-sage-400">Guided Pacer</span>
                        <h2 class="text-lg font-semibold text-white">Breathwork</h2>
                    </div>
                    <span id="breath-session-remaining" class="text-sm font-medium text-sage-300 tabular-nums">05:00</span>
                </div>

                <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
                    <button onclick="selectBreathMode('4-6')" data-breath="4-6" class="breath-mode-btn p-2.5 rounded-xl border text-center transition-all bg-sage-500/20 border-sage-400/60 text-sage-300">
                        <div class="text-sm font-semibold">4 / 6</div>
                        <div class="text-[10px] opacity-80">Wind-Down</div>
                    </button>
                    <button onclick="selectBreathMode('6-9')" data-breath="6-9" class="breath-mode-btn p-2.5 rounded-xl border text-center transition-all bg-surfaceLight border-borderZen text-gray-400">
                        <div class="text-sm font-semibold">6 / 9</div>
                        <div class="text-[10px] opacity-80">Deep Calm</div>
                    </button>
                    <button onclick="selectBreathMode('10-15')" data-breath="10-15" class="breath-mode-btn p-2.5 rounded-xl border text-center transition-all bg-surfaceLight border-borderZen text-gray-400">
                        <div class="text-sm font-semibold">10 / 15</div>
                        <div class="text-[10px] opacity-80">Extended</div>
                    </button>
                    <button onclick="selectBreathMode('energize')" data-breath="energize" class="breath-mode-btn p-2.5 rounded-xl border text-center transition-all bg-surfaceLight border-borderZen text-gray-400">
                        <div class="text-sm font-semibold">2 / 2</div>
                        <div class="text-[10px] opacity-80">Wake-Up</div>
                    </button>
                </div>

                <div class="py-8 flex flex-col items-center justify-center relative">
                    <div class="w-52 h-52 rounded-full border border-borderZen/70 flex items-center justify-center relative bg-obsidian/50">
                        <div id="breath-orb" class="w-28 h-28 rounded-full bg-sage-500/25 border-2 border-sage-400/70 shadow-[0_0_30px_rgba(16,185,129,0.2)] flex flex-col items-center justify-center" style="transform: scale(0.85);">
                            <span id="breath-phase-text" class="text-sm font-semibold uppercase tracking-widest text-white">Ready</span>
                            <span id="breath-count-text" class="text-3xl font-light text-sage-300 tabular-nums mt-0.5">—</span>
                        </div>
                    </div>
                    <p id="breath-cue-note" class="text-xs text-gray-400 mt-4 text-center">Inhale gently through the nose for 4s, exhale slowly for 6s.</p>
                </div>

                <div class="flex items-center justify-center gap-2">
                    <span class="text-xs text-gray-400 mr-1">Session:</span>
                    <button onclick="setBreathDuration(3)" data-bdur="3" class="breath-dur-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-surfaceLight text-gray-400 border border-borderZen">3 min</button>
                    <button onclick="setBreathDuration(5)" data-bdur="5" class="breath-dur-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-sage-500/20 text-sage-300 border border-sage-400/50">5 min</button>
                    <button onclick="setBreathDuration(10)" data-bdur="10" class="breath-dur-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-surfaceLight text-gray-400 border border-borderZen">10 min</button>
                </div>

                <button id="breath-start-btn" onclick="toggleBreathSession()" class="w-full py-3.5 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian font-semibold text-sm transition-all active:scale-95">
                    Start Breathing Session
                </button>
            </div>
        </section>

        <!-- TAB 4: RITUALS -->
        <section id="tab-rituals" class="hidden space-y-5">

            <div class="rounded-2xl bg-surface border border-borderZen p-5 space-y-4">
                <div class="flex items-center justify-between">
                    <div>
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-sky-400">Morning Wake-Up Window</span>
                        <h2 class="text-base font-semibold text-white">Cool Tap Water Hydration</h2>
                    </div>
                    <div class="text-right">
                        <span id="water-oz-display" class="text-2xl font-semibold text-sky-300 tabular-nums">0</span>
                        <span class="text-xs text-gray-400">/ 32 oz</span>
                    </div>
                </div>

                <div class="relative pt-1">
                    <div class="h-3 bg-surfaceLight rounded-full overflow-hidden border border-borderZen">
                        <div id="water-bar" class="h-full bg-gradient-to-r from-sky-600 to-sky-400 rounded-full transition-all duration-300" style="width: 0%"></div>
                    </div>
                    <div class="flex justify-between text-[10px] text-gray-400 mt-1.5">
                        <span>0 oz</span>
                        <span class="text-sky-300 font-medium">16 oz Min</span>
                        <span>32 oz Goal</span>
                    </div>
                </div>

                <div class="grid grid-cols-4 gap-2">
                    <button onclick="adjustWater(4)" class="py-2.5 rounded-xl bg-sky-500/15 border border-sky-400/40 text-sky-300 text-xs font-semibold hover:bg-sky-500/25 active:scale-95 transition-all">+4 oz</button>
                    <button onclick="adjustWater(8)" class="py-2.5 rounded-xl bg-sky-500/20 border border-sky-400/50 text-sky-200 text-xs font-semibold hover:bg-sky-500/30 active:scale-95 transition-all">+8 oz</button>
                    <button onclick="adjustWater(-4)" class="py-2.5 rounded-xl bg-surfaceLight border border-borderZen text-gray-300 text-xs font-medium hover:text-white active:scale-95 transition-all">-4 oz</button>
                    <button onclick="resetWater()" class="py-2.5 rounded-xl bg-surfaceLight border border-borderZen text-gray-400 text-xs font-medium hover:text-white active:scale-95 transition-all">Reset</button>
                </div>
            </div>

            <div class="rounded-2xl bg-surface border border-borderZen p-5 space-y-4">
                <div class="flex items-start justify-between gap-2">
                    <div>
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-amberZen-400">Thich Nhat Hanh Tea / Coffee</span>
                        <h2 class="text-base font-semibold text-white">1/2 Cup — 1 Hour Sipping</h2>
                    </div>
                    <div class="flex items-center gap-2">
                        <span id="cup-count-badge" class="px-2.5 py-1 rounded-full text-[11px] font-medium bg-surfaceLight text-gray-300 border border-borderZen">0 cups today</span>
                        <button onclick="resetCups()" class="px-2 py-1 rounded-lg text-[11px] text-gray-400 hover:text-white bg-surfaceLight border border-borderZen active:scale-95 transition-all" title="Reset today's cup log">Reset</button>
                    </div>
                </div>

                <div class="p-4 rounded-xl bg-obsidian/70 border border-borderZen space-y-3">
                    <div class="flex items-center justify-between gap-2">
                        <div>
                            <div class="text-xs text-gray-400">Slow Sipping Pace</div>
                            <div id="sip-time-display" class="text-3xl font-light text-amberZen-300 tabular-nums mt-0.5">60:00</div>
                        </div>
                        <div class="flex items-center gap-2">
                            <button id="sip-start-btn" onclick="toggleSipTimer()" class="px-3.5 py-2.5 rounded-xl bg-amberZen-500 hover:bg-amberZen-400 text-obsidian text-xs font-semibold transition-all active:scale-95">
                                Start 1h Sip
                            </button>
                            <button onclick="finishCupNow(false)" class="px-3 py-2.5 rounded-xl bg-surfaceLight border border-borderZen text-gray-200 hover:border-amberZen-400/50 text-xs font-medium transition-all active:scale-95">
                                Log Cup
                            </button>
                        </div>
                    </div>
                    <div class="h-2 bg-surfaceLight rounded-full overflow-hidden">
                        <div id="sip-progress-bar" class="h-full bg-gradient-to-r from-amberZen-500 to-amberZen-300 rounded-full transition-all duration-300" style="width: 0%"></div>
                    </div>
                </div>

                <div class="p-3.5 rounded-xl bg-surfaceLight/60 border border-borderZen space-y-1.5">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-medium text-gray-300">2–3 Hour Spacing Tracker</span>
                        <span id="spacing-status-pill" class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-sage-500/20 text-sage-300">Clear for Cup</span>
                    </div>
                    <p id="spacing-detail-text" class="text-xs text-gray-400">
                        No cup logged yet today. Remember: 1/2 hour after breakfast or 1 hour after midday meal.
                    </p>
                </div>
            </div>

            <div class="rounded-2xl bg-surface border border-borderZen p-5 space-y-4">
                <div class="flex items-center justify-between">
                    <div>
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-purple-400">Evening Discipline</span>
                        <h2 class="text-base font-semibold text-white">Intermittent Fasting</h2>
                    </div>
                    <div class="flex rounded-xl bg-obsidian p-1 border border-borderZen">
                        <button onclick="setFastGoal(13)" data-fast-hrs="13" class="fast-goal-btn px-3 py-1 rounded-lg text-xs font-semibold bg-purple-500/25 text-purple-300 transition-all">13h</button>
                        <button onclick="setFastGoal(16)" data-fast-hrs="16" class="fast-goal-btn px-3 py-1 rounded-lg text-xs font-semibold text-gray-400 transition-all">16h</button>
                    </div>
                </div>

                <div class="p-4 rounded-xl bg-obsidian/70 border border-borderZen space-y-3">
                    <div class="flex items-baseline justify-between">
                        <div>
                            <div class="text-xs text-gray-400">Time Fasted</div>
                            <div id="fast-elapsed-display" class="text-3xl font-light text-white tabular-nums mt-0.5">00:00:00</div>
                        </div>
                        <div class="text-right">
                            <div class="text-xs text-gray-400">Target Break-Fast</div>
                            <div id="fast-target-time" class="text-sm font-semibold text-purple-300 mt-0.5">9:00 AM</div>
                        </div>
                    </div>

                    <div class="h-2.5 bg-surfaceLight rounded-full overflow-hidden">
                        <div id="fast-progress-bar" class="h-full bg-gradient-to-r from-purple-600 to-purple-400 rounded-full transition-all duration-500" style="width: 0%"></div>
                    </div>

                    <div class="flex justify-between text-[11px] text-gray-400">
                        <span id="fast-started-label">Not fasting</span>
                        <span id="fast-remaining-label">Goal: 13h</span>
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-2.5">
                    <button id="fast-8pm-btn" onclick="startFastAt8PM()" class="py-3 rounded-xl bg-purple-500/20 border border-purple-400/40 text-purple-200 hover:bg-purple-500/30 text-xs font-semibold transition-all active:scale-95">
                        Start at 8:00 PM
                    </button>
                    <button id="fast-now-btn" onclick="toggleFastNow()" class="py-3 rounded-xl bg-surfaceLight border border-borderZen text-gray-200 hover:bg-borderZen text-xs font-semibold transition-all active:scale-95">
                        Start Fast Now
                    </button>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FIXED BOTTOM NAVIGATION BAR ==================== -->
    <nav class="fixed bottom-0 inset-x-0 z-40 bg-obsidian/95 backdrop-blur-md border-t border-borderZen">
        <div class="max-w-xl mx-auto grid grid-cols-4 px-2 py-2 gap-1">
            <button onclick="switchTab('schedule')" data-tab="schedule" class="nav-btn flex flex-col items-center justify-center py-2 rounded-xl text-sage-400 bg-sage-500/10 transition-all">
                <svg class="w-5 h-5 mb-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4" />
                </svg>
                <span class="text
```
