<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Panrita Math — Komposisi Fungsi SMA Kelas XI</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Plus Jakarta Sans & Lora -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,600;0,700;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <!-- Font Awesome untuk Ikon -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
            serif: ['"Lora"', 'serif'],
          },
          colors: {
            laut: {
              950: '#041424',
              900: '#08233E',
              800: '#0E375E',
              700: '#164E82',
              600: '#1E69AD',
              100: '#E6F1FA',
            },
            pinisi: {
              gold: '#E5A93B',
              amber: '#C8841B',
              cream: '#FDF8EE',
              sand: '#F5EBD6',
              wood: '#5C3A21',
            }
          }
        }
      }
    }
  </script>

  <style>
    /* Animasi lembut untuk ombak & perahu Pinisi */
    @keyframes floatBoat {
      0%, 100% { transform: translateY(0px) rotate(-1.5deg); }
      50% { transform: translateY(-7px) rotate(1.5deg); }
    }
    @keyframes waveSlide {
      0% { transform: translateX(0); }
      100% { transform: translateX(-50%); }
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-boat {
      animation: floatBoat 4s ease-in-out infinite;
    }
    .animate-fade-in {
      animation: fadeIn 0.35s ease-out forwards;
    }
    /* Custom scrollbar ramah mobile */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #F5EBD6;
    }
    ::-webkit-scrollbar-thumb {
      background: #0E375E;
      border-radius: 9999px;
    }
    .math-badge {
      font-family: 'Cambria Math', 'Lora', serif;
      letter-spacing: 0.02em;
    }
  </style>
