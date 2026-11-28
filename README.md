# FOCUSED-STUDIOS
Website 
<!DOCTYPE html>
<html lang="en" class="dark scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PARADIGM SHIFT | FOKUSED STUDIOS (@fokusedstudios) — Directed by RATIF ALI</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        noir: {
                            950: '#060608',
                            900: '#0c0c10',
                            800: '#15151c',
                            700: '#20202a',
                        },
                        silver: {
                            100: '#f5f5f7',
                            200: '#e2e2e8',
                            300: '#c2c2cc',
                            400: '#8e8e9c',
                        },
                        amberview: {
                            400: '#fbbf24',
                            500: '#f59e0b',
                        },
                        cyanview: {
                            400: '#22d3ee',
                            500: '#06b6d4',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #060608;
            color: #f5f5f7;
            overflow-x: hidden;
        }
        .film-grain {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 50;
            opacity: 0.032;
            background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
        }
        .glass-panel {
            background: rgba(16, 16, 22, 0.72);
            backdrop-filter: blur(18px);
            -webkit-backdrop-filter: blur(18px);
            border: 1px solid rgba(255, 255, 255, 0.09);
        }
        .anamorphic-flare {
            background: linear-gradient(90deg, transparent 0%, rgba(251, 191, 36, 0.14) 30%, rgba(34, 211, 238, 0.24) 50%, rgba(251, 191, 36, 0.14) 70%, transparent 100%);
        }
    </style>
