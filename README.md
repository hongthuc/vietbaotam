<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH THƯƠNG MẠI VÀ DỊCH VỤ KỸ THUẬT VIỆT BẢO TÂM | vietbaotam.com</title>
    <meta name="description" content="Công ty TNHH Thương Mại và Dịch Vụ Kỹ Thuật Việt Bảo Tâm - Chuyên thiết kế, thi công bảng hiệu chữ nổi, hộp đèn, đèn LED, màn hình LED, mặt dựng Alu và trang trí nội ngoại thất tại Đà Nẵng. Hotline: 0905.110.778.">

    <!-- Ảnh Thumbnail (Logo trang web) khi chia sẻ link trên Zalo, Facebook, Messenger -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://vietbaotam.com/">
    <meta property="og:site_name" content="Việt Bảo Tâm - vietbaotam.com">
    <meta property="og:title" content="CÔNG TY TNHH TM & DV KỸ THUẬT VIỆT BẢO TÂM - Thi Công Bảng Hiệu Quảng Cáo Đà Nẵng">
    <meta property="og:description" content="Chuyên thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn, đèn LED, mặt dựng Alu chuyên nghiệp tại 10 Nguyễn Thiện Kế, P. An Hải, TP Đà Nẵng. Hotline: 0905.110.778.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1HLHNu--KzXdBz62bJUfuTN5bcBPeNZdv&sz=w1200">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1HLHNu--KzXdBz62bJUfuTN5bcBPeNZdv&sz=w1200">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1HLHNu--KzXdBz62bJUfuTN5bcBPeNZdv&sz=w256">

    <!-- Font Inter & Tailwind CSS CDN -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script src="https://cdn.tailwindcss.com"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#0B3D91',     /* Xanh dương kỹ thuật đậm theo tông logo */
                            secondary: '#1565C0',   /* Xanh dương nổi bật */
                            dark: '#072252',        /* Xanh navy nền đậm */
                            accent: '#D32F2F',      /* Đỏ giảm giá chuẩn Flatsome */
                            gold: '#F59E0B',        /* Vàng kim bảng hiệu */
                            light: '#F4F7FB',       /* Nền xám xanh dịu nhẹ */
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Thiết lập chống tràn viền tuyệt đối và chuẩn hiển thị khi không có DOCTYPE */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
            color: #1e293b;
            background-color: #ffffff;
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }
        table {
            font-size: inherit;
            border-collapse: collapse;
        }
        img {
            max-width: 100%;
            display: block;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% màn hình, điện thoại căn đều không lệch */
        .vbt-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .vbt-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Tỉ lệ Banner chuẩn: Điện thoại 300x250px | Máy tính 1920x1000px */
        .vbt-banner-wrapper {
            position: relative;
            width: 100%;
            overflow: hidden;
            aspect-ratio: 300 / 250;
            min-height: 250px;
            background-color: #071936;
        }
        @media (min-width: 768px) {
            .vbt-banner-wrapper {
                aspect-ratio: 1920 / 1000;
                min-height: 360px;
            }
        }

        /* Hiệu ứng trượt mượt mà cho 2 Banner */
        .vbt-slide {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
            z-index: 1;
        }
        .vbt-slide.active {
            opacity: 1;
            visibility: visible;
            z-index: 2;
        }

        /* Chuẩn thanh tiêu đề mục phong cách Flatsome UXBuilder */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #e2e8f0;
            padding-bottom: 8px;
            margin-bottom: 16px;
            gap: 8px;
        }
        .flatsome-section-title h2 {
            position: relative;
            margin: 0;
            font-size: 14px;
            font-weight: 700;
            text-transform: uppercase;
            color: #0B3D91;
            letter-spacing: 0.02em;
            line-height: 1.3;
        }
        @media (min-width: 768px) {
            .flatsome-section-title h2 {
                font-size: 16px;
            }
        }
        .flatsome-section-title h2::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -10px;
            width: 100%;
            height: 2px;
            background-color: #0B3D91;
        }

        /* Menu dropdown Flatsome trên máy tính */
        .nav-dropdown-parent {
            position: relative;
        }
        .nav-dropdown-menu {
            display: none;
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 260px;
            background: #ffffff;
            border: 1px solid #e2e8f0;
            border-top: 2px solid #0B3D91;
            box-shadow: 0 12px 28px rgba(11, 61, 145, 0.14);
            border-radius: 0 0 8px 8px;
            z-index: 60;
            padding: 6px 0;
        }
        .nav-dropdown-parent:hover .nav-dropdown-menu {
            display: block;
        }

        /* Hiệu ứng nút sản phẩm Flatsome */
        .flatsome-card {
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }
        .flatsome-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(15, 23, 42, 0.08);
        }
        .flatsome-card img {
            transition: transform 0.4s ease;
        }
        .flatsome-card:hover img {
            transform: scale(1.04);
        }

        /* Vòng tròn giảm giá góc trái trên chuẩn Flatsome */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            background-color: #D32F2F;
            color: #ffffff;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(211, 47, 47, 0.35);
            pointer-events: none;
        }

        /* Hiệu ứng nhịp nhẹ cho nút Hotline nổi */
        @keyframes vbtPulse {
            0% { box-shadow: 0 0 0 0 rgba(211, 47, 47, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(211, 47, 47, 0); }
            100% { box-shadow: 0 0 0 0 rgba(211, 47, 47, 0); }
        }
        .hotline-pulse {
            animation: vbtPulse 2s infinite;
        }

        /* Ẩn thanh cuộn phụ nhưng vẫn mượt */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-slate-800">

    <!-- ==================== HEADER CHUẨN FLATSOME ==================== -->
    <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (Không để nút gọi ngay tránh tràn viền) -->
    <!-- Hàng dưới: Thanh danh mục nằm gọn 1 hàng trên máy tính, không xuống dòng tên danh mục -->
    <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-200 w-full">
        <!-- Hàng 1: Logo - Tìm kiếm - Giỏ hàng -->
        <div class="vbt-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-4 w-full">
                <!-- Nút mở menu trên điện thoại -->
                <button id="mobile-menu-open" type="button" aria-label="Mở danh mục" class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-primary hover:bg-slate-50 shrink-0">
                    <i class="fa-solid fa-bars text-base"></i>
                </button>

                <!-- Logo công ty chỉnh gọn nhỏ -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
                    <img
                        src="https://drive.google.com/thumbnail?id=1HLHNu--KzXdBz62bJUfuTN5bcBPeNZdv&sz=w600"
                        data-drive-id="1HLHNu--KzXdBz62bJUfuTN5bcBPeNZdv"
                        data-fallback-text="VIET BAO TAM"
                        alt="Logo Công ty TNHH TM & DV Kỹ Thuật Việt Bảo Tâm"
                        onerror="handleImageError(this)"
                        class="h-9 sm:h-10 md:h-11 w-auto max-w-[130px] sm:max-w-[160px] object-contain rounded"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-[12px] md:text-[13px] font-extrabold text-brand-primary tracking-tight whitespace-nowrap">VIỆT BẢO TÂM</span>
                        <span class="text-[10px] text-slate-500 font-medium whitespace-nowrap">vietbaotam.com</span>
                    </div>
                </a>

                <!-- Ô tìm kiếm (hiện đầy đủ trên máy tính & máy tính bảng) -->
                <div class="relative flex-1 max-w-xl hidden md:block">
                    <form id="desktop-search-form" onsubmit="handleSearchSubmit(event, 'desktop')" class="flex items-center w-full">
                        <input
                            id="desktop-search-input"
                            type="text"
                            placeholder="Tìm kiếm bảng hiệu chữ nổi, hộp đèn, LED, mặt dựng Alu..."
                            oninput="handleLiveSearch(this.value, 'desktop-search-results')"
                            class="w-full h-9 pl-3.5 pr-10 text-[13px] bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 rounded-full bg-brand-primary text-white flex items-center justify-center hover:bg-brand-secondary transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </form>
                    <!-- Kết quả tìm kiếm nhanh -->
                    <div id="desktop-search-results" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto"></div>
                </div>

                <!-- Nút tìm kiếm mobile + Giỏ hàng -->
                <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
                    <button id="mobile-search-toggle" type="button" aria-label="Tìm kiếm" class="md:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-slate-700 hover:text-brand-primary hover:bg-slate-50">
                        <i class="fa-solid fa-magnifying-glass text-sm"></i>
                    </button>

                    <button onclick="openCartDrawer()" type="button" aria-label="Giỏ hàng" class="relative flex items-center gap-1.5 h-9 px-2.5 sm:px-3.5 rounded-lg bg-brand-light border border-blue-100 text-brand-primary hover:bg-brand-primary hover:text-white transition">
                        <i class="fa-solid fa-cart-shopping text-sm"></i>
                        <span class="hidden sm:inline text-[12px] font-semibold whitespace-nowrap">Giỏ hàng</span>
                        <span id="cart-count-badge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold rounded-full bg-brand-accent text-white">0</span>
                    </button>
                </div>
            </div>

            <!-- Thanh tìm kiếm thả xuống trên điện thoại -->
            <div id="mobile-search-bar" class="hidden md:hidden mt-2 relative">
                <form onsubmit="handleSearchSubmit(event, 'mobile')" class="flex items-center w-full">
                    <input
                        id="mobile-search-input"
                        type="text"
                        placeholder="Tìm bảng hiệu, hộp đèn, LED..."
                        oninput="handleLiveSearch(this.value, 'mobile-search-results')"
                        class="w-full h-9 pl-3 pr-10 text-[13px] bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary focus:bg-white"
                    >
                    <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 rounded-md bg-brand-primary text-white flex items-center justify-center">
                        <i class="fa-solid fa-magnifying-glass text-xs"></i>
                    </button>
                </form>
                <div id="mobile-search-results" class="hidden absolute left-0 right-0 top-full mt-1 bg-white border border-slate-200 rounded-lg shadow-xl z-50 max-h-72 overflow-y-auto"></div>
            </div>
        </div>

        <!-- Hàng 2: Thanh Danh Mục Trang Web (Nằm gọn trên 1 hàng máy tính, chữ nhỏ gọn, tuyệt đối không xuống dòng tên danh mục) -->
        <nav class="hidden lg:block bg-brand-primary text-white w-full border-t border-blue-900/40">
            <div class="vbt-container">
                <ul class="flex flex-wrap items-center justify-center gap-x-1 xl:gap-x-3 py-0 m-0 list-none">
                    <li>
                        <a href="#trang-chu" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-white/15 transition rounded-sm">TRANG CHỦ</a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-white/15 transition rounded-sm">GIỚI THIỆU</a>
                    </li>
                    <li class="nav-dropdown-parent">
                        <a href="#dich-vu" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-white/15 transition rounded-sm">
                            <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown-menu text-slate-700">
                            <a href="#cat-chu-noi" class="block px-4 py-2 text-[12.5px] font-medium whitespace-nowrap hover:bg-brand-light hover:text-brand-primary transition">Bảng hiệu chữ nổi</a>
                            <a href="#cat-hop-den" class="block px-4 py-2 text-[12.5px] font-medium whitespace-nowrap hover:bg-brand-light hover:text-brand-primary transition">Bảng hiệu hộp đèn</a>
                            <a href="#cat-led-dien-tu" class="block px-4 py-2 text-[12.5px] font-medium whitespace-nowrap hover:bg-brand-light hover:text-brand-primary transition">Bảng hiệu đèn LED &amp; Điện tử</a>
                            <a href="#cat-mat-dung" class="block px-4 py-2 text-[12.5px] font-medium whitespace-nowrap hover:bg-brand-light hover:text-brand-primary transition">Mặt dựng &amp; Trang trí nội ngoại thất</a>
                            <a href="#cat-nganh-nghe" class="block px-4 py-2 text-[12.5px] font-medium whitespace-nowrap hover:bg-brand-light hover:text-brand-primary transition">Dịch vụ theo ngành nghề</a>
                        </div>
                    </li>
                    <li class="nav-dropdown-parent">
                        <a href="#du-an" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-white/15 transition rounded-sm">
                            <span>DỰ ÁN ĐÃ LÀM</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown-menu text-slate-700">
                            <a href="#du-an" class="block px-4 py-2 text-[12.5px] font-medium whitespace-nowrap hover:bg-brand-light hover:text-brand-primary transition">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                            <a href="#du-an" class="block px-4 py-2 text-[12.5px] font-medium whitespace-nowrap hover:bg-brand-light hover:text-brand-primary transition">Hộp đèn / LED vẫy</a>
                            <a href="#du-an" class="block px-4 py-2 text-[12.5px] font-medium whitespace-nowrap hover:bg-brand-light hover:text-brand-primary transition">Backdrop lễ tân / Văn phòng</a>
                            <a href="#du-an" class="block px-4 py-2 text-[12.5px] font-medium whitespace-nowrap hover:bg-brand-light hover:text-brand-primary transition">Chữ nổi nghệ thuật / Neon Sign</a>
                        </div>
                    </li>
                    <li>
                        <a href="#bang-gia" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-white/15 transition rounded-sm">BẢNG GIÁ</a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-white/15 transition rounded-sm">TIN TỨC</a>
                    </li>
                    <li>
                        <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-white/15 transition rounded-sm">LIÊN HỆ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn ngang tiện lợi trên điện thoại -->
        <div class="lg:hidden bg-brand-primary text-white w-full border-t border-blue-900/30">
            <div class="flex items-center gap-1 overflow-x-auto no-scrollbar px-2 py-1.5">
                <a href="#trang-chu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/10">Trang chủ</a>
                <a href="#gioi-thieu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Giới thiệu</a>
                <a href="#dich-vu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Dịch vụ / Bảng hiệu</a>
                <a href="#du-an" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Dự án đã làm</a>
                <a href="#bang-gia" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Bảng giá</a>
                <a href="#tin-tuc" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Tin tức</a>
                <a href="#lien-he" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== MENU DI ĐỘNG (DRAWER) ==================== -->
    <div id="mobile-menu-overlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden transition-opacity" onclick="closeMobileMenu()"></div>
    <aside id="mobile-menu-drawer" class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[310px] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-brand-primary text-white">
            <span class="text-xs font-bold uppercase tracking-wide">DANH MỤC VIỆT BẢO TÂM</span>
            <button onclick="closeMobileMenu()" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-lg flex items-center justify-center hover:bg-white/15">
                <i class="fa-solid fa-xmark text-base"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto py-2 px-3 text-[13px]">
            <a href="#trang-chu" onclick="closeMobileMenu()" class="block py-2.5 px-2 font-semibold text-slate-800 border-b border-slate-100 hover:text-brand-primary">TRANG CHỦ</a>
            <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block py-2.5 px-2 font-semibold text-slate-800 border-b border-slate-100 hover:text-brand-primary">GIỚI THIỆU</a>

            <div class="border-b border-slate-100">
                <button type="button" onclick="toggleMobileSubmenu('mob-sub-services', this)" class="w-full flex items-center justify-between py-2.5 px-2 font-semibold text-slate-800 hover:text-brand-primary">
                    <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                    <i class="fa-solid fa-chevron-down text-[11px] transition-transform"></i>
                </button>
                <div id="mob-sub-services" class="hidden pl-4 pb-2 space-y-1.5 text-[12.5px] text-slate-600">
                    <a href="#cat-chu-noi" onclick="closeMobileMenu()" class="block py-1 hover:text-brand-primary">• Bảng hiệu chữ nổi</a>
                    <a href="#cat-hop-den" onclick="closeMobileMenu()" class="block py-1 hover:text-brand-primary">• Bảng hiệu hộp đèn</a>
                    <a href="#cat-led-dien-tu" onclick="closeMobileMenu()" class="block py-1 hover:text-brand-primary">• Bảng hiệu đèn LED &amp; Điện tử</a>
                    <a href="#cat-mat-dung" onclick="closeMobileMenu()" class="block py-1 hover:text-brand-primary">• Mặt dựng &amp; Trang trí nội ngoại thất</a>
                    <a href="#cat-nganh-nghe" onclick="closeMobileMenu()" class="block py-1 hover:text-brand-primary">• Dịch vụ theo ngành nghề</a>
                </div>
            </div>

            <a href="#du-an" onclick="closeMobileMenu()" class="block py-2.5 px-2 font-semibold text-slate-800 border-b border-slate-100 hover:text-brand-primary">DỰ ÁN ĐÃ LÀM</a>
            <a href="#bang-gia" onclick="closeMobileMenu()" class="block py-2.5 px-2 font-semibold text-slate-800 border-b border-slate-100 hover:text-brand-primary">BẢNG GIÁ</a>
            <a href="#tin-tuc" onclick="closeMobileMenu()" class="block py-2.5 px-2 font-semibold text-slate-800 border-b border-slate-100 hover:text-brand-primary">TIN TỨC</a>
            <a href="#lien-he" onclick="closeMobileMenu()" class="block py-2.5 px-2 font-semibold text-slate-800 hover:text-brand-primary">LIÊN HỆ</a>
        </div>
        <div class="p-3 bg-brand-light border-t border-slate-200 text-[12px] text-slate-600 space-y-1">
            <p class="font-bold text-brand-primary">Hotline: 0905.110.778</p>
            <p>10 Nguyễn Thiện Kế, P. An Hải, TP Đà Nẵng</p>
        </div>
    </aside>

    <!-- ==================== NỘI DUNG CHÍNH ==================== -->
    <main id="trang-chu" class="w-full overflow-x-hidden">

        <!-- ==================== 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY) ==================== -->
        <!-- Máy tính: tỉ lệ 1920x1000 px | Điện thoại: tỉ lệ 300x250 px -->
        <!-- Nền màu đậm dễ đọc, toàn bộ hình ảnh & chữ nằm gọn bên trong, cách xa viền banner -->
        <section class="vbt-container pt-2 pb-4 md:pt-3 md:pb-6">
            <div class="vbt-banner-wrapper rounded-xl shadow-md" id="hero-banner-slider">

                <!-- BANNER 1 -->
                <div class="vbt-slide active" style="background: linear-gradient(125deg, #051329 0%, #0B3D91 52%, #071b3d 100%);">
                    <!-- Họa tiết hình học nhẹ bên trong khung nền đậm -->
                    <div class="absolute inset-0 opacity-15 pointer-events-none" style="background-image: radial-gradient(#ffffff 1px, transparent 1px); background-size: 24px 24px;"></div>

                    <!-- Khung chứa nội dung có khoảng đệm lớn cách xa viền banner ở cả mobile và desktop -->
                    <div class="relative z-10 w-full h-full flex items-center justify-between px-7 py-5 sm:px-10 sm:py-7 md:px-16 md:py-12 lg:px-24 lg:py-16 gap-4 md:gap-10">
                        <!-- Cột chữ nổi bật -->
                        <div class="w-full md:w-[58%] text-white flex flex-col justify-center">
                            <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-400 mb-1.5 md:mb-3">
                                CÔNG TY TNHH TM &amp; DV KỸ THUẬT VIỆT BẢO TÂM
                            </p>
                            <h1 class="text-[16px] sm:text-xl md:text-3xl lg:text-5xl font-extrabold leading-snug md:leading-tight text-white mb-2 md:mb-4">
                                THIẾT KẾ &amp; THI CÔNG BẢNG HIỆU QUẢNG CÁO CHUYÊN NGHIỆP
                            </h1>
                            <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-blue-100 leading-relaxed mb-3 md:mb-6 max-w-2xl">
                                Chữ nổi Mica, Inox 304, Hộp đèn hút nổi, Mặt dựng Alu &amp; Màn hình LED sắc nét tại Đà Nẵng. Khảo sát tận nơi — Bảo hành dài hạn.
                            </p>
                            <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                <a href="#form-bao-gia" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold text-[11px] sm:text-xs md:text-sm transition shadow">
                                    <span>Nhận báo giá ngay</span>
                                    <i class="fa-solid fa-arrow-right text-[10px] md:text-xs"></i>
                                </a>
                                <a href="#dich-vu" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/30 text-white font-semibold text-[11px] sm:text-xs md:text-sm transition">
                                    <span>Xem mẫu bảng hiệu</span>
                                </a>
                            </div>
                        </div>

                        <!-- Cột ảnh minh họa thực tế nằm gọn hoàn toàn trong banner (hiện từ tablet/máy tính) -->
                        <div class="hidden md:flex w-[38%] h-full max-h-[82%] items-center justify-center">
                            <div class="w-full h-full grid grid-cols-2 gap-3 p-3 rounded-2xl bg-white/10 border border-white/20 backdrop-blur-sm">
                                <div class="rounded-xl overflow-hidden bg-slate-900/50 h-full">
                                    <img
                                        src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w800"
                                        data-drive-id="1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
                                        data-fallback-text="Chu Noi Mica"
                                        alt="Chữ nổi mica vàng viền inox"
                                        onerror="handleImageError(this)"
                                        class="w-full h-full object-cover"
                                    >
                                </div>
                                <div class="rounded-xl overflow-hidden bg-slate-900/50 h-full">
                                    <img
                                        src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w800"
                                        data-drive-id="1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN"
                                        data-fallback-text="Mat Dung Alu"
                                        alt="Thi công mặt dựng Alu"
                                        onerror="handleImageError(this)"
                                        class="w-full h-full object-cover"
                                    >
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- BANNER 2 -->
                <div class="vbt-slide" style="background: linear-gradient(125deg, #0d1626 0%, #1b2f57 52%, #091322 100%);">
                    <div class="absolute inset-0 opacity-15 pointer-events-none" style="background-image: linear-gradient(45deg, rgba(245,158,11,0.22) 1px, transparent 1px); background-size: 28px 28px;"></div>

                    <!-- Khung nội dung có khoảng đệm rộng cách xa viền banner -->
                    <div class="relative z-10 w-full h-full flex items-center justify-between px-7 py-5 sm:px-10 sm:py-7 md:px-16 md:py-12 lg:px-24 lg:py-16 gap-4 md:gap-10">
                        <!-- Cột chữ nổi bật -->
                        <div class="w-full md:w-[58%] text-white flex flex-col justify-center">
                            <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-400 mb-1.5 md:mb-3">
                                GIẢI PHÁP NHẬN DIỆN THƯƠNG HIỆU NỔI BẬT
                            </p>
                            <h2 class="text-[16px] sm:text-xl md:text-3xl lg:text-5xl font-extrabold leading-snug md:leading-tight text-white mb-2 md:mb-4">
                                ĐÈN LED MA TRẬN, NEON SIGN &amp; MÀN HÌNH LED QUẢNG CÁO
                            </h2>
                            <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-200 leading-relaxed mb-3 md:mb-6 max-w-2xl">
                                Thi công trọn gói cho Spa, Quán Cafe, Showroom, Văn phòng, Nhà xưởng. Giá trực tiếp tại xưởng — Tư vấn miễn phí qua Hotline 0905.110.778.
                            </p>
                            <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                <a href="#bang-gia" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-brand-accent hover:bg-red-600 text-white font-bold text-[11px] sm:text-xs md:text-sm transition shadow">
                                    <span>Xem bảng giá thi công</span>
                                    <i class="fa-solid fa-file-invoice-dollar text-[10px] md:text-xs"></i>
                                </a>
                                <a href="#du-an" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/30 text-white font-semibold text-[11px] sm:text-xs md:text-sm transition">
                                    <span>Dự án đã hoàn thành</span>
                                </a>
                            </div>
                        </div>

                        <!-- Cột ảnh minh họa thực tế nằm gọn bên trong banner -->
                        <div class="hidden md:flex w-[38%] h-full max-h-[82%] items-center justify-center">
                            <div class="w-full h-full grid grid-cols-2 gap-3 p-3 rounded-2xl bg-white/10 border border-white/20 backdrop-blur-sm">
                                <div class="rounded-xl overflow-hidden bg-slate-900/50 h-full">
                                    <img
                                        src="https://drive.google.com/thumbnail?id=1USMMiH87hI6eHzomjhOg3mscwjYdpV3t&sz=w800"
                                        data-drive-id="1USMMiH87hI6eHzomjhOg3mscwjYdpV3t"
                                        data-fallback-text="Man Hinh LED"
                                        alt="Màn hình LED quảng cáo"
                                        onerror="handleImageError(this)"
                                        class="w-full h-full object-cover"
                                    >
                                </div>
                                <div class="rounded-xl overflow-hidden bg-slate-900/50 h-full">
                                    <img
                                        src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w800"
                                        data-drive-id="1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z"
                                        data-fallback-text="Neon Sign LED"
                                        alt="Thi công đèn Neon Sign LED"
                                        onerror="handleImageError(this)"
                                        class="w-full h-full object-cover"
                                    >
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nút điều hướng chuyển slide trái / phải (đặt sát mép, không đè chữ) -->
                <button onclick="changeSlide(-1)" type="button" aria-label="Banner trước" class="absolute left-1.5 md:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-[11px] md:text-sm"></i>
                </button>
                <button onclick="changeSlide(1)" type="button" aria-label="Banner sau" class="absolute right-1.5 md:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-[11px] md:text-sm"></i>
                </button>

                <!-- Chấm chỉ báo vị trí banner -->
                <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button onclick="goToSlide(0)" type="button" aria-label="Banner 1" class="banner-dot w-6 h-1.5 md:w-8 md:h-2 rounded-full bg-amber-400 transition-all"></button>
                    <button onclick="goToSlide(1)" type="button" aria-label="Banner 2" class="banner-dot w-2 h-1.5 md:w-2.5 md:h-2 rounded-full bg-white/50 transition-all"></button>
                </div>
            </div>
        </section>

        <!-- ==================== THANH DANH MỤC NHANH TRANG CHỦ (CHỮ NHỎ GỌN, DỄ CHỌN) ==================== -->
        <section class="vbt-container pb-5">
            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2">
                <a href="#cat-chu-noi" class="flex items-center justify-center gap-2 px-3 py-2.5 rounded-lg bg-brand-light border border-blue-100 hover:border-brand-primary hover:bg-white text-brand-primary transition text-center">
                    <i class="fa-solid fa-font text-xs shrink-0"></i>
                    <span class="text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap">Bảng hiệu chữ nổi</span>
                </a>
                <a href="#cat-hop-den" class="flex items-center justify-center gap-2 px-3 py-2.5 rounded-lg bg-brand-light border border-blue-100 hover:border-brand-primary hover:bg-white text-brand-primary transition text-center">
                    <i class="fa-regular fa-lightbulb text-xs shrink-0"></i>
                    <span class="text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap">Bảng hiệu hộp đèn</span>
                </a>
                <a href="#cat-led-dien-tu" class="flex items-center justify-center gap-2 px-3 py-2.5 rounded-lg bg-brand-light border border-blue-100 hover:border-brand-primary hover:bg-white text-brand-primary transition text-center">
                    <i class="fa-solid fa-tv text-xs shrink-0"></i>
                    <span class="text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap">Đèn LED &amp; Điện tử</span>
                </a>
                <a href="#cat-mat-dung" class="flex items-center justify-center gap-2 px-3 py-2.5 rounded-lg bg-brand-light border border-blue-100 hover:border-brand-primary hover:bg-white text-brand-primary transition text-center">
                    <i class="fa-solid fa-building text-xs shrink-0"></i>
                    <span class="text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap">Mặt dựng &amp; Nội thất</span>
                </a>
                <a href="#cat-nganh-nghe" class="flex items-center justify-center gap-2 px-3 py-2.5 rounded-lg bg-brand-light border border-blue-100 hover:border-brand-primary hover:bg-white text-brand-primary transition text-center">
                    <i class="fa-solid fa-store text-xs shrink-0"></i>
                    <span class="text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap">Theo ngành nghề</span>
                </a>
                <a href="#du-an" class="flex items-center justify-center gap-2 px-3 py-2.5 rounded-lg bg-brand-light border border-blue-100 hover:border-brand-primary hover:bg-white text-brand-primary transition text-center">
                    <i class="fa-solid fa-briefcase text-xs shrink-0"></i>
                    <span class="text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap">Dự án đã làm</span>
                </a>
            </div>
        </section>

        <!-- ==================== DANH MỤC DỊCH VỤ / LOẠI BẢNG HIỆU (RENDER CHUẨN FLATSOME) ==================== -->
        <!-- Mỗi mục chia 2 cột trên điện thoại, 4 cột trên máy tính, tên sản phẩm chữ nhỏ đầy đủ không bị cắt -->
        <div id="dich-vu" class="w-full">
            <!-- Section 1: Bảng hiệu chữ nổi -->
            <section id="cat-chu-noi" class="vbt-container py-5">
                <div class="flatsome-section-title">
                    <h2>BẢNG HIỆU CHỮ NỔI</h2>
                    <a href="#form-bao-gia" class="text-[12px] font-semibold text-brand-secondary hover:underline whitespace-nowrap">Tư vấn &amp; báo giá <i class="fa-solid fa-angle-right text-[10px]"></i></a>
                </div>
                <div id="grid-chu-noi" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- Section 2: Bảng hiệu hộp đèn -->
            <section id="cat-hop-den" class="w-full bg-brand-light py-6">
                <div class="vbt-container">
                    <div class="flatsome-section-title">
                        <h2>BẢNG HIỆU HỘP ĐÈN</h2>
                        <a href="#form-bao-gia" class="text-[12px] font-semibold text-brand-secondary hover:underline whitespace-nowrap">Tư vấn &amp; báo giá <i class="fa-solid fa-angle-right text-[10px]"></i></a>
                    </div>
                    <div id="grid-hop-den" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
                </div>
            </section>

            <!-- Section 3: Bảng hiệu đèn LED & Điện tử -->
            <section id="cat-led-dien-tu" class="vbt-container py-6">
                <div class="flatsome-section-title">
                    <h2>BẢNG HIỆU ĐÈN LED &amp; ĐIỆN TỬ</h2>
                    <a href="#form-bao-gia" class="text-[12px] font-semibold text-brand-secondary hover:underline whitespace-nowrap">Tư vấn &amp; báo giá <i class="fa-solid fa-angle-right text-[10px]"></i></a>
                </div>
                <div id="grid-led-dien-tu" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- Section 4: Mặt dựng & Trang trí nội ngoại thất -->
            <section id="cat-mat-dung" class="w-full bg-brand-light py-6">
                <div class="vbt-container">
                    <div class="flatsome-section-title">
                        <h2>MẶT DỰNG &amp; TRANG TRÍ NỘI NGOẠI THẤT</h2>
                        <a href="#form-bao-gia" class="text-[12px] font-semibold text-brand-secondary hover:underline whitespace-nowrap">Tư vấn &amp; báo giá <i class="fa-solid fa-angle-right text-[10px]"></i></a>
                    </div>
                    <div id="grid-mat-dung" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
                </div>
            </section>

            <!-- Section 5: Dịch vụ theo ngành nghề -->
            <section id="cat-nganh-nghe" class="vbt-container py-6">
                <div class="flatsome-section-title">
                    <h2>DỊCH VỤ THEO NGÀNH NGHỀ</h2>
                    <a href="#form-bao-gia" class="text-[12px] font-semibold text-brand-secondary hover:underline whitespace-nowrap">Tư vấn &amp; báo giá <i class="fa-solid fa-angle-right text-[10px]"></i></a>
                </div>
                <div id="grid-nganh-nghe" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>
        </div>

        <!-- ==================== DỰ ÁN ĐÃ LÀM ==================== -->
        <section id="du-an" class="w-full bg-brand-light py-7 border-y border-slate-200">
            <div class="vbt-container">
                <div class="flatsome-section-title">
                    <h2>DỰ ÁN ĐÃ LÀM</h2>
                    <a href="#form-bao-gia" class="text-[12px] font-semibold text-brand-secondary hover:underline whitespace-nowrap">Đặt lịch khảo sát <i class="fa-solid fa-angle-right text-[10px]"></i></a>
                </div>
                <div id="grid-du-an" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- ==================== GIỚI THIỆU CÔNG TY ==================== -->
        <section id="gioi-thieu" class="vbt-container py-8">
            <div class="flatsome-section-title">
                <h2>GIỚI THIỆU VIỆT BẢO TÂM</h2>
                <span class="text-[12px] text-slate-500 hidden sm:inline">MST: 0401202518</span>
            </div>
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center bg-white border border-slate-200 rounded-xl p-4 sm:p-6">
                <div class="lg:col-span-7 space-y-3">
                    <h3 class="text-base sm:text-lg font-bold text-brand-primary leading-snug">
                        CÔNG TY TNHH THƯƠNG MẠI VÀ DỊCH VỤ KỸ THUẬT VIỆT BẢO TÂM
                    </h3>
                    <p class="text-[13px] sm:text-[14px] text-slate-600 leading-relaxed">
                        Tọa lạc tại <strong>10 Nguyễn Thiện Kế, Phường An Hải, TP Đà Nẵng</strong>, Công ty TNHH Thương Mại và Dịch Vụ Kỹ Thuật Việt Bảo Tâm là đơn vị chuyên sâu trong lĩnh vực thiết kế, gia công và thi công trọn gói bảng hiệu quảng cáo, chữ nổi Mica – Inox 304, hộp đèn hút nổi, bảng LED ma trận, màn hình LED, ốp mặt dựng Aluminium và vách ngăn CNC trang trí nội ngoại thất.
                    </p>
                    <p class="text-[13px] sm:text-[14px] text-slate-600 leading-relaxed">
                        Với xưởng sản xuất trực tiếp, hệ thống máy cắt CNC – Laser hiện đại cùng đội ngũ kỹ thuật lành nghề, chúng tôi cam kết mang lại công trình sắc nét, bền đẹp theo thời gian, đúng tiến độ và chi phí tối ưu nhất cho mọi khách hàng doanh nghiệp, cửa hàng, showroom, spa và quán cafe.
                    </p>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
                        <div class="bg-brand-light rounded-lg p-3 text-center border border-blue-100">
                            <div class="text-base sm:text-lg font-extrabold text-brand-primary">100%</div>
                            <div class="text-[11px] text-slate-600 font-medium">Gia công tại xưởng</div>
                        </div>
                        <div class="bg-brand-light rounded-lg p-3 text-center border border-blue-100">
                            <div class="text-base sm:text-lg font-extrabold text-brand-primary">Miễn phí</div>
                            <div class="text-[11px] text-slate-600 font-medium">Khảo sát &amp; thiết kế</div>
                        </div>
                        <div class="bg-brand-light rounded-lg p-3 text-center border border-blue-100">
                            <div class="text-base sm:text-lg font-extrabold text-brand-primary">12–24 Tháng</div>
                            <div class="text-[11px] text-slate-600 font-medium">Bảo hành kỹ thuật</div>
                        </div>
                        <div class="bg-brand-light rounded-lg p-3 text-center border border-blue-100">
                            <div class="text-base sm:text-lg font-extrabold text-brand-primary">Đúng hẹn</div>
                            <div class="text-[11px] text-slate-600 font-medium">Bàn giao nhanh gọn</div>
                        </div>
                    </div>
                </div>
                <div class="lg:col-span-5 grid grid-cols-2 gap-2.5">
                    <div class="rounded-lg overflow-hidden aspect-[4/3] bg-slate-100 border border-slate-200">
                        <img src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w600" data-drive-id="1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6" data-fallback-text="Backdrop Le Tan" alt="Backdrop Quầy Lễ Tân" onerror="handleImageError(this)" class="w-full h-full object-cover">
                    </div>
                    <div class="rounded-lg overflow-hidden aspect-[4/3] bg-slate-100 border border-slate-200">
                        <img src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w600" data-drive-id="1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy" data-fallback-text="Inox 304" alt="Chữ nổi inox vàng đồng 304" onerror="handleImageError(this)" class="w-full h-full object-cover">
                    </div>
                    <div class="rounded-lg overflow-hidden aspect-[4/3] bg-slate-100 border border-slate-200">
                        <img src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w600" data-drive-id="1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc" data-fallback-text="Mat Dung Alu" alt="Quán sữa chua cô Tây" onerror="handleImageError(this)" class="w-full h-full object-cover">
                    </div>
                    <div class="rounded-lg overflow-hidden aspect-[4/3] bg-slate-100 border border-slate-200">
                        <img src="https://drive.google.com/thumbnail?id=1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY&sz=w600" data-drive-id="1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY" data-fallback-text="Bang Hieu Cong Ty" alt="Bảng hiệu Công ty" onerror="handleImageError(this)" class="w-full h-full object-cover">
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== BẢNG GIÁ THAM KHẢO ==================== -->
        <section id="bang-gia" class="w-full bg-brand-light py-7 border-t border-slate-200">
            <div class="vbt-container">
                <div class="flatsome-section-title">
                    <h2>BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
                    <a href="#form-bao-gia" class="text-[12px] font-semibold text-brand-secondary hover:underline whitespace-nowrap">Nhận báo giá chi tiết</a>
                </div>
                <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
                    <div class="overflow-x-auto w-full">
                        <table class="w-full text-left text-[12.5px] sm:text-[13.5px]">
                            <thead class="bg-brand-primary text-white">
                                <tr>
                                    <th class="py-3 px-3 sm:px-4 font-semibold whitespace-nowrap">Hạng mục thi công</th>
                                    <th class="py-3 px-3 sm:px-4 font-semibold">Quy cách vật liệu tiêu chuẩn</th>
                                    <th class="py-3 px-3 sm:px-4 font-semibold whitespace-nowrap">Đơn vị</th>
                                    <th class="py-3 px-3 sm:px-4 font-semibold text-right whitespace-nowrap">Đơn giá ưu đãi</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200 text-slate-700">
                                <tr class="hover:bg-slate-50">
                                    <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-900">Chữ nổi Mica viền Inox vàng gương</td>
                                    <td class="py-2.5 px-3 sm:px-4">Mặt Mica Đài Loan 3mm, hông Inox 304, LED Hàn Quốc siêu sáng</td>
                                    <td class="py-2.5 px-3 sm:px-4 whitespace-nowrap">m²</td>
                                    <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">2.850.000đ</td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-900">Chữ nổi Inox vàng đồng 304</td>
                                    <td class="py-2.5 px-3 sm:px-4">Inox 304 chống gỉ dày 1.0mm, uốn nổi 3D, tùy chọn hắt sáng chân</td>
                                    <td class="py-2.5 px-3 sm:px-4 whitespace-nowrap">m²</td>
                                    <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">3.600.000đ</td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-900">Hộp đèn in bạt Hiflex / bạt 3M</td>
                                    <td class="py-2.5 px-3 sm:px-4">Khung sắt hộp mạ kẽm, đèn tuýp LED tiết kiệm điện, viền V nhôm</td>
                                    <td class="py-2.5 px-3 sm:px-4 whitespace-nowrap">m²</td>
                                    <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">580.000đ</td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-900">Hộp đèn hút nổi Mica 40x60cm</td>
                                    <td class="py-2.5 px-3 sm:px-4">2 mặt Mica hút nổi in UV sắc nét, khung nhôm định hình, đèn LED</td>
                                    <td class="py-2.5 px-3 sm:px-4 whitespace-nowrap">Bộ</td>
                                    <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">950.000đ</td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-900">Ốp mặt dựng Alu (Aluminium)</td>
                                    <td class="py-2.5 px-3 sm:px-4">Tấm Alu Alcorest / Trieuchen dày 3mm độ nhôm 0.10–0.21, khung sắt</td>
                                    <td class="py-2.5 px-3 sm:px-4 whitespace-nowrap">m²</td>
                                    <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">650.000đ</td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-900">Biển LED ma trận / Màn hình LED</td>
                                    <td class="py-2.5 px-3 sm:px-4">Module P10, P5, P3 ngoài trời chống nước IP65, điều khiển Wifi</td>
                                    <td class="py-2.5 px-3 sm:px-4 whitespace-nowrap">m²</td>
                                    <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand-accent whitespace-nowrap">5.200.000đ</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                    <div class="px-4 py-2.5 bg-slate-50 border-t border-slate-200 text-[12px] text-slate-500 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                        <span>* Đơn giá mang tính tham khảo và có thể thay đổi theo kích thước, vị trí lắp đặt thực tế.</span>
                        <a href="tel:0905110778" class="font-bold text-brand-primary whitespace-nowrap">Hotline báo giá: 0905.110.778</a>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ ==================== -->
        <section id="tin-tuc" class="vbt-container py-7">
            <div class="flatsome-section-title">
                <h2>TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU</h2>
            </div>

            <!-- Danh mục bài viết trang chủ (Bộ lọc gọn nhẹ chuẩn UXBuilder) -->
            <div class="flex flex-wrap items-center gap-1.5 sm:gap-2 mb-4" id="blog-category-tabs">
                <button type="button" onclick="filterPosts('all', this)" class="blog-tab-btn px-3 py-1.5 rounded-full text-[12px] font-semibold bg-brand-primary text-white transition">Tất cả bài viết</button>
                <button type="button" onclick="filterPosts('kinh-nghiem', this)" class="blog-tab-btn px-3 py-1.5 rounded-full text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Kinh nghiệm chọn bảng hiệu</button>
                <button type="button" onclick="filterPosts('xu-huong', this)" class="blog-tab-btn px-3 py-1.5 rounded-full text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Xu hướng thiết kế</button>
                <button type="button" onclick="filterPosts('ky-thuat', this)" class="blog-tab-btn px-3 py-1.5 rounded-full text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Kiến thức kỹ thuật LED &amp; Alu</button>
            </div>

            <div id="grid-tin-tuc" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4"></div>
        </section>

        <!-- ==================== FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ ==================== -->
        <section id="form-bao-gia" class="w-full bg-brand-primary text-white py-8">
            <div class="vbt-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-5 space-y-3">
                        <h2 class="text-lg sm:text-2xl font-extrabold uppercase tracking-tight">
                            YÊU CẦU TƯ VẤN &amp; BÁO GIÁ MIỄN PHÍ
                        </h2>
                        <p class="text-[13px] sm:text-[14px] text-blue-100 leading-relaxed">
                            Quý khách cần làm bảng hiệu mới, nâng cấp mặt dựng Alu hay lắp đặt màn hình LED tại Đà Nẵng và khu vực miền Trung? Hãy để lại thông tin, đội ngũ kỹ thuật <strong>Việt Bảo Tâm</strong> sẽ liên hệ khảo sát và gửi báo giá trong vòng 15 phút.
                        </p>
                        <div class="space-y-2 pt-1 text-[13px]">
                            <div class="flex items-start gap-2.5">
                                <i class="fa-solid fa-location-dot mt-1 text-amber-400 shrink-0"></i>
                                <span>10 Nguyễn Thiện Kế, Phường An Hải, TP Đà Nẵng</span>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <i class="fa-solid fa-phone text-amber-400 shrink-0"></i>
                                <a href="tel:0905110778" class="font-bold text-white hover:text-amber-300">0905.110.778</a>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <i class="fa-solid fa-globe text-amber-400 shrink-0"></i>
                                <span>vietbaotam.com</span>
                            </div>
                        </div>
                    </div>

                    <div class="lg:col-span-7">
                        <form id="quote-form" onsubmit="handleQuoteSubmit(event)" class="bg-white text-slate-800 rounded-xl p-4 sm:p-6 shadow-lg space-y-3.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="q-name" class="block text-[12px] font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                    <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                                <div>
                                    <label for="q-phone" class="block text-[12px] font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="q-phone" type="tel" required placeholder="Ví dụ: 0905.110.778" class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="q-service" class="block text-[12px] font-semibold text-slate-700 mb-1">Loại bảng hiệu / Dịch vụ quan tâm</label>
                                    <select id="q-service" class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                        <option value="Bảng hiệu chữ nổi (Mica / Inox / Tôn / Alu)">Bảng hiệu chữ nổi (Mica / Inox / Tôn / Alu)</option>
                                        <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)</option>
                                        <option value="Bảng hiệu LED ma trận / Neon Sign / Màn hình LED">Bảng hiệu LED ma trận / Neon Sign / Màn hình LED</option>
                                        <option value="Ốp mặt dựng Alu / Vách CNC / Tranh dán tường">Ốp mặt dựng Alu / Vách CNC / Tranh dán tường</option>
                                        <option value="Thi công trọn gói theo ngành nghề (Spa / Cafe / Shop / Công ty)">Thi công trọn gói (Spa / Cafe / Shop / Công ty)</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="q-size" class="block text-[12px] font-semibold text-slate-700 mb-1">Kích thước dự kiến / Địa chỉ lắp đặt</label>
                                    <input id="q-size" type="text" placeholder="Ví dụ: Ngang 4m x Cao 1.2m - Đà Nẵng" class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>
                            <div>
                                <label for="q-note" class="block text-[12px] font-semibold text-slate-700 mb-1">Yêu cầu chi tiết</label>
                                <textarea id="q-note" rows="2" placeholder="Mô tả nội dung bảng hiệu, chất liệu mong muốn hoặc thời gian cần lắp đặt..." class="w-full p-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                            </div>
                            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                                <button type="submit" class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-brand-accent hover:bg-red-700 text-white font-bold text-[13px] uppercase tracking-wide transition shadow">
                                    <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
                                </button>
                                <span class="text-[11.5px] text-slate-500">Hoặc gọi trực tiếp: <strong class="text-brand-primary">0905.110.778</strong></span>
                            </div>
                            <div id="quote-feedback" class="hidden p-3 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-[12.5px] font-medium"></div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== BẢN ĐỒ GOOGLE MAP & FANPAGE TRANG CHỦ ==================== -->
        <section id="lien-he" class="vbt-container py-8">
            <div class="flatsome-section-title">
                <h2>BẢN ĐỒ CHỈ ĐƯỜNG &amp; FANPAGE CHÍNH THỨC</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                <!-- Cột Google Maps (7 phần trên máy tính) -->
                <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 bg-brand-light border-b border-slate-200 flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2 min-w-0">
                            <i class="fa-solid fa-map-location-dot text-brand-primary shrink-0"></i>
                            <span class="text-[13px] font-bold text-slate-800 truncate">10 Nguyễn Thiện Kế, Phường An Hải, TP Đà Nẵng</span>
                        </div>
                        <a href="https://www.google.com/maps/search/?api=1&query=10+Nguyen+Thien+Ke,+An+Hai,+Da+Nang" target="_blank" rel="noopener" class="text-[11.5px] font-semibold text-brand-primary hover:underline whitespace-nowrap shrink-0">
                            Mở bản đồ <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
                        </a>
                    </div>
                    <div class="w-full h-[300px] sm:h-[340px] bg-slate-100 relative">
                        <iframe
                            title="Bản đồ Công ty TNHH TM & DV Kỹ Thuật Việt Bảo Tâm - 10 Nguyễn Thiện Kế, Phường An Hải, TP Đà Nẵng"
                            src="https://maps.google.com/maps?q=10%20Nguy%E1%BB%85n%20Thi%E1%BB%87n%20K%E1%BA%BF,%20An%20H%E1%BA%A3i,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade"
                        ></iframe>
                    </div>
                </div>

                <!-- Cột Fanpage Facebook ngoài trang chủ (5 phần trên máy tính) -->
                <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between">
                        <div class="flex items-center gap-2">
                            <i class="fa-brands fa-facebook text-lg"></i>
                            <span class="text-[13px] font-bold">FANPAGE VIỆT BẢO TÂM</span>
                        </div>
                        <a href="https://www.facebook.com/" target="_blank" rel="noopener" class="text-[11.5px] font-semibold bg-white/20 hover:bg-white/30 px-2.5 py-1 rounded-md transition whitespace-nowrap">
                            Theo dõi ngay
                        </a>
                    </div>

                    <!-- Khối hiển thị Fanpage trực quan chuẩn đẹp trên mọi thiết bị -->
                    <div class="p-4 flex-1 flex flex-col justify-between bg-slate-50">
                        <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
                            <!-- Ảnh bìa Fanpage -->
                            <div class="relative h-28 bg-gradient-to-r from-[#072252] via-[#0B3D91] to-[#1565C0] p-3 flex items-end">
                                <div class="flex items-center gap-3">
                                    <div class="w-14 h-14 rounded-lg bg-white p-1.5 shadow border border-slate-200 shrink-0 flex items-center justify-center">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1HLHNu--KzXdBz62bJUfuTN5bcBPeNZdv&sz=w300"
                                            data-drive-id="1HLHNu--KzXdBz62bJUfuTN5bcBPeNZdv"
                                            data-fallback-text="VBT"
                                            alt="Logo Fanpage Việt Bảo Tâm"
                                            onerror="handleImageError(this)"
                                            class="w-full h-full object-contain"
                                        >
                                    </div>
                                    <div class="text-white min-w-0">
                                        <h3 class="text-[13.5px] font-bold leading-snug">Bảng Hiệu Quảng Cáo Việt Bảo Tâm</h3>
                                        <p class="text-[11.5px] text-blue-100">Cập nhật công trình thực tế mỗi ngày</p>
                                    </div>
                                </div>
                            </div>
                            <!-- Thông tin trang -->
                            <div class="p-3.5 space-y-2.5 text-[12.5px] text-slate-600">
                                <p class="leading-relaxed">
                                    Theo dõi Fanpage để xem thêm hàng trăm mẫu bảng hiệu chữ nổi Mica, Inox, hộp đèn, mặt dựng Alu và nhận ưu đãi thi công mới nhất tại Đà Nẵng.
                                </p>
                                <div class="flex items-center gap-2 pt-1">
                                    <a href="https://www.facebook.com/" target="_blank" rel="noopener" class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white font-semibold text-[12px] transition">
                                        <i class="fa-solid fa-thumbs-up"></i>
                                        <span>Thích Trang</span>
                                    </a>
                                    <a href="https://zalo.me/0905110778" target="_blank" rel="noopener" class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 font-semibold text-[12px] border border-slate-200 transition">
                                        <i class="fa-solid fa-comment-dots text-brand-primary"></i>
                                        <span>Nhắn tin tư vấn</span>
                                    </a>
                                </div>
                            </div>
                        </div>

                        <div class="mt-3 text-[11.5px] text-slate-500 flex items-center justify-between px-1">
                            <span><i class="fa-regular fa-clock mr-1 text-brand-primary"></i>Làm việc: 07:30 – 18:00 (T2 – T7)</span>
                            <a href="tel:0905110778" class="font-bold text-brand-primary">0905.110.778</a>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-[#071936] text-slate-300 w-full mt-4">
        <div class="vbt-container py-8">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 text-[13px]">
                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-3">
                    <div class="inline-flex items-center gap-2.5 bg-white px-3 py-1.5 rounded-lg">
                        <img
                            src="https://drive.google.com/thumbnail?id=1HLHNu--KzXdBz62bJUfuTN5bcBPeNZdv&sz=w400"
                            data-drive-id="1HLHNu--KzXdBz62bJUfuTN5bcBPeNZdv"
                            data-fallback-text="VIET BAO TAM"
                            alt="Logo Việt Bảo Tâm"
                            onerror="handleImageError(this)"
                            class="h-8 w-auto object-contain"
                        >
                    </div>
                    <h3 class="text-white font-bold text-[13.5px] leading-snug">
                        CÔNG TY TNHH THƯƠNG MẠI VÀ DỊCH VỤ KỸ THUẬT VIỆT BẢO TÂM
                    </h3>
                    <ul class="space-y-1.5 text-[12.5px]">
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-location-dot text-amber-400 mt-1 shrink-0"></i>
                            <span>10 Nguyễn Thiện Kế, Phường An Hải, TP Đà Nẵng</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-phone text-amber-400 shrink-0"></i>
                            <a href="tel:0905110778" class="hover:text-white font-semibold">0905.110.778</a>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-globe text-amber-400 shrink-0"></i>
                            <a href="https://vietbaotam.com" class="hover:text-white">vietbaotam.com</a>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-file-lines text-amber-400 shrink-0"></i>
                            <span>MST: 0401202518</span>
                        </li>
                    </ul>
                </div>

                <!-- Cột 2: Danh mục dịch vụ -->
                <div>
                    <h4 class="text-white font-bold uppercase text-[13px] mb-3 pb-1.5 border-b border-white/15">DỊCH VỤ BẢNG HIỆU</h4>
                    <ul class="space-y-1.5 text-[12.5px]">
                        <li><a href="#cat-chu-noi" class="hover:text-amber-400 transition">Bảng hiệu chữ nổi Mica / Inox / Alu</a></li>
                        <li><a href="#cat-hop-den" class="hover:text-amber-400 transition">Bảng hiệu hộp đèn Hiflex / Hút nổi</a></li>
                        <li><a href="#cat-led-dien-tu" class="hover:text-amber-400 transition">Bảng hiệu LED ma trận &amp; Màn hình LED</a></li>
                        <li><a href="#cat-mat-dung" class="hover:text-amber-400 transition">Ốp mặt dựng Alu &amp; Vách ngăn CNC</a></li>
                        <li><a href="#cat-nganh-nghe" class="hover:text-amber-400 transition">Thi công bảng hiệu theo ngành nghề</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Hỗ trợ khách hàng -->
                <div>
                    <h4 class="text-white font-bold uppercase text-[13px] mb-3 pb-1.5 border-b border-white/15">CHÍNH SÁCH &amp; HỖ TRỢ</h4>
                    <ul class="space-y-1.5 text-[12.5px]">
                        <li><a href="#gioi-thieu" class="hover:text-amber-400 transition">Giới thiệu công ty</a></li>
                        <li><a href="#du-an" class="hover:text-amber-400 transition">Dự án đã thực hiện</a></li>
                        <li><a href="#bang-gia" class="hover:text-amber-400 transition">Bảng giá thi công tham khảo</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-400 transition">Tin tức &amp; Kinh nghiệm</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-amber-400 transition">Đăng ký khảo sát &amp; báo giá</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Kết nối nhanh -->
                <div>
                    <h4 class="text-white font-bold uppercase text-[13px] mb-3 pb-1.5 border-b border-white/15">KẾT NỐI NHANH</h4>
                    <p class="text-[12.5px] leading-relaxed mb-3">
                        Tư vấn tận tâm, khảo sát trực tiếp tại công trình, thiết kế phối cảnh rõ ràng trước khi sản xuất.
                    </p>
                    <div class="flex items-center gap-2.5">
                        <a href="tel:0905110778" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-brand-accent hover:bg-red-600 text-white text-[12px] font-bold transition">
                            <i class="fa-solid fa-phone"></i> 0905.110.778
                        </a>
                        <a href="https://zalo.me/0905110778" target="_blank" rel="noopener" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-[#0068FF] hover:bg-blue-600 text-white text-[12px] font-bold transition">
                            Zalo
                        </a>
                    </div>
                </div>
            </div>
        </div>
        <div class="border-t border-white/10 py-3.5 text-center text-[12px] text-slate-400">
            <div class="vbt-container">
                © 2026 CÔNG TY TNHH THƯƠNG MẠI VÀ DỊCH VỤ KỸ THUẬT VIỆT BẢO TÂM — vietbaotam.com. Bảo lưu mọi quyền.
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO - FACEBOOK - HOTLINE) ==================== -->
    <!-- Tương thích gọn đẹp trên cả máy tính và điện thoại, không gây tràn ngang -->
    <div class="fixed right-3 bottom-4 sm:right-5 sm:bottom-5 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/" target="_blank" rel="noopener" aria-label="Facebook Việt Bảo Tâm" class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white h-10 sm:h-11 px-3 sm:px-4 rounded-full shadow-lg transition">
            <i class="fa-brands fa-facebook-f text-base sm:text-lg w-4 text-center"></i>
            <span class="hidden sm:inline text-[12.5px] font-bold whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Zalo -->
        <a href="https://zalo.me/0905110778" target="_blank" rel="noopener" aria-label="Chat Zalo 0905.110.778" class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-600 text-white h-10 sm:h-11 px-3 sm:px-4 rounded-full shadow-lg transition">
            <span class="font-extrabold text-[12px] sm:text-[13px] tracking-tighter bg-white text-[#0068FF] px-1.5 py-0.5 rounded-full leading-none">Zalo</span>
            <span class="hidden sm:inline text-[12.5px] font-bold whitespace-nowrap">Chat Zalo</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0905110778" aria-label="Gọi Hotline 0905.110.778" class="hotline-pulse flex items-center gap-2 bg-brand-accent hover:bg-red-700 text-white h-10 sm:h-11 px-3 sm:px-4 rounded-full shadow-lg transition">
            <i class="fa-solid fa-phone-volume text-sm sm:text-base"></i>
            <span class="text-[12px] sm:text-[13px] font-extrabold whitespace-nowrap">0905.110.778</span>
        </a>
    </div>

    <!-- ==================== GIỎ HÀNG / YÊU CẦU BÁO GIÁ NHANH (DRAWER) ==================== -->
    <div id="cart-overlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden" onclick="closeCartDrawer()"></div>
    <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 w-[92%] max-w-[380px] bg-white z-50 transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand-primary text-white">
            <div class="flex items-center gap-2">
                <i class="fa-solid fa-cart-shopping"></i>
                <h3 class="text-sm font-bold uppercase">Giỏ hàng dự toán</h3>
            </div>
            <button onclick="closeCartDrawer()" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-lg flex items-center justify-center hover:bg-white/15">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-slate-600">Tạm tính ước lượng:</span>
                <span id="cart-total-price" class="font-extrabold text-brand-accent text-base">0đ</span>
            </div>
            <button onclick="proceedCartToQuote()" type="button" class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-secondary text-white font-bold text-[13px] uppercase transition">
                Gửi danh sách nhận báo giá
            </button>
            <a href="tel:0905110778" class="block w-full text-center py-2 rounded-lg border border-brand-primary text-brand-primary hover:bg-brand-light font-semibold text-[12.5px] transition">
                Gọi tư vấn ngay: 0905.110.778
            </a>
        </div>
    </aside>

    <!-- ==================== MODAL XEM CHI TIẾT SẢN PHẨM / DỰ ÁN / BÀI VIẾT ==================== -->
    <div id="detail-modal" class="fixed inset-0 bg-slate-900/60 z-50 hidden items-center justify-center p-3 sm:p-5" onclick="closeDetailModal(event)">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative" onclick="event.stopPropagation()">
            <button onclick="forceCloseDetailModal()" type="button" aria-label="Đóng cửa sổ" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detail-modal-body" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== THÔNG BÁO TOAST GỌN NHẸ (KHÔNG DÙNG ALERT) ==================== -->
    <div id="toast-box" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-50 hidden bg-slate-900 text-white px-4 py-2.5 rounded-lg shadow-xl text-[12.5px] font-medium max-w-[90vw] text-center"></div>

    <!-- ==================== JAVASCRIPT QUẢN LÝ DỮ LIỆU & TƯƠNG TÁC ==================== -->
    <script>
        /**
         * Hàm hỗ trợ tạo đường dẫn ảnh Google Drive ổn định
         * Ưu tiên dùng endpoint thumbnail độ phân giải cao (w800), có dự phòng sang lh3 và ảnh placeholder
         */
        function getDriveImgUrl(id, size) {
            return 'https://drive.google.com/thumbnail?id=' + id + '&sz=w' + (size || 800);
        }

        function handleImageError(img) {
            try {
                var step = parseInt(img.getAttribute('data-err-step') || '0', 10);
                var driveId = img.getAttribute('data-drive-id');
                var fallbackText = img.getAttribute('data-fallback-text') || 'Viet Bao Tam';

                if (step === 0 && driveId) {
                    img.setAttribute('data-err-step', '1');
                    img.src = 'https://lh3.googleusercontent.com/d/' + driveId + '=w800';
                } else if (step === 1) {
                    img.setAttribute('data-err-step', '2');
                    img.src = 'https://placehold.co/600x600/0B3D91/FFFFFF?text=' + encodeURIComponent(fallbackText);
                }
            } catch (e) {
                img.onerror = null;
            }
        }

        /**
         * Toàn bộ danh mục sản phẩm / dịch vụ bảng hiệu đúng theo yêu cầu & hình ảnh thực tế
         */
        var PRODUCTS_DATA = [
            // 1. Bảng hiệu chữ nổi
            {
                id: 'p1',
                category: 'chu-noi',
                categoryLabel: 'Bảng hiệu chữ nổi',
                subType: 'Chữ nổi Mica (có đèn / không đèn)',
                name: 'Chữ nổi mica vàng, viền inox vàng gương',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                oldPrice: 3400000,
                price: 2850000,
                unit: 'm²',
                discount: 16,
                desc: 'Mặt chữ Mica Đài Loan màu vàng nổi bật kết hợp hông viền Inox 304 vàng gương sáng bóng, tích hợp LED hắt sáng mặt cực kỳ sang trọng cả ngày lẫn đêm.'
            },
            {
                id: 'p2',
                category: 'chu-noi',
                categoryLabel: 'Bảng hiệu chữ nổi',
                subType: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                name: 'Chữ nổi inox vàng đồng 304',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                oldPrice: 4200000,
                price: 3600000,
                unit: 'm²',
                discount: 14,
                desc: 'Gia công từ Inox 304 cao cấp chống oxy hóa tuyệt đối ngoài trời, bề mặt vàng đồng sang trọng, cắt laser sắc nét, thích hợp cho mặt tiền công ty, showroom và khách sạn.'
            },
            {
                id: 'p3',
                category: 'chu-noi',
                categoryLabel: 'Bảng hiệu chữ nổi',
                subType: 'Chữ nổi Tôn sơn tĩnh điện',
                name: 'Chữ Tôn Sơn Tĩnh Điện',
                driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                oldPrice: 2400000,
                price: 1950000,
                unit: 'm²',
                discount: 19,
                desc: 'Kết cấu tôn mạ kẽm uốn nổi cứng cáp, phủ sơn tĩnh điện bền màu chịu mưa nắng, đặc biệt phù hợp với bộ chữ kích thước lớn lắp trên nóc tòa nhà và nhà xưởng.'
            },
            {
                id: 'p4',
                category: 'chu-noi',
                categoryLabel: 'Bảng hiệu chữ nổi',
                subType: 'Chữ nổi Alu',
                name: 'Chữ nổi Alu',
                driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                oldPrice: 1850000,
                price: 1550000,
                unit: 'm²',
                discount: 16,
                desc: 'Chữ nổi cắt CNC từ tấm hợp kim nhôm Aluminium nhẹ, độ bền thời tiết cao, đa dạng màu sắc (gương, xước, đơn sắc) với mức chi phí rất hợp lý.'
            },

            // 2. Bảng hiệu hộp đèn
            {
                id: 'p5',
                category: 'hop-den',
                categoryLabel: 'Bảng hiệu hộp đèn',
                subType: 'Hộp đèn bạt Hiflex / bạt 3M',
                name: 'Hộp đèn in bạt Hiflex',
                driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                oldPrice: 700000,
                price: 580000,
                unit: 'm²',
                discount: 17,
                desc: 'Hộp đèn khung sắt hộp mạ kẽm chắc chắn, căng bạt Hiflex xuyên sáng hoặc bạt 3M cao cấp in mực dầu sắc nét, ánh sáng LED đều đẹp vào ban đêm.'
            },
            {
                id: 'p6',
                category: 'hop-den',
                categoryLabel: 'Bảng hiệu hộp đèn',
                subType: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                oldPrice: 1150000,
                price: 950000,
                unit: 'bộ',
                discount: 17,
                desc: 'Hộp đèn mica hút nổi 2 mặt kích thước 40cmx60cm, khung nhôm định hình sơn tĩnh điện, in UV trực tiếp hoặc dán decal xuyên sáng, thu hút ánh nhìn từ hai chiều.'
            },
            {
                id: 'p7',
                category: 'hop-den',
                categoryLabel: 'Bảng hiệu hộp đèn',
                subType: 'Hộp đèn siêu mỏng (tranh điện)',
                name: 'Hộp đèn siêu mỏng',
                driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                oldPrice: 1650000,
                price: 1380000,
                unit: 'm²',
                discount: 16,
                desc: 'Tranh điện siêu mỏng độ dày chỉ 1.5–2cm, sử dụng tấm dẫn sáng cao cấp và phim Backlit sắc nét, dễ thay đổi hình ảnh menu tại quán trà sữa, showroom, trung tâm thương mại.'
            },
            {
                id: 'p8',
                category: 'hop-den',
                categoryLabel: 'Bảng hiệu hộp đèn',
                subType: 'Hộp đèn LED vẫy',
                name: 'Hộp Đèn LED Vẫy',
                driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                oldPrice: 1500000,
                price: 1200000,
                unit: 'bộ',
                discount: 20,
                desc: 'Bảng vẫy gắn bóng LED ruồi 5mm siêu sáng, lập trình hiệu ứng nhấp nháy bắt mắt, tiết kiệm điện và giúp khách hàng dễ dàng nhận diện cửa hàng từ xa.'
            },

            // 3. Bảng hiệu đèn LED & Điện tử
            {
                id: 'p9',
                category: 'led-dien-tu',
                categoryLabel: 'Bảng hiệu đèn LED & Điện tử',
                subType: 'Bảng hiệu LED ma trận (chạy chữ)',
                name: 'Biển LED ma trận',
                driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                oldPrice: 6200000,
                price: 5200000,
                unit: 'm²',
                discount: 16,
                desc: 'Biển LED ma trận chạy chữ 1 màu, 3 màu hoặc Full Color ngoài trời chống nước tốt, dễ dàng cập nhật nội dung khuyến mãi trực tiếp qua điện thoại bằng Wifi.'
            },
            {
                id: 'p10',
                category: 'led-dien-tu',
                categoryLabel: 'Bảng hiệu đèn LED & Điện tử',
                subType: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                name: 'Thi công đèn Neon Sign LED',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                oldPrice: 1250000,
                price: 990000,
                unit: 'bộ',
                discount: 21,
                desc: 'Đèn LED Neon Flex silicon thế hệ mới an toàn, tỏa nhiệt thấp, uốn chữ nghệ thuật theo mọi kiểu dáng trên nền mica trong, tạo điểm nhấn check-in cực ấn tượng.'
            },
            {
                id: 'p11',
                category: 'led-dien-tu',
                categoryLabel: 'Bảng hiệu đèn LED & Điện tử',
                subType: 'Màn hình LED quảng cáo',
                name: 'Màn hình LED quảng cáo',
                driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                oldPrice: 13500000,
                price: 11500000,
                unit: 'm²',
                discount: 15,
                desc: 'Cung cấp và lắp đặt màn hình LED quảng cáo trong nhà và ngoài trời (P2.5, P3, P4, P5), độ sáng cao, trình chiếu video sống động, hỗ trợ kỹ thuật 24/7.'
            },

            // 4. Mặt dựng & Trang trí nội ngoại thất
            {
                id: 'p12',
                category: 'mat-dung',
                categoryLabel: 'Mặt dựng & Trang trí nội ngoại thất',
                subType: 'Ốp mặt dựng Alu (Aluminium)',
                name: 'Thi công tấm Alu',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                oldPrice: 780000,
                price: 650000,
                unit: 'm²',
                discount: 17,
                desc: 'Thi công ốp mặt dựng tấm Aluminium kết hợp khung sắt hộp mạ kẽm chắc chắn, đường ron silicon thẩm mỹ, chống thấm, cách nhiệt và nâng tầm diện mạo mặt tiền.'
            },
            {
                id: 'p13',
                category: 'mat-dung',
                categoryLabel: 'Mặt dựng & Trang trí nội ngoại thất',
                subType: 'Vách ngăn CNC / Cắt khắc Laser',
                name: 'Vách ngăn CNC',
                driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                oldPrice: 1100000,
                price: 890000,
                unit: 'm²',
                discount: 19,
                desc: 'Cắt hoa văn CNC tinh xảo trên tấm Pima, MDF chống ẩm, Alu hoặc gỗ nhựa Composite, tối ưu không gian sang trọng cho văn phòng, nhà ở, spa và showroom.'
            },
            {
                id: 'p14',
                category: 'mat-dung',
                categoryLabel: 'Mặt dựng & Trang trí nội ngoại thất',
                subType: 'Tranh dán tường, decal kính văn phòng',
                name: 'Tranh Dán Tường 3D',
                driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                oldPrice: 320000,
                price: 250000,
                unit: 'm²',
                discount: 22,
                desc: 'In UV tranh dán tường 3D sắc nét trên lụa Hàn Quốc và thi công decal mờ, decal cắt logo kính văn phòng chuyên nghiệp, bền màu, dễ vệ sinh.'
            },

            // 5. Dịch vụ theo ngành nghề
            {
                id: 'p15',
                category: 'nganh-nghe',
                categoryLabel: 'Dịch vụ theo ngành nghề',
                subType: 'Bảng hiệu Spa / Thẩm mỹ viện',
                name: 'Bảng Quảng Cáo Spa',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                oldPrice: 9500000,
                price: 7900000,
                unit: 'gói',
                discount: 17,
                desc: 'Thiết kế trọn gói bảng hiệu Spa, Thẩm mỹ viện với tông màu sang trọng, chữ nổi Inox vàng gương hắt sáng chân kết hợp mặt dựng Alu hoặc thanh lam sóng cao cấp.'
            },
            {
                id: 'p16',
                category: 'nganh-nghe',
                categoryLabel: 'Dịch vụ theo ngành nghề',
                subType: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                name: 'Bảng hiệu Quán Cafe',
                driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                oldPrice: 6800000,
                price: 5600000,
                unit: 'gói',
                discount: 18,
                desc: 'Thi công bảng hiệu quán Cafe, Trà sữa, Nhà hàng theo phong cách hiện đại hoặc cổ điển: nền lam gỗ, tôn sóng, chữ nổi đèn LED ấm và hộp đèn hút nổi bắt mắt.'
            },
            {
                id: 'p17',
                category: 'nganh-nghe',
                categoryLabel: 'Dịch vụ theo ngành nghề',
                subType: 'Bảng hiệu Shop thời trang / Showroom',
                name: 'Bảng hiệu Shop thời trang',
                driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                oldPrice: 7500000,
                price: 6200000,
                unit: 'gói',
                discount: 17,
                desc: 'Giải pháp bảng hiệu mặt tiền Shop thời trang, Showroom nổi bật cá tính thương hiệu với mặt dựng phẳng mịn, bộ chữ nổi Mica – Inox sáng rõ và hệ đèn rọi chuyên dụng.'
            },
            {
                id: 'p18',
                category: 'nganh-nghe',
                categoryLabel: 'Dịch vụ theo ngành nghề',
                subType: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                name: 'Bảng hiệu Công ty',
                driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                oldPrice: 5500000,
                price: 4500000,
                unit: 'gói',
                discount: 18,
                desc: 'Thi công bảng hiệu công ty, văn phòng, nhà xưởng chuẩn nhận diện doanh nghiệp: bảng tên Inox ăn mòn, bảng mặt tiền Alu chữ nổi và backdrop lễ tân đồng bộ.'
            }
        ];

        /**
         * Danh sách 4 Dự án đã làm thực tế
         */
        var PROJECTS_DATA = [
            {
                id: 'pr1',
                categoryLabel: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                location: 'TP Đà Nẵng',
                desc: 'Hạng mục thi công trọn gói mặt dựng Alu mặt tiền kết hợp bộ chữ nổi Mica phát sáng và hệ thống hộp đèn trang trí nổi bật cho thương hiệu Quán sữa chua cô Tây.'
            },
            {
                id: 'pr2',
                categoryLabel: 'Hộp đèn / LED vẫy',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                location: 'TP Đà Nẵng',
                desc: 'Thi công hệ thống hộp đèn nhận diện thương hiệu và biển LED vẫy chuẩn quy chuẩn doanh nghiệp Hàn Quốc, ánh sáng đồng đều, hoàn thiện sắc nét.'
            },
            {
                id: 'pr3',
                categoryLabel: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                location: 'TP Đà Nẵng',
                desc: 'Thiết kế và lắp đặt vách Backdrop quầy lễ tân văn phòng kết hợp logo chữ nổi Mica/Inox hắt đèn LED sang trọng, tạo ấn tượng chuyên nghiệp ngay từ cái nhìn đầu tiên.'
            },
            {
                id: 'pr4',
                categoryLabel: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                location: 'TP Đà Nẵng',
                desc: 'Gia công bộ chữ nổi nghệ thuật kết hợp đèn LED chiếu sáng tinh tế, tạo điểm nhấn thẩm mỹ độc đáo cho không gian kinh doanh và khu vực đón tiếp khách hàng.'
            }
        ];

        /**
         * Danh mục bài viết / Tin tức hiển thị ngoài trang chủ
         */
        var POSTS_DATA = [
            {
                id: 'b1',
                cat: 'kinh-nghiem',
                catName: 'Kinh nghiệm chọn bảng hiệu',
                date: '20/12/2026',
                title: 'Nên chọn chữ nổi Mica hay chữ nổi Inox 304 cho mặt tiền kinh doanh?',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                excerpt: 'So sánh chi tiết độ bền, hiệu ứng chiếu sáng ban đêm và mức chi phí giữa chữ nổi Mica viền Inox và Inox 304 nguyên khối.',
                content: 'Khi thi công bảng hiệu mặt tiền tại khu vực khí hậu ven biển như Đà Nẵng, độ bền vật liệu là yếu tố hàng đầu. Chữ nổi Mica viền Inox vàng gương mang lại ưu thế phát sáng rực rỡ toàn bộ bề mặt vào ban đêm, rất phù hợp cho cửa hàng, spa, quán cafe hoạt động buổi tối. Trong khi đó, chữ nổi Inox 304 nguyên khối (vàng đồng, trắng xước) lại thể hiện vẻ đẳng cấp, bền bỉ trước nắng gió và thường được các văn phòng công ty, khách sạn, showroom ưu tiên lựa chọn.'
            },
            {
                id: 'b2',
                cat: 'xu-huong',
                catName: 'Xu hướng thiết kế',
                date: '15/12/2026',
                title: '5 mẫu bảng hiệu Spa & Quán Cafe thu hút khách nhìn từ xa',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                excerpt: 'Tổng hợp những kiểu phối màu nền Alu, lam sóng cùng hộp đèn hút nổi mica giúp cửa hàng nổi bật giữa phố đông.',
                content: 'Một bảng hiệu đẹp không cần quá nhiều chữ mà cần bố cục tinh gọn, độ tương phản cao giữa nền và bộ chữ. Xu hướng năm nay ưu tiên nền mặt dựng Alu phẳng hoặc lam sóng kết hợp bộ chữ nổi hắt sáng chân ấm áp, đi kèm một hộp đèn hút nổi mica 40x60cm gắn vuông góc mặt tiền để đón tầm nhìn người đi đường từ cả hai hướng.'
            },
            {
                id: 'b3',
                cat: 'ky-thuat',
                catName: 'Kiến thức kỹ thuật LED & Alu',
                date: '10/12/2026',
                title: 'Lưu ý quan trọng khi ốp mặt dựng Alu ngoài trời chống bong tróc',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: 'Quy chuẩn chọn độ dày nhôm tấm Alu ngoài trời (PVDF), kết cấu khung sắt mạ kẽm và kỹ thuật bơm keo silicon bền đẹp.',
                content: 'Để mặt dựng Alu giữ được độ phẳng và bền màu suốt nhiều năm ngoài trời, cần chọn đúng tấm Alu ngoài trời (lớp sơn PVDF dày từ 0.21mm), gia cố khung xương sắt hộp mạ kẽm chống rỉ với khoảng cách tiêu chuẩn, phay rãnh gấp mép sắc cạnh và xử lý đường ron chống thấm nước mưa triệt để.'
            },
            {
                id: 'b4',
                cat: 'ky-thuat',
                catName: 'Kiến thức kỹ thuật LED & Alu',
                date: '05/12/2026',
                title: 'Cách chọn màn hình LED & biển LED ma trận tiết kiệm điện, siêu bền',
                driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                excerpt: 'Hướng dẫn phân biệt khoảng cách điểm ảnh P3, P5, P10 và tiêu chuẩn chống nước IP65 cho màn hình LED quảng cáo.',
                content: 'Tùy khoảng cách quan sát thực tế của người đi đường mà bạn nên chọn loại module phù hợp: tầm nhìn gần 3–5m chọn P2.5 hoặc P3 cho hình ảnh mịn nét; tầm nhìn xa ngoài đường lớn chọn P5 hoặc biển LED ma trận P10 giúp tối ưu ngân sách mà vẫn đảm bảo độ sáng rõ ngay cả dưới ánh nắng ban ngày.'
            }
        ];

        // Định dạng tiền tệ Việt Nam chuẩn Flatsome
        function formatVND(num) {
            return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + 'đ';
        }

        /**
         * Render thẻ sản phẩm chuẩn Flatsome:
         * - Góc trái bên trên có % giảm giá
         * - Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị đủ không bị cắt hay tràn
         * - Giá gốc gạch ngang + giá ưu đãi nổi bật
         */
        function createProductCardHTML(item) {
            return (
                '<article class="flatsome-card bg-white rounded-lg border border-slate-200 overflow-hidden flex flex-col justify-between h-full">' +
                    '<div>' +
                        '<div class="relative aspect-square bg-slate-100 overflow-hidden cursor-pointer" onclick="openProductDetail(\'' + item.id + '\')">' +
                            '<span class="flatsome-sale-badge">-' + item.discount + '%</span>' +
                            '<img ' +
                                'src="' + getDriveImgUrl(item.driveId, 600) + '" ' +
                                'data-drive-id="' + item.driveId + '" ' +
                                'data-fallback-text="' + item.name + '" ' +
                                'alt="' + item.name + '" ' +
                                'loading="lazy" ' +
                                'onerror="handleImageError(this)" ' +
                                'class="w-full h-full object-cover"' +
                            '>' +
                        '</div>' +
                        '<div class="p-2.5 sm:p-3">' +
                            '<div class="text-[10.5px] sm:text-[11px] text-slate-400 mb-0.5 break-words">' + item.subType + '</div>' +
                            '<h3 onclick="openProductDetail(\'' + item.id + '\')" class="cursor-pointer text-[12.5px] sm:text-[13.5px] font-medium text-slate-800 hover:text-brand-primary leading-snug break-words mb-1.5">' +
                                item.name +
                            '</h3>' +
                            '<div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">' +
                                '<span class="text-[11px] sm:text-[12px] text-slate-400 line-through">' + formatVND(item.oldPrice) + '</span>' +
                                '<span class="text-[13px] sm:text-[14px] font-bold text-brand-accent">' + formatVND(item.price) + '<span class="text-[11px] font-normal text-slate-500">/' + item.unit + '</span></span>' +
                            '</div>' +
                        '</div>' +
                    '</div>' +
                    '<div class="px-2.5 pb-2.5 sm:px-3 sm:pb-3 pt-0">' +
                        '<button type="button" onclick="addToCart(\'' + item.id + '\')" class="w-full py-1.5 sm:py-2 px-2 rounded-md bg-brand-light hover:bg-brand-primary text-brand-primary hover:text-white border border-blue-100 text-[11.5px] sm:text-[12px] font-semibold transition flex items-center justify-center gap-1">' +
                            '<i class="fa-solid fa-cart-plus text-[11px]"></i>' +
                            '<span>Thêm dự toán</span>' +
                        '</button>' +
                    '</div>' +
                '</article>'
            );
        }

        function renderAllProductSections() {
            var map = {
                'chu-noi': document.getElementById('grid-chu-noi'),
                'hop-den': document.getElementById('grid-hop-den'),
                'led-dien-tu': document.getElementById('grid-led-dien-tu'),
                'mat-dung': document.getElementById('grid-mat-dung'),
                'nganh-nghe': document.getElementById('grid-nganh-nghe')
            };

            Object.keys(map).forEach(function (catKey) {
                var el = map[catKey];
                if (!el) return;
                var items = PRODUCTS_DATA.filter(function (p) { return p.category === catKey; });
                el.innerHTML = items.map(createProductCardHTML).join('');
            });
        }

        function renderProjects() {
            var container = document.getElementById('grid-du-an');
            if (!container) return;
            container.innerHTML = PROJECTS_DATA.map(function (pr) {
                return (
                    '<article onclick="openProjectDetail(\'' + pr.id + '\')" class="flatsome-card cursor-pointer bg-white rounded-lg border border-slate-200 overflow-hidden flex flex-col h-full">' +
                        '<div class="aspect-square bg-slate-100 overflow-hidden">' +
                            '<img ' +
                                'src="' + getDriveImgUrl(pr.driveId, 600) + '" ' +
                                'data-drive-id="' + pr.driveId + '" ' +
                                'data-fallback-text="' + pr.name + '" ' +
                                'alt="' + pr.name + '" ' +
                                'loading="lazy" ' +
                                'onerror="handleImageError(this)" ' +
                                'class="w-full h-full object-cover"' +
                            '>' +
                        '</div>' +
                        '<div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between">' +
                            '<div>' +
                                '<div class="text-[10.5px] sm:text-[11px] font-semibold text-brand-secondary mb-1 break-words">' + pr.categoryLabel + '</div>' +
                                '<h3 class="text-[12.5px] sm:text-[13.5px] font-semibold text-slate-800 leading-snug break-words">' + pr.name + '</h3>' +
                            '</div>' +
                            '<div class="mt-2 pt-2 border-t border-slate-100 flex items-center justify-between text-[11px] text-slate-500">' +
                                '<span><i class="fa-solid fa-location-dot text-brand-primary mr-1"></i>' + pr.location + '</span>' +
                                '<span class="text-brand-primary font-semibold">Xem chi tiết</span>' +
                            '</div>' +
                        '</div>' +
                    '</article>'
                );
            }).join('');
        }

        function renderPosts(filterCat) {
            var container = document.getElementById('grid-tin-tuc');
            if (!container) return;
            var list = filterCat === 'all' ? POSTS_DATA : POSTS_DATA.filter(function (b) { return b.cat === filterCat; });
            container.innerHTML = list.map(function (post) {
                return (
                    '<article onclick="openPostDetail(\'' + post.id + '\')" class="flatsome-card cursor-pointer bg-white rounded-lg border border-slate-200 overflow-hidden flex flex-col h-full">' +
                        '<div class="aspect-[16/10] bg-slate-100 overflow-hidden">' +
                            '<img ' +
                                'src="' + getDriveImgUrl(post.driveId, 600) + '" ' +
                                'data-drive-id="' + post.driveId + '" ' +
                                'data-fallback-text="' + post.title + '" ' +
                                'alt="' + post.title + '" ' +
                                'loading="lazy" ' +
                                'onerror="handleImageError(this)" ' +
                                'class="w-full h-full object-cover"' +
                            '>' +
                        '</div>' +
                        '<div class="p-3 flex-1 flex flex-col justify-between">' +
                            '<div>' +
                                '<div class="flex items-center justify-between text-[11px] text-slate-400 mb-1">' +
                                    '<span class="font-semibold text-brand-primary">' + post.catName + '</span>' +
                                    '<span>' + post.date + '</span>' +
                                '</div>' +
                                '<h3 class="text-[13px] sm:text-[13.5px] font-bold text-slate-800 leading-snug mb-1.5 break-words">' + post.title + '</h3>' +
                                '<p class="text-[12px] text-slate-600 leading-relaxed">' + post.excerpt + '</p>' +
                            '</div>' +
                            '<div class="mt-2.5 text-[12px] font-semibold text-brand-secondary">Đọc bài viết <i class="fa-solid fa-arrow-right text-[10px]"></i></div>' +
                        '</div>' +
                    '</article>'
                );
            }).join('');
        }

        function filterPosts(cat, btn) {
            var buttons = document.querySelectorAll('.blog-tab-btn');
            buttons.forEach(function (b) {
                b.className = 'blog-tab-btn px-3 py-1.5 rounded-full text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition';
            });
            if (btn) {
                btn.className = 'blog-tab-btn px-3 py-1.5 rounded-full text-[12px] font-semibold bg-brand-primary text-white transition';
            }
            renderPosts(cat);
        }

        /* ==================== BANNER TỰ TRƯỢT 3 GIÂY ==================== */
        var currentSlide = 0;
        var bannerTimer = null;

        function updateSlideUI() {
            var slides = document.querySelectorAll('.vbt-slide');
            var dots = document.querySelectorAll('.banner-dot');
            slides.forEach(function (slide, idx) {
                if (idx === currentSlide) {
                    slide.classList.add('active');
                } else {
                    slide.classList.remove('active');
                }
            });
            dots.forEach(function (dot, idx) {
                if (idx === currentSlide) {
                    dot.className = 'banner-dot w-6 h-1.5 md:w-8 md:h-2 rounded-full bg-amber-400 transition-all';
                } else {
                    dot.className = 'banner-dot w-2 h-1.5 md:w-2.5 md:h-2 rounded-full bg-white/50 transition-all';
                }
            });
        }

        function startBannerAutoSlide() {
            if (bannerTimer) clearInterval(bannerTimer);
            bannerTimer = setInterval(function () {
                var total = document.querySelectorAll('.vbt-slide').length;
                currentSlide = (currentSlide + 1) % total;
                updateSlideUI();
            }, 3000); // Tự trượt đúng 3 giây
        }

        function changeSlide(step) {
            var total = document.querySelectorAll('.vbt-slide').length;
            currentSlide = (currentSlide + step + total) % total;
            updateSlideUI();
            startBannerAutoSlide();
        }

        function goToSlide(index) {
            currentSlide = index;
            updateSlideUI();
            startBannerAutoSlide();
        }

        /* ==================== GIỎ HÀNG DỰ TOÁN ==================== */
        var cartItems = [];

        function addToCart(productId) {
            var product = PRODUCTS_DATA.find(function (p) { return p.id === productId; });
            if (!product) return;

            var existing = cartItems.find(function (c) { return c.id === productId; });
            if (existing) {
                existing.qty += 1;
            } else {
                cartItems.push({
                    id: product.id,
                    name: product.name,
                    price: product.price,
                    unit: product.unit,
                    driveId: product.driveId,
                    qty: 1
                });
            }
            updateCartUI();
            showToast('Đã thêm "' + product.name + '" vào giỏ dự toán');
        }

        function updateCartQty(productId, delta) {
            var item = cartItems.find(function (c) { return c.id === productId; });
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cartItems = cartItems.filter(function (c) { return c.id !== productId; });
            }
            updateCartUI();
        }

        function updateCartUI() {
            var totalQty = cartItems.reduce(function (sum, i) { return sum + i.qty; }, 0);
            var totalPrice = cartItems.reduce(function (sum, i) { return sum + (i.price * i.qty); }, 0);

            var badge = document.getElementById('cart-count-badge');
            var container = document.getElementById('cart-items-container');
            var totalEl = document.getElementById('cart-total-price');

            if (badge) badge.textContent = totalQty;
            if (totalEl) totalEl.textContent = formatVND(totalPrice);

            if (!container) return;
            if (cartItems.length === 0) {
                container.innerHTML =
                    '<div class="text-center py-10 text-slate-400 space-y-2">' +
                        '<i class="fa-solid fa-cart-shopping text-3xl opacity-40"></i>' +
                        '<p class="text-[13px]">Chưa có sản phẩm bảng hiệu nào trong giỏ dự toán.</p>' +
                    '</div>';
                return;
            }

            container.innerHTML = cartItems.map(function (item) {
                return (
                    '<div class="flex gap-3 p-2.5 bg-slate-50 rounded-lg border border-slate-200">' +
                        '<img src="' + getDriveImgUrl(item.driveId, 200) + '" data-drive-id="' + item.driveId + '" data-fallback-text="SP" onerror="handleImageError(this)" class="w-16 h-16 rounded object-cover shrink-0 bg-white">' +
                        '<div class="flex-1 min-w-0">' +
                            '<h4 class="text-[12.5px] font-semibold text-slate-800 leading-snug break-words">' + item.name + '</h4>' +
                            '<div class="text-[12px] font-bold text-brand-accent mt-0.5">' + formatVND(item.price) + '/' + item.unit + '</div>' +
                            '<div class="flex items-center gap-2 mt-1.5">' +
                                '<button type="button" onclick="updateCartQty(\'' + item.id + '\', -1)" class="w-6 h-6 rounded border border-slate-300 bg-white text-slate-700 font-bold text-xs flex items-center justify-center">-</button>' +
                                '<span class="text-xs font-semibold min-w-[18px] text-center">' + item.qty + '</span>' +
                                '<button type="button" onclick="updateCartQty(\'' + item.id + '\', 1)" class="w-6 h-6 rounded border border-slate-300 bg-white text-slate-700 font-bold text-xs flex items-center justify-center">+</button>' +
                            '</div>' +
                        '</div>' +
                    '</div>'
                );
            }).join('');
        }

        function openCartDrawer() {
            document.getElementById('cart-overlay').classList.remove('hidden');
            document.getElementById('cart-drawer').classList.remove('translate-x-full');
        }

        function closeCartDrawer() {
            document.getElementById('cart-overlay').classList.add('hidden');
            document.getElementById('cart-drawer').classList.add('translate-x-full');
        }

        function proceedCartToQuote() {
            if (cartItems.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 mẫu bảng hiệu trước khi gửi báo giá.');
                return;
            }
            var summary = cartItems.map(function (i) { return i.name + ' (SL: ' + i.qty + ' ' + i.unit + ')'; }).join('; ');
            var noteEl = document.getElementById('q-note');
            if (noteEl) {
                noteEl.value = 'Yêu cầu báo giá các mẫu đã chọn: ' + summary;
            }
            closeCartDrawer();
            var formSection = document.getElementById('form-bao-gia');
            if (formSection) formSection.scrollIntoView({ behavior: 'smooth' });
            showToast('Đã điền danh sách sản phẩm vào form báo giá!');
        }

        /* ==================== TÌM KIẾM NHANH ==================== */
        function handleLiveSearch(keyword, resultBoxId) {
            var box = document.getElementById(resultBoxId);
            if (!box) return;
            var q = (keyword || '').trim().toLowerCase();
            if (q.length < 1) {
                box.classList.add('hidden');
                box.innerHTML = '';
                return;
            }

            var matches = PRODUCTS_DATA.filter(function (p) {
                return (
                    p.name.toLowerCase().indexOf(q) !== -1 ||
                    p.subType.toLowerCase().indexOf(q) !== -1 ||
                    p.categoryLabel.toLowerCase().indexOf(q) !== -1
                );
            });

            if (matches.length === 0) {
                box.innerHTML = '<div class="p-3 text-[12.5px] text-slate-500">Không tìm thấy mẫu bảng hiệu phù hợp với "' + keyword + '".</div>';
                box.classList.remove('hidden');
                return;
            }

            box.innerHTML = matches.slice(0, 6).map(function (item) {
                return (
                    '<div onclick="selectSearchResult(\'' + item.id + '\', \'' + resultBoxId + '\')" class="flex items-center gap-2.5 p-2.5 hover:bg-brand-light cursor-pointer border-b border-slate-100 last:border-b-0">' +
                        '<img src="' + getDriveImgUrl(item.driveId, 160) + '" data-drive-id="' + item.driveId + '" data-fallback-text="SP" onerror="handleImageError(this)" class="w-11 h-11 rounded object-cover shrink-0">' +
                        '<div class="min-w-0 flex-1">' +
                            '<div class="text-[12.5px] font-semibold text-slate-800 leading-snug">' + item.name + '</div>' +
                            '<div class="text-[11.5px] font-bold text-brand-accent">' + formatVND(item.price) + '/' + item.unit + '</div>' +
                        '</div>' +
                    '</div>'
                );
            }).join('');
            box.classList.remove('hidden');
        }

        function selectSearchResult(productId, resultBoxId) {
            var box = document.getElementById(resultBoxId);
            if (box) box.classList.add('hidden');
            openProductDetail(productId);
        }

        function handleSearchSubmit(e, mode) {
            e.preventDefault();
            var inputId = mode === 'desktop' ? 'desktop-search-input' : 'mobile-search-input';
            var boxId = mode === 'desktop' ? 'desktop-search-results' : 'mobile-search-results';
            var val = document.getElementById(inputId).value;
            handleLiveSearch(val, boxId);
        }

        /* ==================== MODAL CHI TIẾT ==================== */
        function openProductDetail(productId) {
            var p = PRODUCTS_DATA.find(function (item) { return item.id === productId; });
            if (!p) return;

            var body = document.getElementById('detail-modal-body');
            body.innerHTML =
                '<div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">' +
                    '<div class="relative rounded-lg overflow-hidden bg-slate-100 aspect-square">' +
                        '<span class="flatsome-sale-badge">-' + p.discount + '%</span>' +
                        '<img src="' + getDriveImgUrl(p.driveId, 800) + '" data-drive-id="' + p.driveId + '" data-fallback-text="' + p.name + '" onerror="handleImageError(this)" class="w-full h-full object-cover">' +
                    '</div>' +
                    '<div class="space-y-3">' +
                        '<div class="text-[11.5px] font-semibold text-brand-secondary uppercase">' + p.categoryLabel + '</div>' +
                        '<h3 class="text-base sm:text-lg font-bold text-slate-900 leading-snug">' + p.name + '</h3>' +
                        '<div class="text-[12px] text-slate-500">Phân loại: ' + p.subType + '</div>' +
                        '<div class="flex items-baseline gap-2 py-1 border-y border-slate-100">' +
                            '<span class="text-sm text-slate-400 line-through">' + formatVND(p.oldPrice) + '</span>' +
                            '<span class="text-lg font-extrabold text-brand-accent">' + formatVND(p.price) + '<span class="text-xs font-normal text-slate-500">/' + p.unit + '</span></span>' +
                        '</div>' +
                        '<p class="text-[13px] text-slate-600 leading-relaxed">' + p.desc + '</p>' +
                        '<div class="space-y-2 pt-1">' +
                            '<button type="button" onclick="addToCart(\'' + p.id + '\'); forceCloseDetailModal();" class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-secondary text-white font-bold text-[13px] transition">' +
                                '<i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ dự toán' +
                            '</button>' +
                            '<a href="tel:0905110778" class="block w-full text-center py-2.5 rounded-lg bg-brand-accent hover:bg-red-700 text-white font-bold text-[13px] transition">' +
                                '<i class="fa-solid fa-phone mr-1.5"></i>Gọi tư vấn: 0905.110.778' +
                            '</a>' +
                        '</div>' +
                    '</div>' +
                '</div>';

            showDetailModal();
        }

        function openProjectDetail(projectId) {
            var pr = PROJECTS_DATA.find(function (item) { return item.id === projectId; });
            if (!pr) return;

            var body = document.getElementById('detail-modal-body');
            body.innerHTML =
                '<div class="space-y-4">' +
                    '<div class="rounded-lg overflow-hidden bg-slate-100 max-h-[360px]">' +
                        '<img src="' + getDriveImgUrl(pr.driveId, 900) + '" data-drive-id="' + pr.driveId + '" data-fallback-text="' + pr.name + '" onerror="handleImageError(this)" class="w-full h-full object-cover">' +
                    '</div>' +
                    '<div class="space-y-2">' +
                        '<div class="text-[11.5px] font-semibold text-brand-secondary uppercase">' + pr.categoryLabel + ' • ' + pr.location + '</div>' +
                        '<h3 class="text-lg font-bold text-slate-900">' + pr.name + '</h3>' +
                        '<p class="text-[13.5px] text-slate-600 leading-relaxed">' + pr.desc + '</p>' +
                    '</div>' +
                    '<div class="flex flex-wrap gap-2 pt-1">' +
                        '<a href="#form-bao-gia" onclick="forceCloseDetailModal()" class="px-4 py-2 rounded-lg bg-brand-primary text-white text-[13px] font-bold">Yêu cầu thi công mẫu tương tự</a>' +
                        '<a href="tel:0905110778" class="px-4 py-2 rounded-lg bg-brand-accent text-white text-[13px] font-bold">Hotline: 0905.110.778</a>' +
                    '</div>' +
                '</div>';

            showDetailModal();
        }

        function openPostDetail(postId) {
            var post = POSTS_DATA.find(function (b) { return b.id === postId; });
            if (!post) return;

            var body = document.getElementById('detail-modal-body');
            body.innerHTML =
                '<div class="space-y-3.5">' +
                    '<div class="text-[11.5px] font-semibold text-brand-primary">' + post.catName + ' • ' + post.date + '</div>' +
                    '<h3 class="text-lg font-bold text-slate-900 leading-snug">' + post.title + '</h3>' +
                    '<div class="rounded-lg overflow-hidden bg-slate-100 max-h-[300px]">' +
                        '<img src="' + getDriveImgUrl(post.driveId, 800) + '" data-drive-id="' + post.driveId + '" data-fallback-text="' + post.title + '" onerror="handleImageError(this)" class="w-full h-full object-cover">' +
                    '</div>' +
                    '<p class="text-[13.5px] text-slate-700 leading-relaxed">' + post.content + '</p>' +
                    '<div class="p-3.5 rounded-lg bg-brand-light border border-blue-100 text-[12.5px] text-slate-700">' +
                        '<strong>Cần tư vấn trực tiếp cho mặt bằng của bạn?</strong> Liên hệ ngay Công ty TNHH TM &amp; DV Kỹ Thuật Việt Bảo Tâm qua số <strong>0905.110.778</strong> để được khảo sát miễn phí tại Đà Nẵng.' +
                    '</div>' +
                '</div>';

            showDetailModal();
        }

        function showDetailModal() {
            var modal = document.getElementById('detail-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal(e) {
            if (e.target.id === 'detail-modal') forceCloseDetailModal();
        }

        function forceCloseDetailModal() {
            var modal = document.getElementById('detail-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* ==================== FORM BÁO GIÁ ==================== */
        function handleQuoteSubmit(e) {
            e.preventDefault();
            var name = document.getElementById('q-name').value.trim();
            var phone = document.getElementById('q-phone').value.trim();
            var service = document.getElementById('q-service').value;
            var feedback = document.getElementById('quote-feedback');

            if (!name || !phone) return;

            feedback.innerHTML =
                '<i class="fa-solid fa-circle-check mr-1.5"></i>' +
                'Cảm ơn <strong>' + name + '</strong>! Yêu cầu báo giá <em>' + service + '</em> đã được gửi tới Việt Bảo Tâm. Chúng tôi sẽ gọi lại số <strong>' + phone + '</strong> trong thời gian sớm nhất.';
            feedback.classList.remove('hidden');
            document.getElementById('quote-form').reset();
            showToast('Gửi yêu cầu báo giá thành công!');
        }

        /* ==================== MENU MOBILE & TOAST ==================== */
        function openMobileMenu() {
            document.getElementById('mobile-menu-overlay').classList.remove('hidden');
            document.getElementById('mobile-menu-drawer').classList.remove('-translate-x-full');
        }

        function closeMobileMenu() {
            document.getElementById('mobile-menu-overlay').classList.add('hidden');
            document.getElementById('mobile-menu-drawer').classList.add('-translate-x-full');
        }

        function toggleMobileSubmenu(id, btn) {
            var el = document.getElementById(id);
            if (!el) return;
            el.classList.toggle('hidden');
            var icon = btn.querySelector('i');
            if (icon) icon.classList.toggle('rotate-180');
        }

        var toastTimer = null;
        function showToast(msg) {
            var box = document.getElementById('toast-box');
            if (!box) return;
            box.textContent = msg;
            box.classList.remove('hidden');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(function () {
                box.classList.add('hidden');
            }, 2600);
        }

        /* ==================== KHỞI TẠO KHI TẢI TRANG ==================== */
        window.onload = function () {
            try {
                renderAllProductSections();
                renderProjects();
                renderPosts('all');
                updateCartUI();
                startBannerAutoSlide();

                var mobMenuBtn = document.getElementById('mobile-menu-open');
                if (mobMenuBtn) mobMenuBtn.addEventListener('click', openMobileMenu);

                var mobSearchBtn = document.getElementById('mobile-search-toggle');
                if (mobSearchBtn) {
                    mobSearchBtn.addEventListener('click', function () {
                        var bar = document.getElementById('mobile-search-bar');
                        if (bar) {
                            bar.classList.toggle('hidden');
                            if (!bar.classList.contains('hidden')) {
                                var inp = document.getElementById('mobile-search-input');
                                if (inp) inp.focus();
                            }
                        }
                    });
                }

                // Ẩn kết quả tìm kiếm khi bấm ra ngoài
                document.addEventListener('click', function (ev) {
                    if (!ev.target.closest('#desktop-search-form') && !ev.target.closest('#desktop-search-results')) {
                        var dRes = document.getElementById('desktop-search-results');
                        if (dRes) dRes.classList.add('hidden');
                    }
                    if (!ev.target.closest('#mobile-search-bar')) {
                        var mRes = document.getElementById('mobile-search-results');
                        if (mRes) mRes.classList.add('hidden');
                    }
                });
            } catch (err) {
                console.error('Lỗi khởi tạo giao diện:', err);
            }
        };
    </script>
</body>
</html>
