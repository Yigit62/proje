<!DOCTYPE html>
<html lang="tr" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mahallede Beceri Paylaşımı - Dikiş Atölyesi</title>
    <meta name="description" content="Becerimizi Paylaşalım, Birlikte Üretelim! Mahallemizdeki dikiş becerilerini paylaşarak öğreniyor, üretiyor ve dayanışmayı büyütüyoruz.">

    <!-- Google Fonts: Playfair Display (Serif Başlıklar) & Plus Jakarta Sans (Okunaklı Metin) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <!-- Özel Renk Paleti ve Tipografi Yapılandırması -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['"Playfair Display"', 'Georgia', 'serif'],
                        sans: ['"Plus Jakarta Sans"', '-apple-system', 'BlinkMacSystemFont', 'sans-serif'],
                    },
                    colors: {
                        cream: {
                            50: '#FDF9F6',
                            100: '#FAF5F0',
                            200: '#F2E7DF',
                            300: '#E5D5CA',
                        },
                        blush: {
                            50: '#FBF3F1',
                            100: '#F8EEEC',
                            200: '#F4E7E4',
                            300: '#EBD7D3',
                        },
                        roseDust: {
                            400: '#B56E73',
                            500: '#A35C61',
                            600: '#995257',
                            700: '#824247',
                        },
                        espresso: {
                            900: '#3D2A24',
                            800: '#4A352F',
                            600: '#6B534B',
                            400: '#8E756D',
                        },
                        goldSoft: '#C59B6D'
                    },
                    boxShadow: {
                        'soft': '0 10px 30px -10px rgba(74, 53, 47, 0.08)',
                        'card': '0 4px 20px -2px rgba(163, 92, 97, 0.07)',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #FAF5F0;
            color: #4A352F;
            font-family: 'Plus Jakarta Sans', sans-serif;
            overflow-x: hidden;
        }

        /* İnce dikiş izi efekti */
        .stitch-border {
            background-image: linear-gradient(to right, #C9A9A6 50%, transparent 50%);
            background-position: bottom;
            background-size: 10px 1px;
            background-repeat: repeat-x;
        }

        .stitch-box {
            border: 1.5px dashed rgba(163, 92, 97, 0.35);
        }

        /* Aktif navigasyon bağlantısı */
        .nav-link {
            position: relative;
            transition: color 0.2s ease;
        }
        .nav-link::after {
            content: '';
            position: absolute;
            bottom: -4px;
            left: 0;
            width: 0;
            height: 2px;
            background-color: #A35C61;
            border-radius: 2px;
            transition: width 0.25s ease;
        }
        .nav-link:hover::after,
        .nav-link.active::after {
            width: 100%;
        }
        .nav-link.active {
            color: #A35C61;
            font-weight: 600;
        }

        /* Yumuşak giriş animasyonu */
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-6px); }
        }
        .animate-float {
            animation: floatSlow 5s ease-in-out infinite;
        }
    </style>