</head>
<body class="antialiased selection:bg-amberview-400 selection:text-noir-950">

    <!-- Subtle Cinema Film Grain Overlay -->
    <div class="film-grain" aria-hidden="true"></div>

    <!-- =======================================================================
         TOP NAVIGATION BAR
    ======================================================================== -->
    <header class="fixed top-0 inset-x-0 z-40 transition-all duration-300 border-b border-white/[0.08] bg-noir-950/85 backdrop-blur-xl">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between gap-4">
            <!-- Brand / FOKUSED STUDIOS YouTube Profile Picture + Viewfinder Ring -->
            <a href="#top" class="flex items-center gap-3 group min-w-0">
                <div class="relative w-10 h-10 sm:w-11 sm:h-11 shrink-0 rounded-full p-0.5 bg-gradient-to-tr from-amberview-400 via-cyanview-400 to-amberview-400 shadow-[0_0_20px_rgba(251,191,36,0.28)] transition-transform duration-300 group-hover:scale-105">
                    <div class="relative w-full h-full rounded-full overflow-hidden bg-noir-900 flex items-center justify-center">
                        <img
                            src="https://unavatar.io/youtube/fokusedstudios"
                            alt="FOKUSED STUDIOS (@fokusedstudios) YouTube Profile Picture"
                            class="yt-avatar-img w-full h-full object-cover"
                            onerror="handleAvatarError(this)"
                        >
                        <svg class="yt-avatar-fallback hidden w-7 h-7" viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="FOKUSED STUDIOS Logo Mark">
                            <path d="M9 15V9H15M33 9H39V15M39 33V39H33M15 39H9V33" stroke="#fbbf24" stroke-width="2.5" stroke-linecap="round"/>
                            <circle cx="24" cy="24" r="9" stroke="#f5f5f7" stroke-width="2"/>
                            <circle cx="24" cy="24" r="3" fill="#22d3ee"/>
                        </svg>
                    </div>
                </div>
                <div class="flex flex-col min-w-0">
                    <div class="flex items-center gap-2">
                        <span class="studio-name-display font-mono text-xs sm:text-sm tracking-[0.22em] uppercase text-white font-bold truncate">
                            FOKUSED STUDIOS
                        </span>
                        <span class="hidden sm:inline-block px-2 py-0.5 rounded bg-amberview-400/15 border border-amberview-400/40 font-mono text-[9px] uppercase tracking-widest text-amberview-400">
                            @fokusedstudios
                        </span>
                    </div>
                    <span class="font-mono text-[10px] tracking-[0.22em] uppercase text-silver-400 truncate">
                        PARADIGM SHIFT • DIR. <span class="director-name-display text-silver-200">RATIF ALI</span>
                    </span>
                </div>
            </a>

            <!-- Desktop Navigation -->
            <nav class="hidden lg:flex items-center gap-6 font-mono text-xs uppercase tracking-[0.18em] text-silver-300">
                <a href="#director" class="hover:text-white transition">Director</a>
                <a href="#screening-room" class="hover:text-amberview-400 transition">Screening Room</a>
                <a href="#episodes" class="hover:text-white transition">Episodes</a>
                <a href="#cast-dossier" class="hover:text-cyanview-400 transition">Cast & Dossier</a>
                <a href="#archive" class="hover:text-white transition">Archive</a>
                <a href="#script" class="hover:text-white transition">Script</a>
            </nav>

            <!-- Action Controls -->
            <div class="flex items-center gap-2.5 shrink-0">
                <button onclick="openEditProfileModal()" class="px-3.5 py-2 rounded-full bg-white/[0.06] hover:bg-white/[0.12] border border-white/15 font-mono text-[11px] uppercase tracking-wider text-silver-200 transition">
                    Edit Credits
                </button>
                <a href="#contact" class="hidden sm:inline-flex items-center gap-2 px-4 py-2 rounded-full bg-amberview-400 text-noir-950 font-mono text-[11px] font-bold uppercase tracking-wider hover:bg-amberview-500 transition">
                    <span>Book Studio</span>
                </a>
            </div>
        </div>
    </header>

    <main id="top">
        <!-- ===================================================================
             HERO SECTION: 2.39:1 ANAMORPHIC SHOWCASE
        ==================================================================== -->
        <section class="relative pt-24 sm:pt-28 pb-16 sm:pb-24 overflow-hidden">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Top Viewfinder Status Strip -->
                <div class="flex flex-wrap items-center justify-between gap-3 mb-4 font-mono text-[11px] uppercase tracking-[0.22em] text-silver-400">
                    <div class="flex items-center gap-2.5">
                        <span class="inline-block w-2 h-2 rounded-full bg-red-500 animate-pulse"></span>
                        <span>REC // 2.39:1 ANAMORPHIC • 24FPS</span>
                    </div>
                    <div class="flex items-center gap-3">
                        <span>JOHANNESBURG, SOUTH AFRICA</span>
                        <span class="text-amberview-400">SEASON 01 LIVE</span>
                    </div>
                </div>

                <!-- Main Widescreen Frame -->
                <div class="relative rounded-2xl sm:rounded-3xl overflow-hidden border border-white/15 bg-noir-900 shadow-2xl min-h-[460px] sm:min-h-[540px] flex items-end">
                    <!-- Dynamic Hero Backdrop -->
                    <img
                        src="https://i.ytimg.com/vi/oSmxEr7W6QU/maxresdefault.jpg"
                        onerror="this.src='https://i.ytimg.com/vi/oSmxEr7W6QU/hqdefault.jpg'"
                        alt="PARADIGM SHIFT Season One Key Frame"
                        class="absolute inset-0 w-full h-full object-cover opacity-50 scale-105 contrast-125"
                    >
                    <div class="absolute inset-0 bg-gradient-to-t from-noir-950 via-noir-950/65 to-noir-950/25"></div>
                    <div class="absolute inset-x-0 top-1/3 h-px anamorphic-flare opacity-80"></div>

                    <!-- Corner Viewfinder Reticles -->
                    <div class="absolute top-5 left-5 w-6 h-6 border-t-2 border-l-2 border-amberview-400/70 pointer-events-none"></div>
                    <div class="absolute top-5 right-5 w-6 h-6 border-t-2 border-r-2 border-amberview-400/70 pointer-events-none"></div>
                    <div class="absolute bottom-5 right-5 font-mono text-[10px] tracking-[0.25em] text-silver-400 hidden sm:block">
                        TC 00:00:26:04 // RAW STREET DRAMA
                    </div>

                    <!-- Hero Content -->
                    <div class="relative z-10 w-full p-6 sm:p-10 lg:p-14">
                        <div class="max-w-3xl">
                            <div class="inline-flex items-center gap-3 px-3.5 py-2 rounded-full bg-noir-950/85 border border-amberview-400/40 backdrop-blur-md mb-5">
                                <div class="relative w-7 h-7 rounded-full overflow-hidden border border-amberview-400 bg-noir-900 shrink-0 flex items-center justify-center">
                                    <img
                                        src="https://unavatar.io/youtube/fokusedstudios"
                                        alt="FOKUSED STUDIOS Channel Avatar"
                                        class="yt-avatar-img w-full h-full object-cover"
                                        onerror="handleAvatarError(this)"
                                    >
                                    <svg class="yt-avatar-fallback hidden w-4 h-4 text-amberview-400" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
                                        <circle cx="16" cy="16" r="6" stroke="#22d3ee" stroke-width="2"/>
                                        <path d="M16 4V9M16 23V28M4 16H9M23 16H28" stroke="currentColor" stroke-width="2"/>
                                    </svg>
                                </div>
                                <span class="font-mono text-[11px] sm:text-xs uppercase tracking-[0.2em] text-amberview-400 font-bold">
                                    <span class="studio-name-display">FOKUSED STUDIOS</span> • DIRECTED BY <span class="director-name-display text-white">RATIF ALI</span>
                                </span>
                            </div>

                            <h1 class="text-4xl sm:text-6xl lg:text-7xl font-extrabold tracking-[0.12em] uppercase text-white leading-[0.95] mb-4 drop-shadow-2xl">
                                PARADIGM SHIFT
                            </h1>
                            <p class="text-base sm:text-xl text-silver-200 max-w-2xl leading-relaxed mb-7">
                                A gritty Johannesburg crime-and-youth drama series following Roy ("Rory"), rising artist Hayden, and a circle caught between viral fame, fractured families, and cross-border danger.
                            </p>

                            <div class="flex flex-wrap items-center gap-3.5">
                                <a href="#screening-room" class="inline-flex items-center gap-2.5 px-6 py-3.5 rounded-full bg-amberview-400 text-noir-950 font-mono text-xs font-bold uppercase tracking-widest hover:bg-amberview-500 transition shadow-lg">
                                    <span>▶ Watch Season One</span>
                                </a>
                                <a href="#cast-dossier" class="inline-flex items-center gap-2 px-6 py-3.5 rounded-full bg-white/[0.08] hover:bg-white/[0.15] border border-white/20 font-mono text-xs uppercase tracking-widest text-white transition">
                                    <span>Cast & Character Dossier</span>
                                </a>
                                <a href="https://www.youtube.com/@fokusedstudios" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-5 py-3.5 rounded-full bg-noir-950/80 hover:border-amberview-400/50 border border-white/15 font-mono text-xs uppercase tracking-widest text-silver-200 transition">
                                    <span>@fokusedstudios ↗</span>
                                </a>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Production Metrics Strip -->
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4 mt-5">
                    <div class="glass-panel rounded-2xl p-4 sm:p-5">
                        <div class="font-mono text-[10px] uppercase tracking-widest text-silver-400">Director & Creator</div>
                        <div class="director-name-display text-base sm:text-lg font-bold text-white mt-1">RATIF ALI</div>
                        <div class="studio-name-display font-mono text-[11px] text-amberview-400 mt-0.5">FOKUSED STUDIOS</div>
                    </div>
                    <div class="glass-panel rounded-2xl p-4 sm:p-5">
                        <div class="font-mono text-[10px] uppercase tracking-widest text-silver-400">Flagship Series</div>
                        <div class="text-base sm:text-lg font-bold text-white mt-1">PARADIGM SHIFT</div>
                        <div class="font-mono text-[11px] text-cyanview-400 mt-0.5">Season 01 • Episodes 1 & 2 Live</div>
                    </div>
                    <div class="glass-panel rounded-2xl p-4 sm:p-5">
                        <div class="font-mono text-[10px] uppercase tracking-widest text-silver-400">Base of Operations</div>
                        <div class="text-base sm:text-lg font-bold text-white mt-1">Johannesburg, SA</div>
                        <div class="font-mono text-[11px] text-silver-300 mt-0.5">On-Location Street Cinema</div>
                    </div>
                    <div class="glass-panel rounded-2xl p-4 sm:p-5">
                        <div class="font-mono text-[10px] uppercase tracking-widest text-silver-400">Ensemble Dossier</div>
                        <div class="text-base sm:text-lg font-bold text-white mt-1">8 Core Profiles</div>
                        <div class="font-mono text-[11px] text-amberview-400 mt-0.5">Editable Cast & Arcs</div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================================
             SECTION 01: DIRECTOR & STUDIO IDENTITY
        ==================================================================== -->
        <section id="director" class="py-16 sm:py-24 border-t border-white/[0.08]">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
                    <!-- Director & Studio Slate Card with YouTube Channel Avatar (5 Cols) -->
                    <div class="lg:col-span-5">
                        <div class="relative rounded-2xl overflow-hidden border border-white/15 aspect-[4/5] bg-noir-900 shadow-2xl group">
                            <img 
                                src="https://unavatar.io/youtube/fokusedstudios" 
                                alt="FOKUSED STUDIOS (@fokusedstudios) YouTube Profile Picture" 
                                class="yt-avatar-img w-full h-full object-cover contrast-110 transition-transform duration-700 group-hover:scale-105"
                                onerror="handleStudioCardError(this)"
                            >
                            <!-- Studio Card Fallback Backdrop -->
                            <div class="yt-studio-card-fallback hidden absolute inset-0 bg-gradient-to-br from-noir-900 via-noir-800 to-noir-950 flex-col items-center justify-center p-8 text-center">
                                <svg class="w-24 h-24 text-amberview-400 mb-4" viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg">
                                    <rect x="2" y="2" width="44" height="44" rx="12" stroke="rgba(255,255,255,0.2)" stroke-width="1.5"/>
                                    <path d="M9 15V9H15M33 9H39V15M39 33V39H33M15 39H9V33" stroke="#fbbf24" stroke-width="2" stroke-linecap="round"/>
                                    <circle cx="24" cy="24" r="10" stroke="#f5f5f7" stroke-width="1.75"/>
                                    <circle cx="24" cy="24" r="3.5" fill="#22d3ee"/>
                                </svg>
                                <div class="font-mono text-xs uppercase tracking-[0.25em] text-amberview-400 font-bold">FOKUSED STUDIOS</div>
                                <div class="font-mono text-[11px] text-silver-400 mt-1">@fokusedstudios • JOHANNESBURG</div>
                            </div>

                            <!-- Top YouTube Channel Pill -->
                            <a href="https://www.youtube.com/@fokusedstudios" target="_blank" rel="noopener noreferrer" class="absolute top-4 left-4 right-4 flex items-center justify-between px-3.5 py-2 rounded-full bg-noir-950/80 border border-white/15 backdrop-blur-md hover:border-amberview-400/50 transition">
                                <span class="flex items-center gap-2 font-mono text-[10px] uppercase tracking-[0.2em] text-white">
                                    <span class="w-2 h-2 rounded-full bg-amberview-400 animate-pulse"></span>
                                    YOUTUBE PROFILE // @FOKUSEDSTUDIOS
                                </span>
                                <span class="font-mono text-[10px] text-amberview-400">↗</span>
                            </a>

                            <div class="absolute inset-0 bg-gradient-to-t from-noir-950 via-noir-950/20 to-transparent pointer-events-none"></div>
                            <div class="absolute bottom-5 left-5 right-5 glass-panel rounded-xl p-4">
                                <div class="flex items-center justify-between gap-3">
                                    <div class="flex items-center gap-3 min-w-0">
                                        <div class="w-11 h-11 rounded-full overflow-hidden border border-amberview-400/60 bg-noir-900 shrink-0 flex items-center justify-center">
                                            <img
                                                src="https://unavatar.io/youtube/fokusedstudios"
                                                alt="FOKUSED STUDIOS Avatar Badge"
                                                class="yt-avatar-img w-full h-full object-cover"
                                                onerror="handleAvatarError(this)"
                                            >
                                            <svg class="yt-avatar-fallback hidden w-6 h-6 text-amberview-400" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
                                                <circle cx="16" cy="16" r="6" stroke="#22d3ee" stroke-width="2"/>
                                            </svg>
                                        </div>
                                        <div class="truncate">
                                            <div class="director-name-display text-base sm:text-lg font-bold text-white truncate">RATIF ALI</div>
                                            <div id="director-role-display" class="font-mono text-[11px] uppercase tracking-[0.16em] text-amberview-400 truncate">Director & Series Creator</div>
                                            <div class="studio-name-display font-mono text-[10px] uppercase tracking-[0.2em] text-silver-300 mt-0.5 truncate">FOKUSED STUDIOS (@fokusedstudios)</div>
                                        </div>
                                    </div>
                                    <button onclick="openEditProfileModal()" class="shrink-0 px-3 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-xs font-mono text-white transition">Edit</button>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Statement & Craft Philosophy (7 Cols) -->
                    <div class="lg:col-span-7 space-y-6">
                        <div class="inline-flex items-center gap-2 font-mono text-xs uppercase tracking-[0.25em] text-amberview-400">
                            <span class="w-6 h-px bg-amberview-400"></span>
                            <span>Director's Statement // <span class="director-name-display text-white">RATIF ALI</span></span>
                        </div>
                        <h2 class="text-3xl sm:text-4xl lg:text-5xl font-bold tracking-tight text-white leading-[1.12]">
                            "Johannesburg doesn't give you a clean frame—you carve the truth out of what's right in front of the lens."
                        </h2>
                        <p class="text-base sm:text-lg text-silver-300 leading-relaxed">
                            Directed by <strong class="text-white director-name-display">RATIF ALI</strong> at <strong class="text-white studio-name-display">FOKUSED STUDIOS</strong> (<span class="text-amberview-400 font-mono text-sm">@fokusedstudios</span>), <strong class="text-white">PARADIGM SHIFT</strong> is built from the street up. Whether shooting an entire therapy session inside a locked sedan because the office door wouldn't open, capturing Hayden's viral breakthrough in real time, or cutting from raw street energy into a radio broadcast about missing youth—every frame is earned.
                        </p>
                        <p class="text-sm sm:text-base text-silver-400 leading-relaxed">
                            Our visual language pairs unvarnished South African realism with sharp narrative tension—letting music, silence, and raw human stakes collide without studio artifice.
                        </p>

                        <!-- Visual Pillars -->
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 pt-3">
                            <div class="glass-panel rounded-xl p-4 border-l-2 border-amberview-400">
                                <div class="font-mono text-[10px] uppercase tracking-widest text-amberview-400 mb-1">01 // Guerrilla Truth</div>
                                <div class="text-sm font-semibold text-white">Adaptive Locations</div>
                                <p class="text-xs text-silver-400 mt-1 leading-relaxed">Turning real constraints—like locked offices into car-interior scenes—into intimate dramatic tension.</p>
                            </div>
                            <div class="glass-panel rounded-xl p-4 border-l-2 border-cyanview-400">
                                <div class="font-mono text-[10px] uppercase tracking-widest text-cyanview-400 mb-1">02 // Sonic Pulse</div>
                                <div class="text-sm font-semibold text-white">Music-Driven Cuts</div>
                                <p class="text-xs text-silver-400 mt-1 leading-relaxed">Original tracks, viral overnight drops, and broadcast news woven directly into narrative momentum.</p>
                            </div>
                            <div class="glass-panel rounded-xl p-4 border-l-2 border-white/60">
                                <div class="font-mono text-[10px] uppercase tracking-widest text-silver-300 mb-1">03 // Street Stakes</div>
                                <div class="text-sm font-semibold text-white">Unfiltered Ensemble</div>
                                <p class="text-xs text-silver-400 mt-1 leading-relaxed">Grounded performances navigating loyalty, hustle, family scars, and cross-border danger.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================================
             SECTION 02: SCREENING ROOM (YOUTUBE EMBED PLAYER)
        ==================================================================== -->
        <section id="screening-room" class="py-16 sm:py-24 border-t border-white/[0.08] bg-noir-900/40">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-10">
                    <div>
                        <div class="flex items-center gap-2 font-mono text-xs uppercase tracking-[0.25em] text-amberview-400 mb-2">
                            <span class="w-2 h-2 rounded-full bg-amberview-400"></span>
                            <span>02 // Screening Room</span>
                        </div>
                        <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">Official Releases & Visuals</h2>
                    </div>
                    <p class="font-mono text-xs text-silver-400 max-w-md leading-relaxed">
                        Stream full Season One episodes of <span class="text-white">PARADIGM SHIFT</span> directed by <span class="director-name-display text-white">RATIF ALI</span> directly from <span class="text-amberview-400">@fokusedstudios</span>.
                    </p>
                </div>

                <!-- Main Screening Deck -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
                    <!-- Video Frame (8 Cols) -->
                    <div class="lg:col-span-8">
                        <div class="relative rounded-2xl overflow-hidden border border-white/15 bg-black shadow-2xl aspect-video">
                            <iframe
                                id="screening-iframe"
                                class="w-full h-full"
                                src="https://www.youtube.com/embed/oSmxEr7W6QU?rel=0"
                                title="PARADIGM SHIFT [SEASON ONE, EPISODE ONE]"
                                frameborder="0"
                                allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
                                allowfullscreen>
                            </iframe>
                        </div>
                        <!-- Active Video Metadata Bar -->
                        <div class="mt-4 glass-panel rounded-xl p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                            <div>
                                <div class="flex items-center gap-2 font-mono text-[11px] uppercase tracking-widest text-amberview-400">
                                    <span id="screening-badge">SEASON 01 • EPISODE 01</span>
                                    <span>•</span>
                                    <span id="screening-runtime">20:01</span>
                                </div>
                                <h3 id="screening-title" class="text-lg sm:text-xl font-bold text-white mt-1">
                                    PARADIGM SHIFT [SEASON ONE, EPISODE ONE]
                                </h3>
                                <p id="screening-desc" class="text-xs sm:text-sm text-silver-300 mt-1 leading-relaxed">
                                    Roy's locked-car therapy session opens the door into street survival, Hayden's overnight hit "Top," and a breaking radio alert on missing Joburg creators.
                                </p>
                            </div>
                            <a id="screening-yt-link" href="https://www.youtube.com/watch?v=oSmxEr7W6QU" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-full bg-white/10 hover:bg-amberview-400 hover:text-noir-950 font-mono text-xs uppercase tracking-wider text-white transition">
                                <span>Open on YouTube</span>
                                <span>↗</span>
                            </a>
                        </div>
                    </div>

                    <!-- Playlist Switcher (4 Cols) -->
                    <div class="lg:col-span-4 space-y-3" id="screening-playlist"></div>
                </div>
            </div>
        </section>

        <!-- ===================================================================
             SECTION 03: SERIES BIBLE & EPISODE BREAKDOWN
        ==================================================================== -->
        <section id="episodes" class="py-16 sm:py-24 border-t border-white/[0.08]">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-10">
                    <div>
                        <div class="flex items-center gap-2 font-mono text-xs uppercase tracking-[0.25em] text-cyanview-400 mb-2">
                            <span class="w-2 h-2 rounded-full bg-cyanview-400"></span>
                            <span>03 // Series Architecture</span>
                        </div>
                        <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">Season One — Episode Breakdown</h2>
                    </div>
                    <p class="font-mono text-xs text-silver-400 max-w-md leading-relaxed">
                        Select an episode or upcoming arc to inspect narrative beats, character dynamics, and directing notes.
                    </p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                    <!-- Episode List (5 Cols) -->
                    <div class="lg:col-span-5 flex flex-col gap-3" id="episode-list"></div>

                    <!-- Active Episode Detail Dossier (7 Cols) -->
                    <div class="lg:col-span-7 glass-panel rounded-2xl p-6 sm:p-8 flex flex-col justify-between border border-white/15">
                        <div>
                            <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-white/10">
                                <span id="ep-tag" class="font-mono text-xs uppercase tracking-[0.22em] text-amberview-400 font-bold">
                                    S01 // EPISODE 01 • RELEASED
                                </span>
                                <span id="ep-runtime" class="px-3 py-1 rounded-full bg-white/[0.06] border border-white/10 font-mono text-xs text-silver-200">
                                    20:01 • YOUTUBE
                                </span>
                            </div>

                            <h3 id="ep-title" class="text-2xl sm:text-3xl font-bold text-white mt-5 tracking-tight">
                                PARADIGM SHIFT [SEASON ONE, EPISODE ONE]
                            </h3>
                            <p id="ep-logline" class="font-mono text-xs sm:text-sm text-cyanview-400 mt-2">
                                "Is it possible for someone to be born in a family without love?"
                            </p>

                            <p id="ep-synopsis" class="text-sm sm:text-base text-silver-300 leading-relaxed mt-5">
                                Inside a parked car because the therapy office is locked, Roy ("Rory") opens up to his therapist of five years about growing up hungry in a fractured home—and being raised instead by ruthless crime boss B ("Ball and B"), who put a gun in his hand at age six. Meanwhile, Roy's best friend Hayden watches his overnight track "Top" surge past 300K views in 30 minutes, drawing a tempting contract offer. As Claire and Kayla navigate loyalty and pressure, a late-night radio bulletin shakes Johannesburg: creators Aya Williams and Bandile have vanished while filming in the streets, last seen bound toward the Mozambique border.
                            </p>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mt-6 pt-6 border-t border-white/10">
                                <div class="rounded-xl bg-noir-950/70 border border-white/10 p-4">
                                    <div class="font-mono text-[10px] uppercase tracking-widest text-amberview-400 mb-1.5">Key Characters & Cast Beats</div>
                                    <p id="ep-characters" class="text-xs text-silver-300 leading-relaxed">
                                        Roy ("Rory"), The Therapist, B ("Ball and B"), Hayden ("Top"), Claire, Kayla, News Anchor Aisha Isa, Aya Williams & Bandile.
                                    </p>
                                </div>
                                <div class="rounded-xl bg-noir-950/70 border border-white/10 p-4">
                                    <div class="font-mono text-[10px] uppercase tracking-widest text-cyanview-400 mb-1.5">Directorial Approach</div>
                                    <p id="ep-direction" class="text-xs text-silver-300 leading-relaxed">
                                        Tight two-shot car framing for emotional claustrophobia, cut against kinetic street energy, studio freestyles, and urgent broadcast audio.
                                    </p>
                                </div>
                            </div>
                        </div>

                        <div class="mt-6 pt-5 border-t border-white/10 flex flex-wrap items-center justify-between gap-4">
                            <span id="ep-date" class="font-mono text-xs text-silver-400">Premiere: July 6, 2026 • Johannesburg, SA</span>
                            <button id="ep-watch-btn" onclick="watchSelectedEpisode()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-amberview-400 text-noir-950 font-mono text-xs font-bold uppercase tracking-wider hover:bg-amberview-500 transition">
                                <span>Load in Screening Room</span>
                                <span>▶</span>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================================
             SECTION 04: CAST & CHARACTERS DOSSIER
        ==================================================================== -->
        <section id="cast-dossier" class="py-16 sm:py-24 border-t border-white/[0.08] bg-noir-900/50">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Header & Faction Filters -->
                <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-10">
                    <div>
                        <div class="flex items-center gap-2 font-mono text-xs uppercase tracking-[0.25em] text-amberview-400 mb-2">
                            <span class="w-2 h-2 rounded-full bg-amberview-400 animate-pulse"></span>
                            <span>04 // Series Bible — Dramatis Personae</span>
                        </div>
                        <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">Cast & Characters Dossier</h2>
                        <p class="text-sm text-silver-400 mt-2 max-w-2xl">
                            Classified character files from <strong class="text-white">PARADIGM SHIFT</strong> Season One. Filter by Johannesburg faction, inspect psychological stakes, or update actor credits live.
                        </p>
                    </div>

                    <!-- Faction Filter Pills -->
                    <div class="flex flex-wrap items-center gap-2" id="dossier-filters">
                        <button onclick="filterDossier('all')" data-faction="all" class="dossier-filter-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-amberview-400 text-noir-950 font-bold transition">
                            All Files (8)
                        </button>
                        <button onclick="filterDossier('inner-circle')" data-faction="inner-circle" class="dossier-filter-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-white/[0.06] text-silver-300 hover:text-white border border-white/10 transition">
                            Inner Circle
                        </button>
                        <button onclick="filterDossier('syndicate')" data-faction="syndicate" class="dossier-filter-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-white/[0.06] text-silver-300 hover:text-white border border-white/10 transition">
                            Syndicate & Streets
                        </button>
                        <button onclick="filterDossier('spotlight')" data-faction="spotlight" class="dossier-filter-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-white/[0.06] text-silver-300 hover:text-white border border-white/10 transition">
                            Spotlight & Missing
                        </button>
                    </div>
                </div>

                <!-- Two-Column Interactive Dossier Layout -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
                    <!-- Left: Character Roster Cards (5 Cols) -->
                    <div class="lg:col-span-5 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-1 gap-3" id="character-roster"></div>

                    <!-- Right: Active Classified Character File (7 Cols) -->
                    <div class="lg:col-span-7 glass-panel rounded-2xl p-6 sm:p-8 border border-white/15 relative overflow-hidden">
                        <!-- Top Viewfinder Corner Markers -->
                        <div class="absolute top-3 left-3 w-4 h-4 border-t border-l border-amberview-400/60 pointer-events-none"></div>
                        <div class="absolute top-3 right-3 w-4 h-4 border-t border-r border-amberview-400/60 pointer-events-none"></div>

                        <!-- File Top Metadata Bar -->
                        <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-white/10">
                            <div class="flex items-center gap-2.5">
                                <span id="dossier-code" class="px-2.5 py-1 rounded bg-amberview-400/15 border border-amberview-400/40 font-mono text-[11px] font-bold uppercase tracking-widest text-amberview-400">
                                    FILE // PS-001
                                </span>
                                <span id="dossier-faction-badge" class="font-mono text-[11px] uppercase tracking-widest text-cyanview-400">
                                    INNER CIRCLE
                                </span>
                            </div>
                            <span id="dossier-status-pill" class="px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-400/30 font-mono text-[10px] uppercase tracking-widest text-emerald-300">
                                STATUS: ACTIVE • S01E01–E02
                            </span>
                        </div>

                        <!-- Character Identity Header -->
                        <div class="mt-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                            <div class="flex items-center gap-4">
                                <div id="dossier-monogram" class="w-16 h-16 sm:w-20 sm:h-20 rounded-2xl bg-gradient-to-br from-amberview-400/25 via-noir-800 to-cyanview-400/20 border border-amberview-400/40 flex items-center justify-center font-mono text-2xl sm:text-3xl font-extrabold text-amberview-400 shrink-0 shadow-lg">
                                    RY
                                </div>
                                <div>
                                    <div id="dossier-archetype" class="font-mono text-[11px] uppercase tracking-[0.22em] text-silver-400">
                                        THE RELUCTANT SOLDIER
                                    </div>
                                    <h3 id="dossier-char-name" class="text-2xl sm:text-3xl font-extrabold text-white tracking-tight mt-0.5">
                                        Roy ("Rory")
                                    </h3>
                                    <div class="flex flex-wrap items-center gap-2 mt-1">
                                        <span class="font-mono text-xs text-silver-400">PORTRAYED BY:</span>
                                        <span id="dossier-actor-name" class="font-mono text-xs font-bold text-amberview-400 uppercase tracking-wider">
                                            CAST CREDIT • FOKUSED ENSEMBLE
                                        </span>
                                    </div>
                                </div>
                            </div>

                            <button onclick="openEditCastModal()" class="self-start sm:self-center px-3.5 py-2 rounded-full bg-white/[0.08] hover:bg-amberview-400 hover:text-noir-950 border border-white/15 font-mono text-[11px] uppercase tracking-wider text-white transition shrink-0">
                                Edit Cast Credit
                            </button>
                        </div>

                        <!-- Signature Quote -->
                        <blockquote class="mt-6 p-4 rounded-xl bg-noir-950/80 border-l-2 border-amberview-400">
                            <p id="dossier-quote" class="font-mono text-xs sm:text-sm text-silver-100 italic leading-relaxed">
                                "Is it possible for someone to be born in a family without love?"
                            </p>
                        </blockquote>

                        <!-- Psychological & Narrative Bio -->
                        <div class="mt-5">
                            <div class="font-mono text-[10px] uppercase tracking-[0.22em] text-silver-400 mb-2">
                                CHARACTER PROFILE & SEASON 01 ARC
                            </div>
                            <p id="dossier-bio" class="text-sm sm:text-base text-silver-300 leading-relaxed">
                                Raised in a fractured home where he often went to school on an empty stomach, Roy was taken under the wing of ruthless crime patriarch B ("Ball and B")—who taught him how to handle a firearm at age six and turned him into a trusted street distributor. Five years into secret therapy sessions, Roy stands caught between loyalty to his best friend Hayden's music dream, his bond with Claire, and a criminal empire that offers no clean exit.
                            </p>
                        </div>

                        <!-- Tactical Dossier Grid -->
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5 mt-6 pt-6 border-t border-white/10">
                            <div class="rounded-xl bg-noir-950/75 border border-white/10 p-3.5">
                                <div class="font-mono text-[10px] uppercase tracking-widest text-amberview-400 mb-1">Core Motivation</div>
                                <p id="dossier-motivation" class="text-xs text-silver-200 leading-relaxed">
                                    Breaking generational trauma while keeping his inner circle alive.
                                </p>
                            </div>
                            <div class="rounded-xl bg-noir-950/75 border border-white/10 p-3.5">
                                <div class="font-mono text-[10px] uppercase tracking-widest text-cyanview-400 mb-1">Key Allegiances</div>
                                <p id="dossier-ties" class="text-xs text-silver-200 leading-relaxed">
                                    Hayden (Best Friend), Claire, The Therapist, B (Handler).
                                </p>
                            </div>
                            <div class="rounded-xl bg-noir-950/75 border border-white/10 p-3.5">
                                <div class="font-mono text-[10px] uppercase tracking-widest text-silver-300 mb-1">Directing & Lens Cue</div>
                                <p id="dossier-visual-cue" class="text-xs text-silver-200 leading-relaxed">
                                    Dashboard two-shots, side-mirror reflections, guarded stillness.
                                </p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================================
             SECTION 05: FOKUSED STUDIOS WORK ARCHIVE (FILTERABLE)
        ==================================================================== -->
        <section id="archive" class="py-16 sm:py-24 border-t border-white/[0.08] bg-noir-900/40">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-10">
                    <div>
                        <div class="flex items-center gap-2 font-mono text-xs uppercase tracking-[0.25em] text-amberview-400 mb-2">
                            <span class="w-2 h-2 rounded-full bg-amberview-400"></span>
                            <span>05 // Studio Catalogue</span>
                        </div>
                        <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">FOKUSED STUDIOS Archive</h2>
                    </div>

                    <!-- Category Filters -->
                    <div class="flex flex-wrap items-center gap-2" id="archive-filters">
                        <button onclick="renderArchive('all')" data-filter="all" class="archive-filter-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-amberview-400 text-noir-950 font-bold transition">
                            All Releases
                        </button>
                        <button onclick="renderArchive('series')" data-filter="series" class="archive-filter-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-white/[0.06] text-silver-300 hover:text-white border border-white/10 transition">
                            Series
                        </button>
                        <button onclick="renderArchive('music')" data-filter="music" class="archive-filter-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-white/[0.06] text-silver-300 hover:text-white border border-white/10 transition">
                            Music Visuals
                        </button>
                        <button onclick="renderArchive('shorts')" data-filter="shorts" class="archive-filter-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-white/[0.06] text-silver-300 hover:text-white border border-white/10 transition">
                            Shorts & Clips
                        </button>
                    </div>
                </div>

                <!-- Archive Grid -->
                <div id="archive-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
            </div>
        </section>

        <!-- ===================================================================
             SECTION 06: INTERACTIVE SCRIPT & SCENE BREAKDOWN
        ==================================================================== -->
        <section id="script" class="py-16 sm:py-24 border-t border-white/[0.08]">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-10">
                    <div>
                        <div class="flex items-center gap-2 font-mono text-xs uppercase tracking-[0.25em] text-cyanview-400 mb-2">
                            <span class="w-2 h-2 rounded-full bg-cyanview-400"></span>
                            <span>06 // Page to Frame</span>
                        </div>
                        <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">Script & Director's Blocking</h2>
                    </div>

                    <!-- Scene Selector Tabs -->
                    <div class="flex flex-wrap gap-2" id="scene-tabs">
                        <button onclick="renderScene(0)" class="scene-tab-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-cyanview-400 text-noir-950 font-bold transition">
                            Scene 01 // Locked Car
                        </button>
                        <button onclick="renderScene(1)" class="scene-tab-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-white/[0.06] text-silver-300 hover:text-white border border-white/10 transition">
                            Scene 02 // Overnight Hit
                        </button>
                        <button onclick="renderScene(2)" class="scene-tab-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-white/[0.06] text-silver-300 hover:text-white border border-white/10 transition">
                            Scene 03 // Radio Alert
                        </button>
                    </div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                    <!-- Formatted Screenplay Excerpt (7 Cols) -->
                    <div class="lg:col-span-7 glass-panel rounded-2xl p-6 sm:p-8 border border-white/15 font-mono text-xs sm:text-sm leading-relaxed">
                        <div class="flex items-center justify-between pb-4 mb-5 border-b border-white/10 text-[11px] text-silver-400">
                            <span id="script-slug">INT. THERAPIST'S SEDAN — DAY</span>
                            <span>PARADIGM SHIFT // DIR. <span class="director-name-display text-white">RATIF ALI</span></span>
                        </div>
                        <div id="script-body" class="space-y-4 text-silver-200"></div>
                    </div>

                    <!-- Director's Camera & Blocking Breakdown (5 Cols) -->
                    <div class="lg:col-span-5 glass-panel rounded-2xl p-6 sm:p-8 border border-amberview-400/25 flex flex-col justify-between">
                        <div>
                            <div class="font-mono text-[10px] uppercase tracking-[0.25em] text-amberview-400 mb-2">
                                DIRECTOR'S SHOT & BLOCKING NOTES
                            </div>
                            <h3 id="blocking-title" class="text-xl font-bold text-white mb-4">
                                Intimate Two-Shot & Windshield Reflections
                            </h3>
                            <ul id="blocking-list" class="space-y-3 text-xs sm:text-sm text-silver-300"></ul>
                        </div>
                        <div class="mt-6 pt-4 border-t border-white/10 flex items-center justify-between font-mono text-[11px] text-silver-400">
                            <span>DIR: <span class="director-name-display text-white">RATIF ALI</span></span>
                            <span id="blocking-lens" class="text-cyanview-400">35MM // NATURAL DAYLIGHT</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================================
             SECTION 07: BOOKING & COLLABORATION DESK
        ==================================================================== -->
        <section id="contact" class="py-16 sm:py-24 border-t border-white/[0.08] bg-noir-900/50">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="glass-panel rounded-3xl p-6 sm:p-10 lg:p-12 border border-white/15">
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
                        <!-- Left Pitch & Direct Channels (5 Cols) -->
                        <div class="lg:col-span-5 space-y-6">
                            <div class="inline-flex items-center gap-2 font-mono text-xs uppercase tracking-[0.25em] text-amberview-400">
                                <span class="w-2 h-2 rounded-full bg-amberview-400 animate-pulse"></span>
                                <span>07 // Production Desk</span>
                            </div>
                            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white leading-tight">
                                Bring Your Next Story Into Focus.
                            </h2>
                            <p class="text-sm sm:text-base text-silver-300 leading-relaxed">
                                Available for series directing, music videos, brand films, and co-productions out of Johannesburg, South Africa. Reach out to <strong class="text-white director-name-display">RATIF ALI</strong> and <strong class="text-white studio-name-display">FOKUSED STUDIOS</strong> directly.
                            </p>

                            <div class="space-y-3 pt-2 font-mono text-xs">
                                <div class="p-4 rounded-xl bg-noir-950/75 border border-white/10 flex items-center justify-between gap-3">
                                    <div>
                                        <div class="text-[10px] uppercase tracking-widest text-silver-400">Studio Channel</div>
                                        <div class="text-white font-semibold mt-0.5">youtube.com/@fokusedstudios</div>
                                    </div>
                                    <a href="https://www.youtube.com/@fokusedstudios" target="_blank" rel="noopener noreferrer" class="px-3.5 py-2 rounded-lg bg-amberview-400 text-noir-950 font-bold uppercase tracking-wider hover:bg-amberview-500 transition">
                                        Visit ↗
                                    </a>
                                </div>

                                <div class="p-4 rounded-xl bg-noir-950/75 border border-white/10 flex items-center justify-between gap-3">
                                    <div>
                                        <div class="text-[10px] uppercase tracking-widest text-silver-400">Direct Production Desk</div>
                                        <div id="studio-email-text" class="text-white font-semibold mt-0.5">bookings@fokusedstudios.co.za</div>
                                    </div>
                                    <button onclick="copyStudioEmail()" class="px-3.5 py-2 rounded-lg bg-white/10 hover:bg-white/20 text-white uppercase tracking-wider transition">
                                        Copy
                                    </button>
                                </div>
                            </div>
                        </div>

                        <!-- Right Inquiry Form (7 Cols) -->
                        <div class="lg:col-span-7">
                            <form id="inquiry-form" class="space-y-4">
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                    <div>
                                        <label class="block font-mono text-[11px] uppercase tracking-wider text-silver-300 mb-1.5">Your Name / Brand</label>
                                        <input type="text" required placeholder="e.g. Thabo Mokoena / Label A&R" class="w-full px-4 py-3 rounded-xl bg-noir-950/90 border border-white/15 text-white text-sm focus:outline-none focus:border-amberview-400">
                                    </div>
                                    <div>
                                        <label class="block font-mono text-[11px] uppercase tracking-wider text-silver-300 mb-1.5">Email Address</label>
                                        <input type="email" required placeholder="you@company.com" class="w-full px-4 py-3 rounded-xl bg-noir-950/90 border border-white/15 text-white text-sm focus:outline-none focus:border-amberview-400">
                                    </div>
                                </div>

                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                    <div>
                                        <label class="block font-mono text-[11px] uppercase tracking-wider text-silver-300 mb-1.5">Project Scope</label>
                                        <select class="w-full px-4 py-3 rounded-xl bg-noir-950/90 border border-white/15 text-white text-sm focus:outline-none focus:border-amberview-400">
                                            <option>Narrative Series / Pilot Direction</option>
                                            <option>Official Music Video</option>
                                            <option>Commercial / Brand Film</option>
                                            <option>PARADIGM SHIFT Licensing / Partnership</option>
                                        </select>
                                    </div>
                                    <div>
                                        <label class="block font-mono text-[11px] uppercase tracking-wider text-silver-300 mb-1.5">Target Shoot Window</label>
                                        <input type="text" placeholder="e.g. Q1 2027 • Johannesburg" class="w-full px-4 py-3 rounded-xl bg-noir-950/90 border border-white/15 text-white text-sm focus:outline-none focus:border-amberview-400">
                                    </div>
                                </div>

                                <div>
                                    <label class="block font-mono text-[11px] uppercase tracking-wider text-silver-300 mb-1.5">Treatment / Project Brief</label>
                                    <textarea rows="4" required placeholder="Share your concept, artist link, location notes, or timeline..." class="w-full px-4 py-3 rounded-xl bg-noir-950/90 border border-white/15 text-white text-sm focus:outline-none focus:border-amberview-400"></textarea>
                                </div>

                                <div class="flex flex-wrap items-center justify-between gap-4 pt-2">
                                    <span id="inquiry-feedback" class="font-mono text-xs text-cyanview-400 hidden">
                                        ✓ Brief logged for RATIF ALI & FOKUSED STUDIOS production desk.
                                    </span>
                                    <button type="submit" class="ml-auto px-7 py-3.5 rounded-full bg-amberview-400 text-noir-950 font-mono text-xs font-bold uppercase tracking-widest hover:bg-amberview-500 transition shadow-lg">
                                        Send Production Brief
                                    </button>
                                </div>
                            </form>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- =======================================================================
         FOOTER
    ======================================================================== -->
    <footer class="relative z-10 border-t border-white/[0.08] bg-noir-950/95 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-6 text-xs font-mono text-silver-400">
            <div class="flex items-center gap-3.5">
                <div class="relative w-10 h-10 shrink-0 rounded-full p-0.5 bg-gradient-to-tr from-amberview-400 to-cyanview-400">
                    <div class="w-full h-full rounded-full overflow-hidden bg-noir-900 flex items-center justify-center">
                        <img
                            src="https://unavatar.io/youtube/fokusedstudios"
                            alt="FOKUSED STUDIOS YouTube Avatar"
                            class="yt-avatar-img w-full h-full object-cover"
                            onerror="handleAvatarError(this)"
                        >
                        <svg class="yt-avatar-fallback hidden w-6 h-6" viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                            <path d="M9 15V9H15M33 9H39V15M39 33V39H33M15 39H9V33" stroke="#fbbf24" stroke-width="2" stroke-linecap="round"/>
                            <circle cx="24" cy="24" r="8" stroke="#f5f5f7" stroke-width="1.75"/>
                            <circle cx="24" cy="24" r="2.5" fill="#22d3ee"/>
                        </svg>
                    </div>
                </div>
                <div>
                    <div class="flex flex-wrap items-center gap-2">
                        <span class="studio-name-display tracking-[0.22em] uppercase text-white font-bold">FOKUSED STUDIOS</span>
                        <span class="text-amberview-400">@fokusedstudios</span>
                        <span>•</span>
                        <span class="tracking-[0.2em] uppercase text-white">PARADIGM SHIFT</span>
                    </div>
                    <div class="text-[11px] text-silver-400 mt-0.5">
                        JOHANNESBURG, SOUTH AFRICA • DIRECTED BY <span class="director-name-display uppercase text-silver-200 font-semibold">RATIF ALI</span>
                    </div>
                </div>
            </div>
            <div class="flex items-center gap-6">
                <a href="https://www.youtube.com/@fokusedstudios" target="_blank" rel="noopener noreferrer" class="hover:text-amberview-400 transition">YouTube ↗</a>
                <a href="#screening-room" class="hover:text-white transition">Watch</a>
                <a href="#cast-dossier" class="hover:text-white transition">Cast Dossier</a>
                <a href="#contact" class="hover:text-white transition">Book Studio</a>
            </div>
        </div>
    </footer>

    <!-- =======================================================================
         EDITABLE DIRECTOR, STUDIO & YOUTUBE AVATAR CREDITS MODAL
    ======================================================================= -->
    <div id="profile-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/85 backdrop-blur-lg overflow-y-auto">
        <div class="glass-panel w-full max-w-lg rounded-2xl p-6 sm:p-8 border border-white/20 my-auto">
            <div class="flex items-center justify-between mb-5">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full overflow-hidden border border-amberview-400 bg-noir-900 shrink-0 flex items-center justify-center">
                        <img
                            id="modal-avatar-preview"
                            src="https://unavatar.io/youtube/fokusedstudios"
                            alt="Avatar Preview"
                            class="yt-avatar-img w-full h-full object-cover"
                            onerror="handleAvatarError(this)"
                        >
                        <svg class="yt-avatar-fallback hidden w-5 h-5 text-amberview-400" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <circle cx="16" cy="16" r="5" stroke="#22d3ee" stroke-width="1.5"/>
                        </svg>
                    </div>
                    <div>
                        <span class="font-mono text-[10px] uppercase tracking-[0.25em] text-silver-400">LIVE PORTFOLIO CREDITS</span>
                        <h3 class="text-xl font-bold text-white">Director & Studio Credits</h3>
                    </div>
                </div>
                <button onclick="closeEditProfileModal()" class="p-2 rounded-full hover:bg-white/10 text-silver-400 hover:text-white">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>

            <form id="profile-form" class="space-y-4">
                <div>
                    <label class="block font-mono text-[11px] uppercase tracking-wider text-silver-300 mb-1.5">Director Name</label>
                    <input id="input-director-name" type="text" value="RATIF ALI" required class="w-full px-4 py-3 rounded-xl bg-noir-950/90 border border-white/15 text-white text-sm focus:outline-none focus:border-amberview-400">
                </div>
                <div>
                    <label class="block font-mono text-[11px] uppercase tracking-wider text-silver-300 mb-1.5">Role / Credit Title</label>
                    <input id="input-director-role" type="text" value="Director & Series Creator" required class="w-full px-4 py-3 rounded-xl bg-noir-950/90 border border-white/15 text-white text-sm focus:outline-none focus:border-amberview-400">
                </div>
                <div>
                    <label class="block font-mono text-[11px] uppercase tracking-wider text-silver-300 mb-1.5">Studio Banner</label>
                    <input id="input-studio-name" type="text" value="FOKUSED STUDIOS" required class="w-full px-4 py-3 rounded-xl bg-noir-950/90 border border-white/15 text-white text-sm focus:outline-none focus:border-amberview-400">
                </div>

                <div class="pt-1 border-t border-white/10">
                    <div class="flex items-center justify-between mb-1.5">
                        <label class="font-mono text-[11px] uppercase tracking-wider text-amberview-400">YouTube Profile Picture (URL or Upload)</label>
                        <button type="button" onclick="resetYouTubeAvatar()" class="font-mono text-[10px] uppercase tracking-wider text-cyanview-400 hover:underline">
                            Reset @fokusedstudios Default
                        </button>
                    </div>
                    <input id="input-avatar-url" type="text" placeholder="Paste yt3.googleusercontent.com/... image URL" class="w-full px-4 py-2.5 rounded-xl bg-noir-950/90 border border-white/15 text-white text-xs font-mono focus:outline-none focus:border-amberview-400 mb-2">
                    <label class="flex items-center justify-center gap-2 w-full px-4 py-2.5 rounded-xl bg-white/[0.05] hover:bg-white/[0.1] border border-dashed border-white/25 cursor-pointer font-mono text-xs text-silver-200 transition">
                        <svg class="w-4 h-4 text-amberview-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.75" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"/></svg>
                        <span>Or Upload Channel Avatar File</span>
                        <input id="input-avatar-file" type="file" accept="image/*" class="hidden">
                    </label>
                </div>

                <div class="pt-2 flex items-center justify-end gap-3">
                    <button type="button" onclick="closeEditProfileModal()" class="px-4 py-2.5 rounded-full text-xs font-mono uppercase tracking-wider text-silver-300 hover:text-white">Cancel</button>
                    <button type="submit" class="px-6 py-2.5 rounded-full bg-amberview-400 text-noir-950 font-mono text-xs font-bold uppercase tracking-wider hover:bg-amberview-500 transition">Apply Credits</button>
                </div>
            </form>
        </div>
    </div>

    <!-- =======================================================================
         EDITABLE CAST CREDIT MODAL (FOR CHARACTER DOSSIER)
    ======================================================================= -->
    <div id="cast-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/85 backdrop-blur-lg">
        <div class="glass-panel w-full max-w-md rounded-2xl p-6 sm:p-7 border border-white/20">
            <div class="flex items-center justify-between mb-4">
                <div>
                    <span id="cast-modal-code" class="font-mono text-[10px] uppercase tracking-[0.25em] text-amberview-400">FILE // PS-001</span>
                    <h3 id="cast-modal-heading" class="text-lg font-bold text-white mt-0.5">Update Cast Credit</h3>
                </div>
                <button onclick="closeEditCastModal()" class="p-2 rounded-full hover:bg-white/10 text-silver-400 hover:text-white">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>

            <form id="cast-credit-form" class="space-y-4">
                <div>
                    <label class="block font-mono text-[11px] uppercase tracking-wider text-silver-300 mb-1.5">Actor / Talent Name</label>
                    <input id="input-cast-actor" type="text" required placeholder="e.g. Actor Name / @handle" class="w-full px-4 py-3 rounded-xl bg-noir-950/90 border border-white/15 text-white text-sm focus:outline-none focus:border-amberview-400">
                </div>
                <div>
                    <label class="block font-mono text-[11px] uppercase tracking-wider text-silver-300 mb-1.5">Season 01 Status Badge</label>
                    <input id="input-cast-status" type="text" required placeholder="e.g. STATUS: ACTIVE • S01E01–E02" class="w-full px-4 py-3 rounded-xl bg-noir-950/90 border border-white/15 text-white text-xs font-mono focus:outline-none focus:border-amberview-400">
                </div>
                <div class="pt-2 flex items-center justify-end gap-3">
                    <button type="button" onclick="closeEditCastModal()" class="px-4 py-2 rounded-full text-xs font-mono uppercase tracking-wider text-silver-300 hover:text-white">Cancel</button>
                    <button type="submit" class="px-5 py-2 rounded-full bg-amberview-400 text-noir-950 font-mono text-xs font-bold uppercase tracking-wider hover:bg-amberview-500 transition">Save Cast File</button>
                </div>
            </form>
        </div>
    </div>

    <!-- =======================================================================
         JAVASCRIPT APPLICATION LOGIC (@fokusedstudios DATA)
    ======================================================================= -->
    <script>
        const SCREENING_VIDEOS = [
            {
                id: 'oSmxEr7W6QU',
                badge: 'SEASON 01 • EPISODE 01',
                runtime: '20:01',
                date: 'July 6, 2026',
                title: 'PARADIGM SHIFT [SEASON ONE, EPISODE ONE]',
                desc: 'Roy\'s locked-car therapy session opens the door into street survival, Hayden\'s overnight hit "Top," and a breaking radio alert on missing Joburg creators.',
                url: 'https://www.youtube.com/watch?v=oSmxEr7W6QU'
            },
            {
                id: 'PHu-Y2lnCHM',
                badge: 'SEASON 01 • EPISODE 02',
                runtime: '24:46',
                date: 'July 15, 2026',
                title: 'PARADIGM SHIFT [ SEASON ONE / EPISODE 2 ]',
                desc: 'Pressure mounts across Johannesburg as news spreads about Aliya and Bandile, street rules tighten, and cross-border stakes collide with viral ambition.',
                url: 'https://www.youtube.com/watch?v=PHu-Y2lnCHM'
            },
            {
                id: 'o9LvdZrXVic',
                badge: 'MUSIC VISUAL • SHOT BY BABY GOON',
                runtime: '02:07',
                date: 'July 1, 2023',
                title: 'yng tif - crazy 4 u - (official video)',
                desc: 'Sun-drenched Johannesburg performance visual featuring yng tif, Ashton, and Buhle—capturing raw Day 1 / Day 2 kinetic street energy.',
                url: 'https://www.youtube.com/watch?v=o9LvdZrXVic'
            }
        ];

        let activeScreeningIndex = 0;

        function selectScreeningVideo(index) {
            activeScreeningIndex = index;
            const item = SCREENING_VIDEOS[index];
            document.getElementById('screening-iframe').src = `https://www.youtube.com/embed/${item.id}?rel=0`;
            document.getElementById('screening-badge').textContent = item.badge;
            document.getElementById('screening-runtime').textContent = item.runtime;
            document.getElementById('screening-title').textContent = item.title;
            document.getElementById('screening-desc').textContent = item.desc;
            document.getElementById('screening-yt-link').href = item.url;
            renderScreeningDeck();
        }

        function renderScreeningDeck() {
            const container = document.getElementById('screening-playlist');
            container.innerHTML = SCREENING_VIDEOS.map((vid, idx) => {
                const isActive = idx === activeScreeningIndex;
                return `
                    <button onclick="selectScreeningVideo(${idx})" class="w-full text-left p-4 rounded-2xl border transition flex gap-3.5 items-center ${
                        isActive
                            ? 'bg-white/[0.09] border-amberview-400 shadow-lg'
                            : 'glass-panel border-white/10 hover:border-white/25'
                    }">
                        <div class="relative w-24 h-16 rounded-lg overflow-hidden bg-noir-950 shrink-0 border border-white/10">
                            <img src="https://i.ytimg.com/vi/${vid.id}/hqdefault.jpg" alt="${vid.title}" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/320x180/111116/fbbf24?text=FOKUSED'">
                            <span class="absolute bottom-1 right-1 px-1.5 py-0.5 rounded bg-black/85 font-mono text-[9px] text-white">${vid.runtime}</span>
                        </div>
                        <div class="min-w-0 flex-1">
                            <div class="font-mono text-[10px] uppercase tracking-wider ${isActive ? 'text-amberview-400 font-bold' : 'text-silver-400'}">
                                ${vid.badge}
                            </div>
                            <div class="text-sm font-semibold text-white truncate mt-0.5">${vid.title}</div>
                            <div class="font-mono text-[10px] text-silver-400 mt-1">${vid.date}</div>
                        </div>
                    </button>
                `;
            }).join('');
        }

        const EPISODES = [
            {
                tag: 'S01 // EPISODE 01 • RELEASED',
                runtime: '20:01 • YOUTUBE',
                title: 'PARADIGM SHIFT [SEASON ONE, EPISODE ONE]',
                logline: '"Is it possible for someone to be born in a family without love?"',
                synopsis: 'Inside a parked car because the therapy office is locked, Roy ("Rory") opens up to his therapist of five years about growing up hungry in a fractured home—and being raised instead by ruthless crime boss B ("Ball and B"), who put a gun in his hand at age six. Meanwhile, Roy\'s best friend Hayden watches his overnight track "Top" surge past 300K views in 30 minutes, drawing a tempting contract offer. As Claire and Kayla navigate loyalty and pressure, a late-night radio bulletin shakes Johannesburg: creators Aya Williams and Bandile have vanished while filming in the streets, last seen bound toward the Mozambique border.',
                characters: 'Roy ("Rory"), The Therapist, B ("Ball and B"), Hayden ("Top"), Claire, Kayla, News Anchor Aisha Isa, Aya Williams & Bandile.',
                direction: 'Tight two-shot car framing for emotional claustrophobia, cut against kinetic street energy, studio freestyles, and urgent broadcast audio.',
                date: 'Premiere: July 6, 2026 • Directed by RATIF ALI',
                screeningIndex: 0
            },
            {
                tag: 'S01 // EPISODE 02 • RELEASED',
                runtime: '24:46 • YOUTUBE',
                title: 'PARADIGM SHIFT [ SEASON ONE / EPISODE 2 ]',
                logline: '"Show the bigger picture—every rule has a price when the streets start watching."',
                synopsis: 'Panic ripples through the crew as word spreads that Aliya and Bandile have been kidnapped. While B enforces strict rules over moving product before week\'s end and demands accountability with zero room for error, Hayden\'s rising lifestyle and influence collide with dangerous street realities and a ticking three-day deadline.',
                characters: 'Roy, B, Hayden, Aliya & Bandile, Crew Enforcers & Street Circle.',
                direction: 'Escalating handheld tension, multilingual dialogue rhythms (isiZulu & English), and stark contrast between influencer gloss and cartel pressure.',
                date: 'Premiere: July 15, 2026 • Directed by RATIF ALI',
                screeningIndex: 1
            },
            {
                tag: 'S01 // EPISODE 03 • IN DEVELOPMENT',
                runtime: 'IN PRODUCTION • 2026',
                title: 'PARADIGM SHIFT [ SEASON ONE / EPISODE 3 ]',
                logline: '"No contract saves you when the border closes behind you."',
                synopsis: 'With the Mozambique border tightening and loyalties fracturing inside Roy\'s inner circle, Hayden must decide what he is willing to sacrifice for fame while Roy confronts the man who raised him.',
                characters: 'Roy, Hayden, B, Claire, Kayla.',
                direction: 'Nocturnal sodium-vapor exterior palette, long tracking takes, and stripped-back percussive score.',
                date: 'Status: Script & Pre-Production • Directed by RATIF ALI',
                screeningIndex: 0
            }
        ];

        let selectedEpisodeIdx = 0;

        function selectEpisode(idx) {
            selectedEpisodeIdx = idx;
            const ep = EPISODES[idx];
            document.getElementById('ep-tag').textContent = ep.tag;
            document.getElementById('ep-runtime').textContent = ep.runtime;
            document.getElementById('ep-title').textContent = ep.title;
            document.getElementById('ep-logline').textContent = ep.logline;
            document.getElementById('ep-synopsis').textContent = ep.synopsis;
            document.getElementById('ep-characters').textContent = ep.characters;
            document.getElementById('ep-direction').textContent = ep.direction;
            document.getElementById('ep-date').textContent = ep.date;
            renderEpisodes();
        }

        function watchSelectedEpisode() {
            const ep = EPISODES[selectedEpisodeIdx];
            selectScreeningVideo(ep.screeningIndex);
            document.getElementById('screening-room').scrollIntoView({ behavior: 'smooth' });
        }

        function renderEpisodes() {
            const list = document.getElementById('episode-list');
            list.innerHTML = EPISODES.map((ep, idx) => {
                const active = idx === selectedEpisodeIdx;
                return `
                    <button onclick="selectEpisode(${idx})" class="text-left p-5 rounded-2xl border transition ${
                        active
                            ? 'bg-white/[0.09] border-cyanview-400 shadow-lg'
                            : 'glass-panel border-white/10 hover:border-white/25'
                    }">
                        <div class="flex items-center justify-between gap-2 font-mono text-[10px] uppercase tracking-widest ${active ? 'text-cyanview-400 font-bold' : 'text-silver-400'}">
                            <span>${ep.tag}</span>
                            <span>${ep.runtime}</span>
                        </div>
                        <div class="text-base sm:text-lg font-bold text-white mt-1.5">${ep.title}</div>
                        <p class="text-xs text-silver-400 mt-1.5 line-clamp-2 leading-relaxed">${ep.logline}</p>
                    </button>
                `;
            }).join('');
        }

        /* =====================================================================
           CAST & CHARACTERS DOSSIER DATA & INTERACTION
        ===================================================================== */
        const CHARACTER_DOSSIER = [
            {
                id: 'roy',
                code: 'FILE // PS-001',
                monogram: 'RY',
                faction: 'inner-circle',
                factionLabel: 'INNER CIRCLE',
                archetype: 'THE RELUCTANT SOLDIER',
                name: 'Roy ("Rory")',
                actor: 'CAST CREDIT • FOKUSED ENSEMBLE',
                status: 'STATUS: ACTIVE • S01E01–E02',
                statusTone: 'emerald',
                quote: '"Is it possible for someone to be born in a family without love?"',
                bio: 'Raised in a fractured home where he often went to school on an empty stomach, Roy was taken under the wing of ruthless crime patriarch B ("Ball and B")—who taught him how to handle a firearm at age six and turned him into a trusted street distributor. Five years into secret therapy sessions, Roy stands caught between loyalty to his best friend Hayden\'s music dream, his bond with Claire, and a criminal empire that offers no clean exit.',
                motivation: 'Breaking generational trauma while keeping his inner circle alive.',
                ties: 'Hayden (Best Friend), Claire, The Therapist, B (Handler).',
                visualCue: 'Dashboard two-shots, side-mirror reflections, guarded stillness.'
            },
            {
                id: 'hayden',
                code: 'FILE // PS-002',
                monogram: 'HD',
                faction: 'inner-circle',
                factionLabel: 'INNER CIRCLE',
                archetype: 'THE VIRAL PRODIGY',
                name: 'Hayden',
                actor: 'CAST CREDIT • FOKUSED ENSEMBLE',
                status: 'STATUS: RISING • 300K+ VIEWS',
                statusTone: 'amber',
                quote: '"I\'ve always dreamed in myself—that\'s why I named it Top."',
                bio: 'Roy\'s fiercely loyal best friend whose bedroom track "Top" detonates overnight, crossing 300,000 views in 30 minutes. While Hayden wants clean success on his own terms, a mysterious executive presents an "easier" contract that tests how much of his soul—and his friends—he is willing to trade for wealth.',
                motivation: 'Making it out of the hood through music without losing his integrity.',
                ties: 'Roy (Best Friend), Studio Circle, Mystery Label Recruiter.',
                visualCue: '24mm handheld movement, neon monitor glow, phone-screen reflections.'
            },
            {
                id: 'ball-and-b',
                code: 'FILE // PS-003',
                monogram: 'BB',
                faction: 'syndicate',
                factionLabel: 'SYNDICATE & STREETS',
                archetype: 'THE UNFORGIVING KINGPIN',
                name: 'B ("Ball and B")',
                actor: 'CAST CREDIT • FOKUSED ENSEMBLE',
                status: 'STATUS: HIGH THREAT • SYNDICATE',
                statusTone: 'red',
                quote: '"Remember the rules I make—I follow them. Make sure there\'s no fuck-ups."',
                bio: 'Heir to a three-generation syndicate passed from grandfather to father to him, B raised Roy when Roy\'s own parents failed him—and trained him to use a gun at age six. Merciless toward anyone who double-crosses his network, B oversees cross-border drug runs toward Mozambique and enforces strict weekly quotas.',
                motivation: 'Absolute control over Johannesburg street distribution and border routes.',
                ties: 'Roy (Distributor), Street Enforcers, Border Transporters.',
                visualCue: 'Low-angle framing, hard chiaroscuro shadows, cold vocal authority.'
            },
            {
                id: 'therapist',
                code: 'FILE // PS-004',
                monogram: 'TH',
                faction: 'inner-circle',
                factionLabel: 'INNER CIRCLE',
                archetype: 'THE CONFESSOR BEHIND THE WHEEL',
                name: 'The Therapist',
                actor: 'CAST CREDIT • FOKUSED ENSEMBLE',
                status: 'STATUS: ACTIVE • 5 YEARS',
                statusTone: 'cyan',
                quote: '"I\'ve been Roy\'s therapist for five years—and the stories he tells are stories you wouldn\'t imagine."',
                bio: 'When the clinic office is locked, he conducts Roy\'s session straight from the front seat of his sedan. Acting as both Roy\'s psychological lifeline and the audience\'s window into the crew\'s hidden history, he holds five years of dangerous confessions that could shatter everyone involved.',
                motivation: 'Helping Roy confront his past before street violence consumes him.',
                ties: 'Roy (Patient), Observer of Hayden, Claire & Kayla.',
                visualCue: 'Calm profile framing, patient pauses, natural daylight through glass.'
            },
            {
                id: 'claire',
                code: 'FILE // PS-005',
                monogram: 'CL',
                faction: 'inner-circle',
                factionLabel: 'INNER CIRCLE',
                archetype: 'THE QUIET ANCHOR',
                name: 'Claire',
                actor: 'CAST CREDIT • FOKUSED ENSEMBLE',
                status: 'STATUS: ACTIVE • S01E01–E02',
                statusTone: 'emerald',
                quote: '"There\'s nothing else I can do, I swear—so why don\'t you come here with me?"',
                bio: 'Grounded, perceptive, and emotionally intertwined with Roy, Claire navigates the widening fault lines between everyday student life and the hidden dangers shadowing the boys she cares about.',
                motivation: 'Protecting her connection with Roy while finding freedom on her own terms.',
                ties: 'Roy (Romantic Tension), Kayla (Close Friend).',
                visualCue: 'Warm natural skin tones, soft shallow depth of field, intimate eye-lines.'
            },
            {
                id: 'kayla',
                code: 'FILE // PS-006',
                monogram: 'KY',
                faction: 'inner-circle',
                factionLabel: 'INNER CIRCLE',
                archetype: 'THE REBEL HEIRESS',
                name: 'Kayla',
                actor: 'CAST CREDIT • FOKUSED ENSEMBLE',
                status: 'STATUS: ACTIVE • S01E01–E02',
                statusTone: 'amber',
                quote: '"I\'m growing—I\'m not locked out of my own life anymore."',
                bio: 'Born into an affluent household whose parents disapprove of her hanging out with kids from the block, Kayla gravitates toward the raw authenticity of Roy, Claire, and Hayden—unaware how quickly their world can turn lethal.',
                motivation: 'Escaping sheltered expectations for real loyalty and belonging.',
                ties: 'Claire, Roy, Hayden, Affluent Family.',
                visualCue: 'Crisp wardrobe contrast against raw Johannesburg street textures.'
            },
            {
                id: 'aya-bandile',
                code: 'FILE // PS-007',
                monogram: 'AB',
                faction: 'spotlight',
                factionLabel: 'SPOTLIGHT & MISSING',
                archetype: 'THE VANISHED CREATORS',
                name: 'Aya Williams & Bandile',
                actor: 'CAST CREDIT • FOKUSED ENSEMBLE',
                status: 'ALERT: MISSING / ABDUCTED',
                statusTone: 'red',
                quote: '"Last seen in the streets shooting what seemed to be a content video for socials..."',
                bio: 'Instagram influencer Aya (Aliya) Williams and rising content creator Bandile vanish mid-shoot in Johannesburg. Their sudden abduction—linked to a ruthless cross-border smuggling operation bound for Mozambique—sends shockwaves through both social media and B\'s underworld.',
                motivation: 'Survival after their street content shoot crosses paths with syndicate traffickers.',
                ties: 'Johannesburg Creator Scene, B\'s Transport Network.',
                visualCue: 'Found-footage social clips cut harshly into nocturnal kidnapping tension.'
            },
            {
                id: 'aisha-isa',
                code: 'FILE // PS-008',
                monogram: 'AI',
                faction: 'spotlight',
                factionLabel: 'SPOTLIGHT & MISSING',
                archetype: 'THE VOICE OF THE CITY',
                name: 'Aisha Isa (News Anchor)',
                actor: 'CAST CREDIT • FOKUSED ENSEMBLE',
                status: 'STATUS: ON AIR • BULLETIN',
                statusTone: 'cyan',
                quote: '"Friends and relatives plead with anyone who has seen them to contact the nearest police station."',
                bio: 'Evening radio and broadcast journalist whose urgent bulletin bridges the private underworld of PARADIGM SHIFT with public panic across Johannesburg—turning a quiet street disappearance into a city-wide flashpoint.',
                motivation: 'Delivering verified public alerts as the missing-creators story breaks.',
                ties: 'Johannesburg Broadcast Desk, Public Hotline.',
                visualCue: 'Audio pre-laps over car radios and empty night pavements.'
            }
        ];

        const STORAGE_KEY_CAST = 'fokused_studios_cast_v1';
        let activeDossierFaction = 'all';
        let selectedCharacterId = 'roy';

        function loadSavedCastOverrides() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY_CAST);
                if (!raw) return;
                const overrides = JSON.parse(raw);
                CHARACTER_DOSSIER.forEach(char => {
                    if (overrides[char.id]) {
                        if (overrides[char.id].actor) char.actor = overrides[char.id].actor;
                        if (overrides[char.id].status) char.status = overrides[char.id].status;
                    }
                });
            } catch (e) {}
        }

        function getStatusBadgeClasses(tone) {
            if (tone === 'red') {
                return 'px-3 py-1 rounded-full bg-red-500/15 border border-red-400/40 font-mono text-[10px] uppercase tracking-widest text-red-300';
            }
            if (tone === 'amber') {
                return 'px-3 py-1 rounded-full bg-amberview-400/15 border border-amberview-400/40 font-mono text-[10px] uppercase tracking-widest text-amberview-400';
            }
            if (tone === 'cyan') {
                return 'px-3 py-1 rounded-full bg-cyanview-400/15 border border-cyanview-400/40 font-mono text-[10px] uppercase tracking-widest text-cyanview-400';
            }
            return 'px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-400/30 font-mono text-[10px] uppercase tracking-widest text-emerald-300';
        }

        function selectCharacter(charId) {
            selectedCharacterId = charId;
            const char = CHARACTER_DOSSIER.find(c => c.id === charId) || CHARACTER_DOSSIER[0];

            document.getElementById('dossier-code').textContent = char.code;
            document.getElementById('dossier-faction-badge').textContent = char.factionLabel;
            const statusPill = document.getElementById('dossier-status-pill');
            statusPill.textContent = char.status;
            statusPill.className = getStatusBadgeClasses(char.statusTone);

            document.getElementById('dossier-monogram').textContent = char.monogram;
            document.getElementById('dossier-archetype').textContent = char.archetype;
            document.getElementById('dossier-char-name').textContent = char.name;
            document.getElementById('dossier-actor-name').textContent = char.actor;
            document.getElementById('dossier-quote').textContent = char.quote;
            document.getElementById('dossier-bio').textContent = char.bio;
            document.getElementById('dossier-motivation').textContent = char.motivation;
            document.getElementById('dossier-ties').textContent = char.ties;
            document.getElementById('dossier-visual-cue').textContent = char.visualCue;

            renderCharacterRoster();
        }

        function filterDossier(faction) {
            activeDossierFaction = faction;
            document.querySelectorAll('.dossier-filter-btn').forEach(btn => {
                const isSelected = btn.getAttribute('data-faction') === faction;
                btn.className = isSelected
                    ? 'dossier-filter-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-amberview-400 text-noir-950 font-bold transition'
                    : 'dossier-filter-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-white/[0.06] text-silver-300 hover:text-white border border-white/10 transition';
            });

            const visible = faction === 'all'
                ? CHARACTER_DOSSIER
                : CHARACTER_DOSSIER.filter(c => c.faction === faction);

            if (visible.length && !visible.some(c => c.id === selectedCharacterId)) {
                selectCharacter(visible[0].id);
            } else {
                renderCharacterRoster();
            }
        }

        function renderCharacterRoster() {
            const roster = document.getElementById('character-roster');
            const visible = activeDossierFaction === 'all'
                ? CHARACTER_DOSSIER
                : CHARACTER_DOSSIER.filter(c => c.faction === activeDossierFaction);

            roster.innerHTML = visible.map(char => {
                const isSelected = char.id === selectedCharacterId;
                return `
                    <button onclick="selectCharacter('${char.id}')" class="w-full text-left p-4 rounded-2xl border transition flex items-center gap-3.5 ${
                        isSelected
                            ? 'bg-white/[0.1] border-amberview-400 shadow-lg'
                            : 'glass-panel border-white/10 hover:border-white/25'
                    }">
                        <div class="w-12 h-12 rounded-xl flex items-center justify-center font-mono text-sm font-extrabold shrink-0 border ${
                            isSelected
                                ? 'bg-amberview-400 text-noir-950 border-amberview-400'
                                : 'bg-noir-950 text-amberview-400 border-white/15'
                        }">
                            ${char.monogram}
                        </div>
                        <div class="min-w-0 flex-1">
                            <div class="flex items-center justify-between gap-2">
                                <span class="font-mono text-[10px] uppercase tracking-widest ${isSelected ? 'text-amberview-400 font-bold' : 'text-silver-400'}">
                                    ${char.archetype}
                                </span>
                                <span class="font-mono text-[9px] text-silver-400 shrink-0">${char.code.replace('FILE // ', '')}</span>
                            </div>
                            <div class="text-base font-bold text-white truncate mt-0.5">${char.name}</div>
                            <div class="font-mono text-[10px] text-silver-400 truncate mt-0.5">${char.actor}</div>
                        </div>
                    </button>
                `;
            }).join('');
        }

        function openEditCastModal() {
            const char = CHARACTER_DOSSIER.find(c => c.id === selectedCharacterId) || CHARACTER_DOSSIER[0];
            document.getElementById('cast-modal-code').textContent = char.code;
            document.getElementById('cast-modal-heading').textContent = `Cast Credit: ${char.name}`;
            document.getElementById('input-cast-actor').value = char.actor;
            document.getElementById('input-cast-status').value = char.status;

            const modal = document.getElementById('cast-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeEditCastModal() {
            const modal = document.getElementById('cast-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        document.getElementById('cast-credit-form').addEventListener('submit', (e) => {
            e.preventDefault();
            const char = CHARACTER_DOSSIER.find(c => c.id === selectedCharacterId);
            if (!char) return;

            const newActor = document.getElementById('input-cast-actor').value.trim();
            const newStatus = document.getElementById('input-cast-status').value.trim();

            if (newActor) char.actor = newActor;
            if (newStatus) char.status = newStatus;

            try {
                const raw = localStorage.getItem(STORAGE_KEY_CAST);
                const overrides = raw ? JSON.parse(raw) : {};
                overrides[char.id] = { actor: char.actor, status: char.status };
                localStorage.setItem(STORAGE_KEY_CAST, JSON.stringify(overrides));
            } catch (err) {}

            selectCharacter(char.id);
            closeEditCastModal();
        });

        /* =====================================================================
           STUDIO CATALOGUE ARCHIVE
        ===================================================================== */
        const ARCHIVE_ITEMS = [
            {
                id: 'oSmxEr7W6QU',
                category: 'series',
                label: 'SERIES • S01E01',
                duration: '20:01',
                title: 'PARADIGM SHIFT [SEASON ONE, EPISODE ONE]',
                meta: 'July 6, 2026 • Dir. RATIF ALI',
                url: 'https://www.youtube.com/watch?v=oSmxEr7W6QU'
            },
            {
                id: 'PHu-Y2lnCHM',
                category: 'series',
                label: 'SERIES • S01E02',
                duration: '24:46',
                title: 'PARADIGM SHIFT [ SEASON ONE / EPISODE 2 ]',
                meta: 'July 15, 2026 • Dir. RATIF ALI',
                url: 'https://www.youtube.com/watch?v=PHu-Y2lnCHM'
            },
            {
                id: 'o9LvdZrXVic',
                category: 'music',
                label: 'MUSIC VIDEO',
                duration: '02:07',
                title: 'yng tif - crazy 4 u - (official video) shot by baby goon',
                meta: 'July 1, 2023 • Official Music Visual',
                url: 'https://www.youtube.com/watch?v=o9LvdZrXVic'
            },
            {
                id: 'VQ9pQTSiLEE',
                category: 'music',
                label: 'SOUNDTRACK VISUAL',
                duration: '02:22',
                title: 'Tiff2fokused ,iamHenoc - nice day - (FROM THE PARADIGM SHIFT SHOW)',
                meta: 'March 24, 2024 • Series Soundtrack',
                url: 'https://www.youtube.com/watch?v=VQ9pQTSiLEE'
            },
            {
                id: 'nKAaOZNXQDM',
                category: 'music',
                label: 'SOUNDTRACK VISUAL',
                duration: '03:20',
                title: 'Tiff2fokused - all 4 luv - ft. lil croak (FROM THE PARADIGM SHIFT SHOW)',
                meta: 'March 24, 2024 • Series Soundtrack',
                url: 'https://www.youtube.com/watch?v=nKAaOZNXQDM'
            },
            {
                id: 'fAB4NKxOVqY',
                category: 'shorts',
                label: 'YOUTUBE SHORT',
                duration: '00:35',
                title: 'Tanzania was a hit man 🔥🔥😭',
                meta: 'March 18, 2026 • Viral Short Cut',
                url: 'https://www.youtube.com/watch?v=fAB4NKxOVqY'
            }
        ];

        function renderArchive(filter) {
            document.querySelectorAll('.archive-filter-btn').forEach(btn => {
                const isSelected = btn.getAttribute('data-filter') === filter;
                btn.className = isSelected
                    ? 'archive-filter-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-amberview-400 text-noir-950 font-bold transition'
                    : 'archive-filter-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-white/[0.06] text-silver-300 hover:text-white border border-white/10 transition';
            });

            const filtered = filter === 'all'
                ? ARCHIVE_ITEMS
                : ARCHIVE_ITEMS.filter(item => item.category === filter);

            const grid = document.getElementById('archive-grid');
            grid.innerHTML = filtered.map(item => `
                <a href="${item.url}" target="_blank" rel="noopener noreferrer" class="group glass-panel rounded-2xl overflow-hidden border border-white/10 hover:border-amberview-400/50 transition flex flex-col">
                    <div class="relative aspect-video bg-noir-950 overflow-hidden">
                        <img src="https://i.ytimg.com/vi/${item.id}/hqdefault.jpg" alt="${item.title}" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" onerror="this.src='https://placehold.co/640x360/111116/fbbf24?text=FOKUSED+STUDIOS'">
                        <div class="absolute inset-0 bg-gradient-to-t from-noir-950/90 via-transparent to-transparent"></div>
                        <span class="absolute top-3 left-3 px-2.5 py-1 rounded-md bg-noir-950/85 border border-white/15 font-mono text-[10px] uppercase tracking-wider text-amberview-400">
                            ${item.label}
                        </span>
                        <span class="absolute bottom-3 right-3 px-2 py-0.5 rounded bg-black/85 font-mono text-[11px] text-white">
                            ${item.duration}
                        </span>
                    </div>
                    <div class="p-5 flex-1 flex flex-col justify-between">
                        <div>
                            <h3 class="text-base font-bold text-white group-hover:text-amberview-400 transition leading-snug">
                                ${item.title}
                            </h3>
                            <p class="font-mono text-[11px] text-silver-400 mt-2">${item.meta}</p>
                        </div>
                        <div class="mt-4 pt-3 border-t border-white/10 flex items-center justify-between font-mono text-[11px] text-silver-300">
                            <span>@fokusedstudios</span>
                            <span class="text-amberview-400 group-hover:translate-x-0.5 transition">Watch ↗</span>
                        </div>
                    </div>
                </a>
            `).join('');
        }

        const SCRIPT_SCENES = [
            {
                slug: "INT. THERAPIST'S SEDAN — DAY",
                lens: '35MM // NATURAL DAYLIGHT',
                blockingTitle: 'Intimate Two-Shot & Windshield Reflections',
                blockingNotes: [
                    'Camera mounted low on dashboard looking back across front seats—trapping Roy and his therapist inside the cabin frame.',
                    'Natural Johannesburg daylight cuts across Roy\'s face, emphasizing subtle shifts when B ("Ball and B") is mentioned.',
                    'Minimal camera movement during the confession beat; let ambient street hum carry the pause before the flashback cut.'
                ],
                lines: [
                    { type: 'action', text: 'A parked sedan outside a locked office block. The engine ticks softly. THERAPIST (30s) adjusts a notepad on the passenger seat beside ROY (19), whose eyes stay fixed on the side mirror.' },
                    { type: 'char', text: 'THERAPIST' },
                    { type: 'dial', text: 'I\'m sorry today\'s session has to be in the car—the office was locked. How are you doing today, Roy?' },
                    { type: 'char', text: 'ROY' },
                    { type: 'dial', text: 'Surviving, I guess... Is it possible for someone to be born in a family without love?' },
                    { type: 'action', text: 'Silence hangs inside the glass. Outside, Johannesburg traffic blurs past—a world moving without them.' }
                ]
            },
            {
                slug: 'INT. MAKESHIFT HOME STUDIO — NIGHT',
                lens: '24MM HANDHELD // PRACTICAL NEON',
                blockingTitle: 'Kinetic Handheld & Phone-Screen Glow',
                blockingNotes: [
                    'Whip-pan between the studio monitor waveform and the smartphone screen ticking past 300K views in 30 minutes.',
                    'Warm tungsten practicals contrast against cool phone-screen blue light on Hayden\'s face.',
                    'Fast rhythmic jump-cuts synced to the 808 drop of "Top" to mirror overnight viral momentum.'
                ],
                lines: [
                    { type: 'action', text: 'Bass rattles the windowpane. HAYDEN leans over the desk as notifications flood his phone screen.' },
                    { type: 'char', text: 'HAYDEN' },
                    { type: 'dial', text: '300K in thirty minutes! Look at the comments—this song from yesterday and the views are hitting like this!' },
                    { type: 'char', text: 'ROY' },
                    { type: 'dial', text: 'Go take your shot, bro. I trust you—you can pull this off.' }
                ]
            },
            {
                slug: 'EXT. JOHANNESBURG STREET / RADIO BROADCAST — NIGHT',
                lens: '50MM ANAMORPHIC // SODIUM VAPOR',
                blockingTitle: 'Cross-Cut Broadcast & Street Disappearance',
                blockingNotes: [
                    'Audio pre-lap of Aisha Isa\'s evening news bulletin enters two seconds before the cut from B\'s cold phone call.',
                    'Slow dolly push-in on empty street pavement where Aya Williams and Bandile were last seen filming.',
                    'Hard cut to black on the final border warning to punctuate the episode cliffhanger.'
                ],
                lines: [
                    { type: 'action', text: 'Static crackles over a car radio. AISHA ISA\'s calm, urgent voice cuts through the night air.' },
                    { type: 'char', text: 'AISHA ISA (V.O.)' },
                    { type: 'dial', text: 'On today\'s headlines, we have two missing teenagers—Aya Williams, an Instagram influencer, and Bandile, an up-and-coming content creator, last seen filming content in the streets...' },
                    { type: 'action', text: 'CUT TO BLACK.' }
                ]
            }
        ];

        function renderScene(index) {
            document.querySelectorAll('.scene-tab-btn').forEach((btn, idx) => {
                btn.className = idx === index
                    ? 'scene-tab-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-cyanview-400 text-noir-950 font-bold transition'
                    : 'scene-tab-btn px-4 py-2 rounded-full font-mono text-xs uppercase tracking-wider bg-white/[0.06] text-silver-300 hover:text-white border border-white/10 transition';
            });

            const scene = SCRIPT_SCENES[index];
            document.getElementById('script-slug').textContent = scene.slug;
            document.getElementById('blocking-title').textContent = scene.blockingTitle;
            document.getElementById('blocking-lens').textContent = scene.lens;

            document.getElementById('script-body').innerHTML = scene.lines.map(line => {
                if (line.type === 'action') {
                    return `<p class="text-silver-300">${line.text}</p>`;
                }
                if (line.type === 'char') {
                    return `<div class="text-center font-bold tracking-widest text-amberview-400 pt-2">${line.text}</div>`;
                }
                return `<p class="max-w-md mx-auto text-white">${line.text}</p>`;
            }).join('');

            document.getElementById('blocking-list').innerHTML = scene.blockingNotes.map((note, i) => `
                <li class="flex items-start gap-3">
                    <span class="font-mono text-xs text-amberview-400 font-bold mt-0.5">0${i + 1}</span>
                    <span>${note}</span>
                </li>
            `).join('');
        }

        function copyStudioEmail() {
            const email = document.getElementById('studio-email-text').textContent.trim();
            const temp = document.createElement('textarea');
            temp.value = email;
            document.body.appendChild(temp);
            temp.select();
            document.execCommand('copy');
            document.body.removeChild(temp);

            const feedback = document.getElementById('inquiry-feedback');
            feedback.textContent = `✓ Copied ${email} to clipboard.`;
            feedback.classList.remove('hidden');
        }

        document.getElementById('inquiry-form').addEventListener('submit', (e) => {
            e.preventDefault();
            const feedback = document.getElementById('inquiry-feedback');
            feedback.textContent = '✓ Production brief logged for RATIF ALI & FOKUSED STUDIOS (@fokusedstudios).';
            feedback.classList.remove('hidden');
            e.target.reset();
        });

        const DEFAULT_YT_AVATAR = 'https://unavatar.io/youtube/fokusedstudios';
        const STORAGE_KEY_CREDITS = 'fokused_studios_credits_v2';

        function handleAvatarError(imgEl) {
            imgEl.classList.add('hidden');
            const fallback = imgEl.parentElement ? imgEl.parentElement.querySelector('.yt-avatar-fallback') : null;
            if (fallback) {
                fallback.classList.remove('hidden');
            }
        }

        function handleStudioCardError(imgEl) {
            imgEl.classList.add('hidden');
            const fallback = imgEl.parentElement ? imgEl.parentElement.querySelector('.yt-studio-card-fallback') : null;
            if (fallback) {
                fallback.classList.remove('hidden');
                fallback.classList.add('flex');
            }
        }

        function applyAvatarSrc(src) {
            const targetSrc = src || DEFAULT_YT_AVATAR;
            document.querySelectorAll('.yt-avatar-img').forEach(img => {
                img.classList.remove('hidden');
                img.src = targetSrc;
            });
            document.querySelectorAll('.yt-avatar-fallback').forEach(svg => {
                svg.classList.add('hidden');
            });
            document.querySelectorAll('.yt-studio-card-fallback').forEach(div => {
                div.classList.add('hidden');
                div.classList.remove('flex');
            });
        }

        function resetYouTubeAvatar() {
            document.getElementById('input-avatar-url').value = DEFAULT_YT_AVATAR;
            applyAvatarSrc(DEFAULT_YT_AVATAR);
        }

        function loadSavedCredits() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY_CREDITS);
                if (!raw) {
                    document.getElementById('input-avatar-url').value = DEFAULT_YT_AVATAR;
                    return;
                }
                const saved = JSON.parse(raw);
                if (saved.directorName) {
                    document.querySelectorAll('.director-name-display').forEach(el => el.textContent = saved.directorName);
                    document.getElementById('input-director-name').value = saved.directorName;
                }
                if (saved.directorRole) {
                    document.getElementById('director-role-display').textContent = saved.directorRole;
                    document.getElementById('input-director-role').value = saved.directorRole;
                }
                if (saved.studioName) {
                    document.querySelectorAll('.studio-name-display').forEach(el => el.textContent = saved.studioName);
                    document.getElementById('input-studio-name').value = saved.studioName;
                }
                const avatarSrc = saved.avatarUrl || DEFAULT_YT_AVATAR;
                document.getElementById('input-avatar-url').value = avatarSrc;
                applyAvatarSrc(avatarSrc);
            } catch (err) {
                applyAvatarSrc(DEFAULT_YT_AVATAR);
            }
        }

        function openEditProfileModal() {
            const m = document.getElementById('profile-modal');
            m.classList.remove('hidden');
            m.classList.add('flex');
        }
        function closeEditProfileModal() {
            const m = document.getElementById('profile-modal');
            m.classList.add('hidden');
            m.classList.remove('flex');
        }

        document.getElementById('input-avatar-file').addEventListener('change', (e) => {
            const file = e.target.files && e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (ev) => {
                const dataUrl = ev.target.result;
                document.getElementById('input-avatar-url').value = dataUrl;
                applyAvatarSrc(dataUrl);
            };
            reader.readAsDataURL(file);
        });

        document.getElementById('input-avatar-url').addEventListener('input', (e) => {
            const val = e.target.value.trim();
            if (val) {
                applyAvatarSrc(val);
            }
        });

        document.getElementById('profile-form').addEventListener('submit', (e) => {
            e.preventDefault();
            const newName = document.getElementById('input-director-name').value.trim();
            const newRole = document.getElementById('input-director-role').value.trim();
            const newStudio = document.getElementById('input-studio-name').value.trim();
            const newAvatar = document.getElementById('input-avatar-url').value.trim() || DEFAULT_YT_AVATAR;

            if (newName) {
                document.querySelectorAll('.director-name-display').forEach(el => el.textContent = newName);
            }
            if (newRole) {
                document.getElementById('director-role-display').textContent = newRole;
            }
            if (newStudio) {
                document.querySelectorAll('.studio-name-display').forEach(el => el.textContent = newStudio);
            }
            applyAvatarSrc(newAvatar);

            try {
                localStorage.setItem(STORAGE_KEY_CREDITS, JSON.stringify({
                    directorName: newName,
                    directorRole: newRole,
                    studioName: newStudio,
                    avatarUrl: newAvatar
                }));
            } catch (err) {}
            closeEditProfileModal();
        });

        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                closeEditProfileModal();
                closeEditCastModal();
            }
        });

        window.addEventListener('DOMContentLoaded', () => {
            loadSavedCredits();
            loadSavedCastOverrides();
            renderScreeningDeck();
            renderEpisodes();
            selectCharacter('roy');
            renderArchive('all');
            renderScene(0);
        });
    </script>
</body>
</html>