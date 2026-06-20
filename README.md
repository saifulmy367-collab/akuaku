<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SDC Group | Holding Company & F&B Innovation</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome untuk Icon -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            dark: '#0f172a',
                            primary: '#1e3a8a',
                            secondary: '#3b82f6',
                            accent: '#f59e0b',
                            light: '#f8fafc'
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-brand-light text-slate-800 font-sans antialiased">

    <!-- NAVIGATION -->
    <nav class="bg-white/90 backdrop-blur-md shadow-sm fixed w-full z-50 transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <div class="flex-shrink-0">
                    <span class="text-2xl font-black tracking-wider text-brand-primary">SDC <span class="text-brand-accent">GROUP</span></span>
                </div>
                <div class="hidden md:block">
                    <div class="ml-10 flex items-baseline space-x-6">
                        <a href="#home" class="hover:text-brand-secondary px-3 py-2 text-sm font-semibold transition-colors">Home</a>
                        <a href="#tentang" class="hover:text-brand-secondary px-3 py-2 text-sm font-semibold transition-colors">Tentang Kami</a>
                        <a href="#visi-misi" class="hover:text-brand-secondary px-3 py-2 text-sm font-semibold transition-colors">Visi & Misi</a>
                        <a href="#unit-bisnis" class="hover:text-brand-secondary px-3 py-2 text-sm font-semibold transition-colors">Unit Bisnis</a>
                        <a href="#struktur" class="hover:text-brand-secondary px-3 py-2 text-sm font-semibold transition-colors">Struktur</a>
                        <a href="#galeri" class="hover:text-brand-secondary px-3 py-2 text-sm font-semibold transition-colors">Galeri</a>
                        <a href="#karir" class="hover:text-brand-secondary px-3 py-2 text-sm font-semibold transition-colors">Karir</a>
                        <a href="#kontak" class="bg-brand-primary text-white hover:bg-brand-secondary px-4 py-2 rounded-lg text-sm font-semibold transition-all shadow-md">Hubungi Kami</a>
                    </div>
                </div>
                <!-- Mobile menu button -->
                <div class="md:hidden">
                    <button id="mobile-menu-btn" class="text-slate-600 hover:text-brand-primary focus:outline-none">
                        <i class="fa-solid fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
        </div>
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-slate-100 px-4 pt-2 pb-6 space-y-2 shadow-lg">
            <a href="#home" class="block mobile-link px-3 py-2 rounded-md text-base font-medium hover:bg-slate-50">Home</a>
            <a href="#tentang" class="block mobile-link px-3 py-2 rounded-md text-base font-medium hover:bg-slate-50">Tentang Kami</a>
            <a href="#visi-misi" class="block mobile-link px-3 py-2 rounded-md text-base font-medium hover:bg-slate-50">Visi & Misi</a>
            <a href="#unit-bisnis" class="block mobile-link px-3 py-2 rounded-md text-base font-medium hover:bg-slate-50">Unit Bisnis</a>
            <a href="#struktur" class="block mobile-link px-3 py-2 rounded-md text-base font-medium hover:bg-slate-50">Struktur</a>
            <a href="#galeri" class="block mobile-link px-3 py-2 rounded-md text-base font-medium hover:bg-slate-50">Galeri</a>
            <a href="#karir" class="block mobile-link px-3 py-2 rounded-md text-base font-medium hover:bg-slate-50">Karir</a>
            <a href="#kontak" class="block mobile-link px-3 py-2 rounded-md text-base font-medium bg-brand-primary text-white text-center">Hubungi Kami</a>
        </div>
    </nav>

    <!-- 1. HERO SECTION -->
    <section id="home" class="relative pt-32 pb-24 md:pt-48 md:pb-40 bg-gradient-to-br from-brand-dark to-slate-800 text-white overflow-hidden">
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#3b82f6_1px,transparent_1px)] [background-size:16px_16px]"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="text-center max-w-3xl mx-auto">
                <span class="inline-block bg-brand-secondary/20 text-brand-secondary px-4 py-1.5 rounded-full text-sm font-semibold uppercase tracking-wider mb-6 border border-brand-secondary/30">Welcome to SDC Group</span>
                <h1 class="text-4xl md:text-6xl font-black tracking-tight mb-6 leading-tight">
                    Membangun Masa Depan Kuliner Indonesia yang <span class="text-transparent bg-clip-text bg-gradient-to-r from-brand-secondary to-brand-accent">Berkualitas & Berkelanjutan</span>
                </h1>
                <p class="text-lg md:text-xl text-slate-300 mb-10 leading-relaxed">
                    Sebagai perusahaan induk strategis, SDC Group menaungi dan mengintegrasikan berbagai unit bisnis kuliner unggulan untuk memberikan cita rasa terbaik dan pelayanan prima kepada masyarakat.
                </p>
                <div class="flex flex-col sm:flex-row justify-center gap-4">
                    <a href="#tentang" class="bg-brand-secondary hover:bg-blue-600 text-white font-bold px-8 py-4 rounded-xl shadow-lg shadow-brand-secondary/20 transition-all transform hover:-translate-y-0.5 text-center">
                        Pelajari Lebih Lanjut <i class="fa-solid fa-arrow-right ml-2"></i>
                    </a>
                    <a href="#unit-bisnis" class="bg-white/10 hover:bg-white/20 text-white border border-white/20 font-bold px-8 py-4 rounded-xl transition-all text-center">
                        Lihat Unit Bisnis
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- 2. TENTANG KAMI -->
    <section id="tentang" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid lg:grid-cols-2 gap-12 items-center">
                <div>
                    <span class="text-brand-secondary font-bold uppercase tracking-widest text-sm">Profil Perusahaan</span>
                    <h2 class="text-3xl md:text-4xl font-bold text-brand-dark mt-2 mb-6">Bertumbuh Bersama Cita Rasa dan Sinergi Integritas</h2>
                    <p class="text-slate-600 mb-4 leading-relaxed">
                        Berawal dari visi sederhana untuk menyajikan hidangan berkualitas tinggi, **SDC Group** didirikan sebagai perusahaan induk (*holding company*) yang berfokus pada pengelolaan dan pengembangan ekosistem industri Food & Beverage (F&B) yang dinamis. 
                    </p>
                    <p class="text-slate-600 mb-6 leading-relaxed">
                        Kami mengonsolidasikan berbagai merek kuliner populer ke dalam satu manajemen profesional demi memastikan standar mutu operasional, efisiensi rantai pasok, dan inovasi produk yang berkelanjutan di setiap anak perusahaan kami.
                    </p>
                    <div class="border-l-4 border-brand-accent pl-4 italic text-slate-700 bg-slate-50 py-3 rounded-r-lg">
                        "Integritas dalam menyajikan keaslian rasa dan profesionalisme manajemen adalah kunci pertumbuhan kami di industri F&B."
                    </div>
                </div>
                <div class="bg-slate-50 p-8 rounded-3xl border border-slate-100 shadow-sm grid sm:grid-cols-2 gap-6">
                    <div class="p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
                        <div class="w-12 h-12 bg-amber-100 rounded-xl flex items-center justify-center text-brand-accent text-xl font-bold mb-4">01</div>
                        <h4 class="font-bold text-lg mb-2">Integritas</h4>
                        <p class="text-sm text-slate-500">Menjaga kejujuran dan standar etika tinggi dalam setiap lini bisnis operasional kami.</p>
                    </div>
                    <div class="p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
                        <div class="w-12 h-12 bg-blue-100 rounded-xl flex items-center justify-center text-brand-secondary text-xl font-bold mb-4">02</div>
                        <h4 class="font-bold text-lg mb-2">Inovasi Rasa</h4>
                        <p class="text-sm text-slate-500">Terus beradaptasi menciptakan menu kreatif tanpa menghilangkan cita rasa otentik.</p>
                    </div>
                    <div class="p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
                        <div class="w-12 h-12 bg-green-100 rounded-xl flex items-center justify-center text-green-600 text-xl font-bold mb-4">03</div>
                        <h4 class="font-bold text-lg mb-2">Kualitas Mutu</h4>
                        <p class="text-sm text-slate-500">Memastikan bahan baku segar dan proses higienis bersertifikasi resmi.</p>
                    </div>
                    <div class="p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
                        <div class="w-12 h-12 bg-purple-100 rounded-xl flex items-center justify-center text-purple-600 text-xl font-bold mb-4">04</div>
                        <h4 class="font-bold text-lg mb-2">Sinergi</h4>
                        <p class="text-sm text-slate-500">Membangun kolaborasi solid antar anak perusahaan demi kesuksesan bersama.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 3. VISI DAN MISI -->
    <section id="visi-misi" class="py-20 bg-brand-dark text-white relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-16">
                <span class="text-brand-secondary font-bold uppercase tracking-widest text-sm">Arah & Tujuan</span>
                <h2 class="text-3xl md:text-4xl font-bold mt-2">Visi & Misi Perusahaan</h2>
            </div>
            <div class="grid md:grid-cols-2 gap-12">
                <!-- Visi -->
                <div class="bg-slate-800/50 p-8 rounded-3xl border border-slate-700/50 flex flex-col justify-between">
                    <div>
                        <div class="w-14 h-14 bg-brand-secondary/20 rounded-2xl flex items-center justify-center text-brand-secondary text-2xl mb-6">
                            <i class="fa-solid fa-eye"></i>
                        </div>
                        <h3 class="text-2xl font-bold mb-4">Visi Kami</h3>
                        <p class="text-slate-300 leading-relaxed text-lg">
                            Menjadi grup perusahaan induk F&B terkemuka di Indonesia yang dikenal karena keunggulan operasional, inovasi merek yang berkelanjutan, serta komitmen kuat dalam melestarikan sekaligus memajukan warisan kuliner Nusantara yang adaptif terhadap zaman.
                        </p>
                    </div>
                </div>
                <!-- Misi -->
                <div class="bg-slate-800/50 p-8 rounded-3xl border border-slate-700/50">
                    <div class="w-14 h-14 bg-brand-accent/20 rounded-2xl flex items-center justify-center text-brand-accent text-2xl mb-6">
                        <i class="fa-solid fa-bullseye"></i>
                    </div>
                    <h3 class="text-2xl font-bold mb-4">Misi Kami</h3>
                    <ul class="space-y-4 text-slate-300">
                        <li class="flex items-start">
                            <i class="fa-solid fa-circle-check text-brand-accent mt-1.5 mr-3 flex-shrink-0"></i>
                            <span>Menyediakan sistem manajemen korporasi yang profesional dan suportif bagi pertumbuhan seluruh anak perusahaan.</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fa-solid fa-circle-check text-brand-accent mt-1.5 mr-3 flex-shrink-0"></i>
                            <span>Menjaga konsistensi rasa, mutu higienitas, dan standarisasi layanan di setiap outlet unit bisnis.</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fa-solid fa-circle-check text-brand-accent mt-1.5 mr-3 flex-shrink-0"></i>
                            <span>Mengembangkan bakat SDM internal secara kontinu demi melahirkan pemimpin industri kuliner masa depan.</span>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- 4. UNIT BISNIS / ANAK PERUSAHAAN -->
    <section id="unit-bisnis" class="py-20 md:py-28 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-16">
                <span class="text-brand-secondary font-bold uppercase tracking-widest text-sm">Grup Portofolio</span>
                <h2 class="text-3xl md:text-4xl font-bold text-brand-dark mt-2 mb-4">Unit Bisnis & Anak Perusahaan</h2>
                <p class="text-slate-500">Pusat informasi dan direktori resmi seluruh merek dagang kuliner yang bernaung di bawah payung hukum manajemen SDC Group.</p>
            </div>
            
            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
                <!-- Unit 1 -->
                <div class="bg-white rounded-2xl overflow-hidden shadow-sm hover:shadow-xl transition-all border border-slate-100 flex flex-col justify-between group">
                    <div>
                        <!-- Placeholder Logo / Gambar -->
                        <div class="bg-sky-100 h-48 flex items-center justify-center relative overflow-hidden">
                            <div class="text-sky-600 text-center p-4">
                                <i class="fa-solid fa-cow text-5xl mb-2 group-hover:scale-110 transition-transform"></i>
                                <p class="text-xs font-bold uppercase tracking-widest">F&B - Dairy Product</p>
                            </div>
                        </div>
                        <div class="p-6">
                            <h3 class="text-xl font-bold text-brand-dark mb-2">Sahabat Susu Segar</h3>
                            <p class="text-sm text-slate-600 leading-relaxed">
                                Produsen dan jaringan outlet minuman susu sapi murni lokal dengan varian rasa modern yang sehat, segar, dan higienis.
                            </p>
                        </div>
                    </div>
                    <div class="p-6 pt-0">
                        <a href="#" class="block w-full text-center bg-slate-100 hover:bg-brand-primary hover:text-white text-brand-primary text-sm font-semibold py-2.5 px-4 rounded-xl transition-all">
                            Kunjungi Website <i class="fa-solid fa-arrow-up-right-from-square ml-1 text-xs"></i>
                        </a>
                    </div>
                </div>

                <!-- Unit 2 -->
                <div class="bg-white rounded-2xl overflow-hidden shadow-sm hover:shadow-xl transition-all border border-slate-100 flex flex-col justify-between group">
                    <div>
                        <div class="bg-amber-100 h-48 flex items-center justify-center relative overflow-hidden">
                            <div class="text-amber-700 text-center p-4">
                                <i class="fa-solid fa-fire text-5xl mb-2 group-hover:scale-110 transition-transform"></i>
                                <p class="text-xs font-bold uppercase tracking-widest">F&B - Traditional Culinary</p>
                            </div>
                        </div>
                        <div class="p-6">
                            <h3 class="text-xl font-bold text-brand-dark mb-2">Sahabat Sego Sambel Manahan</h3>
                            <p class="text-sm text-slate-600 leading-relaxed">
                                Penyedia kuliner tradisional nasi sambal pedas autentik khas Manahan dengan pilihan lauk penyetan yang lengkap.
                            </p>
                        </div>
                    </div>
                    <div class="p-6 pt-0">
                        <a href="#" class="block w-full text-center bg-slate-100 hover:bg-brand-primary hover:text-white text-brand-primary text-sm font-semibold py-2.5 px-4 rounded-xl transition-all">
                            Kunjungi Website <i class="fa-solid fa-arrow-up-right-from-square ml-1 text-xs"></i>
                        </a>
                    </div>
                </div>

                <!-- Unit 3 -->
                <div class="bg-white rounded-2xl overflow-hidden shadow-sm hover:shadow-xl transition-all border border-slate-100 flex flex-col justify-between group">
                    <div>
                        <div class="bg-orange-100 h-48 flex items-center justify-center relative overflow-hidden">
                            <div class="text-orange-700 text-center p-4">
                                <i class="fa-solid fa-pepper-hot text-5xl mb-2 group-hover:scale-110 transition-transform"></i>
                                <p class="text-xs font-bold uppercase tracking-widest">F&B - Casual Dining</p>
                            </div>
                        </div>
                        <div class="p-6">
                            <h3 class="text-xl font-bold text-brand-dark mb-2">Sahabat Sego Sambel Honggowongso</h3>
                            <p class="text-sm text-slate-600 leading-relaxed">
                                Cabang kuliner sego sambel premium berkonsep nyaman di area Honggowongso yang ramah untuk makan bersama keluarga.
                            </p>
                        </div>
                    </div>
                    <div class="p-6 pt-0">
                        <a href="#" class="block w-full text-center bg-slate-100 hover:bg-brand-primary hover:text-white text-brand-primary text-sm font-semibold py-2.5 px-4 rounded-xl transition-all">
                            Kunjungi Website <i class="fa-solid fa-arrow-up-right-from-square ml-1 text-xs"></i>
                        </a>
                    </div>
                </div>

                <!-- Unit 4 -->
                <div class="bg-white rounded-2xl overflow-hidden shadow-sm hover:shadow-xl transition-all border border-slate-100 flex flex-col justify-between group">
                    <div>
                        <div class="bg-emerald-100 h-48 flex items-center justify-center relative overflow-hidden">
                            <div class="text-emerald-700 text-center p-4">
                                <i class="fa-solid fa-bowl-food text-5xl mb-2 group-hover:scale-110 transition-transform"></i>
                                <p class="text-xs font-bold uppercase tracking-widest">F&B - Heritage Soup</p>
                            </div>
                        </div>
                        <div class="p-6">
                            <h3 class="text-xl font-bold text-brand-dark mb-2">Soto Seger Manahan</h3>
                            <p class="text-sm text-slate-600 leading-relaxed">
                                Restoran soto berkuah bening segar khas tradisi lokal dengan racikan rempah warisan yang kaya rasa nan menggugah selera.
                            </p>
                        </div>
                    </div>
                    <div class="p-6 pt-0">
                        <a href="#" class="block w-full text-center bg-slate-100 hover:bg-brand-primary hover:text-white text-brand-primary text-sm font-semibold py-2.5 px-4 rounded-xl transition-all">
                            Kunjungi Website <i class="fa-solid fa-arrow-up-right-from-square ml-1 text-xs"></i>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 5. STRUKTUR PERUSAHAAN -->
    <section id="struktur" class="py-20 bg-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-16">
                <span class="text-brand-secondary font-bold uppercase tracking-widest text-sm">Tata Kelola Organisasi</span>
                <h2 class="text-3xl md:text-4xl font-bold text-brand-dark mt-2 mb-4">Struktur Hubungan Bisnis</h2>
                <p class="text-slate-500">Bagan integrasi komando strategis dan kolaborasi fungsional SDC Group terhadap seluruh unit usaha anak perusahaan.</p>
            </div>

            <!-- Bagan Struktur Modern Interaktif -->
            <div class="flex flex-col items-center space-y-8">
                <!-- Parent -->
                <div class="bg-brand-dark text-white p-6 rounded-2xl shadow-md text-center w-64 border-2 border-brand-secondary">
                    <span class="text-xs text-brand-secondary font-bold uppercase tracking-wider">Holding Company</span>
                    <h3 class="text-xl font-black tracking-wide mt-1">SDC GROUP</h3>
                    <p class="text-xs text-slate-400 mt-1">Manajemen Pusat & Kebijakan Strategis</p>
                </div>

                <!-- Connector Line Vertical -->
                <div class="w-1 h-10 bg-brand-secondary"></div>

                <!-- Core Support Level -->
                <div class="bg-slate-50 text-slate-700 px-6 py-3 rounded-xl border border-slate-200 text-sm font-semibold shadow-sm">
                    Sistem Rantai Pasok, Keuangan, & Legal Terpadu
                </div>

                <!-- Connector Line Vertical -->
                <div class="w-1 h-10 bg-brand-secondary"></div>

                <!-- Children Level Grid -->
                <div class="grid grid-cols-2 md:grid-cols-4 gap-4 w-full text-center">
                    <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
                        <p class="text-xs text-sky-600 font-bold mb-1">Anak Perusahaan 01</p>
                        <h4 class="font-bold text-sm text-brand-dark">Sahabat Susu Segar</h4>
                    </div>
                    <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
                        <p class="text-xs text-amber-600 font-bold mb-1">Anak Perusahaan 02</p>
                        <h4 class="font-bold text-sm text-brand-dark">Sahabat Sego Sambel Manahan</h4>
                    </div>
                    <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
                        <p class="text-xs text-orange-600 font-bold mb-1">Anak Perusahaan 03</p>
                        <h4 class="font-bold text-sm text-brand-dark">Sahabat Sego Sambel Honggowongso</h4>
                    </div>
                    <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
                        <p class="text-xs text-emerald-600 font-bold mb-1">Anak Perusahaan 04</p>
                        <h4 class="font-bold text-sm text-brand-dark">Soto Seger Manahan</h4>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 6. GALERI KEGIATAN PERUSAHAAN -->
    <section id="galeri" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-16">
                <span class="text-brand-secondary font-bold uppercase tracking-widest text-sm">Dokumentasi</span>
                <h2 class="text-3xl md:text-4xl font-bold text-brand-dark mt-2 mb-4">Galeri Kegiatan Perusahaan</h2>
                <p class="text-slate-500">Sekilas aktivitas korporasi, peresmian outlet baru, serta kebersamaan tim di lingkungan SDC Group.</p>
            </div>

            <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
                <!-- Gallery Item 1 -->
                <div class="bg-slate-200 aspect-video rounded-xl overflow-hidden relative group cursor-pointer border border-slate-300 flex items-center justify-center">
                    <span class="text-slate-400 text-sm font-medium"><i class="fa-regular fa-image mr-2"></i>Outlet Opening.jpg</span>
                    <div class="absolute inset-0 bg-brand-dark/70 opacity-0 group-hover:opacity-100 transition-opacity flex flex-col justify-end p-4 text-white">
                        <h4 class="font-bold text-sm">Peresmian Outlet Baru</h4>
                        <p class="text-xs text-slate-300">Ekspansi Unit Bisnis</p>
                    </div>
                </div>
                <!-- Gallery Item 2 -->
                <div class="bg-slate-200 aspect-video rounded-xl overflow-hidden relative group cursor-pointer border border-slate-300 flex items-center justify-center">
                    <span class="text-slate-400 text-sm font-medium"><i class="fa-regular fa-image mr-2"></i>Annual Gathering.jpg</span>
                    <div class="absolute inset-0 bg-brand-dark/70 opacity-0 group-hover:opacity-100 transition-opacity flex flex-col justify-end p-4 text-white">
                        <h4 class="font-bold text-sm">Rapat Kerja & Gathering Tahunan</h4>
                        <p class="text-xs text-slate-300">Sinergi Manajemen</p>
                    </div>
                </div>
                <!-- Gallery Item 3 -->
                <div class="bg-slate-200 aspect-video rounded-xl overflow-hidden relative group cursor-pointer border border-slate-300 flex items-center justify-center">
                    <span class="text-slate-400 text-sm font-medium"><i class="fa-regular fa-image mr-2"></i>Quality Check.jpg</span>
                    <div class="absolute inset-0 bg-brand-dark/70 opacity-0 group-hover:opacity-100 transition-opacity flex flex-col justify-end p-4 text-white">
                        <h4 class="font-bold text-sm">Inspeksi Standar Mutu Kuliner</h4>
                        <p class="text-xs text-slate-300">Quality Assurance</p>
                    </div>
                </div>
                <!-- Gallery Item 4 -->
                <div class="bg-slate-200 aspect-video rounded-xl overflow-hidden relative group cursor-pointer border border-slate-300 flex items-center justify-center">
                    <span class="text-slate-400 text-sm font-medium"><i class="fa-regular fa-image mr-2"></i>CSR Activity.jpg</span>
                    <div class="absolute inset-0 bg-brand-dark/70 opacity-0 group-hover:opacity-100 transition-opacity flex flex-col justify-end p-4 text-white">
                        <h4 class="font-bold text-sm">Aksi Sosial Kemasyarakatan</h4>
                        <p class="text-xs text-slate-300">Corporate Social Responsibility</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 7. KARIR -->
    <section id="karir" class="py-20 bg-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 bg-gradient-to-r from-brand-primary to-blue-900 rounded-3xl p-8 md:p-12 text-white shadow-xl relative overflow-hidden">
            <div class="absolute right-0 bottom-0 opacity-10 text-9xl translate-x-10 translate-y-10">
                <i class="fa-solid fa-briefcase"></i>
            </div>
            <div class="relative z-10 max-w-2xl">
                <span class="bg-white/20 text-brand-accent px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider">Career Opportunities</span>
                <h2 class="text-3xl font-bold mt-4 mb-4">Mari Tumbuh Bersama SDC Group</h2>
                <p class="text-slate-200 mb-6 leading-relaxed">
                    Kami senantiasa mencari individu berbakat, berintegritas, dan memiliki passion besar di industri kuliner untuk bergabung menciptakan standar baru pelayanan hospitality terbaik di Indonesia.
                </p>
                <div class="bg-white/10 rounded-2xl p-6 border border-white/10 mb-8">
                    <h4 class="font-semibold mb-2 flex items-center text-brand-accent"><i class="fa-solid fa-graduation-cap mr-2"></i> Program Pengembangan SDM:</h4>
                    <p class="text-sm text-slate-300">Kami menyediakan jalur training intensif, penjaminan karir yang transparan, serta lingkungan kerja suportif yang mengutamakan work-life integration.</p>
                </div>
                <a href="mailto:recruitment@sdcgroup.co.id" class="inline-block bg-brand-accent hover:bg-amber-600 text-brand-dark font-bold px-6 py-3 rounded-xl transition-all shadow-md">
                    Kirim CV / Hubungi HRD <i class="fa-solid fa-envelope ml-1"></i>
                </a>
            </div>
        </div>
    </section>

    <!-- 8. KONTAK -->
    <section id="kontak" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid lg:grid-cols-3 gap-12">
                <!-- Info text -->
                <div class="lg:col-span-1">
                    <span class="text-brand-secondary font-bold uppercase tracking-widest text-sm">Hubungi Kami</span>
                    <h2 class="text-3xl font-bold text-brand-dark mt-2 mb-4">Koneksi Responsif</h2>
                    <p class="text-slate-600 mb-6">Punya pertanyaan seputar kemitraan waralaba, kerja sama suplai bahan baku, atau pertanyaan umum korporasi? Jangan ragu menghubungi manajemen kantor pusat kami.</p>
                    
                    <div class="flex space-x-4">
                        <a href="#" class="w-10 h-10 rounded-xl bg-white border border-slate-200 flex items-center justify-center text-slate-600 hover:text-brand-secondary hover:shadow-sm transition-all"><i class="fa-brands fa-instagram"></i></a>
                        <a href="#" class="w-10 h-10 rounded-xl bg-white border border-slate-200 flex items-center justify-center text-slate-600 hover:text-brand-secondary hover:shadow-sm transition-all"><i class="fa-brands fa-linkedin"></i></a>
                        <a href="#" class="w-10 h-10 rounded-xl bg-white border border-slate-200 flex items-center justify-center text-slate-600 hover:text-brand-secondary hover:shadow-sm transition-all"><i class="fa-brands fa-facebook"></i></a>
                    </div>
                </div>

                <!-- Info detail cards -->
                <div class="lg:col-span-2 grid sm:grid-cols-2 gap-6">
                    <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-100 flex items-start space-x-4">
                        <div class="w-10 h-10 bg-blue-50 text-brand-secondary rounded-lg flex items-center justify-center flex-shrink-0 text-lg"><i class="fa-solid fa-location-dot"></i></div>
                        <div>
                            <h4 class="font-bold text-brand-dark mb-1">Kantor Pusat</h4>
                            <p class="text-sm text-slate-500 leading-relaxed">Jl. Manahan No. 12, Kav. B, Kota Surakarta, Jawa Tengah, Indonesia</p>
                        </div>
                    </div>
                    <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-100 flex items-start space-x-4">
                        <div class="w-10 h-10 bg-blue-50 text-brand-secondary rounded-lg flex items-center justify-center flex-shrink-0 text-lg"><i class="fa-solid fa-envelope"></i></div>
                        <div>
                            <h4 class="font-bold text-brand-dark mb-1">Surel Resmi</h4>
                            <p class="text-sm text-slate-500">info@sdcgroup.co.id<br>corporate@sdcgroup.co.id</p>
                        </div>
                    </div>
                    <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-100 flex items-start space-x-4">
                        <div class="w-10 h-10 bg-blue-50 text-brand-secondary rounded-lg flex items-center justify-center flex-shrink-0 text-lg"><i class="fa-solid fa-phone"></i></div>
                        <div>
                            <h4 class="font-bold text-brand-dark mb-1">Telepon Office</h4>
                            <p class="text-sm text-slate-500">(0271) 7654-321<br>Senin - Jumat (08.00 - 17.00 WIB)</p>
                        </div>
                    </div>
                    <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-100 flex items-start space-x-4">
                        <div class="w-10 h-10 bg-blue-50 text-brand-secondary rounded-lg flex items-center justify-center flex-shrink-0 text-lg"><i class="fa-solid fa-headset"></i></div>
                        <div>
                            <h4 class="font-bold text-brand-dark mb-1">Kemitraan & Franchise</h4>
                            <p class="text-sm text-slate-500">WhatsApp: +62 812-3456-7890</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 9. FOOTER -->
    <footer class="bg-brand-dark text-slate-400 pt-12 pb-6 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-3 gap-8 pb-8 border-b border-slate-800">
                <div>
                    <span class="text-xl font-black text-white tracking-wider">SDC <span class="text-brand-accent">GROUP</span></span>
                    <p class="text-xs text-slate-500 mt-2 leading-relaxed">Sinergi tata kelola korporasi profesional untuk kesuksesan pertumbuhan ekosistem bisnis kuliner Indonesia.</p>
                </div>
                <div>
                    <h4 class="text-white text-sm font-bold mb-3 uppercase tracking-wider">Navigasi Cepat</h4>
                    <div class="grid grid-cols-2 gap-2 text-xs">
                        <a href="#home" class="hover:text-white transition-colors">Home</a>
                        <a href="#tentang" class="hover:text-white transition-colors">Tentang Kami</a>
                        <a href="#visi-misi" class="hover:text-white transition-colors">Visi & Misi</a>
                        <a href="#unit-bisnis" class="hover:text-white transition-colors">Unit Bisnis</a>
                        <a href="#struktur" class="hover:text-white transition-colors">Struktur Organisasi</a>
                        <a href="#karir" class="hover:text-white transition-colors">Karir</a>
                    </div>
                </div>
                <div>
                    <h4 class="text-white text-sm font-bold mb-3 uppercase tracking-wider">Regulasi & Legalitas</h4>
                    <p class="text-xs text-slate-500 leading-relaxed">Seluruh hak operasional merek dagang anak perusahaan terdaftar resmi di bawah manajemen hukum perlindungan HAKI SDC Group Indonesia.</p>
                </div>
            </div>
            <div class="pt-6 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500">
                <p>&copy; 2026 SDC Group. All Rights Reserved.</p>
                <p class="mt-2 sm:mt-0">Designed for Professional Corporate Excellence.</p>
            </div>
        </div>
    </footer>

    <!-- JAVASCRIPT -->
    <script>
        // Logika Mobile Menu Toggle
        const menuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        const mobileLinks = document.querySelectorAll('.mobile-link');

        menuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Menutup menu otomatis jika salah satu link navigasi mobile diklik
        mobileLinks.forEach(link => {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
            });
        });
    </script>
</body>
</html>