</head>
<body class="antialiased selection:bg-roseDust-500 selection:text-white">

    <!-- ==================== 1. ÜST GEZİNME ÇUBUĞU (STICKY NAVBAR) ==================== -->
    <header class="sticky top-0 z-40 bg-cream-50/95 backdrop-blur-md border-b border-cream-200 transition-all">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                
                <!-- Sol: Özel Vintage Dikiş Makinesi Logosu & Başlık -->
                <a href="#ana-sayfa" class="flex items-center gap-3 group focus:outline-none">
                    <!-- Yuvarlak Vintage Dikiş Logosu (Inline SVG) -->
                    <div class="w-14 h-14 sm:w-16 sm:h-16 shrink-0 transition-transform duration-300 group-hover:scale-105">
                        <svg viewBox="0 0 160 160" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
                            <!-- Dış krem daire -->
                            <circle cx="80" cy="80" r="76" fill="#FAF5F0" stroke="#B89B92" stroke-width="1.5"/>
                            <circle cx="80" cy="80" r="71" fill="none" stroke="#A35C61" stroke-width="0.9" stroke-dasharray="4 3"/>
                            
                            <!-- Üstte Küçük Pembe İplik Makarası -->
                            <rect x="91" y="24" width="12" height="14" rx="1.5" fill="#C48488"/>
                            <rect x="89" y="22" width="16" height="2.5" rx="1" fill="#4A352F"/>
                            <rect x="89" y="38" width="16" height="2.5" rx="1" fill="#4A352F"/>
                            <!-- Makaradan iğneye giden ince ip -->
                            <path d="M91 29 Q72 28 57 42" fill="none" stroke="#8E756D" stroke-width="0.9"/>

                            <!-- Klasik Siyah/Kahve Dikiş Makinesi Gövdesi -->
                            <path d="M48 73 L112 73 L112 77 L48 77 Z" fill="#3D2A24"/>
                            <path d="M96 73 L96 47 C96 41 91 39 83 39 L61 39 C55 39 53 43 53 49 L53 56 L61 56 L61 48 L82 48 L82 73 Z" fill="#3D2A24"/>
                            <!-- Makine üzeri altın yaprak süslemesi -->
                            <path d="M88 68 Q92 58 87 50 M89 62 L93 59 M88 56 L84 53" fill="none" stroke="#C59B6D" stroke-width="1.2" stroke-linecap="round"/>
                            <!-- Volan Tekerleği -->
                            <circle cx="105" cy="52" r="8" fill="none" stroke="#3D2A24" stroke-width="2.5"/>
                            <circle cx="105" cy="52" r="3" fill="#C59B6D"/>
                            <!-- İğne Mili ve İğne -->
                            <rect x="55.5" y="56" width="2.5" height="9" fill="#6B534B"/>
                            <line x1="56.7" y1="65" x2="56.7" y2="72" stroke="#3D2A24" stroke-width="1"/>
                            
                            <!-- Kalp Çizen İplik -->
                            <path d="M56 68 C42 68 35 55 29 60 C25 63 29 70 33 73 C37 69 40 62 35 59 C30 56 26 68 38 75" fill="none" stroke="#A35C61" stroke-width="1"/>

                            <!-- Sağda Dikiş İğnesi -->
                            <line x1="127" y1="58" x2="117" y2="95" stroke="#6B534B" stroke-width="1.4" stroke-linecap="round"/>
                            <ellipse cx="126.3" cy="60.5" rx="0.7" ry="1.8" transform="rotate(15 126.3 60.5)" fill="#FAF5F0"/>

                            <!-- "Dikiş" Serif Tipografi -->
                            <text x="80" y="102" font-family="'Playfair Display', serif" font-size="27" font-weight="700" fill="#3D2A24" text-anchor="middle" letter-spacing="0.5">Dikiş</text>
                            
                            <!-- İnce Çizgi ve Küçük Kalp -->
                            <line x1="47" y1="109" x2="72" y2="109" stroke="#B89B92" stroke-width="0.9"/>
                            <path d="M80 112.5 C80 112.5 76 109.5 76 107.5 C76 106.2 77 105.3 78.2 105.3 C79.1 105.3 79.7 105.9 80 106.5 C80.3 105.9 80.9 105.3 81.8 105.3 C83 105.3 84 106.2 84 107.5 C84 109.5 80 112.5 80 112.5 Z" fill="#A35C61"/>
                            <line x1="88" y1="109" x2="113" y2="109" stroke="#B89B92" stroke-width="0.9"/>

                            <!-- Alt Slogan: EMEK • TASARIM • ÖZEN -->
                            <text x="80" y="121" font-family="'Plus Jakarta Sans', sans-serif" font-size="6.4" font-weight="600" fill="#6B534B" text-anchor="middle" letter-spacing="1.4">EMEK • TASARIM • ÖZEN</text>

                            <!-- Alt Yaprak Dalları ve Merkez Makara -->
                            <path d="M68 142 Q50 138 38 125" fill="none" stroke="#B56E73" stroke-width="1.2" stroke-linecap="round"/>
                            <ellipse cx="56" cy="136" rx="4" ry="2" transform="rotate(-20 56 136)" fill="#C48488"/>
                            <ellipse cx="47" cy="131" rx="4" ry="2" transform="rotate(-35 47 131)" fill="#D4A39E"/>
                            <ellipse cx="62" cy="143" rx="3.5" ry="1.8" transform="rotate(15 62 143)" fill="#C48488"/>

                            <path d="M92 142 Q110 138 122 125" fill="none" stroke="#B56E73" stroke-width="1.2" stroke-linecap="round"/>
                            <ellipse cx="104" cy="136" rx="4" ry="2" transform="rotate(20 104 136)" fill="#C48488"/>
                            <ellipse cx="113" cy="131" rx="4" ry="2" transform="rotate(35 113 131)" fill="#D4A39E"/>
                            <ellipse cx="98" cy="143" rx="3.5" ry="1.8" transform="rotate(-15 98 143)" fill="#C48488"/>

                            <!-- Alt Merkez Makara -->
                            <rect x="74" y="132" width="12" height="15" rx="1.5" fill="#C48488"/>
                            <rect x="72" y="130" width="16" height="2.8" rx="1" fill="#4A352F"/>
                            <rect x="72" y="147" width="16" height="2.8" rx="1" fill="#4A352F"/>
                        </svg>
                    </div>

                    <!-- Başlık Metni -->
                    <div class="flex flex-col">
                        <span class="font-serif text-lg sm:text-xl font-bold text-espresso-900 leading-tight tracking-tight">
                            Mahallede Beceri Paylaşımı
                        </span>
                        <div class="flex items-center gap-2">
                            <span class="h-[1px] w-4 bg-roseDust-400/50 hidden sm:inline-block"></span>
                            <span class="font-serif italic text-sm sm:text-base text-roseDust-500 font-medium">
                                Dikiş Atölyesi
                            </span>
                            <span class="h-[1px] w-4 bg-roseDust-400/50 hidden sm:inline-block"></span>
                        </div>
                    </div>
                </a>

                <!-- Orta: Masaüstü Navigasyon Bağlantıları -->
                <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-espresso-800">
                    <a href="#ana-sayfa" class="nav-link active">Ana Sayfa</a>
                    <a href="#hakkimizda" class="nav-link">Hakkımızda</a>
                    <a href="#beceriler" class="nav-link">Beceriler</a>
                    <a href="#etkinlikler" class="nav-link">Etkinlikler</a>
                    <a href="#iletisim" class="nav-link">İletişim</a>
                </nav>

                <!-- Sağ: Kayıt Ol Butonu & Mobil Menü Butonu -->
                <div class="flex items-center gap-3">
                    <a href="#katilim-formu" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-roseDust-500 hover:bg-roseDust-600 text-white text-sm font-semibold shadow-sm transition-all duration-200 hover:-translate-y-0.5">
                        <i data-lucide="user-plus" class="w-4 h-4"></i>
                        <span>Kayıt Ol</span>
                    </a>

                    <!-- Mobil Hamburger Menü Butonu -->
                    <button id="mobile-menu-btn" aria-label="Menüyü Aç/Kapat" class="md:hidden p-2 rounded-lg border border-cream-300 bg-cream-100 text-espresso-800 hover:bg-blush-100 transition-colors">
                        <i data-lucide="menu" class="w-5 h-5"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobil Açılır Menü -->
        <div id="mobile-menu" class="hidden md:hidden bg-cream-50 border-b border-cream-200 px-4 pt-2 pb-5 space-y-2">
            <a href="#ana-sayfa" class="mobile-nav-link block px-3 py-2 rounded-lg text-sm font-medium text-espresso-800 hover:bg-blush-100">Ana Sayfa</a>
            <a href="#hakkimizda" class="mobile-nav-link block px-3 py-2 rounded-lg text-sm font-medium text-espresso-800 hover:bg-blush-100">Hakkımızda</a>
            <a href="#beceriler" class="mobile-nav-link block px-3 py-2 rounded-lg text-sm font-medium text-espresso-800 hover:bg-blush-100">Beceriler</a>
            <a href="#etkinlikler" class="mobile-nav-link block px-3 py-2 rounded-lg text-sm font-medium text-espresso-800 hover:bg-blush-100">Etkinlikler</a>
            <a href="#iletisim" class="mobile-nav-link block px-3 py-2 rounded-lg text-sm font-medium text-espresso-800 hover:bg-blush-100">İletişim</a>
        </div>
    </header>

    <main>
        <!-- ==================== 2. HERO BÖLÜMÜ (#ana-sayfa) ==================== -->
        <section id="ana-sayfa" class="relative overflow-hidden bg-gradient-to-br from-cream-50 via-cream-100 to-blush-100/70 pt-8 pb-14 lg:py-16 border-b border-cream-200">
            <!-- Arka Plan Yumuşak Işık Halkaları -->
            <div class="absolute -top-24 -right-24 w-96 h-96 rounded-full bg-blush-200/50 blur-3xl pointer-events-none"></div>
            <div class="absolute bottom-0 left-1/4 w-72 h-72 rounded-full bg-cream-200/60 blur-3xl pointer-events-none"></div>

            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-8 items-center">
                    
                    <!-- Sol Kolon: Ana Başlık, Açıklama, Butonlar ve 3 Değer Rozeti -->
                    <div class="lg:col-span-6 space-y-6 text-center lg:text-left">
                        <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-blush-100 border border-blush-300/70 text-roseDust-600 text-xs font-semibold tracking-wide">
                            <span>♥</span>
                            <span>EMEK • TASARIM • ÖZEN</span>
                        </div>

                        <h1 class="font-serif text-4xl sm:text-5xl lg:text-[54px] font-bold text-espresso-900 leading-[1.15] tracking-tight">
                            Becerimizi Paylaşalım, <br class="hidden sm:inline">
                            <span class="text-roseDust-500">Birlikte</span> Üretelim!
                        </h1>

                        <p class="text-base sm:text-lg text-espresso-600 leading-relaxed max-w-xl mx-auto lg:mx-0">
                            Mahallemizdeki dikiş becerilerini paylaşarak öğreniyor, üretiyor ve dayanışmayı büyütüyoruz.
                        </p>

                        <!-- Eylem Butonları -->
                        <div class="flex flex-wrap items-center justify-center lg:justify-start gap-3.5 pt-1">
                            <a href="#katilim-formu" class="inline-flex items-center gap-2 px-6 py-3.5 rounded-full bg-roseDust-500 hover:bg-roseDust-600 text-white text-sm sm:text-base font-semibold shadow-soft transition-all duration-200 hover:-translate-y-0.5">
                                <span class="text-blush-100">♥</span>
                                <span>Katılmak İstiyorum</span>
                            </a>
                            <a href="#hakkimizda" class="inline-flex items-center gap-1.5 px-6 py-3.5 rounded-full bg-cream-50 hover:bg-blush-100 border border-cream-300 text-espresso-800 text-sm sm:text-base font-semibold transition-all duration-200">
                                <span>Nasıl Çalışır?</span>
                                <i data-lucide="chevron-right" class="w-4 h-4 text-roseDust-500"></i>
                            </a>
                        </div>

                        <!-- Alt 3 Özellik Rozeti (PDF'deki 3 yuvarlak ikonlu rozet) -->
                        <div class="grid grid-cols-3 gap-3 sm:gap-5 pt-4 max-w-lg mx-auto lg:mx-0 border-t border-cream-200/80">
                            <div class="flex items-center gap-2.5 justify-center lg:justify-start">
                                <div class="w-10 h-10 rounded-full bg-blush-200/80 border border-blush-300 flex items-center justify-center text-roseDust-500 shrink-0">
                                    <i data-lucide="users" class="w-5 h-5"></i>
                                </div>
                                <span class="text-xs sm:text-sm font-semibold text-espresso-800 leading-tight text-left">
                                    Komşularla<br>Dayanışma
                                </span>
                            </div>

                            <div class="flex items-center gap-2.5 justify-center lg:justify-start">
                                <div class="w-10 h-10 rounded-full bg-blush-200/80 border border-blush-300 flex items-center justify-center text-roseDust-500 shrink-0">
                                    <i data-lucide="scissors" class="w-5 h-5"></i>
                                </div>
                                <span class="text-xs sm:text-sm font-semibold text-espresso-800 leading-tight text-left">
                                    Beceri<br>Paylaşımı
                                </span>
                            </div>

                            <div class="flex items-center gap-2.5 justify-center lg:justify-start">
                                <div class="w-10 h-10 rounded-full bg-blush-200/80 border border-blush-300 flex items-center justify-center text-roseDust-500 shrink-0">
                                    <i data-lucide="heart" class="w-5 h-5 fill-roseDust-500"></i>
                                </div>
                                <span class="text-xs sm:text-sm font-semibold text-espresso-800 leading-tight text-left">
                                    Birlikte<br>Üretim
                                </span>
                            </div>
                        </div>
                    </div>

                    <!-- Sağ Kolon: El Yapımı Dikiş Atölyesi Sahnesi (Tamamen Özel Vektör İllüstrasyon) -->
                    <div class="lg:col-span-6">
                        <div class="relative rounded-3xl bg-gradient-to-b from-blush-100 to-cream-200/70 border border-cream-300/80 p-4 sm:p-6 shadow-soft overflow-hidden">
                            <!-- Sahne İllüstrasyonu SVG (Dikiş Makinesi, Pembe Kumaş, Makaralar, Mezura, İğnedanlık ve Çiçek Vazosu) -->
                            <svg viewBox="0 0 640 430" class="w-full h-auto rounded-2xl animate-float" xmlns="http://www.w3.org/2000/svg">
                                <defs>
                                    <linearGradient id="wallGrad" x1="0" y1="0" x2="1" y2="1">
                                        <stop offset="0%" stop-color="#FBF3F1"/>
                                        <stop offset="100%" stop-color="#F2E2DC"/>
                                    </linearGradient>
                                    <linearGradient id="tableGrad" x1="0" y1="0" x2="0" y2="1">
                                        <stop offset="0%" stop-color="#F7EFEA"/>
                                        <stop offset="100%" stop-color="#E6D5CC"/>
                                    </linearGradient>
                                    <linearGradient id="machineBody" x1="0" y1="0" x2="0" y2="1">
                                        <stop offset="0%" stop-color="#FFFDFB"/>
                                        <stop offset="100%" stop-color="#EFE5DE"/>
                                    </linearGradient>
                                    <linearGradient id="pinkCloth" x1="0" y1="0" x2="1" y2="1">
                                        <stop offset="0%" stop-color="#E7B5B8"/>
                                        <stop offset="50%" stop-color="#D49297"/>
                                        <stop offset="100%" stop-color="#BC767B"/>
                                    </linearGradient>
                                </defs>

                                <!-- Arka Plan Duvar ve Masa Yüzeyi -->
                                <rect width="640" height="430" rx="20" fill="url(#wallGrad)"/>
                                <!-- Pencere Işığı Huzmesi -->
                                <polygon points="0,0 260,0 380,330 0,330" fill="#FFFFFF" opacity="0.35"/>
                                <!-- Ahşap / Krem Atölye Masası -->
                                <rect x="0" y="325" width="640" height="105" fill="url(#tableGrad)"/>
                                <line x1="0" y1="325" x2="640" y2="325" stroke="#D8C3B8" stroke-width="2"/>

                                <!-- Sol Arka Plan: Kalp Kabartmalı Seramik Vazo ve Kır Çiçekleri -->
                                <g transform="translate(65, 135)">
                                    <!-- Çiçek Sapları -->
                                    <path d="M55 95 Q35 45 20 20 M55 95 Q55 35 55 10 M55 95 Q75 45 92 22 M55 95 Q85 65 102 52 M55 95 Q25 65 12 48" stroke="#8F9E7D" stroke-width="2.5" fill="none" stroke-linecap="round"/>
                                    <!-- Pembe ve Krem Çiçekler -->
                                    <circle cx="20" cy="20" r="11" fill="#F2C6C9"/>
                                    <circle cx="20" cy="20" r="4" fill="#D99B52"/>
                                    <circle cx="55" cy="12" r="13" fill="#FFFDF9"/>
                                    <circle cx="55" cy="12" r="4.5" fill="#E3B375"/>
                                    <circle cx="92" cy="22" r="11" fill="#E4A7AC"/>
                                    <circle cx="92" cy="22" r="4" fill="#D99B52"/>
                                    <circle cx="38" cy="36" r="10" fill="#FADCE0"/>
                                    <circle cx="74" cy="38" r="10" fill="#FFFDF9"/>
                                    <circle cx="100" cy="52" r="8" fill="#F2C6C9"/>
                                    <circle cx="14" cy="48" r="8" fill="#FFFDF9"/>
                                    <!-- Vazo Kulpu -->
                                    <path d="M88 115 C112 115 112 165 88 165" fill="none" stroke="#EAE0D8" stroke-width="8" stroke-linecap="round"/>
                                    <!-- Vazo Gövdesi -->
                                    <path d="M22 95 L88 95 L93 185 C93 195 85 200 55 200 C25 200 17 195 17 185 Z" fill="#F7F1EC" stroke="#DFD2C8" stroke-width="2"/>
                                    <!-- Vazo Üzeri Kalp -->
                                    <path d="M55 162 C55 162 40 150 40 140 C40 134 45 130 50 130 C53 130 55 133 55 135 C55 133 57 130 60 130 C65 130 70 134 70 140 C70 150 55 162 55 162 Z" fill="none" stroke="#C9B3A6" stroke-width="2"/>
                                </g>

                                <!-- Sol Ön: Ahşap İplik Makarası -->
                                <g transform="translate(38, 285)">
                                    <rect x="6" y="8" width="32" height="44" rx="2" fill="#C9A89A"/>
                                    <line x1="6" y1="16" x2="38" y2="16" stroke="#B38F80" stroke-width="1"/>
                                    <line x1="6" y1="24" x2="38" y2="24" stroke="#B38F80" stroke-width="1"/>
                                    <line x1="6" y1="32" x2="38" y2="32" stroke="#B38F80" stroke-width="1"/>
                                    <line x1="6" y1="40" x2="38" y2="40" stroke="#B38F80" stroke-width="1"/>
                                    <rect x="2" y="2" width="40" height="7" rx="3" fill="#B68B68"/>
                                    <rect x="2" y="51" width="40" height="7" rx="3" fill="#B68B68"/>
                                </g>

                                <!-- MERKEZ: Modern & Vintage Krem Dikiş Makinesi -->
                                <g transform="translate(215, 65)">
                                    <!-- Üst Makara Pimi ve Pembe Makara -->
                                    <rect x="275" y="18" width="4" height="22" fill="#8E756D"/>
                                    <rect x="263" y="-6" width="28" height="34" rx="2" fill="#C98A8E"/>
                                    <rect x="260" y="-10" width="34" height="5" rx="2" fill="#A37A5B"/>
                                    <rect x="260" y="27" width="34" height="5" rx="2" fill="#A37A5B"/>
                                    <!-- Makaradan iğneye ip -->
                                    <path d="M263 10 Q160 15 62 65" fill="none" stroke="#A35C61" stroke-width="1.3"/>

                                    <!-- Makine Alt Tablası -->
                                    <rect x="10" y="235" width="345" height="32" rx="12" fill="url(#machineBody)" stroke="#D9C8BE" stroke-width="2"/>
                                    <!-- Makine Kol ve Gövdesi -->
                                    <path d="M235 235 L235 120 L85 120 L85 148 L35 148 L35 72 C35 50 52 38 78 38 L315 38 C342 38 355 55 355 85 L355 235 Z" fill="url(#machineBody)" stroke="#D9C8BE" stroke-width="2"/>
                                    
                                    <!-- Sağ Yan Volan Tekerleği -->
                                    <rect x="355" y="88" width="16" height="58" rx="6" fill="#E8DCD4" stroke="#CBB8AD" stroke-width="2"/>
                                    <circle cx="332" cy="117" r="14" fill="#F5ECE6" stroke="#CBB8AD" stroke-width="2"/>
                                    <circle cx="332" cy="117" r="5" fill="#A35C61"/>

                                    <!-- Kontrol Düğmeleri -->
                                    <circle cx="145" cy="82" r="13" fill="#FAF5F0" stroke="#CBB8AD" stroke-width="2"/>
                                    <line x1="145" y1="82" x2="152" y2="74" stroke="#A35C61" stroke-width="2.5" stroke-linecap="round"/>
                                    <circle cx="188" cy="82" r="13" fill="#FAF5F0" stroke="#CBB8AD" stroke-width="2"/>
                                    <line x1="188" y1="82" x2="181" y2="75" stroke="#A35C61" stroke-width="2.5" stroke-linecap="round"/>

                                    <!-- Makine Gövdesindeki Dikiş Atölyesi Logosu -->
                                    <g transform="translate(292, 175)">
                                        <circle cx="0" cy="0" r="38" fill="#FAF5F0" stroke="#C5A89E" stroke-width="1.5"/>
                                        <path d="M-16 -6 L16 -6 M10 -6 L10 -18 L-10 -18 L-10 -11" stroke="#3D2A24" stroke-width="3" fill="none" stroke-linecap="round"/>
                                        <text x="0" y="9" font-family="'Playfair Display', serif" font-size="14" font-weight="700" fill="#3D2A24" text-anchor="middle">Dikiş</text>
                                        <text x="0" y="18" font-family="'Plus Jakarta Sans', sans-serif" font-size="4.2" fill="#6B534B" text-anchor="middle" letter-spacing="0.8">EMEK • TASARIM • ÖZEN</text>
                                        <path d="M-18 22 Q0 30 18 22" fill="none" stroke="#A35C61" stroke-width="1.2"/>
                                    </g>

                                    <!-- İğne Mili, Baskı Ayağı ve İğne -->
                                    <rect x="56" y="148" width="6" height="24" fill="#9E8B84"/>
                                    <line x1="59" y1="172" x2="59" y2="196" stroke="#4A352F" stroke-width="1.8"/>
                                    <path d="M48 198 L70 198" stroke="#7A6862" stroke-width="3" stroke-linecap="round"/>
                                </g>

                                <!-- Makine Altından Dökülen Gül Kurusu Dantelli Kumaş -->
                                <path d="M250 264 C235 280 175 292 145 318 C125 335 165 362 215 368 C265 374 335 362 355 338 C370 320 330 282 295 264 Z" fill="url(#pinkCloth)" opacity="0.95"/>
                                <!-- Kumaş kıvrımları ve dantel detayları -->
                                <path d="M210 295 Q245 315 225 352 M265 285 Q295 312 280 355 M175 318 Q210 330 195 358" fill="none" stroke="#B0686E" stroke-width="1.8" stroke-linecap="round"/>
                                <path d="M150 325 Q185 375 260 365 T350 335" fill="none" stroke="#F8EEEC" stroke-width="2.5" stroke-dasharray="3 4"/>

                                <!-- Ön Planda Kıvrımlı Mezura (Ölçüm Şeridi) -->
                                <path d="M210 392 C265 372 325 368 375 385 C425 402 475 375 510 355" fill="none" stroke="#FAF5F0" stroke-width="12" stroke-linecap="round"/>
                                <path d="M210 392 C265 372 325 368 375 385 C425 402 475 375 510 355" fill="none" stroke="#8E756D" stroke-width="12" stroke-dasharray="2 10" opacity="0.55"/>

                                <!-- Sağ Ön: İğnedanlık (Pincushion) ve Toplu İğneler -->
                                <g transform="translate(495, 295)">
                                    <!-- Toplu iğneler -->
                                    <line x1="25" y1="22" x2="10" y2="-4" stroke="#6B534B" stroke-width="1.5"/>
                                    <circle cx="10" cy="-4" r="4.5" fill="#A35C61"/>
                                    <line x1="38" y1="20" x2="38" y2="-10" stroke="#6B534B" stroke-width="1.5"/>
                                    <circle cx="38" cy="-10" r="4.5" fill="#F4E7E4" stroke="#A35C61" stroke-width="1"/>
                                    <line x1="52" y1="22" x2="68" y2="-2" stroke="#6B534B" stroke-width="1.5"/>
                                    <circle cx="68" cy="-2" r="4.5" fill="#C59B6D"/>
                                    <!-- Yastık -->
                                    <ellipse cx="38" cy="34" rx="34" ry="20" fill="#F2E4DC" stroke="#D5C0B4" stroke-width="1.5"/>
                                    <!-- Ahşap Taban -->
                                    <path d="M8 42 L68 42 L62 56 L14 56 Z" fill="#B68B68"/>
                                </g>

                                <!-- Sağ En Ön: Küçük Makaralar ve Altın Dikiş Makası -->
                                <g transform="translate(565, 265)">
                                    <rect x="4" y="6" width="26" height="36" rx="2" fill="#C98A8E"/>
                                    <rect x="0" y="0" width="34" height="6" rx="2" fill="#A37A5B"/>
                                    <rect x="0" y="42" width="34" height="6" rx="2" fill="#A37A5B"/>
                                </g>
                                <g transform="translate(530, 365)">
                                    <circle cx="15" cy="25" r="9" fill="none" stroke="#C59B6D" stroke-width="3"/>
                                    <circle cx="35" cy="35" r="9" fill="none" stroke="#C59B6D" stroke-width="3"/>
                                    <line x1="22" y1="20" x2="75" y2="5" stroke="#C59B6D" stroke-width="3" stroke-linecap="round"/>
                                    <line x1="32" y1="27" x2="78" y2="16" stroke="#B38756" stroke-width="3" stroke-linecap="round"/>
                                </g>
                            </svg>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- ==================== 3. HAKKIMIZDA / 3 KARTLI BÖLÜM (#hakkimizda) ==================== -->
        <section id="hakkimizda" class="py-14 lg:py-20 bg-cream-100">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                
                <!-- Bölüm Başlığı -->
                <div class="text-center max-w-2xl mx-auto mb-10">
                    <span class="text-xs font-bold uppercase tracking-widest text-roseDust-500">Nasıl Çalışır?</span>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-espresso-900 mt-1">
                        Birlikte Öğreniyor, Birlikte Üretiyoruz
                    </h2>
                    <p class="text-sm sm:text-base text-espresso-600 mt-2.5">
                        Dikiş bilen komşularımızın tecrübelerini paylaştığı, öğrenmek isteyenlerin yeni beceriler kazandığı sıcak bir mahalle dayanışması.
                    </p>
                </div>

                <!-- 3 Kolonlu Özellik Kartları (PDF 1. Sayfa Orta Kartlar) -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    
                    <!-- Kart 1: Dikiş Öğrenmek İsteyenler -->
                    <div class="relative overflow-hidden rounded-2xl bg-blush-100 border border-blush-300/70 p-6 sm:p-7 shadow-card flex flex-col justify-between group hover:-translate-y-1 transition-all duration-300">
                        <!-- Arka Plan Filigran Dikiş Makinesi Silüeti -->
                        <svg viewBox="0 0 100 80" class="w-28 h-24 absolute -bottom-2 -right-2 text-roseDust-500/10 pointer-events-none" fill="currentColor">
                            <path d="M10 65 H90 V72 H10 Z M70 65 V30 C70 22 65 18 55 18 H25 C18 18 15 23 15 30 V42 H25 V28 H52 V65 Z M82 35 A10 10 0 1 1 82 34.9 Z"/>
                        </svg>

                        <div class="space-y-4 relative z-10">
                            <div class="flex items-center gap-3.5">
                                <div class="w-12 h-12 rounded-full bg-roseDust-500 text-white flex items-center justify-center shrink-0 shadow-sm">
                                    <i data-lucide="book-open" class="w-5 h-5"></i>
                                </div>
                                <h3 class="font-serif text-xl font-bold text-espresso-900 leading-snug">
                                    Dikiş Öğrenmek İsteyenler
                                </h3>
                            </div>
                            <p class="text-sm text-espresso-600 leading-relaxed">
                                Temel dikişten ileri tekniklere kadar birçok beceriyi komşularımızdan öğrenebilirsiniz.
                            </p>
                        </div>

                        <div class="pt-6 relative z-10">
                            <button onclick="selectRoleAndScroll('Dikiş Öğrenmek İstiyorum')" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-lg bg-cream-50 hover:bg-roseDust-500 text-espresso-800 hover:text-white border border-cream-300 hover:border-roseDust-500 text-xs sm:text-sm font-semibold transition-all">
                                <span>Öğrenmek İstiyorum</span>
                                <i data-lucide="chevron-right" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </div>

                    <!-- Kart 2: Dikiş Becerimi Paylaşmak İsteyenler -->
                    <div class="relative overflow-hidden rounded-2xl bg-cream-50 border border-cream-300/90 p-6 sm:p-7 shadow-card flex flex-col justify-between group hover:-translate-y-1 transition-all duration-300">
                        <!-- Arka Plan Filigran Makas Silüeti -->
                        <svg viewBox="0 0 100 100" class="w-28 h-28 absolute -bottom-3 -right-2 text-goldSoft/15 pointer-events-none" fill="none" stroke="currentColor" stroke-width="5">
                            <circle cx="28" cy="75" r="12"/>
                            <circle cx="62" cy="75" r="12"/>
                            <line x1="35" y1="65" x2="72" y2="15"/>
                            <line x1="55" y1="65" x2="18" y2="15"/>
                        </svg>

                        <div class="space-y-4 relative z-10">
                            <div class="flex items-center gap-3.5">
                                <div class="w-12 h-12 rounded-full bg-goldSoft text-white flex items-center justify-center shrink-0 shadow-sm">
                                    <i data-lucide="hand-heart" class="w-5 h-5"></i>
                                </div>
                                <h3 class="font-serif text-xl font-bold text-espresso-900 leading-snug">
                                    Dikiş Becerimi Paylaşmak İsteyenler
                                </h3>
                            </div>
                            <p class="text-sm text-espresso-600 leading-relaxed">
                                Sahip olduğunuz dikiş becerilerinizi paylaşarak başkalarına ilham olun.
                            </p>
                        </div>

                        <div class="pt-6 relative z-10">
                            <button onclick="selectRoleAndScroll('Dikiş Becerimi Paylaşmak İstiyorum')" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-lg bg-cream-100 hover:bg-goldSoft text-espresso-800 hover:text-white border border-cream-300 hover:border-goldSoft text-xs sm:text-sm font-semibold transition-all">
                                <span>Paylaşmak İstiyorum</span>
                                <i data-lucide="chevron-right" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </div>

                    <!-- Kart 3: Etkinlik ve Atölyeler -->
                    <div class="relative overflow-hidden rounded-2xl bg-blush-100 border border-blush-300/70 p-6 sm:p-7 shadow-card flex flex-col justify-between group hover:-translate-y-1 transition-all duration-300">
                        <!-- Arka Plan Filigran Terzi Mankeni Silüeti -->
                        <svg viewBox="0 0 80 120" class="w-24 h-28 absolute -bottom-2 right-1 text-roseDust-500/10 pointer-events-none" fill="currentColor">
                            <path d="M40 10 C34 10 30 15 30 22 L24 45 L30 60 L22 85 H58 L50 60 L56 45 L50 22 C50 15 46 10 40 10 Z M38 85 V110 H42 V85 Z M28 110 H52 V115 H28 Z"/>
                        </svg>

                        <div class="space-y-4 relative z-10">
                            <div class="flex items-center gap-3.5">
                                <div class="w-12 h-12 rounded-full bg-roseDust-400 text-white flex items-center justify-center shrink-0 shadow-sm">
                                    <i data-lucide="calendar-heart" class="w-5 h-5"></i>
                                </div>
                                <h3 class="font-serif text-xl font-bold text-espresso-900 leading-snug">
                                    Etkinlik ve Atölyeler
                                </h3>
                            </div>
                            <p class="text-sm text-espresso-600 leading-relaxed">
                                Dikiş atölyeleri, birlikte üretim günleri ve özel etkinliklere katılın.
                            </p>
                        </div>

                        <div class="pt-6 relative z-10">
                            <a href="#etkinlikler" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-lg bg-cream-50 hover:bg-roseDust-500 text-espresso-800 hover:text-white border border-cream-300 hover:border-roseDust-500 text-xs sm:text-sm font-semibold transition-all">
                                <span>Etkinlikleri Gör</span>
                                <i data-lucide="chevron-right" class="w-4 h-4"></i>
                            </a>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- ==================== 4. BECERİLER BÖLÜMÜ (8 DİKİŞ BECERİSİ) (#beceriler) ==================== -->
        <section id="beceriler" class="py-14 lg:py-20 bg-cream-50 border-y border-cream-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10">
                    <div>
                        <span class="text-xs font-bold uppercase tracking-widest text-roseDust-500">Atölye Programı</span>
                        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-espresso-900 mt-1">
                            Paylaşılan Dikiş Becerileri
                        </h2>
                    </div>
                    <p class="text-sm text-espresso-600 max-w-md">
                        İlgilendiğiniz veya öğretmek istediğiniz beceriyi seçerek doğrudan katılım formuna aktarabilirsiniz.
                    </p>
                </div>

                <!-- 8 Beceri Kartı Grid (PDF Sayfa 2'deki 8 başlık) -->
                <div id="skills-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                    <!-- JS ile dinamik olarak doldurulacak -->
                </div>

            </div>
        </section>

        <!-- ==================== 5. ETKİNLİKLER VE ATÖLYELER (#etkinlikler) ==================== -->
        <section id="etkinlikler" class="py-14 lg:py-20 bg-cream-100">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                
                <div class="text-center max-w-2xl mx-auto mb-10">
                    <span class="text-xs font-bold uppercase tracking-widest text-roseDust-500">Mahalle Buluşmaları</span>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-espresso-900 mt-1">
                        Yaklaşan Atölye ve Etkinlikler
                    </h2>
                    <p class="text-sm sm:text-base text-espresso-600 mt-2">
                        Çayımızı alıp dikiş makinelerimizin başına geçiyoruz. Kontenjan dolmadan yerinizi ayırtın!
                    </p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <!-- Etkinlik 1 -->
                    <div class="rounded-2xl bg-cream-50 border border-cream-300 p-6 shadow-card flex flex-col justify-between">
                        <div class="space-y-3">
                            <div class="flex items-center justify-between">
                                <span class="px-3 py-1 rounded-full bg-blush-200 text-roseDust-600 text-xs font-bold">Her Cumartesi</span>
                                <span class="text-xs text-espresso-400 font-medium">14:00 - 17:00</span>
                            </div>
                            <h3 class="font-serif text-xl font-bold text-espresso-900">Haftalık Komşu Dikiş Buluşması</h3>
                            <p class="text-sm text-espresso-600 leading-relaxed">
                                Yarım kalan projelerinizi getirin; paça kısaltma, sökük tamiri ve temel dikiş tekniklerini komşularımızla birlikte uygulayalım.
                            </p>
                            <div class="flex items-center gap-2 text-xs text-espresso-600 pt-2">
                                <i data-lucide="map-pin" class="w-4 h-4 text-roseDust-500"></i>
                                <span>Mahalle Kültür Evi Atölye Salonu</span>
                            </div>
                        </div>
                        <div class="pt-5 mt-5 border-t border-cream-200">
                            <button onclick="selectSkillAndScroll('Temel Dikiş')" class="w-full py-2.5 px-4 rounded-xl bg-blush-100 hover:bg-roseDust-500 text-roseDust-600 hover:text-white text-xs sm:text-sm font-semibold transition-colors">
                                Etkinliğe Katıl
                            </button>
                        </div>
                    </div>

                    <!-- Etkinlik 2 -->
                    <div class="rounded-2xl bg-cream-50 border border-cream-300 p-6 shadow-card flex flex-col justify-between">
                        <div class="space-y-3">
                            <div class="flex items-center justify-between">
                                <span class="px-3 py-1 rounded-full bg-blush-200 text-roseDust-600 text-xs font-bold">Çarşamba Atölyesi</span>
                                <span class="text-xs text-espresso-400 font-medium">13:30 - 16:00</span>
                            </div>
                            <h3 class="font-serif text-xl font-bold text-espresso-900">Kıyafet Yenileme & Geri Dönüşüm</h3>
                            <p class="text-sm text-espresso-600 leading-relaxed">
                                Eski kot pantolon ve gömlekleri bez çantalara, kırlent kılıflarına ve modern tasarımlara dönüştürerek doğaya katkı sağlıyoruz.
                            </p>
                            <div class="flex items-center gap-2 text-xs text-espresso-600 pt-2">
                                <i data-lucide="map-pin" class="w-4 h-4 text-roseDust-500"></i>
                                <span>Semt Konağı El Sanatları Odası</span>
                            </div>
                        </div>
                        <div class="pt-5 mt-5 border-t border-cream-200">
                            <button onclick="selectSkillAndScroll('Geri Dönüşüm')" class="w-full py-2.5 px-4 rounded-xl bg-blush-100 hover:bg-roseDust-500 text-roseDust-600 hover:text-white text-xs sm:text-sm font-semibold transition-colors">
                                Etkinliğe Katıl
                            </button>
                        </div>
                    </div>

                    <!-- Etkinlik 3 -->
                    <div class="rounded-2xl bg-cream-50 border border-cream-300 p-6 shadow-card flex flex-col justify-between">
                        <div class="space-y-3">
                            <div class="flex items-center justify-between">
                                <span class="px-3 py-1 rounded-full bg-blush-200 text-roseDust-600 text-xs font-bold">Pazar Özel</span>
                                <span class="text-xs text-espresso-400 font-medium">11:00 - 14:30</span>
                            </div>
                            <h3 class="font-serif text-xl font-bold text-espresso-900">Makine Kullanımı & Kalıp Başlangıç</h3>
                            <p class="text-sm text-espresso-600 leading-relaxed">
                                Dikiş makinesine iplik takma, tansiyon ayarı, düz dikiş ve basit etek/çanta kalıbı çıkarma üzerine uygulamalı başlangıç eğitimi.
                            </p>
                            <div class="flex items-center gap-2 text-xs text-espresso-600 pt-2">
                                <i data-lucide="map-pin" class="w-4 h-4 text-roseDust-500"></i>
                                <span>Mahalle Dayanışma Atölyesi</span>
                            </div>
                        </div>
                        <div class="pt-5 mt-5 border-t border-cream-200">
                            <button onclick="selectSkillAndScroll('Makine Kullanımı')" class="w-full py-2.5 px-4 rounded-xl bg-blush-100 hover:bg-roseDust-500 text-roseDust-600 hover:text-white text-xs sm:text-sm font-semibold transition-colors">
                                Etkinliğe Katıl
                            </button>
                        </div>
                    </div>
                </div>

            </div>
        </section>

        <!-- ==================== 6. KATILIM FORMU & NEDEN KATILMALISINIZ (#katilim-formu) ==================== -->
        <section id="katilim-formu" class="py-14 lg:py-20 bg-cream-50 border-t border-cream-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                
                <!-- 3 Kolonlu Katılım Kartı (PDF 1. Sayfa Alt Form Düzeni) -->
                <div class="rounded-3xl bg-cream-100/80 border border-cream-300 p-6 sm:p-8 lg:p-10 shadow-soft">
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
                        
                        <!-- SOL KOLON (3 birim): Katılım Formu Başlığı, Pembe Makara & Çiçek SVG ve Tarayıcı Kayıt Listesi -->
                        <div class="lg:col-span-3 flex flex-col justify-between space-y-6">
                            <div class="space-y-3">
                                <div class="flex items-center gap-2">
                                    <h2 class="font-serif text-2xl sm:text-3xl font-bold text-espresso-900">Katılım Formu</h2>
                                    <span class="text-roseDust-400 text-lg">♥</span>
                                </div>
                                <p class="text-sm text-espresso-600 leading-relaxed">
                                    Dikiş topluluğumuza katılmak için formu doldurun. Sizi aramızda görmekten mutluluk duyarız!
                                </p>
                            </div>

                            <!-- Dekoratif Pembe İplik Makarası, Çiçekler ve Kalp İğne SVG -->
                            <div class="py-2 flex justify-center lg:justify-start">
                                <svg viewBox="0 0 240 150" class="w-56 h-auto" xmlns="http://www.w3.org/2000/svg">
                                    <!-- İnce kalp çizen iplik -->
                                    <path d="M58 95 C90 115 145 105 175 72 C192 52 178 32 162 42 C152 48 156 62 165 68 C175 62 182 48 172 41 C160 33 145 55 168 78 L208 42" fill="none" stroke="#9C7A74" stroke-width="1.2" stroke-linecap="round"/>
                                    <!-- İğne -->
                                    <line x1="218" y1="30" x2="188" y2="68" stroke="#6B534B" stroke-width="2" stroke-linecap="round"/>
                                    
                                    <!-- Çiçek Dalları -->
                                    <path d="M72 110 Q105 95 130 65 M85 112 Q122 108 148 92" fill="none" stroke="#94A187" stroke-width="1.8" stroke-linecap="round"/>
                                    <ellipse cx="102" cy="96" rx="7" ry="3.5" transform="rotate(-25 102 96)" fill="#A8B59B"/>
                                    <ellipse cx="122" cy="103" rx="7" ry="3.5" transform="rotate(15 122 103)" fill="#A8B59B"/>
                                    
                                    <!-- Pembe Çiçekler -->
                                    <g transform="translate(128, 66)">
                                        <circle cx="0" cy="-7" r="6" fill="#E8B4B8"/>
                                        <circle cx="7" cy="-2" r="6" fill="#F2C8CB"/>
                                        <circle cx="4" cy="6" r="6" fill="#E8B4B8"/>
                                        <circle cx="-5" cy="6" r="6" fill="#F2C8CB"/>
                                        <circle cx="-7" cy="-2" r="6" fill="#E8B4B8"/>
                                        <circle cx="0" cy="0" r="3.5" fill="#A35C61"/>
                                    </g>
                                    <g transform="translate(148, 92)">
                                        <circle cx="0" cy="-5" r="4.5" fill="#F2C8CB"/>
                                        <circle cx="5" cy="0" r="4.5" fill="#E8B4B8"/>
                                        <circle cx="0" cy="5" r="4.5" fill="#F2C8CB"/>
                                        <circle cx="-5" cy="0" r="4.5" fill="#E8B4B8"/>
                                        <circle cx="0" cy="0" r="2.5" fill="#C59B6D"/>
                                    </g>

                                    <!-- Pembe İplik Makarası -->
                                    <g transform="translate(22, 42) rotate(-8)">
                                        <rect x="8" y="10" width="44" height="58" rx="3" fill="#D59599"/>
                                        <line x1="8" y1="20" x2="52" y2="20" stroke="#C27D82" stroke-width="1.2"/>
                                        <line x1="8" y1="30" x2="52" y2="30" stroke="#C27D82" stroke-width="1.2"/>
                                        <line x1="8" y1="40" x2="52" y2="40" stroke="#C27D82" stroke-width="1.2"/>
                                        <line x1="8" y1="50" x2="52" y2="50" stroke="#C27D82" stroke-width="1.2"/>
                                        <line x1="8" y1="60" x2="52" y2="60" stroke="#C27D82" stroke-width="1.2"/>
                                        <rect x="2" y="2" width="56" height="9" rx="4" fill="#BA8F6D"/>
                                        <rect x="2" y="67" width="56" height="9" rx="4" fill="#BA8F6D"/>
                                    </g>
                                </svg>
                            </div>

                            <!-- Tarayıcı Hafızası (localStorage) Kayıt Özeti Kutusu -->
                            <div class="rounded-2xl bg-cream-50 border border-cream-300 p-4 space-y-2.5">
                                <div class="flex items-center justify-between">
                                    <span class="text-xs font-bold text-espresso-800 flex items-center gap-1.5">
                                        <i data-lucide="bookmark-check" class="w-3.5 h-3.5 text-roseDust-500"></i>
                                        <span>Kayıtlı Başvurularınız</span>
                                    </span>
                                    <span id="saved-count-badge" class="px-2 py-0.5 rounded-full bg-blush-200 text-roseDust-600 text-[11px] font-bold">0</span>
                                </div>
                                <p class="text-[11px] text-espresso-600 leading-snug">
                                    Gönderdiğiniz formlar tarayıcınızda (localStorage) güvenle saklanır ve sayfa yenilense de korunur.
                                </p>
                                <div id="saved-entries-list" class="space-y-2 max-h-40 overflow-y-auto pr-1">
                                    <!-- JS ile doldurulacak -->
                                </div>
                            </div>
                        </div>

                        <!-- ORTA KOLON (6 birim): Form Alanları -->
                        <div class="lg:col-span-6">
                            <!-- Başarı / Teşekkür Bildirim Kutusu (Form gönderilince görünür) -->
                            <div id="form-success-banner" class="hidden mb-5 rounded-2xl bg-emerald-50 border border-emerald-200 p-4 text-emerald-900 shadow-sm">
                                <div class="flex items-start gap-3">
                                    <div class="w-8 h-8 rounded-full bg-emerald-600 text-white flex items-center justify-center shrink-0 mt-0.5">
                                        <i data-lucide="check" class="w-4 h-4"></i>
                                    </div>
                                    <div class="space-y-1 flex-1">
                                        <h4 class="font-serif font-bold text-base text-emerald-950">Başvurunuz Alındı, Teşekkür Ederiz! ♥</h4>
                                        <p id="form-success-text" class="text-xs sm:text-sm text-emerald-800 leading-relaxed"></p>
                                    </div>
                                    <button type="button" onclick="document.getElementById('form-success-banner').classList.add('hidden')" class="text-emerald-700 hover:text-emerald-950">
                                        <i data-lucide="x" class="w-4 h-4"></i>
                                    </button>
                                </div>
                            </div>

                            <!-- Genel Doğrulama Uyarı Kutusu -->
                            <div id="form-error-banner" class="hidden mb-5 rounded-2xl bg-red-50 border border-red-200 p-3.5 text-red-800 text-xs sm:text-sm flex items-center gap-2.5">
                                <i data-lucide="alert-circle" class="w-4 h-4 text-red-600 shrink-0"></i>
                                <span id="form-error-text">Lütfen zorunlu alanları (Adınız Soyadınız ve Rolünüz) eksiksiz doldurunuz.</span>
                            </div>

                            <form id="join-workshop-form" novalidate class="space-y-4">
                                <!-- Satır 1: Adınız Soyadınız, E-posta, Telefon -->
                                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5">
                                    <div>
                                        <label for="fullName" class="block text-xs font-semibold text-espresso-800 mb-1.5">
                                            Adınız Soyadınız <span class="text-roseDust-500">*</span>
                                        </label>
                                        <input type="text" id="fullName" name="fullName" required placeholder="Adınızı ve soyadınızı yazınız"
                                            class="w-full px-3.5 py-2.5 text-sm rounded-xl bg-cream-50 border border-cream-300 text-espresso-900 placeholder-espresso-400/70 focus:outline-none focus:border-roseDust-500 focus:ring-2 focus:ring-roseDust-500/20 transition-all">
                                        <p id="error-fullName" class="hidden text-[11px] text-red-600 font-medium mt-1">Ad-soyad alanı boş bırakılamaz.</p>
                                    </div>

                                    <div>
                                        <label for="email" class="block text-xs font-semibold text-espresso-800 mb-1.5">
                                            E-posta
                                        </label>
                                        <input type="email" id="email" name="email" placeholder="ornek@email.com"
                                            class="w-full px-3.5 py-2.5 text-sm rounded-xl bg-cream-50 border border-cream-300 text-espresso-900 placeholder-espresso-400/70 focus:outline-none focus:border-roseDust-500 focus:ring-2 focus:ring-roseDust-500/20 transition-all">
                                        <p id="error-email" class="hidden text-[11px] text-red-600 font-medium mt-1">Geçerli bir e-posta adresi giriniz.</p>
                                    </div>

                                    <div>
                                        <label for="phone" class="block text-xs font-semibold text-espresso-800 mb-1.5">
                                            Telefon
                                        </label>
                                        <input type="tel" id="phone" name="phone" placeholder="5XX XXX XX XX"
                                            class="w-full px-3.5 py-2.5 text-sm rounded-xl bg-cream-50 border border-cream-300 text-espresso-900 placeholder-espresso-400/70 focus:outline-none focus:border-roseDust-500 focus:ring-2 focus:ring-roseDust-500/20 transition-all">
                                    </div>
                                </div>

                                <!-- Satır 2: Yaşınız, Mahalleniz, Rolünüz -->
                                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5">
                                    <div>
                                        <label for="ageRange" class="block text-xs font-semibold text-espresso-800 mb-1.5">
                                            Yaşınız
                                        </label>
                                        <select id="ageRange" name="ageRange"
                                            class="w-full px-3.5 py-2.5 text-sm rounded-xl bg-cream-50 border border-cream-300 text-espresso-900 focus:outline-none focus:border-roseDust-500 focus:ring-2 focus:ring-roseDust-500/20 transition-all">
                                            <option value="">Seçiniz</option>
                                            <option value="18 yaş altı">18 yaş altı</option>
                                            <option value="18-25">18-25</option>
                                            <option value="26-35">26-35</option>
                                            <option value="36-50">36-50</option>
                                            <option value="50+">50+</option>
                                        </select>
                                    </div>

                                    <div>
                                        <label for="neighborhood" class="block text-xs font-semibold text-espresso-800 mb-1.5">
                                            Mahalleniz
                                        </label>
                                        <input type="text" id="neighborhood" name="neighborhood" placeholder="Mahallenizi yazınız"
                                            class="w-full px-3.5 py-2.5 text-sm rounded-xl bg-cream-50 border border-cream-300 text-espresso-900 placeholder-espresso-400/70 focus:outline-none focus:border-roseDust-500 focus:ring-2 focus:ring-roseDust-500/20 transition-all">
                                    </div>

                                    <div>
                                        <label for="role" class="block text-xs font-semibold text-espresso-800 mb-1.5">
                                            Rolünüz <span class="text-roseDust-500">*</span>
                                        </label>
                                        <select id="role" name="role" required
                                            class="w-full px-3.5 py-2.5 text-sm rounded-xl bg-cream-50 border border-cream-300 text-espresso-900 focus:outline-none focus:border-roseDust-500 focus:ring-2 focus:ring-roseDust-500/20 transition-all">
                                            <option value="">Seçiniz</option>
                                            <option value="Dikiş Öğrenmek İstiyorum">Dikiş Öğrenmek İstiyorum</option>
                                            <option value="Dikiş Becerimi Paylaşmak İstiyorum">Dikiş Becerimi Paylaşmak İstiyorum</option>
                                            <option value="Hem Öğrenmek Hem Paylaşmak İstiyorum">Hem Öğrenmek Hem Paylaşmak İstiyorum</option>
                                        </select>
                                        <p id="error-role" class="hidden text-[11px] text-red-600 font-medium mt-1">Lütfen katılım rolünüzü seçiniz.</p>
                                    </div>
                                </div>

                                <!-- Satır 3: Dikişle İlgili İlginiz (8 beceri seçeneği) -->
                                <div>
                                    <label for="skillInterest" class="block text-xs font-semibold text-espresso-800 mb-1.5">
                                        Dikişle İlgili İlginiz
                                    </label>
                                    <select id="skillInterest" name="skillInterest"
                                        class="w-full px-3.5 py-2.5 text-sm rounded-xl bg-cream-50 border border-cream-300 text-espresso-900 focus:outline-none focus:border-roseDust-500 focus:ring-2 focus:ring-roseDust-500/20 transition-all">
                                        <option value="">Seçiniz</option>
                                        <option value="Temel Dikiş">Temel Dikiş</option>
                                        <option value="Makine Kullanımı">Makine Kullanımı</option>
                                        <option value="Paça Kısaltma">Paça Kısaltma</option>
                                        <option value="Sökük ve Tamir">Sökük ve Tamir</option>
                                        <option value="Kalıp Hazırlama">Kalıp Hazırlama</option>
                                        <option value="Fermuar Dikimi">Fermuar Dikimi</option>
                                        <option value="Nakış">Nakış</option>
                                        <option value="Geri Dönüşüm">Geri Dönüşüm</option>
                                    </select>
                                </div>

                                <!-- Satır 4: Kısaca kendinizden bahseder misiniz? -->
                                <div>
                                    <label for="bio" class="block text-xs font-semibold text-espresso-800 mb-1.5">
                                        Kısaca kendinizden bahseder misiniz?
                                    </label>
                                    <textarea id="bio" name="bio" rows="3" placeholder="Dikişle ilgili deneyiminiz, ilgi alanlarınız..."
                                        class="w-full px-3.5 py-2.5 text-sm rounded-xl bg-cream-50 border border-cream-300 text-espresso-900 placeholder-espresso-400/70 focus:outline-none focus:border-roseDust-500 focus:ring-2 focus:ring-roseDust-500/20 transition-all resize-y"></textarea>
                                </div>

                                <!-- Gönder Butonu -->
                                <div class="pt-1">
                                    <button type="submit" class="w-full py-3.5 px-6 rounded-xl bg-roseDust-500 hover:bg-roseDust-600 text-white font-semibold text-sm sm:text-base shadow-soft transition-all duration-200 flex items-center justify-center gap-2 cursor-pointer">
                                        <span class="text-blush-100">♥</span>
                                        <span>Gönder</span>
                                    </button>
                                </div>
                            </form>
                        </div>

                        <!-- SAĞ KOLON (3 birim): Neden Katılmalısınız? Kartı -->
                        <div class="lg:col-span-3">
                            <div class="relative rounded-2xl bg-blush-200/75 border border-blush-300 p-6 space-y-4 overflow-hidden">
                                <h3 class="font-serif text-xl font-bold text-roseDust-600">
                                    Neden Katılmalısınız?
                                </h3>

                                <ul class="space-y-3 text-sm text-espresso-800">
                                    <li class="flex items-start gap-2.5">
                                        <span class="text-roseDust-500 text-sm mt-0.5">♥</span>
                                        <span>Yeni beceriler öğrenin</span>
                                    </li>
                                    <li class="flex items-start gap-2.5">
                                        <span class="text-roseDust-500 text-sm mt-0.5">♥</span>
                                        <span>Becerinizi paylaşarak başkalarına ilham olun</span>
                                    </li>
                                    <li class="flex items-start gap-2.5">
                                        <span class="text-roseDust-500 text-sm mt-0.5">♥</span>
                                        <span>Komşularınızla bağ kurun</span>
                                    </li>
                                    <li class="flex items-start gap-2.5">
                                        <span class="text-roseDust-500 text-sm mt-0.5">♥</span>
                                        <span>Birlikte üretmenin keyfini yaşayın</span>
                                    </li>
                                    <li class="flex items-start gap-2.5">
                                        <span class="text-roseDust-500 text-sm mt-0.5">♥</span>
                                        <span>Sosyal sorumluluk kapsamında katkı sağlayın</span>
                                    </li>
                                </ul>

                                <!-- Sağ Alt: Dikişli Kumaş Kalp ve İğne İllüstrasyonu SVG -->
                                <div class="pt-3 flex justify-end">
                                    <svg viewBox="0 0 110 90" class="w-24 h-20" xmlns="http://www.w3.org/2000/svg">
                                        <!-- Kumaş Kalp -->
                                        <path d="M52 76 C52 76 16 52 16 30 C16 18 25 10 36 10 C43 10 49 14 52 20 C55 14 61 10 68 10 C79 10 88 18 88 30 C88 52 52 76 52 76 Z" fill="#E3A3A7" stroke="#A35C61" stroke-width="1.5"/>
                                        <!-- Kalp İçi Beyaz El Dikişi İzi -->
                                        <path d="M52 70 C52 70 21 49 21 30 C21 21 28 15 36 15 C42 15 48 19 52 25 C56 19 62 15 68 15 C76 15 83 21 83 30 C83 49 52 70 52 70 Z" fill="none" stroke="#FAF5F0" stroke-width="1.4" stroke-dasharray="4 3"/>
                                        <!-- Kalbe Saplı Dikiş İğnesi -->
                                        <line x1="96" y1="8" x2="62" y2="52" stroke="#6B534B" stroke-width="2" stroke-linecap="round"/>
                                        <path d="M96 8 C105 18 102 35 86 42" fill="none" stroke="#8E756D" stroke-width="1"/>
                                    </svg>
                                </div>
                            </div>
                        </div>

                    </div>
                </div>

            </div>
        </section>
    </main>

    <!-- ==================== 7. ALT BİLGİ / FOOTER (#iletisim) ==================== -->
    <footer id="iletisim" class="bg-roseDust-500 text-cream-50 relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 lg:py-14 relative z-10">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-12 gap-8 lg:gap-6 items-start">
                
                <!-- Kolon 1 (4 birim): Yuvarlak Logo, Marka İsmi, Slogan ve Sosyal İkonlar -->
                <div class="lg:col-span-4 flex items-start gap-4">
                    <!-- Yuvarlak Dikiş Logosu -->
                    <div class="w-20 h-20 shrink-0 rounded-full bg-cream-50 p-1 shadow-md">
                        <svg viewBox="0 0 160 160" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
                            <circle cx="80" cy="80" r="76" fill="#FAF5F0" stroke="#B89B92" stroke-width="1.5"/>
                            <circle cx="80" cy="80" r="71" fill="none" stroke="#A35C61" stroke-width="0.9" stroke-dasharray="4 3"/>
                            <rect x="91" y="24" width="12" height="14" rx="1.5" fill="#C48488"/>
                            <rect x="89" y="22" width="16" height="2.5" rx="1" fill="#4A352F"/>
                            <rect x="89" y="38" width="16" height="2.5" rx="1" fill="#4A352F"/>
                            <path d="M48 73 L112 73 L112 77 L48 77 Z" fill="#3D2A24"/>
                            <path d="M96 73 L96 47 C96 41 91 39 83 39 L61 39 C55 39 53 43 53 49 L53 56 L61 56 L61 48 L82 48 L82 73 Z" fill="#3D2A24"/>
                            <circle cx="105" cy="52" r="8" fill="none" stroke="#3D2A24" stroke-width="2.5"/>
                            <text x="80" y="102" font-family="'Playfair Display', serif" font-size="27" font-weight="700" fill="#3D2A24" text-anchor="middle">Dikiş</text>
                            <text x="80" y="121" font-family="'Plus Jakarta Sans', sans-serif" font-size="6.4" font-weight="600" fill="#6B534B" text-anchor="middle" letter-spacing="1.4">EMEK • TASARIM • ÖZEN</text>
                            <rect x="74" y="132" width="12" height="15" rx="1.5" fill="#C48488"/>
                        </svg>
                    </div>

                    <div class="space-y-2.5">
                        <h3 class="font-serif text-lg font-bold text-white leading-snug">
                            Mahallede Beceri Paylaşımı - Dikiş Atölyesi
                        </h3>
                        <p class="text-xs sm:text-sm text-blush-100">
                            Birlikte öğreniyor, birlikte üretiyoruz.
                        </p>

                        <!-- Sosyal Medya İkonları (Facebook, Instagram, WhatsApp) -->
                        <div class="flex items-center gap-2.5 pt-1">
                            <a href="#iletisim" aria-label="Facebook" class="w-9 h-9 rounded-full bg-white text-roseDust-500 hover:bg-blush-100 flex items-center justify-center transition-colors shadow-xs">
                                <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M14 13.5h2.5l1-4H14v-2c0-1.03 0-2 2-2h1.5V2.14c-.326-.043-1.557-.14-2.857-.14C11.928 2 10 3.657 10 6.7v2.8H7v4h3V22h4v-8.5z"/></svg>
                            </a>
                            <a href="#iletisim" aria-label="Instagram" class="w-9 h-9 rounded-full bg-white text-roseDust-500 hover:bg-blush-100 flex items-center justify-center transition-colors shadow-xs">
                                <i data-lucide="instagram" class="w-4 h-4"></i>
                            </a>
                            <a href="#iletisim" aria-label="WhatsApp" class="w-9 h-9 rounded-full bg-white text-roseDust-500 hover:bg-blush-100 flex items-center justify-center transition-colors shadow-xs">
                                <i data-lucide="message-circle" class="w-4 h-4"></i>
                            </a>
                        </div>
                    </div>
                </div>

                <!-- Kolon 2 (2 birim): Hızlı Linkler -->
                <div class="lg:col-span-2 space-y-3">
                    <h4 class="font-serif text-base font-bold text-white">Hızlı Linkler</h4>
                    <ul class="space-y-2 text-xs sm:text-sm text-blush-100">
                        <li><a href="#ana-sayfa" class="hover:text-white hover:underline">Ana Sayfa</a></li>
                        <li><a href="#hakkimizda" class="hover:text-white hover:underline">Hakkımızda</a></li>
                        <li><a href="#beceriler" class="hover:text-white hover:underline">Beceriler</a></li>
                        <li><a href="#etkinlikler" class="hover:text-white hover:underline">Etkinlikler</a></li>
                        <li><a href="#iletisim" class="hover:text-white hover:underline">İletişim</a></li>
                    </ul>
                </div>

                <!-- Kolon 3 (3 birim): Becerilerimiz -->
                <div class="lg:col-span-3 space-y-3">
                    <h4 class="font-serif text-base font-bold text-white">Becerilerimiz</h4>
                    <ul class="space-y-2 text-xs sm:text-sm text-blush-100">
                        <li><button onclick="selectSkillAndScroll('Temel Dikiş')" class="hover:text-white hover:underline text-left">Temel Dikiş</button></li>
                        <li><button onclick="selectSkillAndScroll('Kalıp Hazırlama')" class="hover:text-white hover:underline text-left">Kalıp Hazırlama</button></li>
                        <li><button onclick="selectSkillAndScroll('Makine Kullanımı')" class="hover:text-white hover:underline text-left">Makine Dikişi</button></li>
                        <li><button onclick="selectSkillAndScroll('Nakış')" class="hover:text-white hover:underline text-left">Nakış</button></li>
                        <li><button onclick="selectSkillAndScroll('Geri Dönüşüm')" class="hover:text-white hover:underline text-left">Geri Dönüşüm</button></li>
                    </ul>
                </div>

                <!-- Kolon 4 (3 birim): İletişim Bilgileri & İğne-Kalp Çizgisi -->
                <div class="lg:col-span-3 space-y-3 relative">
                    <h4 class="font-serif text-base font-bold text-white">İletişim</h4>
                    <ul class="space-y-2.5 text-xs sm:text-sm text-blush-100">
                        <li class="flex items-center gap-2.5">
                            <i data-lucide="mail" class="w-4 h-4 text-blush-200 shrink-0"></i>
                            <a href="mailto:dikis.atolyesi@gmail.com" class="hover:text-white hover:underline">dikis.atolyesi@gmail.com</a>
                        </li>
                        <li class="flex items-center gap-2.5">
                            <i data-lucide="phone" class="w-4 h-4 text-blush-200 shrink-0"></i>
                            <span>5XX XXX XX XX</span>
                        </li>
                        <li class="flex items-center gap-2.5">
                            <i data-lucide="map-pin" class="w-4 h-4 text-blush-200 shrink-0"></i>
                            <span>Mahallemizde, Hep Birlikte</span>
                        </li>
                    </ul>

                    <!-- Sağ Alt Dekoratif İğne ve Kalp İplik İllüstrasyonu -->
                    <svg viewBox="0 0 130 95" class="w-28 h-20 absolute -bottom-6 right-0 opacity-45 pointer-events-none" xmlns="http://www.w3.org/2000/svg">
                        <path d="M55 78 C55 78 18 52 18 32 C18 20 28 13 38 13 C46 13 52 18 55 24 C58 18 64 13 72 13 C82 13 92 20 92 32 C92 52 55 78 55 78 Z" fill="none" stroke="#FAF5F0" stroke-width="1.5"/>
                        <line x1="115" y1="25" x2="72" y2="75" stroke="#FAF5F0" stroke-width="1.6" stroke-linecap="round"/>
                        <path d="M112 28 Q125 45 95 65" fill="none" stroke="#FAF5F0" stroke-width="1" stroke-dasharray="3 2"/>
                    </svg>
                </div>

            </div>
        </div>

        <!-- Alt Telif Hakkı ve Eğitim Amaçlı Bilgilendirme Şeridi -->
        <div class="bg-roseDust-600/90 border-t border-white/15 py-4 px-4 text-center space-y-1">
            <p class="text-xs sm:text-sm text-cream-50 font-medium">
                © 2024 Mahallede Beceri Paylaşımı - Dikiş Atölyesi. Tüm hakları saklıdır.
            </p>
            <p class="text-[11px] text-blush-200/90 max-w-3xl mx-auto">
                Not: Bu web uygulaması mahalle dayanışması ve eğitim amaçlı hazırlanmıştır. Form kayıtları yalnızca tarayıcınızın yerel depolama alanında (localStorage) saklanır.
            </p>
        </div>
    </footer>

    <!-- JAVASCRIPT UYGULAMA MANTIĞI -->
    <script>
        // PDF'deki 8 Beceri Başlığı ve Detayları
        const SEWING_SKILLS = [
            {
                title: 'Temel Dikiş',
                level: 'Başlangıç',
                icon: 'needle',
                customIcon: 'sparkles',
                desc: 'Elde teyel, ilik açma, düğme dikme ve temel dikiş teknikleriyle ilk adımı atın.'
            },
            {
                title: 'Makine Kullanımı',
                level: 'Başlangıç',
                icon: 'cog',
                customIcon: 'settings-2',
                desc: 'Ev tipi dikiş makinelerinde masura sarma, üst iplik takma ve düz/zikzak dikiş ayarları.'
            },
            {
                title: 'Paça Kısaltma',
                level: 'Pratik',
                icon: 'scissors',
                customIcon: 'scissors',
                desc: 'Pantolon ve etek boylarını ölçüsüne uygun, düzgün ve görünmez dikişle kısaltma.'
            },
            {
                title: 'Sökük ve Tamir',
                level: 'Pratik',
                icon: 'bandage',
                customIcon: 'heart-handshake',
                desc: 'Yırtık onarımı, yama teknikleri ve sevdiğiniz kıyafetleri yeniden kullanılabilir hale getirme.'
            },
            {
                title: 'Kalıp Hazırlama',
                level: 'Orta Seviye',
                icon: 'ruler',
                customIcon: 'ruler',
                desc: 'Beden ölçüsü alma, temel kalıp çıkarma ve kumaş üzerine doğru yerleştirme yöntemleri.'
            },
            {
                title: 'Fermuar Dikimi',
                level: 'Orta Seviye',
                icon: 'arrow-up-down',
                customIcon: 'sliders-vertical',
                desc: 'Gizli fermuar ve klasik fermuar ayaklarıyla etek, pantolon ve çantalara temiz montaj.'
            },
            {
                title: 'Nakış',
                level: 'Yaratıcı',
                icon: 'flower-2',
                customIcon: 'flower-2',
                desc: 'Kumaş yüzeyine el nakışı motifleri, çiçek işlemeleri ve dekoratif dikiş süslemeleri.'
            },
            {
                title: 'Geri Dönüşüm',
                level: 'Sürdürülebilir',
                icon: 'recycle',
                customIcon: 'recycle',
                desc: 'Kullanılmayan tekstil ürünlerinden bez çanta, mutfak önlüğü ve ev aksesuarları üretimi.'
            }
        ];

        const STORAGE_KEY = 'mahalle_dikis_kayitlar';

        // Sayfa Yüklendiğinde Başlat
        document.addEventListener('DOMContentLoaded', () => {
            renderSkillsGrid();
            renderSavedEntries();
            setupMobileMenu();
            setupScrollSpy();
            lucide.createIcons();
        });

        // 1. 8 Beceri Kartını Oluştur
        function renderSkillsGrid() {
            const grid = document.getElementById('skills-grid');
            if (!grid) return;

            grid.innerHTML = SEWING_SKILLS.map(skill => `
                <div class="rounded-2xl bg-cream-100/90 hover:bg-blush-100/80 border border-cream-300 hover:border-roseDust-400/50 p-5 shadow-card flex flex-col justify-between transition-all duration-200 group">
                    <div class="space-y-3">
                        <div class="flex items-center justify-between">
                            <div class="w-10 h-10 rounded-xl bg-blush-200 text-roseDust-600 flex items-center justify-center group-hover:bg-roseDust-500 group-hover:text-white transition-colors">
                                <i data-lucide="${skill.customIcon}" class="w-5 h-5"></i>
                            </div>
                            <span class="px-2.5 py-0.5 rounded-full bg-cream-50 border border-cream-300 text-[11px] font-semibold text-espresso-600">
                                ${skill.level}
                            </span>
                        </div>
                        <h3 class="font-serif text-lg font-bold text-espresso-900">
                            ${skill.title}
                        </h3>
                        <p class="text-xs sm:text-sm text-espresso-600 leading-relaxed">
                            ${skill.desc}
                        </p>
                    </div>

                    <div class="pt-4 mt-4 border-t border-cream-200/80">
                        <button type="button" onclick="selectSkillAndScroll('${skill.title}')"
                            class="w-full py-2 px-3 rounded-lg bg-cream-50 hover:bg-roseDust-500 text-espresso-800 hover:text-white border border-cream-300 hover:border-roseDust-500 text-xs font-semibold transition-all flex items-center justify-center gap-1.5">
                            <span>Bu Beceriyi Seç</span>
                            <i data-lucide="arrow-down-right" class="w-3.5 h-3.5"></i>
                        </button>
                    </div>
                </div>
            `).join('');
        }

        // 2. Kartlardan Rol veya Beceri Seçip Forma Yumuşak Kaydırma
        function selectRoleAndScroll(roleValue) {
            const roleSelect = document.getElementById('role');
            if (roleSelect) {
                roleSelect.value = roleValue;
                clearFieldError('role');
            }
            scrollToForm();
        }

        function selectSkillAndScroll(skillValue) {
            const skillSelect = document.getElementById('skillInterest');
            if (skillSelect) {
                skillSelect.value = skillValue;
            }
            scrollToForm();
        }

        function scrollToForm() {
            const formSection = document.getElementById('katilim-formu');
            if (formSection) {
                formSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
                setTimeout(() => {
                    const nameInput = document.getElementById('fullName');
                    if (nameInput && !nameInput.value.trim()) nameInput.focus();
                }, 600);
            }
        }

        // 3. Form Doğrulama ve localStorage Kayıt İşlemi
        const joinForm = document.getElementById('join-workshop-form');
        joinForm.addEventListener('submit', function(e) {
            e.preventDefault();

            const fullNameInput = document.getElementById('fullName');
            const emailInput = document.getElementById('email');
            const phoneInput = document.getElementById('phone');
            const ageInput = document.getElementById('ageRange');
            const neighborhoodInput = document.getElementById('neighborhood');
            const roleInput = document.getElementById('role');
            const skillInput = document.getElementById('skillInterest');
            const bioInput = document.getElementById('bio');

            const fullName = fullNameInput.value.trim();
            const email = emailInput.value.trim();
            const role = roleInput.value.trim();

            let isValid = true;
            clearAllFormErrors();

            // Zorunlu Alan 1: Adınız Soyadınız
            if (!fullName) {
                showFieldError('fullName');
                isValid = false;
            }

            // Opsiyonel E-posta format kontrolü
            if (email && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
                showFieldError('email');
                isValid = false;
            }

            // Zorunlu Alan 2: Rolünüz
            if (!role) {
                showFieldError('role');
                isValid = false;
            }

            if (!isValid) {
                const errBanner = document.getElementById('form-error-banner');
                errBanner.classList.remove('hidden');
                errBanner.scrollIntoView({ behavior: 'smooth', block: 'center' });
                return;
            }

            // Geçerli kaydı oluştur
            const newEntry = {
                id: 'kayit-' + Date.now(),
                fullName: fullName,
                email: email || 'Belirtilmedi',
                phone: phoneInput.value.trim() || 'Belirtilmedi',
                ageRange: ageInput.value || 'Belirtilmedi',
                neighborhood: neighborhoodInput.value.trim() || 'Mahallemiz',
                role: role,
                skillInterest: skillInput.value || 'Genel Dikiş Atölyesi',
                bio: bioInput.value.trim(),
                createdAt: new Date().toLocaleDateString('tr-TR', {
                    day: '2-digit',
                    month: 'long',
                    year: 'numeric',
                    hour: '2-digit',
                    minute: '2-digit'
                })
            };

            // localStorage'a kaydet
            const existing = getSavedEntries();
            existing.unshift(newEntry);
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(existing));
            } catch (err) {
                console.warn('Tarayıcı hafızasına kayıt yapılamadı:', err);
            }

            // Teşekkür mesajını göster
            const successBanner = document.getElementById('form-success-banner');
            const successText = document.getElementById('form-success-text');
            successText.textContent = `Sevgili ${fullName}, "${role}" rolüyle (${newEntry.skillInterest}) başvurunuz tarayıcı hafızasına başarıyla kaydedildi. Komşularımızla birlikte üretmek için sabırsızlanıyoruz!`;
            successBanner.classList.remove('hidden');
            successBanner.scrollIntoView({ behavior: 'smooth', block: 'center' });

            // Formu sıfırla ve kayıt listesini güncelle
            joinForm.reset();
            renderSavedEntries();
            lucide.createIcons();
        });

        function showFieldError(fieldId) {
            const input = document.getElementById(fieldId);
            const errText = document.getElementById('error-' + fieldId);
            if (input) {
                input.classList.add('border-red-500', 'bg-red-50/40');
            }
            if (errText) {
                errText.classList.remove('hidden');
            }
        }

        function clearFieldError(fieldId) {
            const input = document.getElementById(fieldId);
            const errText = document.getElementById('error-' + fieldId);
            if (input) {
                input.classList.remove('border-red-500', 'bg-red-50/40');
            }
            if (errText) {
                errText.classList.add('hidden');
            }
        }

        function clearAllFormErrors() {
            ['fullName', 'email', 'role'].forEach(clearFieldError);
            document.getElementById('form-error-banner').classList.add('hidden');
        }

        // Anlık hata temizleme
        ['fullName', 'email', 'role'].forEach(id => {
            const el = document.getElementById(id);
            if (el) {
                el.addEventListener('input', () => clearFieldError(id));
                el.addEventListener('change', () => clearFieldError(id));
            }
        });

        // 4. Tarayıcıdaki Kayıtları Listeleme ve Silme
        function getSavedEntries() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                return raw ? JSON.parse(raw) : [];
            } catch (e) {
                return [];
            }
        }

        function renderSavedEntries() {
            const entries = getSavedEntries();
            const badge = document.getElementById('saved-count-badge');
            const list = document.getElementById('saved-entries-list');

            if (badge) badge.textContent = entries.length;
            if (!list) return;

            if (entries.length === 0) {
                list.innerHTML = `
                    <p class="text-[11px] italic text-espresso-400 py-1">
                        Henüz kayıtlı bir başvurunuz bulunmuyor.
                    </p>
                `;
                return;
            }

            list.innerHTML = entries.map(item => `
                <div class="p-2.5 rounded-xl bg-blush-50 border border-blush-200 flex items-start justify-between gap-2 text-xs">
                    <div class="min-w-0">
                        <p class="font-bold text-espresso-900 truncate">${escapeHTML(item.fullName)}</p>
                        <p class="text-[11px] text-roseDust-600 font-medium truncate">${escapeHTML(item.role)}</p>
                        <p class="text-[10px] text-espresso-400 mt-0.5">${escapeHTML(item.skillInterest)} · ${escapeHTML(item.createdAt)}</p>
                    </div>
                    <button type="button" onclick="deleteEntry('${item.id}')" title="Kaydı Sil" class="text-espresso-400 hover:text-red-600 p-1 shrink-0">
                        <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                    </button>
                </div>
            `).join('');
            lucide.createIcons();
        }

        function deleteEntry(id) {
            const updated = getSavedEntries().filter(item => item.id !== id);
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(updated));
            } catch (e) {}
            renderSavedEntries();
        }

        // 5. Mobil Menü & Aktif Bölüm Takibi (ScrollSpy)
        function setupMobileMenu() {
            const btn = document.getElementById('mobile-menu-btn');
            const menu = document.getElementById('mobile-menu');
            if (!btn || !menu) return;

            btn.addEventListener('click', () => {
                menu.classList.toggle('hidden');
            });

            document.querySelectorAll('.mobile-nav-link').forEach(link => {
                link.addEventListener('click', () => {
                    menu.classList.add('hidden');
                });
            });
        }

        function setupScrollSpy() {
            const sections = ['ana-sayfa', 'hakkimizda', 'beceriler', 'etkinlikler', 'iletisim'];
            const navLinks = document.querySelectorAll('.nav-link');

            window.addEventListener('scroll', () => {
                let current = 'ana-sayfa';
                const scrollPos = window.scrollY + 140;

                sections.forEach(id => {
                    const sec = document.getElementById(id);
                    if (sec && sec.offsetTop <= scrollPos) {
                        current = id;
                    }
                });

                navLinks.forEach(link => {
                    link.classList.remove('active');
                    if (link.getAttribute('href') === '#' + current) {
                        link.classList.add('active');
                    }
                });
            });
        }

        function escapeHTML(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }
    </script>
</body>
</html>
