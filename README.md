# Personal-Portfolio
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mubtasim Fuad | Executive Student Portfolio</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Playfair Display & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Font Awesome for Luxury Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        navy: {
                            950: '#040812',
                            900: '#060B19',
                            800: '#0B132B',
                            700: '#132043',
                        },
                        gold: {
                            100: '#FAF3D7',
                            200: '#F3E5AB',
                            300: '#E6C973',
                            400: '#D4AF37',
                            500: '#B59224',
                            600: '#8A6D14',
                        }
                    },
                    fontFamily: {
                        serif: ['"Playfair Display"', 'Georgia', 'serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    },
                    animation: {
                        'shimmer': 'shimmer 3s linear infinite',
                        'float': 'float 6s ease-in-out infinite',
                        'pulse-slow': 'pulse 5s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                    },
                    keyframes: {
                        shimmer: {
                            '0%': { backgroundPosition: '200% center' },
                            '100%': { backgroundPosition: '-200% center' },
                        },
                        float: {
                            '0%, 100%': { transform: 'translateY(0px)' },
                            '50%': { transform: 'translateY(-10px)' },
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom Luxury Styling & Scrollbars */
        body {
            background-color: #060B19;
            color: #F8FAFC;
            font-family: 'Plus Jakarta Sans', sans-serif;
            overflow-x: hidden;
        }

        /* Metallic Gold Text Gradient */
        .gold-gradient-text {
            background: linear-gradient(
                135deg,
                #F3E5AB 0%,
                #D4AF37 35%,
                #FFF6CC 50%,
                #D4AF37 65%,
                #AA8214 100%
            );
            background-size: 200% auto;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: shimmer 5s linear infinite;
        }

        /* Gold Leaf Border Effect */
        .gold-border-glow {
            border: 1px solid rgba(212, 175, 55, 0.25);
            box-shadow: 0 10px 40px -10px rgba(0, 0, 0, 0.7), inset 0 1px 0 0 rgba(243, 229, 171, 0.15);
            transition: all 0.4s cubic-bezier(0.23, 1, 0.32, 1);
        }

        .gold-border-glow:hover {
            border-color: rgba(212, 175, 55, 0.65);
            box-shadow: 0 20px 50px -12px rgba(212, 175, 55, 0.18), inset 0 1px 0 0 rgba(243, 229, 171, 0.35);
            transform: translateY(-4px);
        }

        /* Executive Glassmorphism */
        .luxury-glass {
            background: linear-gradient(145deg, rgba(19, 32, 67, 0.45) 0%, rgba(11, 19, 43, 0.75) 100%);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
        }

        /* Subtle Geometric Background Grid */
        .bg-royal-grid {
            background-image: 
                radial-gradient(circle at 15% 20%, rgba(212, 175, 55, 0.08) 0%, transparent 45%),
                radial-gradient(circle at 85% 75%, rgba(212, 175, 55, 0.06) 0%, transparent 45%),
                linear-gradient(to right, rgba(212, 175, 55, 0.03) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(212, 175, 55, 0.03) 1px, transparent 1px);
            background-size: 100% 100%, 100% 100%, 48px 48px, 48px 48px;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #040812;
        }
        ::-webkit-scrollbar-thumb {
            background: linear-gradient(180deg, #D4AF37, #8A6D14);
            border-radius: 999px;
        }

        /* Reveal Animation Classes */
        .reveal {
            opacity: 0;
            transform: translateY(24px);
            transition: all 0.8s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body class="bg-royal-grid antialiased selection:bg-gold-400 selection:text-navy-950">

    <!-- Toast Notification Container (Replaces alert()) -->
    <div id="toast-container" class="fixed bottom-6 right-6 z-50 flex flex-col gap-3 pointer-events-none"></div>

    <!-- Ambient Gold Glow Orbs -->
    <div class="fixed top-0 left-1/4 w-96 h-96 bg-gold-400/5 rounded-full blur-[120px] pointer-events-none -z-10"></div>
    <div class="fixed bottom-0 right-1/4 w-[30rem] h-[30rem] bg-gold-500/5 rounded-full blur-[140px] pointer-events-none -z-10"></div>

    <!-- Top Executive Navigation -->
    <header class="sticky top-0 z-40 border-b border-gold-400/15 bg-navy-950/80 backdrop-blur-xl">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
            <!-- Monogram & Brand -->
            <a href="#top" class="flex items-center gap-3.5 group">
                <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-gold-200 via-gold-400 to-gold-600 p-[1px] shadow-lg shadow-gold-400/20 group-hover:scale-105 transition-transform">
                    <div class="w-full h-full bg-navy-900 rounded-[11px] flex items-center justify-center">
                        <span class="font-serif font-bold text-lg gold-gradient-text tracking-wider">MF</span>
                    </div>
                </div>
                <div>
                    <span class="font-serif text-lg sm:text-xl font-semibold tracking-wide text-white block leading-none">Mubtasim Fuad</span>
                    <span class="text-[11px] uppercase tracking-[0.22em] text-gold-400/80 font-medium mt-1 block">Executive Dossier</span>
                </div>
            </a>

            <!-- Desktop Navigation Links -->
            <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-300">
                <a href="#academics" class="hover:text-gold-300 transition-colors py-2">Academic Profile</a>
                <a href="#family" class="hover:text-gold-300 transition-colors py-2">Heritage & Family</a>
                <a href="#passions" class="hover:text-gold-300 transition-colors py-2">Interests & Focus</a>
                <a href="#contact" class="hover:text-gold-300 transition-colors py-2">Direct Connect</a>
            </nav>

            <!-- WhatsApp Direct Action CTA -->
            <div class="flex items-center gap-3">
                <a href="https://wa.me/8801892383088?text=Assalamu%20Alaikum%20Mubtasim%20Fuad%2C%20I%20visited%20your%20personal%20portfolio." 
                   target="_blank" 
                   rel="noopener noreferrer"
                   class="inline-flex items-center gap-2.5 px-4 sm:px-5 py-2.5 rounded-full bg-gradient-to-r from-gold-300 via-gold-400 to-gold-500 text-navy-950 font-semibold text-xs sm:text-sm shadow-lg shadow-gold-400/20 hover:shadow-gold-400/40 hover:brightness-110 transition-all active:scale-95">
                    <i class="fa-brands fa-whatsapp text-base"></i>
                    <span>Connect</span>
                </a>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <main id="top" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-12 pb-20 lg:pt-20 lg:pb-28">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-10 items-center">
            
            <!-- Left Editorial Column (7 cols) -->
            <div class="lg:col-span-7 space-y-7 text-center lg:text-left reveal active">
                <!-- Prestige Badge -->
                <div class="inline-flex items-center gap-2.5 px-4 py-1.5 rounded-full luxury-glass border border-gold-400/30 text-xs font-medium tracking-[0.18em] uppercase text-gold-200">
                    <span class="w-2 h-2 rounded-full bg-gold-400 animate-ping"></span>
                    <span>Rajshahi Cantonment Public School & College</span>
                </div>

                <!-- Hero Heading -->
                <div class="space-y-3">
                    <p class="text-sm sm:text-base uppercase tracking-[0.28em] text-gold-400 font-semibold">
                        Class XI &bull; Business Studies &bull; Roll 404
                    </p>
                    <h1 class="font-serif text-4xl sm:text-6xl lg:text-7xl font-bold tracking-tight leading-[1.08] text-white">
                        Mubtasim <span class="gold-gradient-text italic font-semibold">Fuad</span>
                    </h1>
                </div>

                <!-- Executive Statement -->
                <p class="text-slate-300 text-base sm:text-lg leading-relaxed max-w-2xl mx-auto lg:mx-0 font-light">
                    An aspiring scholar of <span class="text-gold-200 font-medium">Business Studies</span> with a distinguished passion for <span class="text-gold-200 font-medium">Accounting</span>, community volunteering, and competitive cricket—representing <span class="text-white font-medium">Form Shimul</span> at Rajshahi Cantonment Public School and College.
                </p>

                <!-- Key Quick-Stats Strip -->
                <div class="grid grid-cols-3 gap-3 sm:gap-5 pt-2 max-w-xl mx-auto lg:mx-0">
                    <div class="luxury-glass gold-border-glow rounded-2xl p-3.5 sm:p-4 text-center lg:text-left">
                        <span class="text-[11px] uppercase tracking-widest text-gold-400/80 block">Academic Roll</span>
                        <span class="font-serif text-2xl sm:text-3xl font-bold text-white mt-0.5 block">404</span>
                    </div>
                    <div class="luxury-glass gold-border-glow rounded-2xl p-3.5 sm:p-4 text-center lg:text-left">
                        <span class="text-[11px] uppercase tracking-widest text-gold-400/80 block">House / Form</span>
                        <span class="font-serif text-2xl sm:text-3xl font-bold text-gold-200 mt-0.5 block">Shimul</span>
                    </div>
                    <div class="luxury-glass gold-border-glow rounded-2xl p-3.5 sm:p-4 text-center lg:text-left">
                        <span class="text-[11px] uppercase tracking-widest text-gold-400/80 block">Core Focus</span>
                        <span class="font-serif text-xl sm:text-2xl font-bold text-white mt-1 block">Accounting</span>
                    </div>
                </div>

                <!-- Primary Action Buttons -->
                <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                    <a href="https://wa.me/8801892383088?text=Hello%20Mubtasim%20Fuad!" 
                       target="_blank" 
                       rel="noopener noreferrer"
                       class="px-7 py-3.5 rounded-xl bg-gradient-to-r from-gold-300 via-gold-400 to-gold-500 text-navy-950 font-bold text-sm tracking-wide shadow-xl shadow-gold-400/20 hover:shadow-gold-400/40 hover:-translate-y-0.5 transition-all flex items-center gap-2.5">
                        <i class="fa-brands fa-whatsapp text-lg"></i>
                        <span>Message on WhatsApp</span>
                    </a>
                    <button onclick="copyToClipboard('01892383088', 'WhatsApp Number (01892383088)')"
                            class="px-6 py-3.5 rounded-xl luxury-glass border border-gold-400/35 text-gold-200 hover:text-white hover:border-gold-400 font-medium text-sm tracking-wide transition-all flex items-center gap-2.5 cursor-pointer">
                        <i class="fa-regular fa-copy text-gold-400"></i>
                        <span>01892383088</span>
                    </button>
                </div>
            </div>

            <!-- Right Luxury Portrait Frame (5 cols) -->
            <div class="lg:col-span-5 flex flex-col items-center reveal active">
                <div class="relative w-full max-w-[380px] animate-float">
                    <!-- Outer Decorative Gold Frame -->
                    <div class="absolute -inset-3 rounded-[2rem] bg-gradient-to-tr from-gold-600/40 via-gold-300/30 to-gold-500/40 blur-md opacity-75"></div>
                    <div class="absolute -inset-[1.5px] rounded-[1.85rem] bg-gradient-to-b from-gold-200 via-gold-400 to-gold-600"></div>

                    <!-- Portrait Card -->
                    <div class="relative bg-navy-900 rounded-[1.8rem] overflow-hidden p-3 shadow-2xl">
                        <div class="relative aspect-[4/5] w-full rounded-[1.35rem] overflow-hidden bg-navy-800 border border-gold-400/20 group">
                            
                            <!-- Primary Image pointing to user's specified local path -->
                            <img id="profile-image"
                                 src="file:///C:/Fuad's%20Files/Photos/Fuad.jpg"
                                 alt="Mubtasim Fuad"
                                 onerror="handleImageFallback()"
                                 class="w-full h-full object-cover object-center transition-transform duration-700 group-hover:scale-105">

                            <!-- Graceful Royal Monogram Fallback (Displayed automatically if browser blocks C:\ local path) -->
                            <div id="portrait-fallback" class="hidden absolute inset-0 flex flex-col items-center justify-center bg-gradient-to-b from-navy-800 via-navy-900 to-navy-950 p-6 text-center">
                                <!-- Bespoke Royal Crest SVG -->
                                <svg class="w-40 h-40 mb-4 drop-shadow-[0_10px_25px_rgba(212,175,55,0.25)]" viewBox="0 0 200 200" fill="none" xmlns="http://www.w3.org/2000/svg">
                                    <defs>
                                        <linearGradient id="goldCrest" x1="0%" y1="0%" x2="100%" y2="100%">
                                            <stop offset="0%" stop-color="#F3E5AB"/>
                                            <stop offset="50%" stop-color="#D4AF37"/>
                                            <stop offset="100%" stop-color="#8A6D14"/>
                                        </linearGradient>
                                    </defs>
                                    <circle cx="100" cy="100" r="88" stroke="url(#goldCrest)" stroke-width="2" stroke-dasharray="6 4"/>
                                    <circle cx="100" cy="100" r="78" stroke="url(#goldCrest)" stroke-width="1.5"/>
                                    <path d="M100 26L114 42H86L100 26Z" fill="url(#goldCrest)"/>
                                    <text x="100" y="114" text-anchor="middle" fill="url(#goldCrest)" font-family="Playfair Display, serif" font-size="52" font-weight="700" letter-spacing="4">MF</text>
                                    <text x="100" y="142" text-anchor="middle" fill="#F3E5AB" font-family="Plus Jakarta Sans, sans-serif" font-size="9" font-weight="600" letter-spacing="3">CLASS XI &bull; 404</text>
                                </svg>
                                <p class="font-serif text-lg text-gold-200 font-semibold">Mubtasim Fuad</p>
                                <p class="text-xs text-slate-400 mt-1 max-w-[230px] leading-relaxed">
                                    Local path linked: <span class="text-gold-400/90 font-mono text-[10px] break-all">C:\Fuad's Files\Photos\Fuad.jpg</span>
                                </p>
                            </div>

                            <!-- Subtle Bottom Vignette Overlay -->
                            <div class="absolute inset-x-0 bottom-0 h-28 bg-gradient-to-t from-navy-950 via-navy-950/70 to-transparent pointer-events-none"></div>
                            
                            <!-- Portrait Caption Overlay -->
                            <div class="absolute bottom-4 inset-x-4 flex items-end justify-between">
                                <div>
                                    <span class="text-[10px] uppercase tracking-[0.2em] text-gold-300 font-semibold block">Student Portrait</span>
                                    <span class="font-serif text-lg font-semibold text-white">Mubtasim Fuad</span>
                                </div>
                                <span class="px-2.5 py-1 rounded-lg bg-navy-950/80 border border-gold-400/30 text-gold-300 text-xs font-semibold">
                                    XI &bull; 404
                                </span>
                            </div>
                        </div>

                        <!-- Interactive Local Photo Loader Bar (Allows instant preview of Fuad.jpg in any browser) -->
                        <div class="mt-3 pt-2.5 px-2 flex items-center justify-between gap-2 border-t border-gold-400/15">
                            <span class="text-[11px] text-slate-400 truncate" title="C:\Fuad's Files\Photos\Fuad.jpg">
                                <i class="fa-regular fa-image text-gold-400 mr-1"></i> Fuad.jpg
                            </span>
                            <label for="local-photo-input" class="cursor-pointer inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-gold-400/10 hover:bg-gold-400/20 border border-gold-400/30 text-gold-200 text-xs font-medium transition-colors">
                                <i class="fa-solid fa-camera text-gold-400"></i>
                                <span>Load Photo</span>
                            </label>
                            <input type="file" id="local-photo-input" accept="image/*" class="hidden" onchange="previewLocalPhoto(event)">
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Ornamental Gold Divider -->
        <div class="my-16 sm:my-24 flex items-center justify-center gap-4">
            <div class="h-[1px] flex-1 bg-gradient-to-r from-transparent via-gold-400/40 to-gold-400/60"></div>
            <div class="w-3 h-3 rotate-45 border border-gold-400 bg-navy-900"></div>
            <div class="h-[1px] flex-1 bg-gradient-to-l from-transparent via-gold-400/40 to-gold-400/60"></div>
        </div>

        <!-- Section 1: Academic Credentials & Institutional Identity -->
        <section id="academics" class="space-y-10 reveal">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
                <div>
                    <span class="text-xs uppercase tracking-[0.25em] text-gold-400 font-semibold">Scholastic Dossier</span>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white mt-1">Academic Excellence</h2>
                </div>
                <p class="text-slate-400 text-sm max-w-md">
                    Pursuing Higher Secondary studies with analytical precision in commerce, finance, and structured accounting.
                </p>
            </div>

            <!-- Institution Banner Card -->
            <div class="luxury-glass gold-border-glow rounded-3xl p-6 sm:p-8 relative overflow-hidden">
                <div class="absolute top-0 right-0 w-64 h-64 bg-gold-400/5 rounded-full blur-3xl -mr-16 -mt-16 pointer-events-none"></div>
                <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6">
                    <div class="flex items-start sm:items-center gap-5">
                        <div class="w-14 h-14 sm:w-16 sm:h-16 rounded-2xl bg-gradient-to-br from-gold-300/20 to-gold-500/10 border border-gold-400/40 flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-building-columns text-2xl sm:text-3xl text-gold-300"></i>
                        </div>
                        <div>
                            <span class="text-xs uppercase tracking-[0.2em] text-gold-400 font-semibold">Institution</span>
                            <h3 class="font-serif text-xl sm:text-2xl lg:text-3xl font-bold text-white mt-0.5">
                                Rajshahi Cantonment Public School and College
                            </h3>
                            <p class="text-slate-300 text-sm mt-1">Higher Secondary Certificate (HSC) Candidate &bull; Rajshahi, Bangladesh</p>
                        </div>
                    </div>
                    <div class="flex items-center gap-3 self-start lg:self-center">
                        <span class="px-4 py-2 rounded-xl bg-navy-950/70 border border-gold-400/30 text-gold-200 text-xs font-semibold uppercase tracking-wider">
                            Active Scholar
                        </span>
                    </div>
                </div>

                <!-- 5-Grid Academic Details -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-4 mt-8 pt-8 border-t border-gold-400/15">
                    <!-- Class -->
                    <div class="bg-navy-950/50 rounded-2xl p-4 border border-gold-400/15 hover:border-gold-400/40 transition-colors">
                        <div class="flex items-center justify-between text-gold-400 mb-2">
                            <span class="text-xs uppercase tracking-wider font-semibold">Class</span>
                            <i class="fa-solid fa-graduation-cap"></i>
                        </div>
                        <p class="font-serif text-2xl font-bold text-white">XI</p>
                        <p class="text-xs text-slate-400 mt-1">First Year Higher Secondary</p>
                    </div>

                    <!-- Roll -->
                    <div class="bg-navy-950/50 rounded-2xl p-4 border border-gold-400/15 hover:border-gold-400/40 transition-colors">
                        <div class="flex items-center justify-between text-gold-400 mb-2">
                            <span class="text-xs uppercase tracking-wider font-semibold">Roll Number</span>
                            <i class="fa-solid fa-id-badge"></i>
                        </div>
                        <p class="font-serif text-2xl font-bold text-gold-200">404</p>
                        <p class="text-xs text-slate-400 mt-1">Official College Roll</p>
                    </div>

                    <!-- Form -->
                    <div class="bg-navy-950/50 rounded-2xl p-4 border border-gold-400/15 hover:border-gold-400/40 transition-colors">
                        <div class="flex items-center justify-between text-gold-400 mb-2">
                            <span class="text-xs uppercase tracking-wider font-semibold">Form</span>
                            <i class="fa-solid fa-shield-halved"></i>
                        </div>
                        <p class="font-serif text-2xl font-bold text-white">Shimul</p>
                        <p class="text-xs text-slate-400 mt-1">Designated Section</p>
                    </div>

                    <!-- Group -->
                    <div class="bg-navy-950/50 rounded-2xl p-4 border border-gold-400/15 hover:border-gold-400/40 transition-colors">
                        <div class="flex items-center justify-between text-gold-400 mb-2">
                            <span class="text-xs uppercase tracking-wider font-semibold">Group</span>
                            <i class="fa-solid fa-briefcase"></i>
                        </div>
                        <p class="font-serif text-xl font-bold text-white">Business Studies</p>
                        <p class="text-xs text-slate-400 mt-1">Commerce & Finance Track</p>
                    </div>

                    <!-- Favourite Subject -->
                    <div class="bg-gradient-to-br from-gold-400/15 to-navy-950/70 rounded-2xl p-4 border border-gold-400/40">
                        <div class="flex items-center justify-between text-gold-300 mb-2">
                            <span class="text-xs uppercase tracking-wider font-semibold">Favourite Subject</span>
                            <i class="fa-solid fa-calculator"></i>
                        </div>
                        <p class="font-serif text-2xl font-bold gold-gradient-text">Accounting</p>
                        <p class="text-xs text-gold-200/80 mt-1">Financial Ledger Mastery</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 2: Family & Heritage -->
        <section id="family" class="mt-20 sm:mt-28 space-y-10 reveal">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
                <div>
                    <span class="text-xs uppercase tracking-[0.25em] text-gold-400 font-semibold">Roots & Guidance</span>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white mt-1">Family Heritage</h2>
                </div>
                <p class="text-slate-400 text-sm max-w-md">
                    Grounded in strong family values, integrity, and unwavering parental encouragement.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- Father's Card -->
                <div class="luxury-glass gold-border-glow rounded-3xl p-7 flex items-center gap-5">
                    <div class="w-16 h-16 rounded-2xl bg-navy-950 border border-gold-400/35 flex items-center justify-center shrink-0 shadow-inner">
                        <i class="fa-solid fa-user-tie text-2xl text-gold-300"></i>
                    </div>
                    <div>
                        <span class="text-xs uppercase tracking-[0.2em] text-gold-400 font-semibold block">Father's Name</span>
                        <h3 class="font-serif text-2xl sm:text-3xl font-bold text-white mt-1">Md. Toriqul Islam</h3>
                        <p class="text-xs text-slate-400 mt-1.5">Mentor & Pillar of Inspiration</p>
                    </div>
                </div>

                <!-- Mother's Card -->
                <div class="luxury-glass gold-border-glow rounded-3xl p-7 flex items-center gap-5">
                    <div class="w-16 h-16 rounded-2xl bg-navy-950 border border-gold-400/35 flex items-center justify-center shrink-0 shadow-inner">
                        <i class="fa-solid fa-crown text-2xl text-gold-300"></i>
                    </div>
                    <div>
                        <span class="text-xs uppercase tracking-[0.2em] text-gold-400 font-semibold block">Mother's Name</span>
                        <h3 class="font-serif text-2xl sm:text-3xl font-bold text-white mt-1">Samsunnahar</h3>
                        <p class="text-xs text-slate-400 mt-1.5">Foundation of Values & Grace</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 3: Personal Passions & Hobbies -->
        <section id="passions" class="mt-20 sm:mt-28 space-y-10 reveal">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
                <div>
                    <span class="text-xs uppercase tracking-[0.25em] text-gold-400 font-semibold">Beyond The Classroom</span>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white mt-1">Passions & Pursuits</h2>
                </div>
                <p class="text-slate-400 text-sm max-w-md">
                    Balancing analytical business studies with civic service, strategic gaming, and sportsmanship on the pitch.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Hobby 1: Volunteer -->
                <div class="luxury-glass gold-border-glow rounded-3xl p-7 flex flex-col justify-between group">
                    <div>
                        <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-gold-300/20 to-gold-500/5 border border-gold-400/30 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                            <i class="fa-solid fa-hand-holding-heart text-2xl text-gold-300"></i>
                        </div>
                        <span class="text-[11px] uppercase tracking-[0.2em] text-gold-400 font-semibold">Social Impact</span>
                        <h3 class="font-serif text-2xl font-bold text-white mt-1">Volunteering</h3>
                        <p class="text-slate-300 text-sm leading-relaxed mt-3 font-light">
                            Dedicated to community service, campus initiatives, and lending leadership support wherever collective action makes a difference.
                        </p>
                    </div>
                    <div class="mt-6 pt-4 border-t border-gold-400/10 flex items-center justify-between text-xs text-gold-300 font-medium">
                        <span>Community & Leadership</span>
                        <i class="fa-solid fa-arrow-up-right-from-square opacity-60"></i>
                    </div>
                </div>

                <!-- Hobby 2: Games -->
                <div class="luxury-glass gold-border-glow rounded-3xl p-7 flex flex-col justify-between group">
                    <div>
                        <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-gold-300/20 to-gold-500/5 border border-gold-400/30 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                            <i class="fa-solid fa-gamepad text-2xl text-gold-300"></i>
                        </div>
                        <span class="text-[11px] uppercase tracking-[0.2em] text-gold-400 font-semibold">Strategy & Reflex</span>
                        <h3 class="font-serif text-2xl font-bold text-white mt-1">Games</h3>
                        <p class="text-slate-300 text-sm leading-relaxed mt-3 font-light">
                            Passionate about competitive and strategic games that sharpen tactical decision-making, focus, and rapid problem-solving.
                        </p>
                    </div>
                    <div class="mt-6 pt-4 border-t border-gold-400/10 flex items-center justify-between text-xs text-gold-300 font-medium">
                        <span>Tactical Thinking</span>
                        <i class="fa-solid fa-arrow-up-right-from-square opacity-60"></i>
                    </div>
                </div>

                <!-- Hobby 3: Cricket -->
                <div class="luxury-glass gold-border-glow rounded-3xl p-7 flex flex-col justify-between group">
                    <div>
                        <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-gold-300/20 to-gold-500/5 border border-gold-400/30 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                            <i class="fa-solid fa-baseball-bat-ball text-2xl text-gold-300"></i>
                        </div>
                        <span class="text-[11px] uppercase tracking-[0.2em] text-gold-400 font-semibold">Sportsmanship</span>
                        <h3 class="font-serif text-2xl font-bold text-white mt-1">Cricket</h3>
                        <p class="text-slate-300 text-sm leading-relaxed mt-3 font-light">
                            An enthusiastic cricketer embracing discipline, team synergy, and composure under pressure on the field.
                        </p>
                    </div>
                    <div class="mt-6 pt-4 border-t border-gold-400/10 flex items-center justify-between text-xs text-gold-300 font-medium">
                        <span>Teamwork & Discipline</span>
                        <i class="fa-solid fa-arrow-up-right-from-square opacity-60"></i>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 4: Direct Executive Contact -->
        <section id="contact" class="mt-20 sm:mt-28 reveal">
            <div class="relative rounded-[2rem] p-[1px] bg-gradient-to-r from-gold-500/40 via-gold-200/60 to-gold-500/40 shadow-2xl">
                <div class="bg-navy-900/95 backdrop-blur-xl rounded-[1.95rem] p-8 sm:p-12 lg:p-14 overflow-hidden relative">
                    <div class="absolute -right-20 -bottom-20 w-80 h-80 bg-gold-400/10 rounded-full blur-3xl pointer-events-none"></div>
                    
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                        <div class="lg:col-span-7 space-y-4">
                            <span class="text-xs uppercase tracking-[0.25em] text-gold-400 font-semibold">Direct Correspondence</span>
                            <h2 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-bold text-white">
                                Connect with <span class="gold-gradient-text">Mubtasim Fuad</span>
                            </h2>
                            <p class="text-slate-300 text-sm sm:text-base max-w-xl leading-relaxed font-light">
                                Whether for academic collaboration, volunteering opportunities, or a friendly match of cricket, reach out directly via WhatsApp.
                            </p>
                        </div>

                        <div class="lg:col-span-5 flex flex-col sm:flex-row lg:flex-col gap-4">
                            <!-- Direct WhatsApp Launch Button -->
                            <a href="https://wa.me/8801892383088?text=Assalamu%20Alaikum%20Mubtasim%20Fuad%2C%20connecting%20with%20you%20from%20your%20portfolio." 
                               target="_blank" 
                               rel="noopener noreferrer"
                               class="w-full py-4 px-6 rounded-2xl bg-gradient-to-r from-gold-300 via-gold-400 to-gold-500 text-navy-950 font-bold text-base shadow-xl shadow-gold-400/20 hover:shadow-gold-400/40 hover:brightness-105 transition-all flex items-center justify-center gap-3">
                                <i class="fa-brands fa-whatsapp text-2xl"></i>
                                <span>Chat on WhatsApp</span>
                            </a>

                            <!-- Copyable Number Card -->
                            <button onclick="copyToClipboard('01892383088', 'WhatsApp Number')"
                                    class="w-full py-4 px-6 rounded-2xl luxury-glass border border-gold-400/35 hover:border-gold-400 text-white transition-all flex items-center justify-between group cursor-pointer">
                                <div class="flex items-center gap-3">
                                    <i class="fa-solid fa-phone text-gold-400"></i>
                                    <span class="font-mono text-base sm:text-lg tracking-wider text-gold-100">01892383088</span>
                                </div>
                                <span class="text-xs uppercase tracking-wider text-gold-400 group-hover:text-gold-200 font-semibold flex items-center gap-1.5">
                                    <i class="fa-regular fa-copy"></i> Copy
                                </span>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Luxury Footer -->
    <footer class="border-t border-gold-400/15 bg-navy-950/90 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-center sm:text-left">
            <div class="flex items-center gap-3">
                <span class="font-serif font-bold text-lg gold-gradient-text">MF</span>
                <span class="text-slate-600">|</span>
                <p class="text-xs sm:text-sm text-slate-400">
                    &copy; <span id="year"></span> <span class="text-slate-200 font-medium">Mubtasim Fuad</span>. All Rights Reserved.
                </p>
            </div>
            <p class="text-xs text-slate-500">
                Rajshahi Cantonment Public School and College &bull; Class XI &bull; Roll 404
            </p>
        </div>
    </footer>

    <!-- Interactive Scripts -->
    <script>
        // Set Current Year
        document.getElementById('year').textContent = new Date().getFullYear();

        // Graceful Fallback when local C:\ file path is restricted by browser security
        function handleImageFallback() {
            const img = document.getElementById('profile-image');
            const fallback = document.getElementById('portrait-fallback');
            if (img && fallback) {
                img.classList.add('hidden');
                fallback.classList.remove('hidden');
            }
        }

        // Allow user to load Fuad.jpg directly from their computer for live preview
        function previewLocalPhoto(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                const img = document.getElementById('profile-image');
                const fallback = document.getElementById('portrait-fallback');
                img.src = e.target.result;
                img.classList.remove('hidden');
                fallback.classList.add('hidden');
                showToast('Portrait updated successfully!');
            };
            reader.readAsDataURL(file);
        }

        // Copy to Clipboard using execCommand (reliable across all environments)
        function copyToClipboard(text, label) {
            const tempInput = document.createElement('textarea');
            tempInput.value = text;
            tempInput.style.position = 'fixed';
            tempInput.style.opacity = '0';
            document.body.appendChild(tempInput);
            tempInput.select();
            
            try {
                document.execCommand('copy');
                showToast(`${label} copied to clipboard!`);
            } catch (err) {
                showToast('Unable to copy automatically.');
            }
            
            document.body.removeChild(tempInput);
        }

        // Custom Executive Toast Notification
        function showToast(message) {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            toast.className = 'pointer-events-auto flex items-center gap-3 px-5 py-3.5 rounded-2xl bg-navy-900 border border-gold-400/50 text-gold-100 text-sm font-medium shadow-2xl shadow-black/80 transform translate-y-4 opacity-0 transition-all duration-300';
            toast.innerHTML = `
                <span class="w-2 h-2 rounded-full bg-gold-400"></span>
                <span>${message}</span>
            `;
            container.appendChild(toast);

            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-4', 'opacity-0');
            });

            setTimeout(() => {
                toast.classList.add('translate-y-4', 'opacity-0');
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        // Scroll Reveal Observer
        const observerOptions = {
            threshold: 0.12,
            rootMargin: '0px 0px -40px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
    </script>
</body>
</html>
