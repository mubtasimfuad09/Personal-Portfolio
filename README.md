# Personal-Portfolio
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mubtasim Fuad | Student Leader, Founder & Visionary</title>
    
    <!-- Google Fonts: Space Grotesk (Display) & Plus Jakarta Sans (Body) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Font Awesome for crisp icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Custom Tailwind Configuration & Palette -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'dark-violet': '#0D061A',
                        'violet-surface': '#160B2B',
                        'violet-elevated': '#1F103D',
                        'electric-purple': '#8A2BE2',
                        'electric-bright': '#9D4EDD',
                        'lavender': '#C77DFF',
                        'lavender-soft': '#E0AAFF',
                        'off-white': '#F8F7FA',
                        'muted-lavender': '#B8A9C9'
                    },
                    fontFamily: {
                        display: ['"Space Grotesk"', 'sans-serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    },
                    animation: {
                        'float': 'float 6s ease-in-out infinite',
                        'pulse-slow': 'pulse 8s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                        'spin-slow': 'spin 18s linear infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0px)' },
                            '50%': { transform: 'translateY(-14px)' },
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Core Aesthetics & Custom Styles */
        :root {
            --bg-dark: #0D061A;
            --surface: #160B2B;
            --electric: #8A2BE2;
            --lavender: #C77DFF;
            --off-white: #F8F7FA;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--off-white);
            font-family: 'Plus Jakarta Sans', sans-serif;
            overflow-x: hidden;
        }

        h1, h2, h3, h4, .font-display {
            font-family: 'Space Grotesk', sans-serif;
        }

        /* Subtle Ambient Background Grid */
        .bg-grid-pattern {
            background-size: 48px 48px;
            background-image: 
                linear-gradient(to right, rgba(199, 125, 255, 0.04) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(199, 125, 255, 0.04) 1px, transparent 1px);
        }

        /* Interactive Spotlight Glass Card */
        .spotlight-card {
            position: relative;
            background: rgba(22, 11, 43, 0.72);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(199, 125, 255, 0.14);
            transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.35s ease, box-shadow 0.35s ease;
            overflow: hidden;
        }

        .spotlight-card::before {
            content: "";
            position: absolute;
            inset: 0;
            background: radial-gradient(
                600px circle at var(--mouse-x, 50%) var(--mouse-y, 50%),
                rgba(157, 78, 221, 0.16),
                transparent 40%
            );
            opacity: 0;
            transition: opacity 0.35s ease;
            pointer-events: none;
            z-index: 0;
        }

        .spotlight-card:hover::before {
            opacity: 1;
        }

        .spotlight-card:hover {
            border-color: rgba(199, 125, 255, 0.45);
            box-shadow: 0 20px 40px -15px rgba(138, 43, 226, 0.25);
            transform: translateY(-4px);
        }

        .spotlight-card > * {
            position: relative;
            z-index: 1;
        }

        /* Gradient Text */
        .text-gradient-lavender {
            background: linear-gradient(135deg, #F8F7FA 15%, #E0AAFF 55%, #9D4EDD 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* Glowing Button */
        .btn-electric {
            background: linear-gradient(135deg, #8A2BE2 0%, #9D4EDD 100%);
            box-shadow: 0 8px 25px -6px rgba(138, 43, 226, 0.6);
            transition: all 0.3s ease;
        }

        .btn-electric:hover {
            box-shadow: 0 12px 32px -4px rgba(157, 78, 221, 0.85);
            transform: translateY(-2px);
        }

        /* Scroll Reveal Animation */
        .reveal {
            opacity: 0;
            transform: translateY(28px);
            transition: opacity 0.75s cubic-bezier(0.22, 1, 0.36, 1), transform 0.75s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0D061A;
        }
        ::-webkit-scrollbar-thumb {
            background: #2C1654;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #8A2BE2;
        }
    </style>
</head>
<body class="bg-grid-pattern antialiased selection:bg-electric-purple selection:text-off-white">

    <!-- Ambient Radial Glow Orbs -->
    <div class="fixed inset-0 pointer-events-none overflow-hidden z-0">
        <div class="absolute -top-40 -left-40 w-[520px] h-[520px] rounded-full bg-electric-purple/20 blur-[130px] animate-pulse-slow"></div>
        <div class="absolute top-1/3 -right-48 w-[480px] h-[480px] rounded-full bg-lavender/15 blur-[140px]"></div>
        <div class="absolute -bottom-40 left-1/3 w-[550px] h-[550px] rounded-full bg-electric-bright/15 blur-[150px]"></div>
    </div>

    <!-- Navigation Bar -->
    <header id="navbar" class="fixed top-0 inset-x-0 z-50 transition-all duration-300 border-b border-transparent">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <!-- Brand Logo -->
                <a href="#home" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-electric-purple to-lavender flex items-center justify-center text-off-white font-display font-bold text-lg shadow-lg shadow-electric-purple/30 group-hover:scale-105 transition-transform">
                        MF
                    </div>
                    <span class="font-display font-bold text-xl tracking-tight text-off-white">
                        Mubtasim<span class="text-lavender">.</span>
                    </span>
                </a>

                <!-- Desktop Links -->
                <nav class="hidden md:flex items-center gap-8">
                    <a href="#home" class="nav-link text-sm font-medium text-muted-lavender hover:text-off-white transition-colors">Home</a>
                    <a href="#education" class="nav-link text-sm font-medium text-muted-lavender hover:text-off-white transition-colors">Education & Profile</a>
                    <a href="#leadership" class="nav-link text-sm font-medium text-muted-lavender hover:text-off-white transition-colors">Leadership</a>
                    <a href="#contact" class="px-5 py-2.5 rounded-full text-sm font-semibold bg-violet-surface border border-lavender/30 text-off-white hover:border-lavender hover:bg-electric-purple/20 transition-all">
                        Contact Me
                    </a>
                </nav>

                <!-- Mobile Menu Button -->
                <button id="mobile-menu-btn" aria-label="Toggle Menu" class="md:hidden p-2.5 rounded-xl bg-violet-surface border border-lavender/20 text-off-white hover:border-lavender/50 transition-colors">
                    <i class="fa-solid fa-bars text-lg" id="menu-icon"></i>
                </button>
            </div>
        </div>

        <!-- Mobile Dropdown Drawer -->
        <div id="mobile-menu" class="hidden md:hidden bg-violet-surface/95 backdrop-blur-xl border-b border-lavender/15 px-6 py-6 space-y-4">
            <a href="#home" class="mobile-nav-link block py-2 text-base font-medium text-off-white hover:text-lavender">Home</a>
            <a href="#education" class="mobile-nav-link block py-2 text-base font-medium text-off-white hover:text-lavender">Education & Profile</a>
            <a href="#leadership" class="mobile-nav-link block py-2 text-base font-medium text-off-white hover:text-lavender">Leadership & Organizations</a>
            <a href="#contact" class="mobile-nav-link block w-full text-center py-3 rounded-xl btn-electric text-off-white font-semibold mt-2">
                Contact Me
            </a>
        </div>
    </header>

    <!-- Main Content -->
    <main class="relative z-10">

        <!-- =========================================================
             1. HERO / HOME SECTION
        ========================================================== -->
        <section id="home" class="min-h-screen flex items-center pt-28 pb-16 sm:pt-32 sm:pb-24 px-4 sm:px-6 lg:px-8">
            <div class="max-w-6xl mx-auto w-full">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                    
                    <!-- Hero Text Column -->
                    <div class="lg:col-span-7 space-y-7">
                        <!-- Status Pill -->
                        <div class="inline-flex items-center gap-2.5 px-4 py-2 rounded-full bg-violet-surface/90 border border-lavender/25 shadow-inner">
                            <span class="relative flex h-2.5 w-2.5">
                                <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-lavender opacity-75"></span>
                                <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-electric-bright"></span>
                            </span>
                            <span class="text-xs sm:text-sm font-medium text-lavender-soft tracking-wide">
                                Student Leader • Founder • Visionary
                            </span>
                        </div>

                        <!-- Main Name Heading -->
                        <h1 class="text-4xl sm:text-6xl lg:text-7xl font-bold tracking-tight leading-[1.08]">
                            Hi, I’m <br class="hidden sm:block">
                            <span class="text-gradient-lavender">Mubtasim Fuad</span>
                        </h1>

                        <!-- Exact Short Introduction -->
                        <p class="text-base sm:text-lg text-muted-lavender leading-relaxed max-w-2xl font-normal">
                            I’m Mubtasim Fuad, a Class XI Business Studies student at Rajshahi Cantonment Public School and College. I’m passionate about leadership, learning, creativity, and social development. I’m the Founder of LSO, RCPLC and Aperture Alliance, driven by a vision to learn, lead, and make a difference.
                        </p>

                        <!-- Call to Action Buttons -->
                        <div class="flex flex-wrap items-center gap-4 pt-2">
                            <a href="#leadership" class="btn-electric px-7 py-3.5 rounded-xl font-semibold text-off-white inline-flex items-center gap-2.5">
                                <span>View Leadership</span>
                                <i class="fa-solid fa-arrow-right text-sm"></i>
                            </a>
                            <a href="#contact" class="px-7 py-3.5 rounded-xl font-semibold text-off-white bg-violet-surface border border-lavender/30 hover:border-lavender hover:bg-violet-elevated transition-all inline-flex items-center gap-2.5">
                                <i class="fa-regular fa-paper-plane text-lavender"></i>
                                <span>Contact Me</span>
                            </a>
                        </div>

                        <!-- Quick Highlights Strip -->
                        <div class="pt-6 border-t border-lavender/15 grid grid-cols-3 gap-4 max-w-lg">
                            <div>
                                <p class="font-display text-2xl sm:text-3xl font-bold text-off-white">3+</p>
                                <p class="text-xs sm:text-sm text-muted-lavender mt-0.5">Organizations Founded</p>
                            </div>
                            <div>
                                <p class="font-display text-2xl sm:text-3xl font-bold text-lavender">5.00</p>
                                <p class="text-xs sm:text-sm text-muted-lavender mt-0.5">SSC GPA Achievement</p>
                            </div>
                            <div>
                                <p class="font-display text-2xl sm:text-3xl font-bold text-off-white">BNCC</p>
                                <p class="text-xs sm:text-sm text-muted-lavender mt-0.5">Disciplined Cadet</p>
                            </div>
                        </div>
                    </div>

                    <!-- Hero Visual / Geometric Identity Card -->
                    <div class="lg:col-span-5 flex justify-center">
                        <div class="relative w-full max-w-md">
                            <!-- Decorative Spinning Halo -->
                            <div class="absolute -inset-4 rounded-3xl bg-gradient-to-tr from-electric-purple/30 via-lavender/20 to-transparent blur-2xl"></div>
                            
                            <div class="spotlight-card rounded-3xl p-7 sm:p-8 border border-lavender/25 relative animate-float">
                                <!-- Top Geometric Accent Header -->
                                <div class="flex items-center justify-between mb-6">
                                    <div class="flex items-center gap-2">
                                        <span class="w-3 h-3 rounded-full bg-electric-bright"></span>
                                        <span class="w-3 h-3 rounded-full bg-lavender"></span>
                                        <span class="w-3 h-3 rounded-full bg-off-white/40"></span>
                                    </div>
                                    <span class="text-xs font-mono uppercase tracking-widest text-lavender-soft bg-electric-purple/20 px-3 py-1 rounded-full border border-lavender/20">
                                        RCPSC • XI
                                    </span>
                                </div>

                                <!-- Stylized Monogram Crest -->
                                <div class="relative mx-auto w-36 h-36 sm:w-44 sm:h-44 rounded-2xl bg-gradient-to-br from-violet-elevated to-dark-violet border border-lavender/30 flex items-center justify-center mb-6 shadow-2xl">
                                    <div class="absolute inset-2 rounded-xl border border-dashed border-lavender/30 animate-spin-slow"></div>
                                    <div class="text-center">
                                        <span class="font-display text-4xl sm:text-5xl font-bold text-gradient-lavender tracking-wider">MF</span>
                                        <p class="text-[10px] uppercase tracking-[0.25em] text-muted-lavender mt-1">Learn • Lead</p>
                                    </div>
                                </div>

                                <!-- Core Vision Quote -->
                                <div class="text-center space-y-2 mb-6">
                                    <h2 class="font-display text-xl font-bold text-off-white">Mubtasim Fuad</h2>
                                    <p class="text-sm text-lavender-soft">Founder • Director General & CEO at LSO</p>
                                    <p class="text-xs text-muted-lavender">Rajshahi Cantonment Public School & College</p>
                                </div>

                                <!-- Mini Pill Tags -->
                                <div class="flex flex-wrap justify-center gap-2">
                                    <span class="px-3 py-1 rounded-lg bg-dark-violet/80 border border-lavender/20 text-xs text-off-white">Leadership</span>
                                    <span class="px-3 py-1 rounded-lg bg-dark-violet/80 border border-lavender/20 text-xs text-off-white">Business Studies</span>
                                    <span class="px-3 py-1 rounded-lg bg-dark-violet/80 border border-lavender/20 text-xs text-off-white">Social Impact</span>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- =========================================================
             2. EDUCATION & STUDENT PROFILE SECTION
        ========================================================== -->
        <section id="education" class="py-20 sm:py-28 px-4 sm:px-6 lg:px-8 relative">
            <div class="max-w-6xl mx-auto">
                <!-- Section Header -->
                <div class="max-w-2xl mb-14 reveal">
                    <span class="text-xs font-mono uppercase tracking-[0.2em] text-lavender block mb-2">Academic Foundation</span>
                    <h2 class="text-3xl sm:text-4xl lg:text-5xl font-bold text-off-white">
                        Education & <span class="text-gradient-lavender">Student Profile</span>
                    </h2>
                    <p class="text-muted-lavender mt-3 text-base">
                        Academic milestones, campus identity, and personal passions shaping my journey.
                    </p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
                    
                    <!-- Left Column: Institution & Academic Timeline (7 cols) -->
                    <div class="lg:col-span-7 space-y-6 reveal">
                        <div class="spotlight-card rounded-3xl p-7 sm:p-9">
                            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-6 border-b border-lavender/15">
                                <div class="flex items-start gap-4">
                                    <div class="w-12 h-12 rounded-2xl bg-electric-purple/25 border border-lavender/30 flex items-center justify-center shrink-0 text-lavender text-xl">
                                        <i class="fa-solid fa-building-columns"></i>
                                    </div>
                                    <div>
                                        <span class="text-xs font-semibold uppercase tracking-wider text-lavender">Institution</span>
                                        <h3 class="text-xl sm:text-2xl font-bold text-off-white mt-0.5">
                                            Rajshahi Cantonment Public School & College
                                        </h3>
                                    </div>
                                </div>
                            </div>

                            <!-- Academic Milestones -->
                            <div class="mt-7 space-y-6">
                                <!-- Higher Secondary -->
                                <div class="relative pl-7 border-l-2 border-electric-bright">
                                    <span class="absolute -left-[9px] top-1 w-4 h-4 rounded-full bg-electric-bright ring-4 ring-dark-violet"></span>
                                    <div class="flex flex-wrap items-center justify-between gap-2">
                                        <h4 class="text-lg font-bold text-off-white">Higher Secondary Certificate (HSC)</h4>
                                        <span class="px-3 py-1 rounded-full text-xs font-semibold bg-electric-purple/25 text-lavender-soft border border-lavender/30">
                                            Currently Studying
                                        </span>
                                    </div>
                                    <p class="text-muted-lavender text-sm mt-1.5">
                                        Currently studying in <span class="text-off-white font-medium">Class XI, Business Studies</span> — building strong foundations in management, finance, entrepreneurship, and organizational leadership.
                                    </p>
                                </div>

                                <!-- Secondary School Certificate -->
                                <div class="relative pl-7 border-l-2 border-lavender/40">
                                    <span class="absolute -left-[9px] top-1 w-4 h-4 rounded-full bg-lavender ring-4 ring-dark-violet"></span>
                                    <div class="flex flex-wrap items-center justify-between gap-2">
                                        <h4 class="text-lg font-bold text-off-white">Secondary School Certificate (SSC)</h4>
                                        <span class="px-3 py-1 rounded-full text-xs font-bold bg-lavender/20 text-off-white border border-lavender/40">
                                            GPA 5.00
                                        </span>
                                    </div>
                                    <p class="text-muted-lavender text-sm mt-1.5">
                                        Completed Secondary School Certificate with distinction, achieving a perfect <span class="text-lavender-soft font-semibold">GPA 5.00</span>.
                                    </p>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Right Column: Student Metadata Grid & Personal Interests (5 cols) -->
                    <div class="lg:col-span-5 space-y-6 reveal">
                        
                        <!-- Student Metadata Badges Card -->
                        <div class="spotlight-card rounded-3xl p-7">
                            <div class="flex items-center gap-3 mb-5">
                                <i class="fa-solid fa-id-card-clip text-lavender text-lg"></i>
                                <h3 class="text-lg font-bold text-off-white">Student Identity Matrix</h3>
                            </div>

                            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-2 gap-3.5">
                                <!-- Class -->
                                <div class="p-3.5 rounded-2xl bg-dark-violet/75 border border-lavender/15 hover:border-lavender/40 transition-colors">
                                    <span class="text-[11px] uppercase tracking-wider text-muted-lavender block">Class</span>
                                    <span class="font-display text-lg font-bold text-off-white mt-0.5 block">XI</span>
                                </div>

                                <!-- Group -->
                                <div class="p-3.5 rounded-2xl bg-dark-violet/75 border border-lavender/15 hover:border-lavender/40 transition-colors">
                                    <span class="text-[11px] uppercase tracking-wider text-muted-lavender block">Group</span>
                                    <span class="font-display text-base font-bold text-lavender-soft mt-0.5 block">Business Studies</span>
                                </div>

                                <!-- Form -->
                                <div class="p-3.5 rounded-2xl bg-dark-violet/75 border border-lavender/15 hover:border-lavender/40 transition-colors">
                                    <span class="text-[11px] uppercase tracking-wider text-muted-lavender block">Form</span>
                                    <span class="font-display text-lg font-bold text-off-white mt-0.5 block">Shimul</span>
                                </div>

                                <!-- Roll -->
                                <div class="p-3.5 rounded-2xl bg-dark-violet/75 border border-lavender/15 hover:border-lavender/40 transition-colors">
                                    <span class="text-[11px] uppercase tracking-wider text-muted-lavender block">Roll</span>
                                    <span class="font-display text-lg font-bold text-lavender mt-0.5 block">404</span>
                                </div>

                                <!-- House (Full width on 2-col grid) -->
                                <div class="col-span-2 sm:col-span-1 lg:col-span-2 p-3.5 rounded-2xl bg-gradient-to-r from-electric-purple/20 to-dark-violet/80 border border-lavender/25 flex items-center justify-between">
                                    <div>
                                        <span class="text-[11px] uppercase tracking-wider text-lavender-soft block">House</span>
                                        <span class="font-display text-lg font-bold text-off-white mt-0.5 block">Padma</span>
                                    </div>
                                    <div class="w-9 h-9 rounded-xl bg-lavender/15 flex items-center justify-center text-lavender">
                                        <i class="fa-solid fa-shield-halved"></i>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Personal Interests Card -->
                        <div class="spotlight-card rounded-3xl p-7">
                            <div class="flex items-center gap-3 mb-4">
                                <i class="fa-solid fa-sparkles text-lavender text-lg"></i>
                                <h3 class="text-lg font-bold text-off-white">Personal Interests</h3>
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <!-- Social Impact -->
                                <div class="flex items-center gap-3.5 p-4 rounded-2xl bg-dark-violet/75 border border-lavender/20 hover:border-electric-bright transition-all group">
                                    <div class="w-10 h-10 rounded-xl bg-electric-purple/25 text-lavender flex items-center justify-center group-hover:scale-110 transition-transform">
                                        <i class="fa-solid fa-hand-holding-heart"></i>
                                    </div>
                                    <div>
                                        <p class="font-bold text-off-white text-sm">Social Impact</p>
                                        <p class="text-xs text-muted-lavender">Community & Youth</p>
                                    </div>
                                </div>

                                <!-- Gaming / Game -->
                                <div class="flex items-center gap-3.5 p-4 rounded-2xl bg-dark-violet/75 border border-lavender/20 hover:border-electric-bright transition-all group">
                                    <div class="w-10 h-10 rounded-xl bg-lavender/20 text-lavender-soft flex items-center justify-center group-hover:scale-110 transition-transform">
                                        <i class="fa-solid fa-gamepad"></i>
                                    </div>
                                    <div>
                                        <p class="font-bold text-off-white text-sm">Game</p>
                                        <p class="text-xs text-muted-lavender">Strategy & Esports</p>
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================
             3. LEADERSHIP & ORGANIZATIONS SECTION
        ========================================================== -->
        <section id="leadership" class="py-20 sm:py-28 px-4 sm:px-6 lg:px-8 relative">
            <div class="max-w-6xl mx-auto">
                <!-- Section Header -->
                <div class="flex flex-col md:flex-row md:items-end justify-between mb-14 gap-4 reveal">
                    <div>
                        <span class="text-xs font-mono uppercase tracking-[0.2em] text-lavender block mb-2">Ventures & Service</span>
                        <h2 class="text-3xl sm:text-4xl lg:text-5xl font-bold text-off-white">
                            Leadership & <span class="text-gradient-lavender">Organizations</span>
                        </h2>
                    </div>
                    <p class="text-muted-lavender max-w-md text-sm sm:text-base">
                        Building student-driven platforms, fostering creative alliances, and upholding discipline through service.
                    </p>
                </div>

                <!-- Bento Grid for Leadership Roles -->
                <div class="grid grid-cols-1 md:grid-cols-12 gap-6">
                    
                    <!-- Card 1: LSO (Featured Large Card - 7 cols) -->
                    <div class="md:col-span-7 spotlight-card rounded-3xl p-7 sm:p-9 flex flex-col justify-between reveal border-lavender/30">
                        <div>
                            <div class="flex items-start justify-between gap-4 mb-6">
                                <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-electric-purple to-electric-bright flex items-center justify-center text-off-white text-2xl shadow-lg shadow-electric-purple/30">
                                    <i class="fa-solid fa-graduation-cap"></i>
                                </div>
                                <span class="px-3.5 py-1.5 rounded-full text-xs font-bold bg-electric-purple/30 text-lavender-soft border border-lavender/30">
                                    Executive Leadership
                                </span>
                            </div>
                            <h3 class="text-2xl sm:text-3xl font-bold text-off-white mb-2">
                                Learning and Study Organization (LSO)
                            </h3>
                            <p class="text-lavender font-semibold text-base mb-4">
                                Founder, Director General & CEO
                            </p>
                            <p class="text-muted-lavender text-sm sm:text-base leading-relaxed">
                                Spearheading organizational strategy, educational initiatives, and youth empowerment programs aimed at making collaborative learning accessible and impactful for students.
                            </p>
                        </div>
                        <div class="mt-8 pt-5 border-t border-lavender/15 flex items-center justify-between text-xs text-lavender-soft">
                            <span><i class="fa-solid fa-compass mr-1.5"></i> Vision & Strategy</span>
                            <span class="font-mono">LSO • HQ</span>
                        </div>
                    </div>

                    <!-- Card 2: Aperture Alliance (5 cols) -->
                    <div class="md:col-span-5 spotlight-card rounded-3xl p-7 sm:p-9 flex flex-col justify-between reveal">
                        <div>
                            <div class="flex items-start justify-between gap-4 mb-6">
                                <div class="w-14 h-14 rounded-2xl bg-violet-elevated border border-lavender/30 flex items-center justify-center text-lavender text-2xl">
                                    <i class="fa-solid fa-aperture fa-camera-retro"></i>
                                </div>
                                <span class="px-3.5 py-1.5 rounded-full text-xs font-bold bg-lavender/15 text-lavender-soft border border-lavender/25">
                                    Creative Venture
                                </span>
                            </div>
                            <h3 class="text-2xl font-bold text-off-white mb-2">
                                Aperture Alliance
                            </h3>
                            <p class="text-lavender font-semibold text-base mb-4">
                                Founder
                            </p>
                            <p class="text-muted-lavender text-sm leading-relaxed">
                                Founded a creative collective bringing together visual storytellers, innovators, and young creators to collaborate on impactful media and community projects.
                            </p>
                        </div>
                        <div class="mt-8 pt-5 border-t border-lavender/15 flex items-center justify-between text-xs text-lavender-soft">
                            <span><i class="fa-solid fa-wand-magic-sparkles mr-1.5"></i> Creativity & Media</span>
                            <span class="font-mono">FOUNDER</span>
                        </div>
                    </div>

                    <!-- Card 3: RCPLC (7 cols) -->
                    <div class="md:col-span-7 spotlight-card rounded-3xl p-7 sm:p-9 flex flex-col justify-between reveal">
                        <div>
                            <div class="flex items-start justify-between gap-4 mb-6">
                                <div class="w-14 h-14 rounded-2xl bg-violet-elevated border border-lavender/30 flex items-center justify-center text-lavender-soft text-2xl">
                                    <i class="fa-solid fa-users-rays"></i>
                                </div>
                                <span class="px-3.5 py-1.5 rounded-full text-xs font-bold bg-electric-purple/20 text-lavender-soft border border-lavender/25">
                                    Campus Leadership
                                </span>
                            </div>
                            <h3 class="text-2xl font-bold text-off-white mb-2">
                                Rajshahi Cantonment Public Learners' Club (RCPLC)
                            </h3>
                            <p class="text-lavender font-semibold text-base mb-4">
                                Founding President
                            </p>
                            <p class="text-muted-lavender text-sm sm:text-base leading-relaxed">
                                Established RCPLC as Founding President to cultivate a vibrant culture of peer mentorship, academic excellence, public speaking, and co-curricular leadership on campus.
                            </p>
                        </div>
                        <div class="mt-8 pt-5 border-t border-lavender/15 flex items-center justify-between text-xs text-lavender-soft">
                            <span><i class="fa-solid fa-award mr-1.5"></i> Peer Mentorship & Growth</span>
                            <span class="font-mono">RCPLC</span>
                        </div>
                    </div>

                    <!-- Card 4: BNCC (5 cols) -->
                    <div class="md:col-span-5 spotlight-card rounded-3xl p-7 sm:p-9 flex flex-col justify-between reveal">
                        <div>
                            <div class="flex items-start justify-between gap-4 mb-6">
                                <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-violet-elevated to-electric-purple/40 border border-lavender/30 flex items-center justify-center text-off-white text-2xl">
                                    <i class="fa-solid fa-medal"></i>
                                </div>
                                <span class="px-3.5 py-1.5 rounded-full text-xs font-bold bg-off-white/10 text-off-white border border-off-white/20">
                                    National Service
                                </span>
                            </div>
                            <h3 class="text-2xl font-bold text-off-white mb-2">
                                Bangladesh National Cadet Corps (BNCC)
                            </h3>
                            <p class="text-lavender font-semibold text-base mb-4">
                                Cadet
                            </p>
                            <p class="text-muted-lavender text-sm leading-relaxed">
                                Serving with integrity, discipline, and national spirit—developing resilience, teamwork, and civic responsibility through cadet training and community service.
                            </p>
                        </div>
                        <div class="mt-8 pt-5 border-t border-lavender/15 flex items-center justify-between text-xs text-lavender-soft">
                            <span><i class="fa-solid fa-shield mr-1.5"></i> Knowledge • Discipline • Unity</span>
                            <span class="font-mono">CADET</span>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- =========================================================
             4. CONTACT ME SECTION
        ========================================================== -->
        <section id="contact" class="py-20 sm:py-28 px-4 sm:px-6 lg:px-8 relative">
            <div class="max-w-6xl mx-auto">
                <!-- Section Header -->
                <div class="max-w-2xl mb-14 reveal">
                    <span class="text-xs font-mono uppercase tracking-[0.2em] text-lavender block mb-2">Get In Touch</span>
                    <h2 class="text-3xl sm:text-4xl lg:text-5xl font-bold text-off-white">
                        Let’s Connect & <span class="text-gradient-lavender">Collaborate</span>
                    </h2>
                    <p class="text-muted-lavender mt-3 text-base">
                        Have an idea, leadership initiative, or collaboration in mind? Reach out directly via WhatsApp, Email, or send a quick message below.
                    </p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
                    
                    <!-- Direct Contact Cards (5 cols) -->
                    <div class="lg:col-span-5 space-y-5 reveal">
                        
                        <!-- WhatsApp Card -->
                        <div class="spotlight-card rounded-3xl p-6 sm:p-7">
                            <div class="flex items-center justify-between mb-4">
                                <div class="flex items-center gap-3.5">
                                    <div class="w-12 h-12 rounded-2xl bg-electric-purple/25 border border-lavender/30 flex items-center justify-center text-lavender text-2xl">
                                        <i class="fa-brands fa-whatsapp"></i>
                                    </div>
                                    <div>
                                        <span class="text-xs uppercase tracking-wider text-muted-lavender block">WhatsApp</span>
                                        <p class="font-display text-lg font-bold text-off-white">01892383088</p>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="grid grid-cols-2 gap-3 pt-2">
                                <a href="https://wa.me/8801892383088" target="_blank" rel="noopener noreferrer" class="btn-electric py-2.5 px-4 rounded-xl text-xs sm:text-sm font-semibold text-off-white flex items-center justify-center gap-2">
                                    <i class="fa-brands fa-whatsapp"></i>
                                    <span>Chat Now</span>
                                </a>
                                <button type="button" onclick="copyToClipboard('01892383088', 'WhatsApp number')" class="py-2.5 px-4 rounded-xl text-xs sm:text-sm font-semibold bg-dark-violet/80 border border-lavender/25 text-off-white hover:border-lavender hover:bg-violet-elevated transition-all flex items-center justify-center gap-2">
                                    <i class="fa-regular fa-copy text-lavender"></i>
                                    <span>Copy Number</span>
                                </button>
                            </div>
                        </div>

                        <!-- Email Card -->
                        <div class="spotlight-card rounded-3xl p-6 sm:p-7">
                            <div class="flex items-center justify-between mb-4">
                                <div class="flex items-center gap-3.5 min-w-0">
                                    <div class="w-12 h-12 rounded-2xl bg-lavender/15 border border-lavender/30 flex items-center justify-center text-lavender-soft text-xl shrink-0">
                                        <i class="fa-regular fa-envelope"></i>
                                    </div>
                                    <div class="min-w-0">
                                        <span class="text-xs uppercase tracking-wider text-muted-lavender block">Email Address</span>
                                        <p class="font-display text-sm sm:text-base font-bold text-off-white truncate">mubtasimfuad09@gmail.com</p>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="grid grid-cols-2 gap-3 pt-2">
                                <a href="mailto:mubtasimfuad09@gmail.com" class="btn-electric py-2.5 px-4 rounded-xl text-xs sm:text-sm font-semibold text-off-white flex items-center justify-center gap-2">
                                    <i class="fa-solid fa-paper-plane"></i>
                                    <span>Send Email</span>
                                </a>
                                <button type="button" onclick="copyToClipboard('mubtasimfuad09@gmail.com', 'Email address')" class="py-2.5 px-4 rounded-xl text-xs sm:text-sm font-semibold bg-dark-violet/80 border border-lavender/25 text-off-white hover:border-lavender hover:bg-violet-elevated transition-all flex items-center justify-center gap-2">
                                    <i class="fa-regular fa-copy text-lavender"></i>
                                    <span>Copy Email</span>
                                </button>
                            </div>
                        </div>

                        <!-- Location Badge -->
                        <div class="p-5 rounded-2xl bg-violet-surface/60 border border-lavender/15 flex items-center gap-3.5">
                            <div class="w-10 h-10 rounded-xl bg-dark-violet flex items-center justify-center text-lavender shrink-0">
                                <i class="fa-solid fa-location-dot"></i>
                            </div>
                            <div>
                                <p class="text-sm font-semibold text-off-white">Rajshahi, Bangladesh</p>
                                <p class="text-xs text-muted-lavender">Rajshahi Cantonment Public School & College</p>
                            </div>
                        </div>

                    </div>

                    <!-- Sleek Pre-filled Message Composer Form (7 cols) -->
                    <div class="lg:col-span-7 spotlight-card rounded-3xl p-7 sm:p-9 reveal">
                        <h3 class="text-xl sm:text-2xl font-bold text-off-white mb-2">Send a Direct Message</h3>
                        <p class="text-sm text-muted-lavender mb-6">
                            Compose your message below and launch it directly into WhatsApp or your preferred Email client.
                        </p>

                        <form id="contact-form" class="space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="sender-name" class="block text-xs font-semibold uppercase tracking-wider text-lavender-soft mb-2">Your Name</label>
                                    <input type="text" id="sender-name" required placeholder="e.g., Tanvir Ahmed"
                                        class="w-full px-4 py-3 rounded-xl bg-dark-violet/90 border border-lavender/20 text-off-white placeholder-muted-lavender/50 focus:outline-none focus:border-electric-bright focus:ring-2 focus:ring-electric-purple/30 transition-all text-sm">
                                </div>
                                <div>
                                    <label for="sender-subject" class="block text-xs font-semibold uppercase tracking-wider text-lavender-soft mb-2">Topic / Organization</label>
                                    <input type="text" id="sender-subject" required placeholder="e.g., LSO Collaboration"
                                        class="w-full px-4 py-3 rounded-xl bg-dark-violet/90 border border-lavender/20 text-off-white placeholder-muted-lavender/50 focus:outline-none focus:border-electric-bright focus:ring-2 focus:ring-electric-purple/30 transition-all text-sm">
                                </div>
                            </div>

                            <div>
                                <label for="sender-message" class="block text-xs font-semibold uppercase tracking-wider text-lavender-soft mb-2">Message</label>
                                <textarea id="sender-message" rows="4" required placeholder="Hello Mubtasim, I would love to connect regarding..."
                                    class="w-full px-4 py-3 rounded-xl bg-dark-violet/90 border border-lavender/20 text-off-white placeholder-muted-lavender/50 focus:outline-none focus:border-electric-bright focus:ring-2 focus:ring-electric-purple/30 transition-all text-sm resize-none"></textarea>
                            </div>

                            <div class="pt-2 flex flex-col sm:flex-row gap-3.5">
                                <button type="button" onclick="sendViaWhatsApp()" class="flex-1 btn-electric py-3.5 px-6 rounded-xl font-semibold text-off-white text-sm flex items-center justify-center gap-2.5">
                                    <i class="fa-brands fa-whatsapp text-base"></i>
                                    <span>Send via WhatsApp</span>
                                </button>
                                <button type="button" onclick="sendViaEmail()" class="flex-1 py-3.5 px-6 rounded-xl font-semibold text-off-white bg-violet-elevated border border-lavender/35 hover:border-lavender hover:bg-electric-purple/25 transition-all text-sm flex items-center justify-center gap-2.5">
                                    <i class="fa-regular fa-envelope text-lavender"></i>
                                    <span>Send via Email</span>
                                </button>
                            </div>
                        </form>
                    </div>

                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="relative z-10 border-t border-lavender/15 bg-dark-violet/90 py-10 px-4 sm:px-6 lg:px-8">
        <div class="max-w-6xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-3">
                <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-electric-purple to-lavender flex items-center justify-center text-off-white font-display font-bold text-sm">
                    MF
                </div>
                <span class="font-display font-bold text-off-white">Mubtasim Fuad</span>
            </div>
            
            <p class="text-xs sm:text-sm text-muted-lavender text-center">
                Driven by a vision to <span class="text-lavender-soft font-medium">learn, lead, and make a difference</span>.
            </p>

            <div class="flex items-center gap-4 text-sm text-muted-lavender">
                <a href="#home" class="hover:text-lavender transition-colors">Top <i class="fa-solid fa-arrow-up ml-1 text-xs"></i></a>
            </div>
        </div>
    </footer>

    <!-- Custom Toast Notification Box (Replaces alert()) -->
    <div id="toast-notification" class="fixed bottom-6 right-6 z-50 transform translate-y-24 opacity-0 pointer-events-none transition-all duration-300">
        <div class="flex items-center gap-3 px-5 py-3.5 rounded-2xl bg-violet-elevated border border-lavender/40 shadow-2xl shadow-electric-purple/30 text-off-white">
            <div class="w-8 h-8 rounded-xl bg-electric-purple/30 flex items-center justify-center text-lavender">
                <i class="fa-solid fa-check" id="toast-icon"></i>
            </div>
            <div>
                <p id="toast-title" class="text-sm font-bold text-off-white">Copied!</p>
                <p id="toast-message" class="text-xs text-muted-lavender">Text copied to clipboard.</p>
            </div>
        </div>
    </div>

    <!-- Vanilla JavaScript for Interactivity -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // 1. Navbar Glass Blur on Scroll
            const navbar = document.getElementById('navbar');
            window.addEventListener('scroll', () => {
                if (window.scrollY > 24) {
                    navbar.classList.add('bg-dark-violet/85', 'backdrop-blur-xl', 'border-lavender/15', 'shadow-lg');
                    navbar.classList.remove('border-transparent');
                } else {
                    navbar.classList.remove('bg-dark-violet/85', 'backdrop-blur-xl', 'border-lavender/15', 'shadow-lg');
                    navbar.classList.add('border-transparent');
                }
            });

            // 2. Mobile Navigation Toggle
            const mobileMenuBtn = document.getElementById('mobile-menu-btn');
            const mobileMenu = document.getElementById('mobile-menu');
            const menuIcon = document.getElementById('menu-icon');
            const mobileLinks = document.querySelectorAll('.mobile-nav-link');

            mobileMenuBtn.addEventListener('click', () => {
                const isHidden = mobileMenu.classList.contains('hidden');
                if (isHidden) {
                    mobileMenu.classList.remove('hidden');
                    menuIcon.classList.remove('fa-bars');
                    menuIcon.classList.add('fa-xmark');
                } else {
                    mobileMenu.classList.add('hidden');
                    menuIcon.classList.remove('fa-xmark');
                    menuIcon.classList.add('fa-bars');
                }
            });

            mobileLinks.forEach(link => {
                link.addEventListener('click', () => {
                    mobileMenu.classList.add('hidden');
                    menuIcon.classList.remove('fa-xmark');
                    menuIcon.classList.add('fa-bars');
                });
            });

            // 3. Interactive Mouse Spotlight Effect on Glass Cards
            const cards = document.querySelectorAll('.spotlight-card');
            cards.forEach(card => {
                card.addEventListener('mousemove', (e) => {
                    const rect = card.getBoundingClientRect();
                    const x = e.clientX - rect.left;
                    const y = e.clientY - rect.top;
                    card.style.setProperty('--mouse-x', `${x}px`);
                    card.style.setProperty('--mouse-y', `${y}px`);
                });
            });

            // 4. Scroll Reveal Intersection Observer
            const revealElements = document.querySelectorAll('.reveal');
            const revealObserver = new IntersectionObserver((entries, observer) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('active');
                        observer.unobserve(entry.target);
                    }
                });
            }, {
                threshold: 0.12,
                rootMargin: '0px 0px -40px 0px'
            });

            revealElements.forEach(el => revealObserver.observe(el));
        });

        // 5. Toast Notification Helper
        let toastTimeout;
        function showToast(title, message, isWarning = false) {
            const toast = document.getElementById('toast-notification');
            const toastTitle = document.getElementById('toast-title');
            const toastMessage = document.getElementById('toast-message');
            const toastIcon = document.getElementById('toast-icon');

            toastTitle.textContent = title;
            toastMessage.textContent = message;
            
            if (isWarning) {
                toastIcon.className = 'fa-solid fa-circle-exclamation text-lavender-soft';
            } else {
                toastIcon.className = 'fa-solid fa-check text-lavender';
            }

            toast.classList.remove('translate-y-24', 'opacity-0', 'pointer-events-none');
            toast.classList.add('translate-y-0', 'opacity-100');

            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('translate-y-24', 'opacity-0', 'pointer-events-none');
                toast.classList.remove('translate-y-0', 'opacity-100');
            }, 3200);
        }

        // 6. Copy to Clipboard Function (iFrame-safe fallback with execCommand)
        function copyToClipboard(text, label) {
            const tempInput = document.createElement('textarea');
            tempInput.value = text;
            tempInput.style.position = 'fixed';
            tempInput.style.opacity = '0';
            document.body.appendChild(tempInput);
            tempInput.select();
            
            try {
                document.execCommand('copy');
                showToast(`${label} Copied!`, `${text} is ready to paste.`);
            } catch (err) {
                showToast('Copy Failed', 'Please select and copy manually.', true);
            } finally {
                document.body.removeChild(tempInput);
            }
        }

        // 7. Pre-filled Message Launchers (WhatsApp & Email)
        function getFormValues() {
            const name = document.getElementById('sender-name').value.trim();
            const subject = document.getElementById('sender-subject').value.trim();
            const message = document.getElementById('sender-message').value.trim();
            return { name, subject, message };
        }

        function sendViaWhatsApp() {
            const { name, subject, message } = getFormValues();
            if (!name || !message) {
                showToast('Missing Details', 'Please enter your name and message first.', true);
                return;
            }
            const formattedText = `Hello Mubtasim Fuad,%0A%0A*Name:* ${encodeURIComponent(name)}%0A*Topic:* ${encodeURIComponent(subject || 'General Inquiry')}%0A*Message:* ${encodeURIComponent(message)}`;
            window.open(`https://wa.me/8801892383088?text=${formattedText}`, '_blank', 'noopener,noreferrer');
            showToast('Opening WhatsApp', 'Redirecting with your pre-filled message...');
        }

        function sendViaEmail() {
            const { name, subject, message } = getFormValues();
            if (!name || !message) {
                showToast('Missing Details', 'Please enter your name and message first.', true);
                return;
            }
            const emailSubject = encodeURIComponent(`${subject || 'Portfolio Inquiry'} — from ${name}`);
            const emailBody = encodeURIComponent(`Hello Mubtasim Fuad,\n\n${message}\n\nBest regards,\n${name}`);
            window.location.href = `mailto:mubtasimfuad09@gmail.com?subject=${emailSubject}&body=${emailBody}`;
            showToast('Opening Email Client', 'Launching your default mail app...');
        }
    </script>
</body>
</html>