</head>
<body class="bg-pinisi-cream text-slate-800 font-sans antialiased selection:bg-pinisi-gold selection:text-laut-950 min-h-screen flex flex-col">

  <!-- ==================== TOAST NOTIFICATION (Pengganti alert) ==================== -->
  <div id="toastBox" class="fixed top-4 left-1/2 -translate-x-1/2 z-50 hidden max-w-sm w-[92%] bg-laut-900 text-white px-4 py-3 rounded-2xl shadow-2xl border border-pinisi-gold/50 flex items-center gap-3 transition-all">
    <i id="toastIcon" class="fa-solid fa-circle-info text-pinisi-gold text-lg"></i>
    <p id="toastText" class="text-sm font-medium leading-snug"></p>
  </div>

  <!-- ==================== 1. SPLASH SCREEN / HALAMAN PEMBUKA ==================== -->
  <section id="splashScreen" class="fixed inset-0 z-40 bg-gradient-to-b from-laut-950 via-laut-900 to-laut-800 text-white flex flex-col justify-between items-center p-6 overflow-y-auto">
    <!-- Ornamen Bintang & Lontara halus di latar -->
    <div class="w-full max-w-md flex justify-between items-center pt-2 opacity-80">
      <span class="text-xs uppercase tracking-widest text-pinisi-gold font-bold flex items-center gap-2">
        <i class="fa-solid fa-compass"></i> Kearifan Lokal Bugis-Makassar
      </span>
      <span class="text-xs bg-white/10 px-3 py-1 rounded-full text-pinisi-cream">SMA Kelas XI</span>
    </div>

    <!-- Konten Tengah & Ilustrasi SVG Perahu Pinisi -->
    <div class="w-full max-w-md flex flex-col items-center text-center my-auto py-4">
      <!-- SVG Perahu Pinisi Nusantara -->
      <div class="w-72 sm:w-80 h-56 relative flex items-center justify-center mb-4">
        <svg viewBox="0 0 360 250" class="w-full h-full drop-shadow-2xl overflow-visible">
          <!-- Lingkaran Matahari/Bulan Emas di Belakang -->
          <circle cx="180" cy="115" r="78" fill="url(#sunGrad)" opacity="0.22" />
          <circle cx="180" cy="115" r="56" fill="url(#sunGrad)" opacity="0.35" />
          <defs>
            <linearGradient id="sunGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#F6C86E"/>
              <stop offset="100%" stop-color="#E5A93B" stop-opacity="0"/>
            </linearGradient>
            <linearGradient id="hullGrad" x1="0" y1="0" x2="1" y2="0">
              <stop offset="0%" stop-color="#4A2C16"/>
              <stop offset="50%" stop-color="#784926"/>
              <stop offset="100%" stop-color="#3E2411"/>
            </linearGradient>
            <linearGradient id="sailGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#FFFDF8"/>
              <stop offset="100%" stop-color="#F2DFBA"/>
            </linearGradient>
          </defs>

          <!-- Grup Perahu Pinisi yang Mengapung -->
          <g class="animate-boat" style="transform-origin: 180px 175px;">
            <!-- Tiang Utama & Tiang Depan -->
            <line x1="150" y1="32" x2="150" y2="165" stroke="#E5A93B" stroke-width="4" stroke-linecap="round"/>
            <line x1="215" y1="52" x2="215" y2="165" stroke="#E5A93B" stroke-width="3.5" stroke-linecap="round"/>
            <!-- Anjungan / Cucur Depan Pinisi -->
            <line x1="255" y1="155" x2="318" y2="132" stroke="#784926" stroke-width="4" stroke-linecap="round"/>

            <!-- Layar Belakang (Sombala) -->
            <path d="M 146 42 Q 100 95 104 148 L 146 148 Z" fill="url(#sailGrad)" stroke="#E5A93B" stroke-width="1.5"/>
            <!-- Layar Tengah Utama -->
            <path d="M 154 38 Q 205 88 208 148 L 154 148 Z" fill="url(#sailGrad)" stroke="#E5A93B" stroke-width="1.5"/>
            <!-- Layar Depan -->
            <path d="M 219 56 Q 254 98 256 148 L 219 148 Z" fill="url(#sailGrad)" stroke="#E5A93B" stroke-width="1.5"/>
            <!-- Layar Segitiga Depan (Cocoro) -->
            <path d="M 219 62 L 308 133 L 258 145 Z" fill="#FDF8EE" opacity="0.92" stroke="#E5A93B" stroke-width="1.2"/>
            <path d="M 154 44 L 212 75 L 154 90 Z" fill="#E5A93B" opacity="0.9"/>

            <!-- Bendera Kecil di Puncak Tiang -->
            <path d="M 150 26 L 168 31 L 150 36 Z" fill="#D9381E"/>
            <path d="M 215 46 L 230 50 L 215 54 Z" fill="#E5A93B"/>

            <!-- Badan Lambung Perahu Pinisi -->
            <path d="M 82 152 Q 180 164 278 148 L 254 182 Q 180 190 104 182 Z" fill="url(#hullGrad)" stroke="#E5A93B" stroke-width="1.5"/>
            <!-- Garis Aksen Emas pada Lambung -->
            <path d="M 90 162 Q 180 173 270 159" fill="none" stroke="#E5A93B" stroke-width="2"/>
            <!-- Rumah Geladak -->
            <rect x="115" y="142" width="44" height="12" rx="3" fill="#5C3A21" stroke="#E5A93B" stroke-width="1"/>
          </g>

          <!-- Ombak Laut Berlapis -->
          <path d="M 15 188 Q 55 178 95 188 T 175 188 T 255 188 T 345 188 L 345 225 L 15 225 Z" fill="#164E82" opacity="0.85"/>
          <path d="M 10 200 Q 50 190 90 200 T 170 200 T 250 200 T 350 200 L 350 235 L 10 235 Z" fill="#0E375E"/>
          <path d="M 35 212 Q 85 204 135 212 T 235 212 T 325 212" fill="none" stroke="#60A5FA" stroke-width="2" stroke-linecap="round" opacity="0.5"/>
        </svg>
      </div>

      <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-pinisi-gold/20 border border-pinisi-gold/40 text-pinisi-gold text-xs font-semibold mb-3">
        <span>(f ∘ g)(x) = f(g(x))</span>
        <span>•</span>
        <span>Matematika Fase F</span>
      </div>

      <h1 class="font-serif text-4xl sm:text-5xl font-bold tracking-tight text-white mb-2">
        Panrita <span class="text-pinisi-gold">Math</span>
      </h1>
      <p class="text-pinisi-sand/90 text-sm sm:text-base max-w-sm leading-relaxed mb-7">
        Eksplorasi Komposisi Fungsi Bersama Perahu Pinisi — Matematika SMA Kelas XI
      </p>

      <button onclick="enterApp()" class="w-full max-w-xs py-4 px-6 bg-gradient-to-r from-pinisi-gold to-pinisi-amber hover:brightness-110 active:scale-95 text-laut-950 font-extrabold text-base rounded-2xl shadow-xl shadow-pinisi-gold/20 flex items-center justify-center gap-3 transition-all cursor-pointer">
        <span>Mulai Berlayar</span>
        <i class="fa-solid fa-sailboat text-lg"></i>
      </button>
    </div>

    <p class="text-[11px] text-slate-400 text-center pb-2">
      Media Pembelajaran Interaktif Berbasis Koding & AI • Filosofi Panrita Lopi
    </p>
  </section>

  <!-- ==================== 2. HEADER & CONTAINER UTAMA APLIKASI ==================== -->
  <div id="mainApp" class="hidden flex-1 flex flex-col max-w-3xl w-full mx-auto bg-pinisi-cream shadow-xl min-h-screen">
    
    <!-- Top Navigation Bar -->
    <header class="sticky top-0 z-30 bg-laut-900 text-white px-4 py-3.5 shadow-md border-b-2 border-pinisi-gold">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-3">
          <button id="backHomeBtn" onclick="navigateTo('home')" class="hidden w-10 h-10 rounded-xl bg-white/10 hover:bg-white/20 active:scale-95 flex items-center justify-center text-pinisi-gold transition">
            <i class="fa-solid fa-arrow-left"></i>
          </button>
          <div class="flex items-center gap-2.5 cursor-pointer" onclick="navigateTo('home')">
            <div class="w-9 h-9 rounded-xl bg-pinisi-gold text-laut-950 flex items-center justify-center font-bold shadow">
              <i class="fa-solid fa-compass text-lg"></i>
            </div>
            <div>
              <h1 class="font-serif font-bold text-lg leading-none text-white">Panrita <span class="text-pinisi-gold">Math</span></h1>
              <p id="headerSubtitle" class="text-[11px] text-pinisi-sand/80 mt-0.5">Komposisi Fungsi • Kelas XI</p>
            </div>
          </div>
        </div>

        <button onclick="showSplash()" title="Halaman Pembuka" class="px-3 py-1.5 rounded-xl bg-laut-800 hover:bg-laut-700 text-xs text-pinisi-sand border border-white/10 flex items-center gap-1.5 transition">
          <i class="fa-solid fa-anchor text-pinisi-gold"></i>
          <span class="hidden sm:inline">Sampul</span>
        </button>
      </div>
    </header>

    <!-- Konten Dinamis Berdasarkan Menu Aktif -->
    <main class="flex-1 p-4 sm:p-6 pb-24">

      <!-- ==================== BERANDA UTAMA (7 MENU) ==================== -->
      <div id="view-home" class="animate-fade-in space-y-5">
        <!-- Banner Sambutan Nakhoda -->
        <div class="bg-gradient-to-br from-laut-900 via-laut-800 to-laut-700 text-white rounded-3xl p-5 shadow-lg relative overflow-hidden border border-pinisi-gold/30">
          <div class="relative z-10">
            <span class="inline-block px-3 py-1 rounded-full bg-pinisi-gold/20 text-pinisi-gold text-xs font-bold mb-2">
              <i class="fa-solid fa-wind mr-1"></i> Filosofi Pelayaran Pinisi
            </span>
            <h2 class="font-serif text-xl sm:text-2xl font-bold leading-snug mb-1.5">
              Selamat Datang, Nakhoda Muda!
            </h2>
            <p class="text-xs sm:text-sm text-pinisi-sand/90 leading-relaxed max-w-lg">
              Pahami alur komposisi fungsi <span class="font-bold text-pinisi-gold math-badge">(f ∘ g)(x) = f(g(x))</span> layaknya perjalanan Perahu Pinisi dari dermaga awal menuju pelabuhan transit hingga pelabuhan tujuan.
            </p>
          </div>
          <i class="fa-solid fa-dharmachakra absolute -right-6 -bottom-6 text-8xl text-white/5 rotate-12"></i>
        </div>

        <!-- Pengingat Konsep Kunci Anti-Miskonsepsi -->
        <div class="bg-amber-50 border-l-4 border-pinisi-amber rounded-2xl p-4 shadow-sm flex items-start gap-3">
          <div class="w-9 h-9 rounded-xl bg-pinisi-gold/20 text-pinisi-wood flex items-center justify-center shrink-0 mt-0.5">
            <i class="fa-solid fa-lightbulb"></i>
          </div>
          <div class="text-xs sm:text-sm text-slate-700 leading-relaxed">
            <strong class="text-laut-900 block mb-0.5">Kunci Kompas Nakhoda (Anti-Miskonsepsi):</strong>
            Pada <span class="font-bold text-laut-800 math-badge">(f ∘ g)(x)</span>, kerjakan fungsi <strong class="text-pinisi-amber">g(x) terlebih dahulu</strong>, lalu hasilnya dimasukkan ke <strong class="text-laut-800">f</strong>. Umumnya <span class="font-bold text-rose-700 math-badge">(f ∘ g)(x) ≠ (g ∘ f)(x)</span>!
          </div>
        </div>

        <!-- Grid 7 Menu Utama -->
        <div>
          <h3 class="text-sm font-bold uppercase tracking-wider text-laut-900 mb-3 flex items-center gap-2">
            <i class="fa-solid fa-map text-pinisi-amber"></i> Peta Eksplorasi (7 Menu Utama)
          </h3>

          <div class="grid grid-cols-2 sm:grid-cols-3 gap-3.5">
            <!-- 1. Materi -->
            <button onclick="navigateTo('materi')" class="group bg-white hover:bg-laut-900 text-left p-4 rounded-2xl shadow-sm hover:shadow-md border border-pinisi-sand transition-all active:scale-95 flex flex-col justify-between">
              <div class="w-11 h-11 rounded-2xl bg-sky-100 text-laut-800 group-hover:bg-pinisi-gold group-hover:text-laut-950 flex items-center justify-center text-xl mb-3 transition">
                <i class="fa-solid fa-book-open"></i>
              </div>
              <div>
                <span class="text-[10px] font-bold uppercase tracking-wider text-pinisi-amber">Menu 1</span>
                <h4 class="font-bold text-base text-laut-900 group-hover:text-white">Materi</h4>
                <p class="text-xs text-slate-500 group-hover:text-pinisi-sand/80 mt-0.5">Konsep & analogi pelayaran Pinisi</p>
              </div>
            </button>

            <!-- 2. Video / Simulasi -->
            <button onclick="navigateTo('simulasi')" class="group bg-white hover:bg-laut-900 text-left p-4 rounded-2xl shadow-sm hover:shadow-md border border-pinisi-sand transition-all active:scale-95 flex flex-col justify-between">
              <div class="w-11 h-11 rounded-2xl bg-amber-100 text-pinisi-wood group-hover:bg-pinisi-gold group-hover:text-laut-950 flex items-center justify-center text-xl mb-3 transition">
                <i class="fa-solid fa-sailboat"></i>
              </div>
              <div>
                <span class="text-[10px] font-bold uppercase tracking-wider text-pinisi-amber">Menu 2</span>
                <h4 class="font-bold text-base text-laut-900 group-hover:text-white">Simulasi</h4>
                <p class="text-xs text-slate-500 group-hover:text-pinisi-sand/80 mt-0.5">Animasi rute (f ∘ g)(x) & (g ∘ f)(x)</p>
              </div>
            </button>

            <!-- 3. LKPD -->
            <button onclick="navigateTo('lkpd')" class="group bg-white hover:bg-laut-900 text-left p-4 rounded-2xl shadow-sm hover:shadow-md border border-pinisi-sand transition-all active:scale-95 flex flex-col justify-between">
              <div class="w-11 h-11 rounded-2xl bg-emerald-100 text-emerald-800 group-hover:bg-pinisi-gold group-hover:text-laut-950 flex items-center justify-center text-xl mb-3 transition">
                <i class="fa-solid fa-file-pen"></i>
              </div>
              <div>
                <span class="text-[10px] font-bold uppercase tracking-wider text-pinisi-amber">Menu 3</span>
                <h4 class="font-bold text-base text-laut-900 group-hover:text-white">LKPD</h4>
                <p class="text-xs text-slate-500 group-hover:text-pinisi-sand/80 mt-0.5">Lembar kerja penemuan terbimbing</p>
              </div>
            </button>

            <!-- 4. GeoGebra / Grafik -->
            <button onclick="navigateTo('geogebra')" class="group bg-white hover:bg-laut-900 text-left p-4 rounded-2xl shadow-sm hover:shadow-md border border-pinisi-sand transition-all active:scale-95 flex flex-col justify-between">
              <div class="w-11 h-11 rounded-2xl bg-indigo-100 text-indigo-800 group-hover:bg-pinisi-gold group-hover:text-laut-950 flex items-center justify-center text-xl mb-3 transition">
                <i class="fa-solid fa-chart-line"></i>
              </div>
              <div>
                <span class="text-[10px] font-bold uppercase tracking-wider text-pinisi-amber">Menu 4</span>
                <h4 class="font-bold text-base text-laut-900 group-hover:text-white">GeoGebra</h4>
                <p class="text-xs text-slate-500 group-hover:text-pinisi-sand/80 mt-0.5">Eksplorasi grafik Kartesius interaktif</p>
              </div>
            </button>

            <!-- 5. AI Nara -->
            <button onclick="navigateTo('ainara')" class="group bg-white hover:bg-laut-900 text-left p-4 rounded-2xl shadow-sm hover:shadow-md border border-pinisi-sand transition-all active:scale-95 flex flex-col justify-between">
              <div class="w-11 h-11 rounded-2xl bg-purple-100 text-purple-800 group-hover:bg-pinisi-gold group-hover:text-laut-950 flex items-center justify-center text-xl mb-3 transition">
                <i class="fa-solid fa-robot"></i>
              </div>
              <div>
                <span class="text-[10px] font-bold uppercase tracking-wider text-pinisi-amber">Menu 5</span>
                <h4 class="font-bold text-base text-laut-900 group-hover:text-white">AI Nara</h4>
                <p class="text-xs text-slate-500 group-hover:text-pinisi-sand/80 mt-0.5">Asisten virtual pemandu belajar</p>
              </div>
            </button>

            <!-- 6. Games -->
            <button onclick="navigateTo('games')" class="group bg-white hover:bg-laut-900 text-left p-4 rounded-2xl shadow-sm hover:shadow-md border border-pinisi-sand transition-all active:scale-95 flex flex-col justify-between">
              <div class="w-11 h-11 rounded-2xl bg-rose-100 text-rose-800 group-hover:bg-pinisi-gold group-hover:text-laut-950 flex items-center justify-center text-xl mb-3 transition">
                <i class="fa-solid fa-gamepad"></i>
              </div>
              <div>
                <span class="text-[10px] font-bold uppercase tracking-wider text-pinisi-amber">Menu 6</span>
                <h4 class="font-bold text-base text-laut-900 group-hover:text-white">Games</h4>
                <p class="text-xs text-slate-500 group-hover:text-pinisi-sand/80 mt-0.5">Petualangan Nakhoda Pinisi</p>
              </div>
            </button>

            <!-- 7. Latihan -->
            <button onclick="navigateTo('latihan')" class="col-span-2 sm:col-span-3 group bg-gradient-to-r from-laut-900 to-laut-800 hover:from-laut-800 hover:to-laut-700 text-white text-left p-4 rounded-2xl shadow-md border border-pinisi-gold/40 transition-all active:scale-98 flex items-center justify-between">
              <div class="flex items-center gap-3.5">
                <div class="w-12 h-12 rounded-2xl bg-pinisi-gold text-laut-950 flex items-center justify-center text-xl shrink-0">
                  <i class="fa-solid fa-clipboard-check"></i>
                </div>
                <div>
                  <span class="text-[10px] font-bold uppercase tracking-wider text-pinisi-gold">Menu 7 • Evaluasi C3–C4</span>
                  <h4 class="font-bold text-base">Latihan Soal Komposisi Fungsi</h4>
                  <p class="text-xs text-pinisi-sand/80">Pilihan Ganda, PG Kompleks, & Benar/Salah dengan pembahasan</p>
                </div>
              </div>
              <i class="fa-solid fa-chevron-right text-pinisi-gold text-lg pr-1"></i>
            </button>
          </div>
        </div>
      </div>

      <!-- ==================== MENU 1: MATERI ==================== -->
      <div id="view-materi" class="hidden animate-fade-in space-y-5">
        <div class="bg-laut-900 text-white rounded-3xl p-5 shadow-md">
          <span class="text-xs font-bold uppercase tracking-wider text-pinisi-gold">Menu 1 • Konsep Dasar</span>
          <h2 class="font-serif text-2xl font-bold mt-1">Memahami Komposisi Fungsi</h2>
          <p class="text-xs sm:text-sm text-pinisi-sand/90 mt-1">Analogi Pelayaran Dua Pelabuhan Perahu Pinisi</p>
        </div>

        <!-- Diagram Alur Pelayaran Pinisi -->
        <div class="bg-white rounded-3xl p-5 shadow-sm border border-pinisi-sand space-y-4">
          <h3 class="font-bold text-laut-900 text-base flex items-center gap-2">
            <i class="fa-solid fa-route text-pinisi-amber"></i> 1. Analogi Perjalanan Perahu Pinisi
          </h3>
          <p class="text-sm text-slate-700 leading-relaxed">
            Bayangkan sebuah <strong>Perahu Pinisi</strong> berangkat membawa muatan awal <span class="font-bold text-laut-800">x</span> dan harus singgah di <strong>dua pelabuhan berurutan</strong> sebelum mencapai tujuan akhir:
          </p>

          <!-- Visual Kotak Alur -->
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-center">
            <div class="bg-pinisi-cream border border-pinisi-sand rounded-2xl p-3.5">
              <div class="w-9 h-9 mx-auto rounded-full bg-laut-900 text-pinisi-gold flex items-center justify-center font-bold mb-2">x</div>
              <h4 class="font-bold text-xs uppercase text-laut-900">Dermaga Awal</h4>
              <p class="text-xs text-slate-600 mt-1">Input awal nilai <strong>x</strong> dimasukkan ke rute pelayaran.</p>
            </div>
            <div class="bg-amber-50 border border-pinisi-gold/50 rounded-2xl p-3.5">
              <div class="w-9 h-9 mx-auto rounded-full bg-pinisi-amber text-white flex items-center justify-center font-bold mb-2">g(x)</div>
              <h4 class="font-bold text-xs uppercase text-pinisi-wood">Pelabuhan 1 (Fungsi g)</h4>
              <p class="text-xs text-slate-600 mt-1">Muatan diolah oleh fungsi <strong>g</strong> menghasilkan <strong>y = g(x)</strong>.</p>
            </div>
            <div class="bg-sky-50 border border-sky-200 rounded-2xl p-3.5">
              <div class="w-9 h-9 mx-auto rounded-full bg-laut-700 text-white flex items-center justify-center font-bold mb-2">f(g(x))</div>
              <h4 class="font-bold text-xs uppercase text-laut-900">Pelabuhan 2 (Fungsi f)</h4>
              <p class="text-xs text-slate-600 mt-1">Hasil <strong>g(x)</strong> diolah lagi oleh <strong>f</strong> menjadi <strong>(f ∘ g)(x)</strong>.</p>
            </div>
          </div>

          <div class="bg-laut-100/70 rounded-2xl p-4 text-sm text-laut-950 space-y-1.5">
            <p class="font-bold">Definisi Matematis:</p>
            <p class="math-badge text-base font-bold text-laut-900">• (f ∘ g)(x) = f(g(x)) <span class="font-sans font-normal text-xs text-slate-600">(g dikerjakan dulu, baru f)</span></p>
            <p class="math-badge text-base font-bold text-laut-900">• (g ∘ f)(x) = g(f(x)) <span class="font-sans font-normal text-xs text-slate-600">(f dikerjakan dulu, baru g)</span></p>
          </div>
        </div>

        <!-- Peringatan Miskonsepsi -->
        <div class="bg-rose-50 border border-rose-200 rounded-3xl p-5 space-y-2.5">
          <h3 class="font-bold text-rose-900 text-base flex items-center gap-2">
            <i class="fa-solid fa-triangle-exclamation text-rose-600"></i> 2. Waspada Miskonsepsi Urutan!
          </h3>
          <p class="text-sm text-slate-700 leading-relaxed">
            Banyak murid mengira <span class="font-bold math-badge">(f ∘ g)(x)</span> berarti menghitung <strong>f(x)</strong> terlebih dahulu karena huruf <strong>f</strong> ditulis di depan. <strong>Itu keliru!</strong>
          </p>
          <p class="text-sm text-slate-700 leading-relaxed">
            Cara membacanya adalah <em>"f bundaran g dari x"</em> atau <strong>f(g(x))</strong>, sehingga fungsi yang paling dekat dengan <strong>x</strong> (yaitu <strong>g</strong>) bekerja lebih dulu. Selain itu, operasi komposisi fungsi <strong>tidak bersifat komutatif</strong>:
          </p>
          <div class="bg-white rounded-xl p-3 text-center font-bold text-rose-800 math-badge border border-rose-200">
            (f ∘ g)(x) ≠ (g ∘ f)(x)
          </div>
        </div>

        <!-- Contoh Soal Langkah demi Langkah -->
        <div class="bg-white rounded-3xl p-5 shadow-sm border border-pinisi-sand space-y-3">
          <h3 class="font-bold text-laut-900 text-base flex items-center gap-2">
            <i class="fa-solid fa-shoe-prints text-pinisi-amber"></i> 3. Contoh Langkah demi Langkah
          </h3>
          <div class="bg-pinisi-cream rounded-2xl p-4 text-sm space-y-2 border border-pinisi-sand">
            <p class="font-semibold text-laut-900">Diketahui: f(x) = 2x + 3 dan g(x) = x - 1. Tentukan (f ∘ g)(4) dan (g ∘ f)(4)!</p>
            <div class="pt-1 border-t border-pinisi-sand/80 space-y-1 text-slate-700">
              <p class="font-bold text-laut-800">a) Mencari (f ∘ g)(4):</p>
              <p>• Langkah 1 (Pelabuhan g): g(4) = 4 - 1 = <strong>3</strong></p>
              <p>• Langkah 2 (Pelabuhan f): f(3) = 2(3) + 3 = 6 + 3 = <strong>9</strong></p>
              <p class="text-emerald-700 font-semibold">Jadi, (f ∘ g)(4) = 9.</p>
            </div>
            <div class="pt-2 border-t border-pinisi-sand/80 space-y-1 text-slate-700">
              <p class="font-bold text-pinisi-wood">b) Mencari (g ∘ f)(4):</p>
              <p>• Langkah 1 (Pelabuhan f): f(4) = 2(4) + 3 = 8 + 3 = <strong>11</strong></p>
              <p>• Langkah 2 (Pelabuhan g): g(11) = 11 - 1 = <strong>10</strong></p>
              <p class="text-rose-700 font-semibold">Jadi, (g ∘ f)(4) = 10 (Terbukti hasilnya berbeda!).</p>
            </div>
          </div>
        </div>

        <!-- Sifat-Sifat Komposisi Fungsi -->
        <div class="bg-white rounded-3xl p-5 shadow-sm border border-pinisi-sand space-y-2.5">
          <h3 class="font-bold text-laut-900 text-base flex items-center gap-2">
            <i class="fa-solid fa-scale-balanced text-pinisi-amber"></i> 4. Sifat-Sifat Komposisi Fungsi
          </h3>
          <ul class="text-sm text-slate-700 space-y-2 list-disc pl-5">
            <li><strong>Tidak Komutatif:</strong> (f ∘ g)(x) ≠ (g ∘ f)(x) secara umum.</li>
            <li><strong>Asosiatif:</strong> ((f ∘ g) ∘ h)(x) = (f ∘ (g ∘ h))(x) untuk tiga pelabuhan berurutan.</li>
            <li><strong>Memiliki Identitas I(x) = x:</strong> (f ∘ I)(x) = (I ∘ f)(x) = f(x).</li>
          </ul>
        </div>
      </div>

      <!-- ==================== MENU 2: SIMULASI INTERAKTIF ==================== -->
      <div id="view-simulasi" class="hidden animate-fade-in space-y-5">
        <div class="bg-laut-900 text-white rounded-3xl p-5 shadow-md">
          <span class="text-xs font-bold uppercase tracking-wider text-pinisi-gold">Menu 2 • Simulasi Pelayaran</span>
          <h2 class="font-serif text-2xl font-bold mt-1">Simulasi Rute Perahu Pinisi</h2>
          <p class="text-xs sm:text-sm text-pinisi-sand/90 mt-1">Atur fungsi dan nilai awal x, lalu amati perjalanan perahu!</p>
        </div>

        <!-- Panel Kontrol Simulasi -->
        <div class="bg-white rounded-3xl p-5 shadow-sm border border-pinisi-sand space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold text-laut-900 mb-1">Pilih Fungsi f(x):</label>
              <select id="simFuncF" onchange="runSimulation()" class="w-full p-3 rounded-xl bg-pinisi-cream border border-pinisi-sand text-sm font-semibold text-laut-900 focus:outline-none focus:border-laut-700">
                <option value="2x+3">f(x) = 2x + 3</option>
                <option value="3x-2">f(x) = 3x - 2</option>
                <option value="x^2+1">f(x) = x² + 1</option>
                <option value="x+5">f(x) = x + 5</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-bold text-laut-900 mb-1">Pilih Fungsi g(x):</label>
              <select id="simFuncG" onchange="runSimulation()" class="w-full p-3 rounded-xl bg-pinisi-cream border border-pinisi-sand text-sm font-semibold text-laut-900 focus:outline-none focus:border-laut-700">
                <option value="x-1">g(x) = x - 1</option>
                <option value="2x">g(x) = 2x</option>
                <option value="x+4">g(x) = x + 4</option>
                <option value="x^2">g(x) = x²</option>
              </select>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 items-end">
            <div>
              <label class="block text-xs font-bold text-laut-900 mb-1">Muatan / Nilai Awal (x):</label>
              <input id="simInputX" type="number" value="3" min="-20" max="20" onchange="runSimulation()" class="w-full p-3 rounded-xl bg-pinisi-cream border border-pinisi-sand text-sm font-bold text-laut-900 focus:outline-none focus:border-laut-700" />
            </div>
            <div>
              <label class="block text-xs font-bold text-laut-900 mb-1">Pilih Rute Pelayaran:</label>
              <div class="grid grid-cols-2 gap-2">
                <button id="btnRouteFG" onclick="setSimRoute('fg')" class="py-3 px-2 rounded-xl font-bold text-xs bg-laut-900 text-pinisi-gold border-2 border-laut-900 transition">
                  (f ∘ g)(x)
                </button>
                <button id="btnRouteGF" onclick="setSimRoute('gf')" class="py-3 px-2 rounded-xl font-bold text-xs bg-pinisi-cream text-laut-900 border-2 border-pinisi-sand transition">
                  (g ∘ f)(x)
                </button>
              </div>
            </div>
          </div>

          <button onclick="animateBoatJourney()" class="w-full py-3.5 bg-gradient-to-r from-pinisi-gold to-pinisi-amber text-laut-950 font-extrabold rounded-2xl shadow flex items-center justify-center gap-2 active:scale-95 transition">
            <i class="fa-solid fa-play"></i> Jalankan Animasi Pelayaran
          </button>
        </div>

        <!-- Panggung Visual Animasi Perahu Pinisi -->
        <div class="bg-gradient-to-b from-sky-100 to-laut-900 rounded-3xl p-5 shadow-md border border-laut-700 text-white relative overflow-hidden">
          <div class="flex justify-between items-center text-xs font-bold text-laut-900 mb-6">
            <span class="bg-white/90 px-3 py-1 rounded-full shadow-sm">Dermaga Awal</span>
            <span id="simPort1Label" class="bg-pinisi-gold text-laut-950 px-3 py-1 rounded-full shadow-sm">Pelabuhan 1: g(x)</span>
            <span id="simPort2Label" class="bg-laut-900 text-white px-3 py-1 rounded-full shadow-sm">Pelabuhan 2: f(u)</span>
          </div>

          <!-- Jalur & Perahu Bergerak -->
          <div class="relative h-24 flex items-center justify-between px-4 my-2">
            <!-- Garis Rute Putus-putus -->
            <div class="absolute left-8 right-8 top-1/2 border-t-2 border-dashed border-white/60"></div>
            
            <!-- Titik 1: Awal -->
            <div class="relative z-10 w-12 h-12 rounded-2xl bg-white text-laut-900 font-extrabold flex flex-col items-center justify-center shadow-lg">
              <span class="text-[9px] uppercase text-slate-500">Input</span>
              <span id="simNodeStart" class="text-sm">x = 3</span>
            </div>

            <!-- Titik 2: Transit -->
            <div class="relative z-10 w-14 h-14 rounded-2xl bg-pinisi-gold text-laut-950 font-extrabold flex flex-col items-center justify-center shadow-lg">
              <span class="text-[9px] uppercase">Transit</span>
              <span id="simNodeMid" class="text-sm">2</span>
            </div>

            <!-- Titik 3: Tujuan -->
            <div class="relative z-10 w-14 h-14 rounded-2xl bg-emerald-400 text-laut-950 font-extrabold flex flex-col items-center justify-center shadow-lg">
              <span class="text-[9px] uppercase">Output</span>
              <span id="simNodeEnd" class="text-sm">7</span>
            </div>

            <!-- Ikon Perahu Pinisi Animasi -->
            <div id="movingBoat" class="absolute left-6 -top-3 z-20 transition-all duration-1000 ease-in-out text-2xl drop-shadow-md">
              ⛵
            </div>
          </div>

          <!-- Penjelasan Aljabar Bertahap -->
          <div id="simStepExplanation" class="mt-4 bg-laut-950/80 backdrop-blur rounded-2xl p-4 text-xs sm:text-sm space-y-1.5 border border-white/10">
            <!-- Diisi dinamis oleh JS -->
          </div>
        </div>

        <!-- Perbandingan Langsung (f ∘ g)(x) vs (g ∘ f)(x) -->
        <div class="bg-white rounded-3xl p-5 shadow-sm border border-pinisi-sand">
          <h3 class="font-bold text-laut-900 text-sm mb-3 flex items-center gap-2">
            <i class="fa-solid fa-code-compare text-pinisi-amber"></i> Perbandingan Kedua Urutan pada x yang Sama:
          </h3>
          <div id="simComparisonBox" class="grid grid-cols-2 gap-3 text-center">
            <!-- Diisi JS -->
          </div>
        </div>
      </div>

      <!-- ==================== MENU 3: LKPD TERBIMBING ==================== -->
      <div id="view-lkpd" class="hidden animate-fade-in space-y-5">
        <div class="bg-laut-900 text-white rounded-3xl p-5 shadow-md">
          <span class="text-xs font-bold uppercase tracking-wider text-pinisi-gold">Menu 3 • Penemuan Terbimbing</span>
          <h2 class="font-serif text-2xl font-bold mt-1">LKPD Digital Panrita Pinisi</h2>
          <p class="text-xs sm:text-sm text-pinisi-sand/90 mt-1">Kerjakan aktivitas berikut secara bertahap lalu salin/simpan hasilnya.</p>
        </div>

        <!-- Identitas Murid -->
        <div class="bg-white rounded-3xl p-5 shadow-sm border border-pinisi-sand space-y-3">
          <h3 class="font-bold text-laut-900 text-sm">Identitas Nakhoda (Murid)</h3>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <input id="lkpdNama" type="text" placeholder="Nama Lengkap Murid..." class="w-full p-3 rounded-xl bg-pinisi-cream border border-pinisi-sand text-sm focus:outline-none focus:border-laut-700">
            <input id="lkpdKelas" type="text" placeholder="Kelas (misal: XI IPA 1 / XI-A)..." class="w-full p-3 rounded-xl bg-pinisi-cream border border-pinisi-sand text-sm focus:outline-none focus:border-laut-700">
          </div>
        </div>

        <!-- Aktivitas 1 -->
        <div class="bg-white rounded-3xl p-5 shadow-sm border border-pinisi-sand space-y-3">
          <span class="inline-block px-3 py-1 rounded-full bg-amber-100 text-pinisi-wood text-xs font-bold">Aktivitas 1: Mengamati Masalah Pelayaran</span>
          <p class="text-sm text-slate-700 leading-relaxed">
            Sebuah Perahu Pinisi membawa <strong>x</strong> peti rempah dari Bulukumba. Di <strong>Pelabuhan Makassar (fungsi g)</strong>, jumlah muatan ditambah 3 peti sehingga <strong>g(x) = x + 3</strong>. Selanjutnya di <strong>Pelabuhan Surabaya (fungsi f)</strong>, seluruh muatan yang tiba dilipatgandakan menjadi dua kali lipat sehingga <strong>f(u) = 2u</strong>.
          </p>
          <div class="space-y-2">
            <label class="block text-xs font-bold text-laut-900">1a. Jika mula-mula perahu membawa x = 5 peti, berapa muatan setelah keluar dari Pelabuhan Makassar g(5)?</label>
            <input id="lkpdQ1" type="number" placeholder="Ketik jawaban angka..." class="w-full p-3 rounded-xl bg-pinisi-cream border border-pinisi-sand text-sm">
          </div>
          <div class="space-y-2">
            <label class="block text-xs font-bold text-laut-900">1b. Setelah itu, berapa muatan akhir saat tiba di Pelabuhan Surabaya f(g(5))?</label>
            <input id="lkpdQ2" type="number" placeholder="Ketik jawaban angka..." class="w-full p-3 rounded-xl bg-pinisi-cream border border-pinisi-sand text-sm">
          </div>
        </div>

        <!-- Aktivitas 2 -->
        <div class="bg-white rounded-3xl p-5 shadow-sm border border-pinisi-sand space-y-3">
          <span class="inline-block px-3 py-1 rounded-full bg-sky-100 text-laut-900 text-xs font-bold">Aktivitas 2: Menyusun Model Aljabar</span>
          <p class="text-sm text-slate-700">
            Dari fungsi <strong>f(x) = 2x</strong> dan <strong>g(x) = x + 3</strong>:
          </p>
          <div class="space-y-2">
            <label class="block text-xs font-bold text-laut-900">2a. Tuliskan bentuk aljabar dari (f ∘ g)(x) = f(x + 3):</label>
            <input id="lkpdQ3" type="text" placeholder="Contoh: 2x + 6" class="w-full p-3 rounded-xl bg-pinisi-cream border border-pinisi-sand text-sm">
          </div>
          <div class="space-y-2">
            <label class="block text-xs font-bold text-laut-900">2b. Sekarang balik urutannya! Tuliskan bentuk aljabar dari (g ∘ f)(x) = g(2x):</label>
            <input id="lkpdQ4" type="text" placeholder="Contoh: 2x + 3" class="w-full p-3 rounded-xl bg-pinisi-cream border border-pinisi-sand text-sm">
          </div>
        </div>

        <!-- Aktivitas 3 -->
        <div class="bg-white rounded-3xl p-5 shadow-sm border border-pinisi-sand space-y-3">
          <span class="inline-block px-3 py-1 rounded-full bg-emerald-100 text-emerald-900 text-xs font-bold">Aktivitas 3: Menyimpulkan Konsep</span>
          <label class="block text-xs font-bold text-laut-900">3. Berdasarkan hasil Aktivitas 2, apakah (f ∘ g)(x) sama dengan (g ∘ f)(x)? Jelaskan kesimpulanmu!</label>
          <textarea id="lkpdKesimpulan" rows="3" placeholder="Tuliskan kesimpulanmu dengan bahasamu sendiri..." class="w-full p-3 rounded-xl bg-pinisi-cream border border-pinisi-sand text-sm"></textarea>

          <div id="lkpdFeedback" class="hidden p-4 rounded-2xl text-sm"></div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2">
            <button onclick="checkLKPD()" class="py-3.5 px-4 bg-laut-900 hover:bg-laut-800 text-pinisi-gold font-bold rounded-2xl shadow flex items-center justify-center gap-2 active:scale-95 transition">
              <i class="fa-solid fa-check-double"></i> Cek Jawaban LKPD
            </button>
            <button onclick="copyLKPDSummary()" class="py-3.5 px-4 bg-pinisi-gold hover:brightness-105 text-laut-950 font-bold rounded-2xl shadow flex items-center justify-center gap-2 active:scale-95 transition">
              <i class="fa-solid fa-copy"></i> Salin Ringkasan Jawaban
            </button>
          </div>
        </div>
      </div>

      <!-- ==================== MENU 4: GEOGEBRA / EKSPLORASI GRAFIK ==================== -->
      <div id="view-geogebra" class="hidden animate-fade-in space-y-5">
        <div class="bg-laut-900 text-white rounded-3xl p-5 shadow-md">
          <span class="text-xs font-bold uppercase tracking-wider text-pinisi-gold">Menu 4 • Visualisasi Kartesius</span>
          <h2 class="font-serif text-2xl font-bold mt-1">Eksplorasi Grafik Komposisi</h2>
          <p class="text-xs sm:text-sm text-pinisi-sand/90 mt-1">Amati kurva f(x), g(x), (f ∘ g)(x), dan (g ∘ f)(x) secara real-time.</p>
        </div>

        <div class="bg-white rounded-3xl p-4 sm:p-5 shadow-sm border border-pinisi-sand space-y-4">
          <!-- Preset Fungsi -->
          <div>
            <label class="block text-xs font-bold text-laut-900 mb-1.5">Pilih Pasangan Fungsi:</label>
            <select id="graphPreset" onchange="drawGraph()" class="w-full p-3 rounded-xl bg-pinisi-cream border border-pinisi-sand text-sm font-semibold text-laut-900">
              <option value="linear1">f(x) = 2x + 1  dan  g(x) = x - 2</option>
              <option value="linear2">f(x) = x + 3  dan  g(x) = 2x - 1</option>
              <option value="quad1">f(x) = x + 2  dan  g(x) = 0.5x²</option>
            </select>
          </div>

          <!-- Slider Titik Telusur x -->
          <div class="bg-pinisi-cream p-3.5 rounded-2xl border border-pinisi-sand">
            <div class="flex justify-between items-center mb-1">
              <label class="text-xs font-bold text-laut-900">Geser Titik Telusur Input (x):</label>
              <span id="graphXVal" class="px-2.5 py-0.5 rounded-lg bg-laut-900 text-pinisi-gold font-bold text-xs">x = 2</span>
            </div>
            <input id="graphSliderX" type="range" min="-4" max="4" step="0.5" value="2" oninput="drawGraph()" class="w-full accent-laut-900 cursor-pointer">
          </div>

          <!-- Canvas Grafik Responsif -->
          <div class="w-full aspect-square max-h-[380px] mx-auto bg-slate-50 rounded-2xl border border-slate-200 overflow-hidden relative">
            <canvas id="cartesianCanvas" class="w-full h-full block"></canvas>
          </div>

          <!-- Legenda Warna -->
          <div class="grid grid-cols-2 gap-2 text-xs font-semibold">
            <div class="flex items-center gap-2 bg-sky-50 p-2 rounded-xl border border-sky-100">
              <span class="w-3.5 h-3.5 rounded-full bg-blue-600 shrink-0"></span>
              <span id="legF">f(x)</span>
            </div>
            <div class="flex items-center gap-2 bg-amber-50 p-2 rounded-xl border border-amber-100">
              <span class="w-3.5 h-3.5 rounded-full bg-amber-500 shrink-0"></span>
              <span id="legG">g(x)</span>
            </div>
            <div class="flex items-center gap-2 bg-emerald-50 p-2 rounded-xl border border-emerald-100">
              <span class="w-3.5 h-3.5 rounded-full bg-emerald-600 shrink-0"></span>
              <span id="legFG">(f ∘ g)(x)</span>
            </div>
            <div class="flex items-center gap-2 bg-rose-50 p-2 rounded-xl border border-rose-100">
              <span class="w-3.5 h-3.5 rounded-full bg-rose-600 shrink-0"></span>
              <span id="legGF">(g ∘ f)(x)</span>
            </div>
          </div>

          <!-- Hasil Penelusuran Koordinat -->
          <div id="graphReadout" class="bg-laut-900 text-white rounded-2xl p-4 text-xs sm:text-sm space-y-1">
            <!-- Diisi JS -->
          </div>
        </div>
      </div>

      <!-- ==================== MENU 5: AI NARA (ASISTEN VIRTUAL) ==================== -->
      <div id="view-ainara" class="hidden animate-fade-in space-y-4">
        <div class="bg-gradient-to-r from-laut-900 to-laut-800 text-white rounded-3xl p-4 sm:p-5 shadow-md flex items-center gap-3.5 border border-pinisi-gold/30">
          <div class="w-12 h-12 rounded-2xl bg-pinisi-gold text-laut-950 flex items-center justify-center text-2xl shrink-0 shadow">
            🧭
          </div>
          <div>
            <div class="flex items-center gap-2">
              <h2 class="font-serif text-xl font-bold">AI Nara</h2>
              <span class="px-2 py-0.5 text-[10px] font-bold bg-emerald-500/20 text-emerald-300 border border-emerald-400/30 rounded-full">Pemandu Pinisi</span>
            </div>
            <p class="text-xs text-pinisi-sand/90 mt-0.5">Tanya konsep atau minta petunjuk bertahap soal komposisi fungsi.</p>
          </div>
        </div>

        <!-- Quick Prompts -->
        <div class="flex gap-2 overflow-x-auto pb-1">
          <button onclick="sendQuickPrompt('Jelaskan bedanya (f ∘ g)(x) dan (g ∘ f)(x) pakai contoh Pinisi!')" class="shrink-0 px-3 py-2 rounded-xl bg-white hover:bg-pinisi-sand border border-pinisi-sand text-xs font-semibold text-laut-900 shadow-sm transition">
            ⛵ Beda (f ∘ g)(x) & (g ∘ f)(x)
          </button>
          <button onclick="sendQuickPrompt('Bimbing saya mengerjakan (f ∘ g)(2) jika f(x) = 3x + 1 dan g(x) = x - 4')" class="shrink-0 px-3 py-2 rounded-xl bg-white hover:bg-pinisi-sand border border-pinisi-sand text-xs font-semibold text-laut-900 shadow-sm transition">
            🧩 Bimbing Latihan Soal
          </button>
          <button onclick="sendQuickPrompt('Kenapa hasil (f ∘ g)(x) dan (g ∘ f)(x) sering tidak sama?')" class="shrink-0 px-3 py-2 rounded-xl bg-white hover:bg-pinisi-sand border border-pinisi-sand text-xs font-semibold text-laut-900 shadow-sm transition">
            🤔 Kenapa Tidak Komutatif?
          </button>
        </div>

        <!-- Kotak Percakapan Chat -->
        <div class="bg-white rounded-3xl shadow-sm border border-pinisi-sand flex flex-col h-[410px] overflow-hidden">
          <div id="chatMessages" class="flex-1 p-4 overflow-y-auto space-y-3 bg-pinisi-cream/50">
            <!-- Pesan Pembuka AI Nara -->
            <div class="flex items-start gap-2.5">
              <div class="w-8 h-8 rounded-full bg-laut-900 text-pinisi-gold flex items-center justify-center text-sm shrink-0 mt-0.5">🧭</div>
              <div class="bg-white border border-pinisi-sand rounded-2xl rounded-tl-none p-3.5 text-sm text-slate-800 shadow-sm max-w-[85%] leading-relaxed">
                Salam bahari, Nakhoda! Saya <strong>AI Nara</strong>. Ada bagian dari komposisi fungsi <span class="font-bold math-badge">(f ∘ g)(x)</span> atau <span class="font-bold math-badge">(g ∘ f)(x)</span> yang ingin kita bahas bersama? Saya akan membimbingmu langkah demi langkah!
              </div>
            </div>
          </div>

          <!-- Input Pesan -->
          <form onsubmit="handleChatSubmit(event)" class="p-3 bg-white border-t border-pinisi-sand flex items-center gap-2">
            <input id="chatInput" type="text" placeholder="Ketik pertanyaanmu di sini..." class="flex-1 p-3 rounded-xl bg-pinisi-cream border border-pinisi-sand text-sm focus:outline-none focus:border-laut-800" required>
            <button id="chatSendBtn" type="submit" class="w-11 h-11 rounded-xl bg-laut-900 hover:bg-laut-800 text-pinisi-gold flex items-center justify-center shrink-0 active:scale-95 transition">
              <i class="fa-solid fa-paper-plane"></i>
            </button>
          </form>
        </div>
      </div>

      <!-- ==================== MENU 6: GAMES (PETUALANGAN PINISI) ==================== -->
      <div id="view-games" class="hidden animate-fade-in space-y-5">
        <div class="bg-laut-900 text-white rounded-3xl p-5 shadow-md flex justify-between items-center">
          <div>
            <span class="text-xs font-bold uppercase tracking-wider text-pinisi-gold">Menu 6 • Gamifikasi</span>
            <h2 class="font-serif text-xl sm:text-2xl font-bold mt-0.5">Petualangan Nakhoda Pinisi</h2>
          </div>
          <div class="text-right">
            <div class="text-xs text-pinisi-sand">Skor: <strong id="gameScore" class="text-pinisi-gold text-base">0</strong></div>
            <div id="gameLives" class="text-sm mt-0.5">❤️❤️❤️</div>
          </div>
        </div>

        <div id="gameCard" class="bg-white rounded-3xl p-5 shadow-sm border border-pinisi-sand space-y-4">
          <div class="flex justify-between items-center">
            <span id="gameLevelBadge" class="px-3 py-1 rounded-full bg-laut-100 text-laut-900 text-xs font-bold">Misi Pelayaran 1 / 5</span>
            <span class="text-xs font-semibold text-pinisi-amber"><i class="fa-solid fa-compass mr-1"></i> Pilih Rute Pelabuhan Tepat</span>
          </div>

          <!-- Soal Misi Game -->
          <div class="bg-gradient-to-br from-laut-900 to-laut-800 text-white rounded-2xl p-4 space-y-2">
            <p id="gameStory" class="text-xs sm:text-sm text-pinisi-sand leading-relaxed">
              Perahu Pinisi membawa muatan awal x = 2. Nakhoda harus melewati pelabuhan sesuai aturan rute agar tiba dengan muatan target!
            </p>
            <div class="bg-white/10 rounded-xl p-3 text-center">
              <p id="gameQuestion" class="font-bold text-base sm:text-lg text-pinisi-gold math-badge">
                Jika f(x) = 3x + 1 dan g(x) = x + 2, tentukan hasil (f ∘ g)(2)!
              </p>
            </div>
          </div>

          <!-- Pilihan Pelabuhan (Opsi Jawaban) -->
          <div id="gameOptions" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <!-- Diisi JS -->
          </div>

          <!-- Umpan Balik Misi -->
          <div id="gameFeedback" class="hidden p-3.5 rounded-2xl text-xs sm:text-sm font-medium"></div>

          <button id="gameNextBtn" onclick="nextGameLevel()" class="hidden w-full py-3.5 bg-pinisi-gold text-laut-950 font-extrabold rounded-2xl shadow active:scale-95 transition">
            Lanjut Pelayaran Berikutnya <i class="fa-solid fa-arrow-right ml-1"></i>
          </button>
        </div>
      </div>

      <!-- ==================== MENU 7: LATIHAN EVALUASI (C3-C4) ==================== -->
      <div id="view-latihan" class="hidden animate-fade-in space-y-5">
        <div class="bg-laut-900 text-white rounded-3xl p-5 shadow-md">
          <span class="text-xs font-bold uppercase tracking-wider text-pinisi-gold">Menu 7 • Evaluasi C3–C4</span>
          <h2 class="font-serif text-2xl font-bold mt-1">Latihan Komposisi Fungsi</h2>
          <p class="text-xs sm:text-sm text-pinisi-sand/90 mt-1">Pilihan Ganda, Pilihan Ganda Kompleks, dan Benar/Salah.</p>
        </div>

        <div id="quizContainer" class="space-y-4">
          <!-- Soal dirender oleh JS -->
        </div>

        <div class="bg-white rounded-3xl p-5 shadow-sm border border-pinisi-sand space-y-3">
          <button onclick="gradeQuiz()" class="w-full py-4 bg-gradient-to-r from-laut-900 to-laut-800 hover:brightness-110 text-pinisi-gold font-extrabold rounded-2xl shadow-lg flex items-center justify-center gap-2 active:scale-95 transition">
            <i class="fa-solid fa-award text-lg"></i> Periksa Hasil & Lihat Pembahasan
          </button>
          <div id="quizSummary" class="hidden p-4 rounded-2xl bg-pinisi-cream border border-pinisi-gold text-center space-y-1">
            <!-- Skor akhir -->
          </div>
        </div>
      </div>

    </main>

    <!-- Bottom Quick Navigation Bar (Mobile-First) -->
    <nav class="fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur border-t border-pinisi-sand max-w-3xl mx-auto px-2 py-1.5 flex justify-around items-center shadow-lg">
      <button onclick="navigateTo('home')" data-nav="home" class="nav-tab flex flex-col items-center p-1.5 rounded-xl text-laut-900 font-bold text-[11px]">
        <i class="fa-solid fa-house text-base mb-0.5"></i>
        <span>Beranda</span>
      </button>
      <button onclick="navigateTo('materi')" data-nav="materi" class="nav-tab flex flex-col items-center p-1.5 rounded-xl text-slate-500 text-[11px]">
        <i class="fa-solid fa-book-open text-base mb-0.5"></i>
        <span>Materi</span>
      </button>
      <button onclick="navigateTo('simulasi')" data-nav="simulasi" class="nav-tab flex flex-col items-center p-1.5 rounded-xl text-slate-500 text-[11px]">
        <i class="fa-solid fa-sailboat text-base mb-0.5"></i>
        <span>Simulasi</span>
      </button>
      <button onclick="navigateTo('ainara')" data-nav="ainara" class="nav-tab flex flex-col items-center p-1.5 rounded-xl text-slate-500 text-[11px]">
        <i class="fa-solid fa-robot text-base mb-0.5"></i>
        <span>AI Nara</span>
      </button>
      <button onclick="navigateTo('latihan')" data-nav="latihan" class="nav-tab flex flex-col items-center p-1.5 rounded-xl text-slate-500 text-[11px]">
        <i class="fa-solid fa-clipboard-check text-base mb-0.5"></i>
        <span>Latihan</span>
      </button>
    </nav>
  </div>

  <!-- ==================== JAVASCRIPT LOGIKA APLIKASI ==================== -->
  <script>
    // --- Helper Notifikasi Toast (Tanpa alert) ---
    function showToast(msg, icon = 'fa-circle-info') {
      const box = document.getElementById('toastBox');
      document.getElementById('toastText').textContent = msg;
      document.getElementById('toastIcon').className = `fa-solid ${icon} text-pinisi-gold text-lg`;
      box.classList.remove('hidden');
      clearTimeout(window.toastTimer);
      window.toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 3200);
    }

    // --- Navigasi Splash & Halaman ---
    function enterApp() {
      document.getElementById('splashScreen').classList.add('hidden');
      document.getElementById('mainApp').classList.remove('hidden');
      navigateTo('home');
    }

    function showSplash() {
      document.getElementById('splashScreen').classList.remove('hidden');
      document.getElementById('mainApp').classList.add('hidden');
    }

    const viewTitles = {
      home: 'Beranda Utama • 7 Menu Eksplorasi',
      materi: 'Menu 1 • Materi & Analogi Pinisi',
      simulasi: 'Menu 2 • Simulasi Pelayaran Fungsi',
      lkpd: 'Menu 3 • LKPD Penemuan Terbimbing',
      geogebra: 'Menu 4 • Eksplorasi Grafik Kartesius',
      ainara: 'Menu 5 • AI Nara Pemandu Belajar',
      games: 'Menu 6 • Games Nakhoda Pinisi',
      latihan: 'Menu 7 • Latihan Evaluasi C3–C4'
    };

    function navigateTo(viewId) {
      const views = ['home', 'materi', 'simulasi', 'lkpd', 'geogebra', 'ainara', 'games', 'latihan'];
      views.forEach(v => {
        const el = document.getElementById(`view-${v}`);
        if (el) el.classList.add('hidden');
      });
      const target = document.getElementById(`view-${viewId}`);
      if (target) target.classList.remove('hidden');

      // Update header & tombol kembali
      document.getElementById('headerSubtitle').textContent = viewTitles[viewId] || 'Komposisi Fungsi • Kelas XI';
      const backBtn = document.getElementById('backHomeBtn');
      if (viewId === 'home') {
        backBtn.classList.add('hidden');
      } else {
        backBtn.classList.remove('hidden');
      }

      // Highlight bottom nav
      document.querySelectorAll('.nav-tab').forEach(btn => {
        if (btn.dataset.nav === viewId) {
          btn.classList.remove('text-slate-500');
          btn.classList.add('text-laut-900', 'font-bold');
        } else {
          btn.classList.add('text-slate-500');
          btn.classList.remove('text-laut-900', 'font-bold');
        }
      });

      window.scrollTo({ top: 0, behavior: 'smooth' });

      // Inisialisasi spesifik halaman saat dibuka
      if (viewId === 'simulasi') runSimulation();
      if (viewId === 'geogebra') setTimeout(drawGraph, 50);
    }

    // ==================== MENU 2: LOGIKA SIMULASI PELAYARAN ====================
    let currentSimRoute = 'fg'; // 'fg' atau 'gf'

    function evalMathFunc(type, x) {
      switch (type) {
        case '2x+3': return 2 * x + 3;
        case '3x-2': return 3 * x - 2;
        case 'x^2+1': return x * x + 1;
        case 'x+5': return x + 5;
        case 'x-1': return x - 1;
        case '2x': return 2 * x;
        case 'x+4': return x + 4;
        case 'x^2': return x * x;
        default: return x;
      }
    }

    function formatFuncLabel(type, varName = 'x') {
      return type.replace(/x/g, varName);
    }

    function setSimRoute(route) {
      currentSimRoute = route;
      const btnFG = document.getElementById('btnRouteFG');
      const btnGF = document.getElementById('btnRouteGF');
      if (route === 'fg') {
        btnFG.className = 'py-3 px-2 rounded-xl font-bold text-xs bg-laut-900 text-pinisi-gold border-2 border-laut-900 transition';
        btnGF.className = 'py-3 px-2 rounded-xl font-bold text-xs bg-pinisi-cream text-laut-900 border-2 border-pinisi-sand transition';
      } else {
        btnGF.className = 'py-3 px-2 rounded-xl font-bold text-xs bg-laut-900 text-pinisi-gold border-2 border-laut-900 transition';
        btnFG.className = 'py-3 px-2 rounded-xl font-bold text-xs bg-pinisi-cream text-laut-900 border-2 border-pinisi-sand transition';
      }
      runSimulation();
    }

    function runSimulation() {
      const fType = document.getElementById('simFuncF').value;
      const gType = document.getElementById('simFuncG').value;
      const x = parseFloat(document.getElementById('simInputX').value) || 0;

      // Hitung kedua urutan untuk perbandingan
      const gOfX = evalMathFunc(gType, x);
      const fOfG = evalMathFunc(fType, gOfX);

      const fOfX = evalMathFunc(fType, x);
      const gOfF = evalMathFunc(gType, fOfX);

      document.getElementById('simNodeStart').textContent = `x = ${x}`;

      if (currentSimRoute === 'fg') {
        document.getElementById('simPort1Label').textContent = `Pelabuhan 1: g(x) = ${gType}`;
        document.getElementById('simPort2Label').textContent = `Pelabuhan 2: f(u) = ${formatFuncLabel(fType, 'u')}`;
        document.getElementById('simNodeMid').textContent = gOfX;
        document.getElementById('simNodeEnd').textContent = fOfG;

        document.getElementById('simStepExplanation').innerHTML = `
          <p class="font-bold text-pinisi-gold">Rute Aktif: (f ∘ g)(${x}) = f(g(${x}))</p>
          <p>• <strong>Tahap 1 (Pelabuhan g):</strong> g(${x}) = ${formatFuncLabel(gType, `(${x})`)} = <strong class="text-pinisi-gold">${gOfX}</strong></p>
          <p>• <strong>Tahap 2 (Pelabuhan f):</strong> f(${gOfX}) = ${formatFuncLabel(fType, `(${gOfX})`)} = <strong class="text-emerald-400">${fOfG}</strong></p>
        `;
      } else {
        document.getElementById('simPort1Label').textContent = `Pelabuhan 1: f(x) = ${fType}`;
        document.getElementById('simPort2Label').textContent = `Pelabuhan 2: g(u) = ${formatFuncLabel(gType, 'u')}`;
        document.getElementById('simNodeMid').textContent = fOfX;
        document.getElementById('simNodeEnd').textContent = gOfF;

        document.getElementById('simStepExplanation').innerHTML = `
          <p class="font-bold text-pinisi-gold">Rute Aktif: (g ∘ f)(${x}) = g(f(${x}))</p>
          <p>• <strong>Tahap 1 (Pelabuhan f):</strong> f(${x}) = ${formatFuncLabel(fType, `(${x})`)} = <strong class="text-pinisi-gold">${fOfX}</strong></p>
          <p>• <strong>Tahap 2 (Pelabuhan g):</strong> g(${fOfX}) = ${formatFuncLabel(gType, `(${fOfX})`)} = <strong class="text-emerald-400">${gOfF}</strong></p>
        `;
      }

      document.getElementById('simComparisonBox').innerHTML = `
        <div class="p-3 rounded-2xl ${currentSimRoute === 'fg' ? 'bg-laut-900 text-white' : 'bg-pinisi-cream text-laut-900'} border border-pinisi-sand">
          <span class="text-xs opacity-80 block">Hasil (f ∘ g)(${x})</span>
          <strong class="text-lg math-badge">${fOfG}</strong>
        </div>
        <div class="p-3 rounded-2xl ${currentSimRoute === 'gf' ? 'bg-laut-900 text-white' : 'bg-pinisi-cream text-laut-900'} border border-pinisi-sand">
          <span class="text-xs opacity-80 block">Hasil (g ∘ f)(${x})</span>
          <strong class="text-lg math-badge">${gOfF}</strong>
        </div>
      `;
    }

    function animateBoatJourney() {
      runSimulation();
      const boat = document.getElementById('movingBoat');
      boat.style.transition = 'none';
      boat.style.left = '1.5rem';
      setTimeout(() => {
        boat.style.transition = 'left 0.9s ease-in-out';
        boat.style.left = 'calc(50% - 14px)';
      }, 60);
      setTimeout(() => {
        boat.style.left = 'calc(100% - 3.5rem)';
        showToast('Perahu Pinisi tiba di pelabuhan tujuan!', 'fa-sailboat');
      }, 1050);
    }

    // ==================== MENU 3: LOGIKA LKPD ====================
    function checkLKPD() {
      const q1 = document.getElementById('lkpdQ1').value.trim();
      const q2 = document.getElementById('lkpdQ2').value.trim();
      const q3 = document.getElementById('lkpdQ3').value.replace(/\s+/g, '').toLowerCase();
      const q4 = document.getElementById('lkpdQ4').value.replace(/\s+/g, '').toLowerCase();
      const fb = document.getElementById('lkpdFeedback');

      let benar = 0;
      if (q1 === '8') benar++;
      if (q2 === '16') benar++;
      if (q3 === '2x+6' || q3 === '6+2x') benar++;
      if (q4 === '2x+3' || q4 === '3+2x') benar++;

      fb.classList.remove('hidden');
      if (benar === 4) {
        fb.className = 'p-4 rounded-2xl text-sm bg-emerald-50 border border-emerald-200 text-emerald-900';
        fb.innerHTML = '<strong>Luar Biasa! (4/4 Benar)</strong><br>Kamu berhasil menemukan bahwa g(5) = 8, f(g(5)) = 16, serta rumus (f ∘ g)(x) = 2x + 6 berbeda dengan (g ∘ f)(x) = 2x + 3.';
      } else {
        fb.className = 'p-4 rounded-2xl text-sm bg-amber-50 border border-amber-200 text-amber-950';
        fb.innerHTML = `<strong>Skor Cek Otomatis: ${benar}/4 Benar.</strong><br>Petunjuk: Hitung g(5) = 5 + 3 = 8, lalu f(8) = 2(8) = 16. Untuk bentuk aljabar, ingat bahwa f(x + 3) = 2(x + 3) = 2x + 6.`;
      }
    }

    function copyLKPDSummary() {
      const nama = document.getElementById('lkpdNama').value || '(Belum diisi)';
      const kelas = document.getElementById('lkpdKelas').value || '(Belum diisi)';
      const q1 = document.getElementById('lkpdQ1').value || '-';
      const q2 = document.getElementById('lkpdQ2').value || '-';
      const q3 = document.getElementById('lkpdQ3').value || '-';
      const q4 = document.getElementById('lkpdQ4').value || '-';
      const kesimpulan = document.getElementById('lkpdKesimpulan').value || '-';

      const textToCopy = `RINGKASAN LKPD PANRITA MATH (KOMPOSISI FUNGSI)
Nama: ${nama}
Kelas: ${kelas}
-----------------------------------------
1a. Muatan setelah Pelabuhan Makassar g(5) = ${q1}
1b. Muatan akhir Pelabuhan Surabaya f(g(5)) = ${q2}
2a. Rumus (f ∘ g)(x) = ${q3}
2b. Rumus (g ∘ f)(x) = ${q4}
3. Kesimpulan: ${kesimpulan}`;

      const tempArea = document.createElement('textarea');
      tempArea.value = textToCopy;
      document.body.appendChild(tempArea);
      tempArea.select();
      document.execCommand('copy');
      document.body.removeChild(tempArea);
      showToast('Ringkasan LKPD berhasil disalin! Siap ditempel ke Word/WA.', 'fa-check-circle');
    }

    // ==================== MENU 4: GEOGEBRA / GRAFIK KARTESIUS ====================
    function drawGraph() {
      const canvas = document.getElementById('cartesianCanvas');
      if (!canvas) return;
      const rect = canvas.parentElement.getBoundingClientRect();
      const dpr = window.devicePixelRatio || 1;
      canvas.width = rect.width * dpr;
      canvas.height = rect.height * dpr;
      const ctx = canvas.getContext('2d');
      ctx.scale(dpr, dpr);

      const w = rect.width;
      const h = rect.height;
      const cx = w / 2;
      const cy = h / 2;
      const scale = w / 16; // Rentang -8 sampai +8

      ctx.clearRect(0, 0, w, h);

      // Grid halus
      ctx.strokeStyle = '#E2E8F0';
      ctx.lineWidth = 1;
      for (let i = -8; i <= 8; i++) {
        ctx.beginPath();
        ctx.moveTo(cx + i * scale, 0);
        ctx.lineTo(cx + i * scale, h);
        ctx.stroke();

        ctx.beginPath();
        ctx.moveTo(0, cy + i * scale);
        ctx.lineTo(w, cy + i * scale);
        ctx.stroke();
      }

      // Sumbu X dan Y
      ctx.strokeStyle = '#334155';
      ctx.lineWidth = 1.8;
      ctx.beginPath();
      ctx.moveTo(0, cy); ctx.lineTo(w, cy);
      ctx.moveTo(cx, 0); ctx.lineTo(cx, h);
      ctx.stroke();

      // Label Angka Sumbu
      ctx.fillStyle = '#64748B';
      ctx.font = '10px Plus Jakarta Sans';
      for (let i = -6; i <= 6; i += 2) {
        if (i !== 0) {
          ctx.fillText(i, cx + i * scale - 4, cy + 12);
          ctx.fillText(i, cx + 5, cy - i * scale + 3);
        }
      }

      const preset = document.getElementById('graphPreset').value;
      const xVal = parseFloat(document.getElementById('graphSliderX').value);
      document.getElementById('graphXVal').textContent = `x = ${xVal}`;

      let fFn, gFn, fLabel, gLabel, fgLabel, gfLabel;
      if (preset === 'linear1') {
        fFn = x => 2 * x + 1;
        gFn = x => x - 2;
        fLabel = 'f(x) = 2x + 1';
        gLabel = 'g(x) = x - 2';
        fgLabel = '(f ∘ g)(x) = 2x - 3';
        gfLabel = '(g ∘ f)(x) = 2x - 1';
      } else if (preset === 'linear2') {
        fFn = x => x + 3;
        gFn = x => 2 * x - 1;
        fLabel = 'f(x) = x + 3';
        gLabel = 'g(x) = 2x - 1';
        fgLabel = '(f ∘ g)(x) = 2x + 2';
        gfLabel = '(g ∘ f)(x) = 2x + 5';
      } else {
        fFn = x => x + 2;
        gFn = x => 0.5 * x * x;
        fLabel = 'f(x) = x + 2';
        gLabel = 'g(x) = 0.5x²';
        fgLabel = '(f ∘ g)(x) = 0.5x² + 2';
        gfLabel = '(g ∘ f)(x) = 0.5(x + 2)²';
      }

      document.getElementById('legF').textContent = fLabel;
      document.getElementById('legG').textContent = gLabel;
      document.getElementById('legFG').textContent = fgLabel;
      document.getElementById('legGF').textContent = gfLabel;

      function plotCurve(fn, color, dashed = false) {
        ctx.strokeStyle = color;
        ctx.lineWidth = 2.4;
        ctx.setLineDash(dashed ? [5, 4] : []);
        ctx.beginPath();
        let started = false;
        for (let px = -8; px <= 8; px += 0.1) {
          const py = fn(px);
          const sx = cx + px * scale;
          const sy = cy - py * scale;
          if (!started) { ctx.moveTo(sx, sy); started = true; }
          else { ctx.lineTo(sx, sy); }
        }
        ctx.stroke();
        ctx.setLineDash([]);
      }

      plotCurve(fFn, '#2563EB', true);
      plotCurve(gFn, '#F59E0B', true);
      plotCurve(x => fFn(gFn(x)), '#059669', false);
      plotCurve(x => gFn(fFn(x)), '#E11D48', false);

      // Titik penelusuran pada xVal
      const yG = gFn(xVal);
      const yFG = fFn(yG);
      const yGF = gFn(fFn(xVal));

      function drawPoint(px, py, color) {
        const sx = cx + px * scale;
        const sy = cy - py * scale;
        ctx.fillStyle = color;
        ctx.beginPath();
        ctx.arc(sx, sy, 5, 0, Math.PI * 2);
        ctx.fill();
        ctx.strokeStyle = '#FFFFFF';
        ctx.lineWidth = 1.5;
        ctx.stroke();
      }

      // Garis bantu vertikal x = xVal
      ctx.strokeStyle = '#94A3B8';
      ctx.setLineDash([3, 3]);
      ctx.beginPath();
      ctx.moveTo(cx + xVal * scale, 0);
      ctx.lineTo(cx + xVal * scale, h);
      ctx.stroke();
      ctx.setLineDash([]);

      drawPoint(xVal, yFG, '#059669');
      drawPoint(xVal, yGF, '#E11D48');

      document.getElementById('graphReadout').innerHTML = `
        <p class="font-bold text-pinisi-gold">Penelusuran Koordinat pada x = ${xVal}:</p>
        <p>• Pelabuhan 1: g(${xVal}) = <strong>${Number(yG.toFixed(2))}</strong></p>
        <p>• Titik Hijau (f ∘ g)(${xVal}) = f(${Number(yG.toFixed(2))}) = <strong class="text-emerald-300">${Number(yFG.toFixed(2))}</strong></p>
        <p>• Titik Merah (g ∘ f)(${xVal}) = <strong class="text-rose-300">${Number(yGF.toFixed(2))}</strong></p>
      `;
    }
    window.addEventListener('resize', () => {
      if (!document.getElementById('view-geogebra').classList.contains('hidden')) drawGraph();
    });

    // ==================== MENU 5: AI NARA (GEMINI API + FALLBACK) ====================
    const aiNaraSystemPrompt = `Kamu adalah "AI Nara", asisten belajar virtual ramah yang menggunakan analogi pelayaran Perahu Pinisi Bugis-Makassar untuk membimbing murid SMA Kelas XI memahami materi Komposisi Fungsi.
Aturan Pedagogis Wajib:
1. Gunakan metode Socratic / scaffolding: bimbing murid berpikir langkah demi langkah (Input x -> Pelabuhan 1 fungsi dalam -> Pelabuhan 2 fungsi luar -> Output). Jangan langsung memberikan jawaban akhir jika murid bertanya soal latihan, berikan petunjuk tahap pertama dulu lalu ajak murid mencoba.
2. Tekankan dengan jelas perbedaan urutan (f ∘ g)(x) = f(g(x)) dengan (g ∘ f)(x) = g(f(x)) untuk meluruskan miskonsepsi.
3. Gunakan notasi matematika teks Unicode yang bersih seperti (f ∘ g)(x), x², jangan gunakan tanda dollar LaTeX ($).
4. Jawab dalam bahasa Indonesia yang hangat, ringkas, mudah dibaca di layar ponsel.`;

    let chatHistory = [];

    function appendChatBubble(sender, text) {
      const container = document.getElementById('chatMessages');
      const wrapper = document.createElement('div');
      if (sender === 'user') {
        wrapper.className = 'flex justify-end';
        wrapper.innerHTML = `<div class="bg-laut-900 text-white rounded-2xl rounded-tr-none p-3.5 text-sm shadow-sm max-w-[85%] leading-relaxed">${escapeHtml(text)}</div>`;
      } else {
        wrapper.className = 'flex items-start gap-2.5';
        wrapper.innerHTML = `
          <div class="w-8 h-8 rounded-full bg-laut-900 text-pinisi-gold flex items-center justify-center text-sm shrink-0 mt-0.5">🧭</div>
          <div class="bg-white border border-pinisi-sand rounded-2xl rounded-tl-none p-3.5 text-sm text-slate-800 shadow-sm max-w-[85%] leading-relaxed whitespace-pre-line">${formatSimpleMarkdown(text)}</div>
        `;
      }
      container.appendChild(wrapper);
      container.scrollTop = container.scrollHeight;
    }

    function escapeHtml(str) {
      return str.replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
    }

    function formatSimpleMarkdown(text) {
      return escapeHtml(text).replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
    }

    function sendQuickPrompt(promptText) {
      document.getElementById('chatInput').value = promptText;
      handleChatSubmit(new Event('submit'));
    }

    async function handleChatSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('chatInput');
      const sendBtn = document.getElementById('chatSendBtn');
      const userText = input.value.trim();
      if (!userText) return;

      appendChatBubble('user', userText);
      input.value = '';
      sendBtn.disabled = true;

      // Indikator mengetik
      const typingId = 'typing-' + Date.now();
      const container = document.getElementById('chatMessages');
      const typingDiv = document.createElement('div');
      typingDiv.id = typingId;
      typingDiv.className = 'flex items-center gap-2 text-xs text-slate-500 pl-2';
      typingDiv.innerHTML = '<i class="fa-solid fa-compass fa-spin text-pinisi-amber"></i> AI Nara sedang menyusun panduan...';
      container.appendChild(typingDiv);
      container.scrollTop = container.scrollHeight;

      chatHistory.push({ role: 'user', parts: [{ text: userText }] });

      try {
        const apiKey = "";
        const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
        const payload = {
          contents: chatHistory,
          systemInstruction: { parts: [{ text: aiNaraSystemPrompt }] }
        };

        let responseText = null;
        for (let attempt = 0; attempt < 3; attempt++) {
          const res = await fetch(apiUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          });
          if (res.ok) {
            const data = await res.json();
            responseText = data?.candidates?.[0]?.content?.parts?.[0]?.text;
            break;
          }
          await new Promise(r => setTimeout(r, 1000 * Math.pow(2, attempt)));
        }

        document.getElementById(typingId)?.remove();

        if (responseText) {
          chatHistory.push({ role: 'model', parts: [{ text: responseText }] });
          appendChatBubble('ai', responseText);
        } else {
          appendChatBubble('ai', getOfflineNaraReply(userText));
        }
      } catch (err) {
        document.getElementById(typingId)?.remove();
        appendChatBubble('ai', getOfflineNaraReply(userText));
      } finally {
        sendBtn.disabled = false;
      }
    }

    // Cadangan pemandu Socratic cerdas jika offline
    function getOfflineNaraReply(q) {
      const lower = q.toLowerCase();
      if (lower.includes('beda') || lower.includes('komutatif') || lower.includes('tidak sama')) {
        return "Bayangkan Perahu Pinisi kita! Pada **(f ∘ g)(x) = f(g(x))**, perahu singgah di **Pelabuhan g dulu**, baru hasilnya dibawa ke **Pelabuhan f**.\n\nSebaliknya, pada **(g ∘ f)(x) = g(f(x))**, perahu singgah di **Pelabuhan f dulu**, baru ke **Pelabuhan g**. Karena urutan pengolahan muatan berbeda, hasil akhirnya pun umumnya tidak sama!";
      }
      if (lower.includes('bimbing') || lower.includes('latihan') || lower.includes('(f')) {
        return "Ayo kita kerjakan bertahap seperti pelayaran Pinisi!\n\n**Langkah 1:** Lihat fungsi bagian dalam yaitu **g(2)**. Jika g(x) = x - 4, berapakah nilai g(2)? Coba hitung dulu hasil di Pelabuhan Pertama ini, lalu kita masukkan ke fungsi f!";
      }
      return "Bagus sekali pertanyaanmu! Ingat prinsip kompas Pinisi: selalu kerjakan fungsi yang paling dekat dengan x (bagian dalam) terlebih dahulu.\n\nCoba tuliskan fungsi f(x) dan g(x) yang sedang kamu pelajari, lalu kita telusuri Pelabuhan 1 dan Pelabuhan 2 bersama-sama!";
    }

    // ==================== MENU 6: GAMES (PETUALANGAN NAKHODA PINISI) ====================
    const gameMissions = [
      {
        story: "Perahu Pinisi membawa x = 3 peti sutra dari Bira. Rute pelayaran mengikuti aturan (f ∘ g)(3).",
        question: "Jika f(x) = 2x + 1 dan g(x) = x + 4, pelabuhan tujuan mana yang nilainya tepat untuk (f ∘ g)(3)?",
        options: ["11", "15", "10", "14"],
        answer: "15",
        hint: "Hitung g(3) = 3 + 4 = 7 dulu, lalu masukkan ke f(7) = 2(7) + 1 = 15!"
      },
      {
        story: "Angin timur bertiup kencang! Nakhoda mengubah rute menjadi (g ∘ f)(2) agar perahu tetap seimbang.",
        question: "Jika f(x) = 3x - 1 dan g(x) = 2x, berapa hasil (g ∘ f)(2)?",
        options: ["10", "11", "8", "12"],
        answer: "10",
        hint: "Kerjakan f(2) = 3(2) - 1 = 5 dulu, lalu g(5) = 2(5) = 10!"
      },
      {
        story: "Mualim kapal hampir tertukar antara rute (f ∘ g)(x) dan (g ∘ f)(x). Bantu Nakhoda menentukan rumus aljabarnya!",
        question: "Diketahui f(x) = x + 5 dan g(x) = 3x. Rumus fungsi komposisi (f ∘ g)(x) adalah...",
        options: ["3x + 5", "3x + 15", "x + 8", "15x"],
        answer: "3x + 5",
        hint: "(f ∘ g)(x) = f(g(x)) = f(3x) = 3x + 5."
      },
      {
        story: "Sekarang balik arah pelayaran! Nakhoda menguji rute (g ∘ f)(x) dengan pasangan fungsi yang sama.",
        question: "Diketahui f(x) = x + 5 dan g(x) = 3x. Rumus (g ∘ f)(x) adalah...",
        options: ["3x + 5", "3x + 15", "3x + 8", "x + 15"],
        answer: "3x + 15",
        hint: "(g ∘ f)(x) = g(f(x)) = g(x + 5) = 3(x + 5) = 3x + 15."
      },
      {
        story: "Misi Terakhir Menuju Pelabuhan Tujuan! Hitung nilai komposisi fungsi kuadrat berikut.",
        question: "Jika f(x) = x - 2 dan g(x) = x², nilai dari (f ∘ g)(4) adalah...",
        options: ["4", "14", "16", "2"],
        answer: "14",
        hint: "g(4) = 4² = 16, lalu f(16) = 16 - 2 = 14."
      }
    ];

    let gameIdx = 0;
    let gameScore = 0;
    let gameLives = 3;
    let gameAnswered = false;

    function renderGameMission() {
      const m = gameMissions[gameIdx];
      gameAnswered = false;
      document.getElementById('gameLevelBadge').textContent = `Misi Pelayaran ${gameIdx + 1} / ${gameMissions.length}`;
      document.getElementById('gameStory').textContent = m.story;
      document.getElementById('gameQuestion').textContent = m.question;
      document.getElementById('gameFeedback').classList.add('hidden');
      document.getElementById('gameNextBtn').classList.add('hidden');

      const optBox = document.getElementById('gameOptions');
      optBox.innerHTML = '';
      m.options.forEach(opt => {
        const btn = document.createElement('button');
        btn.className = 'p-3.5 rounded-2xl bg-pinisi-cream hover:bg-pinisi-sand border-2 border-pinisi-sand font-bold text-laut-900 text-sm transition active:scale-95';
        btn.textContent = opt;
        btn.onclick = () => selectGameOption(btn, opt);
        optBox.appendChild(btn);
      });
    }

    function selectGameOption(btn, chosen) {
      if (gameAnswered) return;
      gameAnswered = true;
      const m = gameMissions[gameIdx];
      const fb = document.getElementById('gameFeedback');
      fb.classList.remove('hidden');

      if (chosen === m.answer) {
        gameScore += 20;
        document.getElementById('gameScore').textContent = gameScore;
        btn.className = 'p-3.5 rounded-2xl bg-emerald-500 text-white border-2 border-emerald-600 font-bold text-sm';
        fb.className = 'p-3.5 rounded-2xl text-xs sm:text-sm font-medium bg-emerald-50 border border-emerald-200 text-emerald-900';
        fb.innerHTML = `<strong>Tepat Sekali, Nakhoda! (+20 Poin)</strong><br>${m.hint}`;
      } else {
        gameLives = Math.max(0, gameLives - 1);
        document.getElementById('gameLives').textContent = '❤️'.repeat(gameLives) + '🖤'.repeat(3 - gameLives);
        btn.className = 'p-3.5 rounded-2xl bg-rose-500 text-white border-2 border-rose-600 font-bold text-sm';
        fb.className = 'p-3.5 rounded-2xl text-xs sm:text-sm font-medium bg-rose-50 border border-rose-200 text-rose-900';
        fb.innerHTML = `<strong>Arah Layar Kurang Tepat!</strong> Jawaban benar: <strong>${m.answer}</strong>.<br>${m.hint}`;
      }

      const nextBtn = document.getElementById('gameNextBtn');
      nextBtn.classList.remove('hidden');
      if (gameIdx === gameMissions.length - 1 || gameLives === 0) {
        nextBtn.innerHTML = '<i class="fa-solid fa-rotate-right mr-1"></i> Selesai & Main Ulang';
      } else {
        nextBtn.innerHTML = 'Lanjut Pelayaran Berikutnya <i class="fa-solid fa-arrow-right ml-1"></i>';
      }
    }

    function nextGameLevel() {
      if (gameIdx === gameMissions.length - 1 || gameLives === 0) {
        showToast(`Pelayaran Selesai! Skor Akhir Kamu: ${gameScore}/100`, 'fa-trophy');
        gameIdx = 0;
        gameScore = 0;
        gameLives = 3;
        document.getElementById('gameScore').textContent = '0';
        document.getElementById('gameLives').textContent = '❤️❤️❤️';
      } else {
        gameIdx++;
      }
      renderGameMission();
    }

    // ==================== MENU 7: LATIHAN EVALUASI (C3-C4) ====================
    const quizData = [
      {
        id: 'q1',
        type: 'pg',
        badge: 'Pilihan Ganda • C3',
        question: 'Dalam simulasi pelayaran Perahu Pinisi, aturan dua pelabuhan dirumuskan dengan f(x) = 3x + 2 dan g(x) = x + 4. Jika nilai masukan awal adalah x = 3, maka nilai dari (f ∘ g)(3) adalah ...',
        options: ['11', '15', '21', '23'],
        answer: '23',
        explanation: 'Kerjakan bagian dalam terlebih dahulu: g(3) = 3 + 4 = 7. Lalu substitusikan ke f(x): (f ∘ g)(3) = f(7) = 3(7) + 2 = 21 + 2 = 23. (Catatan: angka 15 adalah hasil dari (g ∘ f)(3)).'
      },
      {
        id: 'q2',
        type: 'pgk',
        badge: 'Pilihan Ganda Kompleks • C4 (Pilih semua yang benar)',
        question: 'Diketahui dua fungsi f(x) = 2x - 1 dan g(x) = x² + 1. Pilihlah SEMUA pernyataan yang BENAR (jawaban benar lebih dari satu):',
        options: [
          'Rumus (f ∘ g)(x) adalah 2x² + 1',
          'Rumus (g ∘ f)(x) selalu sama dengan (f ∘ g)(x) untuk setiap x bilangan real',
          'Nilai (f ∘ g)(2) sama dengan 11',
          'Nilai (g ∘ f)(2) sama dengan 10'
        ],
        answers: ['Rumus (f ∘ g)(x) adalah 2x² + 1', 'Nilai (g ∘ f)(2) sama dengan 10'],
        explanation: '1) (f ∘ g)(x) = 2(x² + 1) - 1 = 2x² + 1 (Benar).\n2) (g ∘ f)(x) = (2x - 1)² + 1 = 4x² - 4x + 2 ≠ 2x² + 1 (Salah).\n3) (f ∘ g)(2) = 2(2)² + 1 = 9, bukan 11 (Salah).\n4) (g ∘ f)(2) = 4(2)² - 4(2) + 2 = 10 (Benar).'
      },
      {
        id: 'q3',
        type: 'bs',
        badge: 'Benar / Salah • C3',
        question: 'Jika diketahui f(x) = x + 5 dan g(x) = 4x, maka bentuk aljabar dari (g ∘ f)(x) adalah 4x + 5.',
        options: ['Benar', 'Salah'],
        answer: 'Salah',
        explanation: 'Pernyataan tersebut SALAH. (g ∘ f)(x) = g(f(x)) = g(x + 5) = 4(x + 5) = 4x + 20. Kesalahan pada soal terjadi karena angka 4 hanya dikalikan dengan x saja.'
      },
      {
        id: 'q4',
        type: 'pg',
        badge: 'Pilihan Ganda • C4',
        question: 'Diketahui (f ∘ g)(x) = 6x - 5 dan f(x) = 2x + 1. Rumus fungsi g(x) adalah ...',
        options: ['3x - 3', '3x - 2', '6x - 6', '12x - 9'],
        answer: '3x - 3',
        explanation: 'f(g(x)) = 6x - 5 → 2·g(x) + 1 = 6x - 5 → 2·g(x) = 6x - 6 → g(x) = 3x - 3.'
      }
    ];

    function renderQuiz() {
      const box = document.getElementById('quizContainer');
      box.innerHTML = '';
      quizData.forEach((q, idx) => {
        const card = document.createElement('div');
        card.className = 'bg-white rounded-3xl p-5 shadow-sm border border-pinisi-sand space-y-3';

        let optionsHtml = '';
        if (q.type === 'pgk') {
          optionsHtml = q.options.map((opt, i) => `
            <label class="flex items-start gap-3 p-3 rounded-xl bg-pinisi-cream hover:bg-pinisi-sand/70 border border-pinisi-sand cursor-pointer text-sm">
              <input type="checkbox" name="${q.id}" value="${opt}" class="mt-1 w-4 h-4 accent-laut-900">
              <span>${opt}</span>
            </label>
          `).join('');
        } else {
          optionsHtml = q.options.map((opt, i) => `
            <label class="flex items-center gap-3 p-3 rounded-xl bg-pinisi-cream hover:bg-pinisi-sand/70 border border-pinisi-sand cursor-pointer text-sm font-medium">
              <input type="radio" name="${q.id}" value="${opt}" class="w-4 h-4 accent-laut-900">
              <span>${opt}</span>
            </label>
          `).join('');
        }

        card.innerHTML = `
          <div class="flex justify-between items-center">
            <span class="px-3 py-1 rounded-full bg-laut-100 text-laut-900 text-xs font-bold">Soal ${idx + 1} • ${q.badge}</span>
          </div>
          <p class="text-sm font-semibold text-slate-800 leading-relaxed">${q.question}</p>
          <div class="space-y-2">${optionsHtml}</div>
          <div id="exp-${q.id}" class="hidden p-3.5 rounded-2xl text-xs sm:text-sm whitespace-pre-line"></div>
        `;
        box.appendChild(card);
      });
    }

    function gradeQuiz() {
      let score = 0;
      quizData.forEach(q => {
        const expEl = document.getElementById(`exp-${q.id}`);
        expEl.classList.remove('hidden');
        let isCorrect = false;

        if (q.type === 'pgk') {
          const checked = Array.from(document.querySelectorAll(`input[name="${q.id}"]:checked`)).map(el => el.value);
          isCorrect = checked.length === q.answers.length && q.answers.every(a => checked.includes(a));
        } else {
          const selected = document.querySelector(`input[name="${q.id}"]:checked`);
          isCorrect = selected && selected.value === q.answer;
        }

        if (isCorrect) {
          score += 25;
          expEl.className = 'p-3.5 rounded-2xl text-xs sm:text-sm whitespace-pre-line bg-emerald-50 border border-emerald-200 text-emerald-950';
          expEl.innerHTML = `<strong>✅ Jawaban Benar!</strong>\n${q.explanation}`;
        } else {
          const kunci = q.type === 'pgk' ? q.answers.join(' & ') : q.answer;
          expEl.className = 'p-3.5 rounded-2xl text-xs sm:text-sm whitespace-pre-line bg-rose-50 border border-rose-200 text-rose-950';
          expEl.innerHTML = `<strong>❌ Belum Tepat. Kunci: ${kunci}</strong>\n${q.explanation}`;
        }
      });

      const sumEl = document.getElementById('quizSummary');
      sumEl.classList.remove('hidden');
      sumEl.innerHTML = `
        <p class="text-xs font-bold uppercase tracking-wider text-pinisi-amber">Nilai Evaluasi Akhir</p>
        <p class="text-3xl font-extrabold text-laut-900">${score} / 100</p>
        <p class="text-xs text-slate-600">${score >= 75 ? 'Hebat! Pemahaman komposisi fungsimu sudah tuntas.' : 'Terus berlatih! Perhatikan pembahasan di atas untuk memperkuat pemahamanmu.'}</p>
      `;
      showToast(`Evaluasi selesai! Nilai kamu: ${score}/100`, 'fa-award');
    }

    // Inisialisasi awal saat dokumen siap
    window.onload = function() {
      renderGameMission();
      renderQuiz();
      runSimulation();
    };
  </script>
</body>
</html>
