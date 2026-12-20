<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Cây Xanh Hải Lê | Thiết Kế, Thi Công & Cung Cấp Cây Xanh Đà Nẵng</title>
    <meta name="description" content="Cây Xanh Hải Lê (cayxanhhaile.com) - Chuyên thiết kế cảnh quan, thi công cây xanh, cung cấp cây công trình, thảm cỏ và chăm sóc bảo dưỡng cây xanh tại TP Đà Nẵng. Hotline: 0905.870.980.">

    <!-- Ảnh thumbnail khi chia sẻ liên kết trang web (sử dụng Logo Cây Xanh Hải Lê) -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://cayxanhhaile.com/">
    <meta property="og:title" content="Cây Xanh Hải Lê - Thiết Kế & Thi Công Cảnh Quan Đà Nẵng">
    <meta property="og:description" content="Chuyên thiết kế cảnh quan, thi công trồng cây xanh, cung cấp cây công trình, thảm cỏ và bảo dưỡng định kỳ tại TP Đà Nẵng. Hotline: 0905.870.980.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1MQtsIyzIa4KSYdeu71BdUVe7_8c83Zte&sz=w1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1MQtsIyzIa4KSYdeu71BdUVe7_8c83Zte&sz=w1000">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1MQtsIyzIa4KSYdeu71BdUVe7_8c83Zte&sz=w200">

    <!-- Font Inter chuẩn hiện đại & dễ đọc -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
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
                            50: '#f0f9f3',
                            100: '#dcf2e3',
                            200: '#bbe4ca',
                            300: '#8ccfa7',
                            400: '#56b37e',
                            500: '#2f955d',
                            600: '#1f7848', /* Màu xanh chủ đạo theo logo cây xanh */
                            700: '#19603b',
                            800: '#164c30',
                            900: '#133f29',
                        },
                        sale: '#d26e4b' /* Màu cam đất đặc trưng của Flatsome cho nhãn giảm giá */
                    }
                }
            }
        }
    </script>

    <!-- CSS tùy chỉnh nhẹ nhàng chuẩn Flatsome & chống tràn viền tuyệt đối -->
    <style>
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100vw;
            overflow-x: hidden;
            scroll-behavior: smooth;
            font-family: 'Inter', sans-serif;
            background-color: #ffffff;
            color: #334155;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
        .ux-container {
            width: 100%;
            padding-left: 12px;
            padding-right: 12px;
            margin-left: auto;
            margin-right: auto;
        }
        @media (min-width: 1024px) {
            .ux-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Tiêu đề Section phong cách Flatsome (Section Title Center) */
        .flatsome-title-wrap {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 14px;
            margin-bottom: 1.5rem;
        }
        .flatsome-title-wrap::before,
        .flatsome-title-wrap::after {
            content: "";
            flex: 1;
            height: 2px;
            background-color: #e2e8f0;
            max-width: 180px;
        }
        .flatsome-title {
            font-size: 1.15rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.03em;
            color: #19603b;
            text-align: center;
        }
        @media (min-width: 768px) {
            .flatsome-title {
                font-size: 1.35rem;
            }
        }

        /* Dropdown menu mượt mà chuẩn Flatsome trên máy tính */
        .nav-dropdown-parent {
            position: relative;
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }
        .nav-dropdown-parent:hover > .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Hiệu ứng nhịp nhẹ cho các nút liên hệ nổi */
        @keyframes softPulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(31, 120, 72, 0.45); }
            50% { box-shadow: 0 0 0 8px rgba(31, 120, 72, 0); }
        }
        .contact-pulse {
            animation: softPulse 2.2s infinite;
        }

        /* Ẩn thanh cuộn ngang cho thanh filter trên mobile nếu cần */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-slate-700">

    <!-- ==================== HEADER (2 HÀNG CHUẨN FLATSOME) ==================== -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-100 w-full">
        <!-- HÀNG 1: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG có nút Gọi ngay để tránh tràn viền) -->
        <div class="ux-container py-2.5 sm:py-3">
            <div class="flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục" class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand-700 hover:bg-brand-50 shrink-0 transition">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                </button>

                <!-- Logo thương hiệu chỉnh gọn nhỏ lại -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                    <img
                        src="https://drive.google.com/thumbnail?id=1MQtsIyzIa4KSYdeu71BdUVe7_8c83Zte&sz=w400"
                        data-drive-id="1MQtsIyzIa4KSYdeu71BdUVe7_8c83Zte"
                        onerror="handleImgError(this, 'Logo Cây Xanh Hải Lê', 160, 56)"
                        alt="Logo Cây Xanh Hải Lê"
                        class="h-9 sm:h-11 w-auto max-w-[130px] sm:max-w-[160px] object-contain rounded-md"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-sm md:text-base font-extrabold text-brand-700 tracking-tight uppercase">Cây Xanh Hải Lê</span>
                        <span class="text-[11px] text-slate-500 font-medium">cayxanhhaile.com</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm sản phẩm / dịch vụ (Desktop & Tablet) -->
                <div class="hidden md:flex flex-1 max-w-xl mx-2 relative">
                    <form id="desktopSearchForm" class="w-full flex items-center">
                        <input
                            id="desktopSearchInput"
                            type="text"
                            placeholder="Tìm kiếm cây công trình, thảm cỏ, dịch vụ cảnh quan..."
                            class="w-full h-10 pl-4 pr-11 text-sm bg-slate-50 border border-slate-200 rounded-full focus:outline-none focus:border-brand-600 focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 top-1 w-8 h-8 rounded-full bg-brand-600 hover:bg-brand-700 text-white flex items-center justify-center transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z"/>
                            </svg>
                        </button>
                    </form>
                </div>

                <!-- Nút tìm kiếm nhanh (Mobile) & Giỏ hàng (Flatsome Style) -->
                <div class="flex items-center gap-2 shrink-0">
                    <button id="mobileSearchToggle" type="button" aria-label="Tìm kiếm" class="md:hidden flex items-center justify-center w-10 h-10 rounded-full bg-slate-50 border border-slate-200 text-slate-700 hover:text-brand-700 hover:bg-brand-50 transition">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z"/>
                        </svg>
                    </button>

                    <!-- Giỏ hàng -->
                    <button id="openCartBtn" type="button" class="flex items-center gap-2 h-10 px-3 sm:px-4 rounded-full bg-brand-50 hover:bg-brand-100 border border-brand-200 text-brand-800 transition">
                        <div class="relative flex items-center">
                            <svg class="w-5 h-5 text-brand-700" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-1.5 6h13M10 21a1 1 0 100-2 1 1 0 000 2zm8 0a1 1 0 100-2 1 1 0 000 2z"/>
                            </svg>
                            <span id="cartCountBadge" class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-sale text-white text-[10px] font-bold flex items-center justify-center">0</span>
                        </div>
                        <span class="hidden sm:inline text-xs font-semibold uppercase tracking-wide">Giỏ hàng</span>
                    </button>
                </div>
            </div>

            <!-- Thanh tìm kiếm mở rộng cho điện thoại -->
            <div id="mobileSearchBar" class="hidden md:hidden mt-2.5 pt-2 border-t border-slate-100">
                <form id="mobileSearchForm" class="relative flex items-center">
                    <input
                        id="mobileSearchInput"
                        type="text"
                        placeholder="Tìm cây xanh, thảm cỏ, dịch vụ..."
                        class="w-full h-10 pl-4 pr-11 text-sm bg-slate-50 border border-slate-200 rounded-full focus:outline-none focus:border-brand-600 focus:bg-white"
                    >
                    <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 top-1 w-8 h-8 rounded-full bg-brand-600 text-white flex items-center justify-center">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z"/>
                        </svg>
                    </button>
                </form>
            </div>
        </div>

        <!-- HÀNG 2: THANH DANH MỤC TRÊN MÁY TÍNH (Viết liền trên 1 hàng, chữ nhỏ gọn, không xuống dòng) -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-700 text-white w-full">
            <div class="ux-container">
                <ul class="flex items-center justify-center gap-1 xl:gap-3 py-0 m-0 list-none flex-nowrap">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-800 transition rounded-t-sm">Trang chủ</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-800 transition">Giới thiệu</a>
                    </li>

                    <!-- Dropdown Dịch vụ -->
                    <li class="nav-dropdown-parent shrink-0">
                        <a href="#dich-vu" class="inline-flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-800 transition">
                            <span>Dịch vụ</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-[760px] bg-white text-slate-700 shadow-xl rounded-b-xl border border-slate-100 p-5 grid grid-cols-2 gap-5 z-50">
                            <div>
                                <h4 class="text-xs font-bold uppercase text-brand-700 border-b border-brand-100 pb-1.5 mb-2">Thiết kế cảnh quan</h4>
                                <ul class="space-y-1.5 text-[12.5px]">
                                    <li><a href="#dich-vu" onclick="filterServices('thiet-ke')" class="hover:text-brand-700 block">• Thiết kế cảnh quan sân vườn biệt thự, nhà phố</a></li>
                                    <li><a href="#dich-vu" onclick="filterServices('thiet-ke')" class="hover:text-brand-700 block">• Thiết kế cảnh quan resort, khách sạn, quán cafe</a></li>
                                    <li><a href="#dich-vu" onclick="filterServices('thiet-ke')" class="hover:text-brand-700 block">• Thiết kế cảnh quan KCN, nhà máy, công viên, đô thị</a></li>
                                </ul>
                            </div>
                            <div>
                                <h4 class="text-xs font-bold uppercase text-brand-700 border-b border-brand-100 pb-1.5 mb-2">Thi công cây xanh &amp; Cảnh quan</h4>
                                <ul class="space-y-1.5 text-[12.5px]">
                                    <li><a href="#dich-vu" onclick="filterServices('thi-cong')" class="hover:text-brand-700 block">• Thi công trồng cây xanh công trình, cây bóng mát</a></li>
                                    <li><a href="#dich-vu" onclick="filterServices('thi-cong')" class="hover:text-brand-700 block">• Thi công thảm cỏ, mảng xanh văn phòng, vườn tường đứng</a></li>
                                    <li><a href="#dich-vu" onclick="filterServices('thi-cong')" class="hover:text-brand-700 block">• Thi công tiểu cảnh sân vườn, hồ cá Koi, hòn non bộ</a></li>
                                </ul>
                            </div>
                            <div>
                                <h4 class="text-xs font-bold uppercase text-brand-700 border-b border-brand-100 pb-1.5 mb-2">Cung cấp cây xanh &amp; Vật tư</h4>
                                <ul class="space-y-1.5 text-[12.5px]">
                                    <li><a href="#dich-vu" onclick="filterServices('cung-cap')" class="hover:text-brand-700 block">• Cung cấp cây công trình, cây bóng mát, cây ăn trái</a></li>
                                    <li><a href="#dich-vu" onclick="filterServices('cung-cap')" class="hover:text-brand-700 block">• Cung cấp thảm cỏ (cỏ nhung nhật, cỏ lá gừng...)</a></li>
                                </ul>
                            </div>
                            <div>
                                <h4 class="text-xs font-bold uppercase text-brand-700 border-b border-brand-100 pb-1.5 mb-2">Chăm sóc &amp; Bảo dưỡng định kỳ</h4>
                                <ul class="space-y-1.5 text-[12.5px]">
                                    <li><a href="#dich-vu" onclick="filterServices('cham-soc')" class="hover:text-brand-700 block">• Cắt tỉa cây xanh, thảm cỏ, bón phân, phòng trừ sâu bệnh</a></li>
                                    <li><a href="#dich-vu" onclick="filterServices('cham-soc')" class="hover:text-brand-700 block">• Dịch vụ cắt tỉa cây cao đô thị, xử lý cây ngã đổ</a></li>
                                </ul>
                            </div>
                        </div>
                    </li>

                    <!-- Dropdown Dự án đã thi công -->
                    <li class="nav-dropdown-parent shrink-0">
                        <a href="#du-an" class="inline-flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-800 transition">
                            <span>Dự án đã thi công</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-slate-700 shadow-xl rounded-b-xl border border-slate-100 py-2 z-50 text-[13px]">
                            <li><a href="#du-an" class="block px-4 py-2 hover:bg-brand-50 hover:text-brand-700">Khu công nghiệp &amp; Nhà máy</a></li>
                            <li><a href="#du-an" class="block px-4 py-2 hover:bg-brand-50 hover:text-brand-700">Resort, Khách sạn &amp; Nhà hàng</a></li>
                            <li><a href="#du-an" class="block px-4 py-2 hover:bg-brand-50 hover:text-brand-700">Đô thị, Công viên &amp; Đường phố</a></li>
                            <li><a href="#du-an" class="block px-4 py-2 hover:bg-brand-50 hover:text-brand-700">Biệt thự &amp; Sân vườn tư nhân</a></li>
                        </ul>
                    </li>

                    <!-- Dropdown Sản phẩm -->
                    <li class="nav-dropdown-parent shrink-0">
                        <a href="#san-pham" class="inline-flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-800 transition">
                            <span>Sản phẩm</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-700 shadow-xl rounded-b-xl border border-slate-100 py-2 z-50 text-[13px]">
                            <li><a href="#san-pham" onclick="filterProducts('cay-bong-mat')" class="block px-4 py-2 hover:bg-brand-50 hover:text-brand-700">Cây bóng mát / Cây công trình</a></li>
                            <li><a href="#san-pham" onclick="filterProducts('cay-bui')" class="block px-4 py-2 hover:bg-brand-50 hover:text-brand-700">Cây bụi / Cây trồng viền</a></li>
                            <li><a href="#san-pham" onclick="filterProducts('cay-noi-that')" class="block px-4 py-2 hover:bg-brand-50 hover:text-brand-700">Cây nội thất / Cây văn phòng</a></li>
                            <li><a href="#san-pham" onclick="filterProducts('co-cong-trinh')" class="block px-4 py-2 hover:bg-brand-50 hover:text-brand-700">Các loại cỏ công trình</a></li>
                        </ul>
                    </li>

                    <li class="shrink-0">
                        <a href="#anh-thuc-te" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-800 transition">Ảnh thực tế</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-800 transition">Tin tức</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-800 transition">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn ngang gọn đẹp ngay dưới header cho điện thoại -->
        <div class="lg:hidden bg-brand-700 text-white border-t border-brand-600/50">
            <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-2 gap-1.5">
                <a href="#trang-chu" class="shrink-0 px-2.5 py-1 rounded-full text-[11.5px] font-semibold bg-brand-800/80 whitespace-nowrap">Trang chủ</a>
                <a href="#gioi-thieu" class="shrink-0 px-2.5 py-1 rounded-full text-[11.5px] font-medium hover:bg-brand-800 whitespace-nowrap">Giới thiệu</a>
                <a href="#dich-vu" class="shrink-0 px-2.5 py-1 rounded-full text-[11.5px] font-medium hover:bg-brand-800 whitespace-nowrap">Dịch vụ</a>
                <a href="#du-an" class="shrink-0 px-2.5 py-1 rounded-full text-[11.5px] font-medium hover:bg-brand-800 whitespace-nowrap">Dự án</a>
                <a href="#san-pham" class="shrink-0 px-2.5 py-1 rounded-full text-[11.5px] font-medium hover:bg-brand-800 whitespace-nowrap">Sản phẩm</a>
                <a href="#anh-thuc-te" class="shrink-0 px-2.5 py-1 rounded-full text-[11.5px] font-medium hover:bg-brand-800 whitespace-nowrap">Ảnh thực tế</a>
                <a href="#tin-tuc" class="shrink-0 px-2.5 py-1 rounded-full text-[11.5px] font-medium hover:bg-brand-800 whitespace-nowrap">Tin tức</a>
                <a href="#lien-he" class="shrink-0 px-2.5 py-1 rounded-full text-[11.5px] font-medium hover:bg-brand-800 whitespace-nowrap">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== MENU NGĂN KÉO TRÊN ĐIỆN THOẠI (OFF-CANVAS FLATSOME) ==================== -->
    <div id="mobileDrawerOverlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden transition-opacity"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 h-full w-[82%] max-w-[320px] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 border-b border-slate-100 bg-brand-700 text-white">
            <div class="flex items-center gap-2">
                <img src="https://drive.google.com/thumbnail?id=1MQtsIyzIa4KSYdeu71BdUVe7_8c83Zte&sz=w200" onerror="handleImgError(this, 'HL', 40, 40)" alt="Logo" class="h-8 w-auto bg-white rounded p-0.5 object-contain">
                <span class="font-bold text-sm uppercase tracking-tight">Cây Xanh Hải Lê</span>
            </div>
            <button id="closeDrawerBtn" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center hover:bg-white/25">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
        </div>

        <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-sm">
            <a href="#trang-chu" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-50 hover:text-brand-700">Trang chủ</a>
            <a href="#gioi-thieu" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-50 hover:text-brand-700">Giới thiệu</a>

            <!-- Accordion Dịch vụ -->
            <div>
                <button type="button" onclick="toggleSubMenu('mobSubDichVu', this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-brand-50">
                    <span>Dịch vụ</span>
                    <svg class="w-4 h-4 text-slate-400 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="mobSubDichVu" class="hidden bg-slate-50 px-4 py-2 space-y-2 text-[13px] text-slate-600">
                    <a href="#dich-vu" onclick="filterServices('thiet-ke'); closeMobileDrawer()" class="block py-1 font-medium text-brand-700">1. Thiết kế cảnh quan</a>
                    <a href="#dich-vu" onclick="filterServices('thi-cong'); closeMobileDrawer()" class="block py-1 font-medium text-brand-700">2. Thi công cây xanh &amp; Cảnh quan</a>
                    <a href="#dich-vu" onclick="filterServices('cung-cap'); closeMobileDrawer()" class="block py-1 font-medium text-brand-700">3. Cung cấp cây xanh &amp; Vật tư</a>
                    <a href="#dich-vu" onclick="filterServices('cham-soc'); closeMobileDrawer()" class="block py-1 font-medium text-brand-700">4. Chăm sóc &amp; Bảo dưỡng định kỳ</a>
                </div>
            </div>

            <!-- Accordion Dự án -->
            <div>
                <button type="button" onclick="toggleSubMenu('mobSubDuAn', this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-brand-50">
                    <span>Dự án đã thi công</span>
                    <svg class="w-4 h-4 text-slate-400 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="mobSubDuAn" class="hidden bg-slate-50 px-4 py-2 space-y-1.5 text-[13px] text-slate-600">
                    <a href="#du-an" onclick="closeMobileDrawer()" class="block py-1">• Khu công nghiệp &amp; Nhà máy</a>
                    <a href="#du-an" onclick="closeMobileDrawer()" class="block py-1">• Resort, Khách sạn &amp; Nhà hàng</a>
                    <a href="#du-an" onclick="closeMobileDrawer()" class="block py-1">• Đô thị, Công viên &amp; Đường phố</a>
                    <a href="#du-an" onclick="closeMobileDrawer()" class="block py-1">• Biệt thự &amp; Sân vườn tư nhân</a>
                </div>
            </div>

            <!-- Accordion Sản phẩm -->
            <div>
                <button type="button" onclick="toggleSubMenu('mobSubSanPham', this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-brand-50">
                    <span>Sản phẩm</span>
                    <svg class="w-4 h-4 text-slate-400 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="mobSubSanPham" class="hidden bg-slate-50 px-4 py-2 space-y-1.5 text-[13px] text-slate-600">
                    <a href="#san-pham" onclick="filterProducts('cay-bong-mat'); closeMobileDrawer()" class="block py-1">• Cây bóng mát / Cây công trình</a>
                    <a href="#san-pham" onclick="filterProducts('cay-bui'); closeMobileDrawer()" class="block py-1">• Cây bụi / Cây trồng viền</a>
                    <a href="#san-pham" onclick="filterProducts('cay-noi-that'); closeMobileDrawer()" class="block py-1">• Cây nội thất / Cây văn phòng</a>
                    <a href="#san-pham" onclick="filterProducts('co-cong-trinh'); closeMobileDrawer()" class="block py-1">• Các loại cỏ công trình</a>
                </div>
            </div>

            <a href="#anh-thuc-te" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-50 hover:text-brand-700">Ảnh thực tế</a>
            <a href="#tin-tuc" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-50 hover:text-brand-700">Tin tức</a>
            <a href="#lien-he" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-50 hover:text-brand-700">Liên hệ &amp; Báo giá</a>
        </div>

        <div class="p-4 border-t border-slate-100 bg-brand-50 text-xs text-slate-600 space-y-1">
            <p class="font-bold text-brand-800">Cây Xanh Hải Lê - Đà Nẵng</p>
            <p>Hotline/Zalo: <a href="tel:0905870980" class="font-bold text-brand-700">0905.870.980</a></p>
            <p>Website: cayxanhhaile.com</p>
        </div>
    </aside>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main id="trang-chu" class="w-full overflow-x-hidden">

        <!-- ==================== BANNER SLIDER TỰ TRƯỢT 3 GIÂY (CHỮ CÁCH XA VIỀN, TỐI ƯU MOBILE & PC) ==================== -->
        <section class="ux-container pt-3 pb-5 sm:pt-4 sm:pb-6">
            <div id="heroSlider" class="relative w-full rounded-xl overflow-hidden shadow-md bg-brand-900 select-none">
                <!-- Slides wrapper -->
                <div id="sliderTrack" class="flex transition-transform duration-700 ease-out w-full">

                    <!-- SLIDE 1 -->
                    <div class="w-full shrink-0 relative min-h-[290px] sm:min-h-[390px] lg:min-h-[470px] flex items-center">
                        <img
                            src="https://drive.google.com/thumbnail?id=1HaTwgdzklyf0F47_RAvxIWn_BDEByp1h&sz=w1400"
                            data-drive-id="1HaTwgdzklyf0F47_RAvxIWn_BDEByp1h"
                            onerror="handleImgError(this, 'Thiết Kế Cảnh Quan Cây Xanh Hải Lê', 1400, 600)"
                            alt="Thiết kế cảnh quan chuyên nghiệp Cây Xanh Hải Lê"
                            class="absolute inset-0 w-full h-full object-cover"
                        >
                        <div class="absolute inset-0 bg-gradient-to-r from-brand-900/90 via-brand-900/65 to-brand-900/35"></div>
                        <!-- Chữ cách xa viền (px-10 sm:px-16 lg:px-24) đảm bảo không bị tràn hay mất chữ trên điện thoại -->
                        <div class="relative z-10 w-full px-10 sm:px-16 lg:px-24 py-8 sm:py-12">
                            <div class="max-w-2xl text-white">
                                <p class="text-[11px] sm:text-xs font-semibold uppercase tracking-widest text-brand-200 mb-2">Cây Xanh Hải Lê • TP Đà Nẵng</p>
                                <h1 class="text-lg sm:text-3xl lg:text-4xl font-extrabold leading-snug sm:leading-tight mb-2.5 sm:mb-4">
                                    Thiết Kế &amp; Thi Công Cảnh Quan Sân Vườn Chuyên Nghiệp
                                </h1>
                                <p class="text-xs sm:text-sm lg:text-base text-slate-100 leading-relaxed mb-5 sm:mb-6">
                                    Kiến tạo không gian xanh đẳng cấp cho biệt thự, resort, nhà máy và công trình đô thị với giải pháp tối ưu chi phí.
                                </p>
                                <div class="flex flex-wrap items-center gap-2.5 sm:gap-3">
                                    <a href="#bao-gia" class="inline-flex items-center px-4 sm:px-6 py-2 sm:py-2.5 rounded-full bg-brand-500 hover:bg-brand-600 text-white text-xs sm:text-sm font-semibold shadow transition">Nhận báo giá ngay</a>
                                    <a href="#dich-vu" class="inline-flex items-center px-4 sm:px-6 py-2 sm:py-2.5 rounded-full bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/40 text-white text-xs sm:text-sm font-semibold transition">Xem dịch vụ</a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- SLIDE 2 -->
                    <div class="w-full shrink-0 relative min-h-[290px] sm:min-h-[390px] lg:min-h-[470px] flex items-center">
                        <img
                            src="https://drive.google.com/thumbnail?id=13gMQDguqvdSB9jTrnzMYjrMWUsj7ErEc&sz=w1400"
                            data-drive-id="13gMQDguqvdSB9jTrnzMYjrMWUsj7ErEc"
                            onerror="handleImgError(this, 'Cung Cấp & Thi Công Cây Công Trình', 1400, 600)"
                            alt="Cung cấp và thi công cây xanh công trình"
                            class="absolute inset-0 w-full h-full object-cover"
                        >
                        <div class="absolute inset-0 bg-gradient-to-r from-brand-900/90 via-brand-900/65 to-brand-900/35"></div>
                        <div class="relative z-10 w-full px-10 sm:px-16 lg:px-24 py-8 sm:py-12">
                            <div class="max-w-2xl text-white">
                                <p class="text-[11px] sm:text-xs font-semibold uppercase tracking-widest text-brand-200 mb-2">Nguồn Vườn Ươm Chất Lượng</p>
                                <h2 class="text-lg sm:text-3xl lg:text-4xl font-extrabold leading-snug sm:leading-tight mb-2.5 sm:mb-4">
                                    Cung Cấp Cây Công Trình, Cây Bóng Mát &amp; Thảm Cỏ Giá Vườn
                                </h2>
                                <p class="text-xs sm:text-sm lg:text-base text-slate-100 leading-relaxed mb-5 sm:mb-6">
                                    Đa dạng chủng loại: Bàng Đài Loan, Giáng Hương, Lát Hoa, cây bụi trồng viền, cỏ Nhung Nhật, cỏ Lá Gừng khỏe mạnh, dễ sống.
                                </p>
                                <div class="flex flex-wrap items-center gap-2.5 sm:gap-3">
                                    <a href="#san-pham" class="inline-flex items-center px-4 sm:px-6 py-2 sm:py-2.5 rounded-full bg-brand-500 hover:bg-brand-600 text-white text-xs sm:text-sm font-semibold shadow transition">Khám phá sản phẩm</a>
                                    <a href="tel:0905870980" class="inline-flex items-center px-4 sm:px-6 py-2 sm:py-2.5 rounded-full bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/40 text-white text-xs sm:text-sm font-semibold transition">Tư vấn: 0905.870.980</a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- SLIDE 3 -->
                    <div class="w-full shrink-0 relative min-h-[290px] sm:min-h-[390px] lg:min-h-[470px] flex items-center">
                        <img
                            src="https://drive.google.com/thumbnail?id=1eR57PNJ625JjoPCW1MHrUv8EjS_vueSe&sz=w1400"
                            data-drive-id="1eR57PNJ625JjoPCW1MHrUv8EjS_vueSe"
                            onerror="handleImgError(this, 'Chăm Sóc Bảo Dưỡng Cảnh Quan', 1400, 600)"
                            alt="Chăm sóc bảo dưỡng cảnh quan định kỳ"
                            class="absolute inset-0 w-full h-full object-cover"
                        >
                        <div class="absolute inset-0 bg-gradient-to-r from-brand-900/90 via-brand-900/65 to-brand-900/35"></div>
                        <div class="relative z-10 w-full px-10 sm:px-16 lg:px-24 py-8 sm:py-12">
                            <div class="max-w-2xl text-white">
                                <p class="text-[11px] sm:text-xs font-semibold uppercase tracking-widest text-brand-200 mb-2">Dịch Vụ Tận Tâm &amp; An Toàn</p>
                                <h2 class="text-lg sm:text-3xl lg:text-4xl font-extrabold leading-snug sm:leading-tight mb-2.5 sm:mb-4">
                                    Chăm Sóc Bảo Dưỡng Định Kỳ &amp; Cắt Tỉa Cây Đô Thị
                                </h2>
                                <p class="text-xs sm:text-sm lg:text-base text-slate-100 leading-relaxed mb-5 sm:mb-6">
                                    Duy trì mảng xanh luôn tươi tốt cho khu công nghiệp, resort, khách sạn, biệt thự và xử lý an toàn cây cao mùa mưa bão.
                                </p>
                                <div class="flex flex-wrap items-center gap-2.5 sm:gap-3">
                                    <a href="#du-an" class="inline-flex items-center px-4 sm:px-6 py-2 sm:py-2.5 rounded-full bg-brand-500 hover:bg-brand-600 text-white text-xs sm:text-sm font-semibold shadow transition">Xem dự án thực tế</a>
                                    <a href="#bao-gia" class="inline-flex items-center px-4 sm:px-6 py-2 sm:py-2.5 rounded-full bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/40 text-white text-xs sm:text-sm font-semibold transition">Đăng ký khảo sát</a>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng Trái / Phải đặt sát mép, không che chữ -->
                <button id="prevSlideBtn" type="button" aria-label="Banner trước" class="absolute left-2 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brand-700 text-white flex items-center justify-center transition">
                    <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
                </button>
                <button id="nextSlideBtn" type="button" aria-label="Banner tiếp theo" class="absolute right-2 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brand-700 text-white flex items-center justify-center transition">
                    <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
                </button>

                <!-- Chấm chỉ báo Slide -->
                <div class="absolute bottom-3 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" onclick="goToSlide(0)" aria-label="Slide 1" class="slider-dot w-2.5 h-2.5 rounded-full bg-white transition-all"></button>
                    <button type="button" onclick="goToSlide(1)" aria-label="Slide 2" class="slider-dot w-2.5 h-2.5 rounded-full bg-white/50 transition-all"></button>
                    <button type="button" onclick="goToSlide(2)" aria-label="Slide 3" class="slider-dot w-2.5 h-2.5 rounded-full bg-white/50 transition-all"></button>
                </div>
            </div>
        </section>

        <!-- ==================== GIỚI THIỆU (UX BUILDER 2 CỘT ĐƠN GIẢN) ==================== -->
        <section id="gioi-thieu" class="py-7 sm:py-10 bg-brand-50/50 border-y border-slate-100">
            <div class="ux-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-center">
                    <div class="lg:col-span-5">
                        <div class="rounded-xl overflow-hidden shadow-sm border border-slate-200/80 aspect-[16/10] bg-slate-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1K6GHu8Vxa7c0qGTca-qNleMMqdGbeNk5&sz=w1000"
                                data-drive-id="1K6GHu8Vxa7c0qGTca-qNleMMqdGbeNk5"
                                onerror="handleImgError(this, 'Cây Xanh Hải Lê Đà Nẵng', 800, 500)"
                                alt="Giới thiệu Cây Xanh Hải Lê Đà Nẵng"
                                class="w-full h-full object-cover"
                            >
                        </div>
                    </div>
                    <div class="lg:col-span-7 space-y-3.5">
                        <h2 class="text-lg sm:text-2xl font-bold text-brand-700 uppercase tracking-tight">Về Cây Xanh Hải Lê</h2>
                        <p class="text-sm sm:text-[15px] text-slate-600 leading-relaxed">
                            <strong class="text-slate-800">Cây Xanh Hải Lê</strong> (<span class="text-brand-700 font-medium">cayxanhhaile.com</span>) là đơn vị chuyên sâu trong lĩnh vực <strong>thiết kế cảnh quan, thi công cây xanh, cung cấp cây công trình - thảm cỏ và chăm sóc bảo dưỡng định kỳ</strong> tại TP Đà Nẵng và khu vực miền Trung.
                        </p>
                        <p class="text-sm sm:text-[15px] text-slate-600 leading-relaxed">
                            Với nguồn cây giống dồi dào từ vườn ươm cùng đội ngũ kỹ sư cảnh quan, nghệ nhân sân vườn giàu kinh nghiệm, chúng tôi cam kết mang đến công trình xanh bền vững, thẩm mỹ cao, tiến độ chuẩn xác và mức chi phí hợp lý nhất.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
                            <div class="bg-white rounded-lg p-3 border border-brand-100 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-brand-700">10+</div>
                                <div class="text-[11.5px] text-slate-500 mt-0.5">Năm kinh nghiệm</div>
                            </div>
                            <div class="bg-white rounded-lg p-3 border border-brand-100 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-brand-700">300+</div>
                                <div class="text-[11.5px] text-slate-500 mt-0.5">Dự án hoàn thiện</div>
                            </div>
                            <div class="bg-white rounded-lg p-3 border border-brand-100 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-brand-700">100%</div>
                                <div class="text-[11.5px] text-slate-500 mt-0.5">Cây khỏe chuẩn giống</div>
                            </div>
                            <div class="bg-white rounded-lg p-3 border border-brand-100 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-brand-700">24/7</div>
                                <div class="text-[11.5px] text-slate-500 mt-0.5">Hỗ trợ &amp; bảo hành</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== DỊCH VỤ (4 NHÓM CHÍNH - 10 HẠNG MỤC ĐẦY ĐỦ ẢNH) ==================== -->
        <section id="dich-vu" class="py-8 sm:py-12">
            <div class="ux-container">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title">Dịch Vụ Cây Xanh &amp; Cảnh Quan</h2>
                </div>

                <!-- Bộ lọc danh mục dịch vụ gọn nhẹ -->
                <div class="flex flex-wrap items-center justify-center gap-2 mb-6">
                    <button type="button" onclick="filterServices('all')" data-service-tab="all" class="service-tab px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] font-semibold bg-brand-700 text-white transition">Tất cả dịch vụ</button>
                    <button type="button" onclick="filterServices('thiet-ke')" data-service-tab="thiet-ke" class="service-tab px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] font-medium bg-slate-100 text-slate-700 hover:bg-brand-50 hover:text-brand-700 transition">Thiết kế cảnh quan</button>
                    <button type="button" onclick="filterServices('thi-cong')" data-service-tab="thi-cong" class="service-tab px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] font-medium bg-slate-100 text-slate-700 hover:bg-brand-50 hover:text-brand-700 transition">Thi công cây xanh</button>
                    <button type="button" onclick="filterServices('cung-cap')" data-service-tab="cung-cap" class="service-tab px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] font-medium bg-slate-100 text-slate-700 hover:bg-brand-50 hover:text-brand-700 transition">Cung cấp cây &amp; vật tư</button>
                    <button type="button" onclick="filterServices('cham-soc')" data-service-tab="cham-soc" class="service-tab px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] font-medium bg-slate-100 text-slate-700 hover:bg-brand-50 hover:text-brand-700 transition">Chăm sóc &amp; bảo dưỡng</button>
                </div>

                <!-- Lưới hiển thị các dịch vụ (render từ JS để dễ quản lý & lọc) -->
                <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-3 sm:gap-4"></div>
            </div>
        </section>

        <!-- ==================== SẢN PHẨM CHUẨN FLATSOME (2 CỘT TRÊN MOBILE, GIÁ & % GIẢM GIÁ GÓC TRÁI TRÊN) ==================== -->
        <section id="san-pham" class="py-8 sm:py-12 bg-slate-50/70 border-y border-slate-100">
            <div class="ux-container">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title">Sản Phẩm Cây Xanh &amp; Thảm Cỏ</h2>
                </div>

                <!-- Danh mục lọc sản phẩm -->
                <div class="flex flex-wrap items-center justify-center gap-2 mb-6">
                    <button type="button" onclick="filterProducts('all')" data-product-tab="all" class="product-tab px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] font-semibold bg-brand-700 text-white transition">Tất cả sản phẩm</button>
                    <button type="button" onclick="filterProducts('cay-bong-mat')" data-product-tab="cay-bong-mat" class="product-tab px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] font-medium bg-white border border-slate-200 text-slate-700 hover:border-brand-600 hover:text-brand-700 transition">Cây bóng mát / Công trình</button>
                    <button type="button" onclick="filterProducts('cay-bui')" data-product-tab="cay-bui" class="product-tab px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] font-medium bg-white border border-slate-200 text-slate-700 hover:border-brand-600 hover:text-brand-700 transition">Cây bụi / Cây trồng viền</button>
                    <button type="button" onclick="filterProducts('cay-noi-that')" data-product-tab="cay-noi-that" class="product-tab px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] font-medium bg-white border border-slate-200 text-slate-700 hover:border-brand-600 hover:text-brand-700 transition">Cây nội thất / Văn phòng</button>
                    <button type="button" onclick="filterProducts('co-cong-trinh')" data-product-tab="co-cong-trinh" class="product-tab px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] font-medium bg-white border border-slate-200 text-slate-700 hover:border-brand-600 hover:text-brand-700 transition">Các loại cỏ công trình</button>
                </div>

                <!-- Thông báo trạng thái tìm kiếm (ẩn mặc định) -->
                <div id="searchStatusBar" class="hidden mb-4 flex items-center justify-between bg-brand-50 border border-brand-200 rounded-lg px-4 py-2 text-xs sm:text-sm text-brand-800">
                    <span id="searchStatusText"></span>
                    <button type="button" onclick="clearSearch()" class="font-semibold underline hover:text-brand-900 ml-3">Xóa tìm kiếm</button>
                </div>

                <!-- Lưới sản phẩm: 2 cột trên điện thoại, 4 cột trên máy tính -->
                <div id="productsGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5"></div>
            </div>
        </section>

        <!-- ==================== DỰ ÁN ĐÃ THI CÔNG (4 NHÓM DỰ ÁN ĐẦY ĐỦ ẢNH) ==================== -->
        <section id="du-an" class="py-8 sm:py-12">
            <div class="ux-container">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title">Dự Án Đã Thi Công</h2>
                </div>

                <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
                    <!-- Dự án 1 -->
                    <article class="group bg-white rounded-xl overflow-hidden border border-slate-200/80 shadow-sm hover:shadow-md transition">
                        <div class="aspect-[4/3] overflow-hidden bg-slate-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1G6ybKTsG3XMo1cwCIl5ll8zCpQX68mo0&sz=w900"
                                data-drive-id="1G6ybKTsG3XMo1cwCIl5ll8zCpQX68mo0"
                                onerror="handleImgError(this, 'Khu Công Nghiệp & Nhà Máy', 600, 450)"
                                alt="Dự án Khu công nghiệp và Nhà máy"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                            >
                        </div>
                        <div class="p-3 sm:p-4 text-center">
                            <h3 class="text-[13px] sm:text-[15px] font-bold text-slate-800 group-hover:text-brand-700 leading-snug">Khu công nghiệp &amp; Nhà máy</h3>
                            <p class="text-[11.5px] sm:text-xs text-slate-500 mt-1">Trồng cây bóng mát, thảm cỏ khuôn viên, bảo dưỡng định kỳ</p>
                        </div>
                    </article>

                    <!-- Dự án 2 -->
                    <article class="group bg-white rounded-xl overflow-hidden border border-slate-200/80 shadow-sm hover:shadow-md transition">
                        <div class="aspect-[4/3] overflow-hidden bg-slate-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1Htt2r1MjYLGwcsj4sXJJcsQSkfPT6GJV&sz=w900"
                                data-drive-id="1Htt2r1MjYLGwcsj4sXJJcsQSkfPT6GJV"
                                onerror="handleImgError(this, 'Resort, Khách Sạn & Nhà Hàng', 600, 450)"
                                alt="Dự án Resort, Khách sạn và Nhà hàng"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                            >
                        </div>
                        <div class="p-3 sm:p-4 text-center">
                            <h3 class="text-[13px] sm:text-[15px] font-bold text-slate-800 group-hover:text-brand-700 leading-snug">Resort, Khách sạn &amp; Nhà hàng</h3>
                            <p class="text-[11.5px] sm:text-xs text-slate-500 mt-1">Thiết kế thi công cảnh quan nghỉ dưỡng ven biển &amp; sinh thái</p>
                        </div>
                    </article>

                    <!-- Dự án 3 -->
                    <article class="group bg-white rounded-xl overflow-hidden border border-slate-200/80 shadow-sm hover:shadow-md transition">
                        <div class="aspect-[4/3] overflow-hidden bg-slate-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1bdNyoGMazJQeGMAsBLpJvLxFbGZxP703&sz=w900"
                                data-drive-id="1bdNyoGMazJQeGMAsBLpJvLxFbGZxP703"
                                onerror="handleImgError(this, 'Đô Thị, Công Viên & Đường Phố', 600, 450)"
                                alt="Dự án Đô thị, Công viên và Đường phố"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                            >
                        </div>
                        <div class="p-3 sm:p-4 text-center">
                            <h3 class="text-[13px] sm:text-[15px] font-bold text-slate-800 group-hover:text-brand-700 leading-snug">Đô thị, Công viên &amp; Đường phố</h3>
                            <p class="text-[11.5px] sm:text-xs text-slate-500 mt-1">Cây xanh hạ tầng, dải phân cách, công viên khu dân cư</p>
                        </div>
                    </article>

                    <!-- Dự án 4 -->
                    <article class="group bg-white rounded-xl overflow-hidden border border-slate-200/80 shadow-sm hover:shadow-md transition">
                        <div class="aspect-[4/3] overflow-hidden bg-slate-100">
                            <img
                                src="https://drive.google.com/thumbnail?id=1P6sSXCjN7iSZgtcArNeYxH98Dx5ZS9K1&sz=w900"
                                data-drive-id="1P6sSXCjN7iSZgtcArNeYxH98Dx5ZS9K1"
                                onerror="handleImgError(this, 'Biệt Thự & Sân Vườn Tư Nhân', 600, 450)"
                                alt="Dự án Biệt thự và Sân vườn tư nhân"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                            >
                        </div>
                        <div class="p-3 sm:p-4 text-center">
                            <h3 class="text-[13px] sm:text-[15px] font-bold text-slate-800 group-hover:text-brand-700 leading-snug">Biệt thự &amp; Sân vườn tư nhân</h3>
                            <p class="text-[11.5px] sm:text-xs text-slate-500 mt-1">Tiểu cảnh sân vườn, hồ cá Koi, hòn non bộ &amp; cây cảnh quan</p>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- ==================== HÌNH ẢNH THỰC TẾ (CHỈ ĐỂ ẢNH, KHÔNG GHI TÊN) ==================== -->
        <section id="anh-thuc-te" class="py-8 sm:py-12 bg-brand-50/40 border-y border-slate-100">
            <div class="ux-container">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title">Hình Ảnh Thực Tế</h2>
                </div>

                <!-- Lưới ảnh thực tế: CHỈ HIỂN THỊ ẢNH, TUYỆT ĐỐI KHÔNG GHI TÊN -->
                <div id="realGalleryGrid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-3.5"></div>
            </div>
        </section>

        <!-- ==================== TIN TỨC & BÀI VIẾT TRANG CHỦ ==================== -->
        <section id="tin-tuc" class="py-8 sm:py-12">
            <div class="ux-container">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title">Tin Tức &amp; Kiến Thức Cây Xanh</h2>
                </div>

                <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5"></div>
            </div>
        </section>

        <!-- ==================== LIÊN HỆ: FORM YÊU CẦU BÁO GIÁ + GOOGLE MAP + FANPAGE TRANG CHỦ ==================== -->
        <section id="lien-he" class="py-8 sm:py-12 bg-slate-50 border-t border-slate-200/80">
            <div class="ux-container">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title">Yêu Cầu Báo Giá &amp; Liên Hệ</h2>
                </div>

                <!-- Hàng 1: Form Yêu Cầu Báo Giá & Bản Đồ Google Map -->
                <div id="bao-gia" class="grid grid-cols-1 lg:grid-cols-12 gap-5 sm:gap-6 items-stretch">

                    <!-- Cột trái: Form Yêu Cầu Tư Vấn & Báo Giá -->
                    <div class="lg:col-span-5 bg-white rounded-xl p-5 sm:p-6 border border-slate-200 shadow-sm flex flex-col justify-between">
                        <div>
                            <h3 class="text-base sm:text-lg font-bold text-brand-700 uppercase mb-1">Gửi Yêu Cầu &amp; Nhận Báo Giá</h3>
                            <p class="text-xs sm:text-[13px] text-slate-500 mb-4">Để lại thông tin, đội ngũ kỹ thuật Cây Xanh Hải Lê sẽ liên hệ tư vấn &amp; khảo sát miễn phí tại Đà Nẵng.</p>

                            <form id="quoteForm" class="space-y-3">
                                <div>
                                    <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3.5 text-sm rounded-lg border border-slate-200 focus:outline-none focus:border-brand-600 bg-slate-50/50 focus:bg-white transition">
                                </div>
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                    <div>
                                        <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                        <input id="qPhone" type="tel" required placeholder="VD: 0905.xxx.xxx" class="w-full h-10 px-3.5 text-sm rounded-lg border border-slate-200 focus:outline-none focus:border-brand-600 bg-slate-50/50 focus:bg-white transition">
                                    </div>
                                    <div>
                                        <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Hạng mục quan tâm</label>
                                        <select id="qService" class="w-full h-10 px-3 text-sm rounded-lg border border-slate-200 focus:outline-none focus:border-brand-600 bg-slate-50/50 focus:bg-white transition">
                                            <option value="Thiết kế cảnh quan">Thiết kế cảnh quan</option>
                                            <option value="Thi công cây xanh & Cảnh quan">Thi công cây xanh &amp; Cảnh quan</option>
                                            <option value="Cung cấp cây xanh & Thảm cỏ">Cung cấp cây xanh &amp; Thảm cỏ</option>
                                            <option value="Chăm sóc & Bảo dưỡng định kỳ">Chăm sóc &amp; Bảo dưỡng định kỳ</option>
                                            <option value="Cắt tỉa cây cao đô thị">Cắt tỉa cây cao đô thị</option>
                                        </select>
                                    </div>
                                </div>
                                <div>
                                    <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Nội dung yêu cầu (diện tích, loại cây, địa điểm...)</label>
                                    <textarea id="qNote" rows="3" placeholder="Mô tả nhu cầu của bạn để chúng tôi báo giá chính xác nhất..." class="w-full p-3 text-sm rounded-lg border border-slate-200 focus:outline-none focus:border-brand-600 bg-slate-50/50 focus:bg-white transition"></textarea>
                                </div>
                                <button type="submit" class="w-full h-11 rounded-lg bg-brand-700 hover:bg-brand-800 text-white text-sm font-bold uppercase tracking-wide shadow-sm transition">
                                    Gửi Yêu Cầu Báo Giá
                                </button>
                            </form>
                            <div id="quoteSuccessBox" class="hidden mt-3 p-3 rounded-lg bg-brand-50 border border-brand-200 text-brand-800 text-xs sm:text-sm font-medium"></div>
                        </div>
                    </div>

                    <!-- Cột giữa: Bản đồ Google Map TP Đà Nẵng ngoài trang chủ -->
                    <div class="lg:col-span-4 bg-white rounded-xl p-4 sm:p-5 border border-slate-200 shadow-sm flex flex-col">
                        <div class="flex items-center justify-between mb-3">
                            <h3 class="text-sm sm:text-base font-bold text-brand-700 uppercase">Bản Đồ Chỉ Đường</h3>
                            <a href="https://maps.google.com/?q=TP+Đà+Nẵng" target="_blank" rel="noopener" class="text-xs font-semibold text-brand-600 hover:underline">Mở Google Maps ↗</a>
                        </div>
                        <div class="flex-1 min-h-[250px] rounded-lg overflow-hidden border border-slate-200 bg-slate-100 relative">
                            <iframe
                                title="Bản đồ Cây Xanh Hải Lê TP Đà Nẵng"
                                src="https://maps.google.com/maps?q=%C4%90%C3%A0%20N%E1%BA%B5ng,%20Vi%E1%BB%87t%20Nam&t=&z=13&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full min-h-[250px] border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                            ></iframe>
                        </div>
                        <div class="mt-3 text-xs text-slate-600 space-y-1">
                            <p><strong class="text-slate-800">Địa chỉ:</strong> TP Đà Nẵng</p>
                            <p><strong class="text-slate-800">Hotline / Zalo:</strong> <a href="tel:0905870980" class="text-brand-700 font-bold">0905.870.980</a></p>
                        </div>
                    </div>

                    <!-- Cột phải: Fanpage Facebook ngoài trang chủ -->
                    <div class="lg:col-span-3 bg-white rounded-xl p-4 sm:p-5 border border-slate-200 shadow-sm flex flex-col justify-between">
                        <div>
                            <h3 class="text-sm sm:text-base font-bold text-brand-700 uppercase mb-3">Fanpage Facebook</h3>
                            <!-- Khung Fanpage mô phỏng chuẩn Facebook Page Plugin (hiển thị ổn định 100% không bị chặn iFrame) -->
                            <div class="rounded-lg overflow-hidden border border-slate-200 bg-white">
                                <div class="relative h-28 bg-brand-800">
                                    <img
                                        src="https://drive.google.com/thumbnail?id=15wKCupAhZYRd5XDrUzPB3-XlI07cpmgs&sz=w600"
                                        data-drive-id="15wKCupAhZYRd5XDrUzPB3-XlI07cpmgs"
                                        onerror="handleImgError(this, 'Fanpage Cây Xanh Hải Lê', 500, 200)"
                                        alt="Ảnh bìa Fanpage Cây Xanh Hải Lê"
                                        class="w-full h-full object-cover opacity-85"
                                    >
                                    <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                                    <div class="absolute bottom-2.5 left-2.5 right-2.5 flex items-center gap-2.5">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1MQtsIyzIa4KSYdeu71BdUVe7_8c83Zte&sz=w200"
                                            onerror="handleImgError(this, 'HL', 60, 60)"
                                            alt="Avatar Fanpage"
                                            class="w-12 h-12 rounded-md border-2 border-white bg-white object-contain shrink-0 shadow"
                                        >
                                        <div class="min-w-0 text-white">
                                            <a href="https://www.facebook.com/" target="_blank" rel="noopener" class="font-bold text-sm leading-tight hover:underline block truncate">Cây Xanh Hải Lê - Đà Nẵng</a>
                                            <p class="text-[11px] text-slate-200">Cảnh quan &amp; Cây công trình</p>
                                        </div>
                                    </div>
                                </div>
                                <div class="p-3 bg-slate-50 space-y-2.5">
                                    <p class="text-xs text-slate-600 leading-relaxed">
                                        Theo dõi Fanpage để cập nhật hình ảnh thi công thực tế, báo giá cây công trình &amp; thảm cỏ mới nhất tại Đà Nẵng.
                                    </p>
                                    <div class="flex items-center gap-2">
                                        <a href="https://www.facebook.com/" target="_blank" rel="noopener" class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-md bg-[#1877f2] hover:bg-[#166fe5] text-white text-xs font-semibold transition">
                                            <svg class="w-3.5 h-3.5 fill-current" viewBox="0 0 24 24"><path d="M22 12c0-5.52-4.48-10-10-10S2 6.48 2 12c0 4.84 3.44 8.87 8 9.8V15H8v-3h2V9.5C10 7.57 11.57 6 13.5 6H16v3h-2c-.55 0-1 .45-1 1v2h3v3h-3v6.95c5.05-.5 9-4.76 9-9.95z"/></svg>
                                            <span>Theo dõi Trang</span>
                                        </a>
                                        <a href="https://zalo.me/0905870980" target="_blank" rel="noopener" class="inline-flex items-center justify-center py-2 px-3 rounded-md bg-white border border-slate-300 hover:bg-slate-100 text-slate-700 text-xs font-semibold transition">
                                            Nhắn tin
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <div class="mt-4 pt-3 border-t border-slate-100 text-xs text-slate-500">
                            Giờ làm việc: <span class="font-semibold text-slate-700">07:00 – 18:00 (Thứ 2 – CN)</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-900 text-slate-200 pt-10 pb-20 sm:pb-10">
        <div class="ux-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-brand-800">
                <!-- Cột 1: Thông tin doanh nghiệp -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://drive.google.com/thumbnail?id=1MQtsIyzIa4KSYdeu71BdUVe7_8c83Zte&sz=w300"
                            onerror="handleImgError(this, 'HL', 50, 50)"
                            alt="Logo Cây Xanh Hải Lê"
                            class="h-10 w-auto bg-white rounded-md p-1 object-contain"
                        >
                        <div>
                            <div class="text-sm font-extrabold text-white uppercase">Cây Xanh Hải Lê</div>
                            <div class="text-xs text-brand-200">cayxanhhaile.com</div>
                        </div>
                    </div>
                    <p class="text-xs sm:text-[13px] text-slate-300 leading-relaxed">
                        Chuyên thiết kế cảnh quan, thi công cây xanh công trình, cung cấp thảm cỏ và bảo dưỡng mảng xanh uy tín hàng đầu tại TP Đà Nẵng.
                    </p>
                    <ul class="text-xs sm:text-[13px] space-y-1.5 text-slate-200">
                        <li><strong>Địa chỉ:</strong> TP Đà Nẵng</li>
                        <li><strong>Hotline / Zalo:</strong> <a href="tel:0905870980" class="text-brand-300 font-bold hover:underline">0905.870.980</a></li>
                        <li><strong>Website:</strong> cayxanhhaile.com</li>
                    </ul>
                </div>

                <!-- Cột 2: Dịch vụ chính -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3 pb-1.5 border-b border-brand-700 inline-block">Dịch vụ chính</h4>
                    <ul class="space-y-2 text-xs sm:text-[13px] text-slate-300">
                        <li><a href="#dich-vu" onclick="filterServices('thiet-ke')" class="hover:text-white transition">Thiết kế cảnh quan sân vườn &amp; đô thị</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('thi-cong')" class="hover:text-white transition">Thi công trồng cây xanh &amp; tiểu cảnh</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('cung-cap')" class="hover:text-white transition">Cung cấp cây công trình &amp; thảm cỏ</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('cham-soc')" class="hover:text-white transition">Chăm sóc bảo dưỡng &amp; cắt tỉa cây cao</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục sản phẩm -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3 pb-1.5 border-b border-brand-700 inline-block">Danh mục sản phẩm</h4>
                    <ul class="space-y-2 text-xs sm:text-[13px] text-slate-300">
                        <li><a href="#san-pham" onclick="filterProducts('cay-bong-mat')" class="hover:text-white transition">Cây bóng mát / Cây công trình</a></li>
                        <li><a href="#san-pham" onclick="filterProducts('cay-bui')" class="hover:text-white transition">Cây bụi / Cây trồng viền</a></li>
                        <li><a href="#san-pham" onclick="filterProducts('cay-noi-that')" class="hover:text-white transition">Cây nội thất / Cây văn phòng</a></li>
                        <li><a href="#san-pham" onclick="filterProducts('co-cong-trinh')" class="hover:text-white transition">Các loại cỏ công trình</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Liên kết nhanh -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3 pb-1.5 border-b border-brand-700 inline-block">Hỗ trợ khách hàng</h4>
                    <ul class="space-y-2 text-xs sm:text-[13px] text-slate-300">
                        <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu Cây Xanh Hải Lê</a></li>
                        <li><a href="#du-an" class="hover:text-white transition">Dự án đã thi công</a></li>
                        <li><a href="#anh-thuc-te" class="hover:text-white transition">Thư viện ảnh thực tế</a></li>
                        <li><a href="#bao-gia" class="hover:text-white transition">Yêu cầu khảo sát &amp; báo giá</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 text-center text-xs text-slate-400">
                © 2026 <strong class="text-white">Cây Xanh Hải Lê (cayxanhhaile.com)</strong> • TP Đà Nẵng • Hotline: 0905.870.980
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH MOBILE & MÁY TÍNH) ==================== -->
    <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/" target="_blank" rel="noopener" aria-label="Facebook Cây Xanh Hải Lê" class="group flex items-center gap-2 bg-[#1877f2] hover:bg-[#1464cc] text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition">
            <svg class="w-5 h-5 fill-current shrink-0" viewBox="0 0 24 24"><path d="M22 12c0-5.52-4.48-10-10-10S2 6.48 2 12c0 4.84 3.44 8.87 8 9.8V15H8v-3h2V9.5C10 7.57 11.57 6 13.5 6H16v3h-2c-.55 0-1 .45-1 1v2h3v3h-3v6.95c5.05-.5 9-4.76 9-9.95z"/></svg>
            <span class="hidden sm:inline text-xs font-bold tracking-wide">Facebook</span>
        </a>

        <!-- Nút Zalo -->
        <a href="https://zalo.me/0905870980" target="_blank" rel="noopener" aria-label="Chat Zalo 0905.870.980" class="group flex items-center gap-2 bg-[#0068ff] hover:bg-[#0055d4] text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition">
            <span class="w-5 h-5 rounded-full bg-white text-[#0068ff] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="hidden sm:inline text-xs font-bold tracking-wide">Chat Zalo</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0905870980" aria-label="Gọi Hotline 0905.870.980" class="contact-pulse flex items-center gap-2 bg-brand-600 hover:bg-brand-700 text-white rounded-full px-3 py-2.5 sm:px-4 sm:py-2.5 shadow-xl transition">
            <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
            </svg>
            <span class="text-xs sm:text-sm font-extrabold tracking-wide whitespace-nowrap">0905.870.980</span>
        </a>
    </div>

    <!-- ==================== NGĂN KÉO GIỎ HÀNG (CART DRAWER FLATSOME) ==================== -->
    <div id="cartOverlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-[90%] max-w-[380px] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 border-b border-slate-100 bg-brand-700 text-white">
            <h3 class="font-bold text-sm uppercase tracking-wide">Giỏ Hàng Của Bạn</h3>
            <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center hover:bg-white/25">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
        </div>

        <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

        <div class="p-4 border-t border-slate-100 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-slate-600">Tạm tính:</span>
                <span id="cartTotalPrice" class="text-base font-extrabold text-brand-700">0₫</span>
            </div>
            <button id="checkoutCartBtn" type="button" class="w-full h-11 rounded-lg bg-brand-700 hover:bg-brand-800 text-white text-sm font-bold uppercase tracking-wide transition">
                Đặt Hàng / Nhận Báo Giá Giỏ Hàng
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL XEM ẢNH THỰC TẾ (LIGHTBOX) ==================== -->
    <div id="lightboxModal" class="fixed inset-0 z-50 bg-black/90 hidden items-center justify-center p-4" onclick="closeLightbox(event)">
        <button type="button" onclick="closeLightbox(event, true)" aria-label="Đóng ảnh" class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/20 hover:bg-white/30 text-white flex items-center justify-center">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
        <img id="lightboxImg" src="" alt="Hình ảnh thực tế" class="max-w-full max-h-[88vh] rounded-lg object-contain shadow-2xl">
    </div>

    <!-- ==================== MODAL ĐỌC BÀI VIẾT TIN TỨC ==================== -->
    <div id="articleModal" class="fixed inset-0 z-50 bg-slate-900/60 hidden items-center justify-center p-4" onclick="closeArticleModal(event)">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[85vh] overflow-y-auto shadow-2xl" onclick="event.stopPropagation()">
            <div class="sticky top-0 bg-white border-b border-slate-100 px-5 py-3.5 flex items-center justify-between">
                <span class="text-xs font-bold uppercase text-brand-700">Tin tức Cây Xanh Hải Lê</span>
                <button type="button" onclick="closeArticleModal(event, true)" class="w-8 h-8 rounded-full hover:bg-slate-100 flex items-center justify-center text-slate-600">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <div id="articleModalBody" class="p-5 sm:p-6 space-y-4"></div>
        </div>
    </div>

    <!-- ==================== THÔNG BÁO TOAST (THAY THẾ ALERT) ==================== -->
    <div id="toastBox" class="fixed top-20 right-4 z-50 hidden max-w-xs bg-brand-800 text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-xl shadow-xl border border-brand-600"></div>

    <!-- ==================== JAVASCRIPT ĐIỀU KHIỂN DỮ LIỆU & TƯƠNG TÁC ==================== -->
    <script>
        // Hàm tạo URL ảnh Google Drive tối ưu (có fallback 2 bước)
        function driveImg(id, size = 900) {
            return `https://drive.google.com/thumbnail?id=${id}&sz=w${size}`;
        }

        // Xử lý dự phòng khi ảnh Google Drive lỗi tải
        function handleImgError(img, label, w = 600, h = 450) {
            const driveId = img.getAttribute('data-drive-id');
            const step = img.getAttribute('data-err-step') || '0';
            if (driveId && step === '0') {
                img.setAttribute('data-err-step', '1');
                img.src = `https://lh3.googleusercontent.com/d/${driveId}=w900`;
                return;
            }
            img.onerror = null;
            const safeText = encodeURIComponent(label || 'Cay Xanh Hai Le');
            img.src = `https://placehold.co/${w}x${h}/dcf2e3/19603b?text=${safeText}`;
        }

        // ==================== DỮ LIỆU DỊCH VỤ (10 DỊCH VỤ ĐẦY ĐỦ ẢNH) ====================
        const servicesData = [
            {
                category: 'thiet-ke',
                groupLabel: 'Thiết kế cảnh quan',
                title: 'Thiết kế cảnh quan sân vườn biệt thự, nhà phố',
                imgId: '1HaTwgdzklyf0F47_RAvxIWn_BDEByp1h'
            },
            {
                category: 'thiet-ke',
                groupLabel: 'Thiết kế cảnh quan',
                title: 'Thiết kế cảnh quan resort, khách sạn, quán cafe',
                imgId: '1eR57PNJ625JjoPCW1MHrUv8EjS_vueSe'
            },
            {
                category: 'thiet-ke',
                groupLabel: 'Thiết kế cảnh quan',
                title: 'Thiết kế cảnh quan khu công nghiệp, nhà máy, công viên, đô thị',
                imgId: '15wKCupAhZYRd5XDrUzPB3-XlI07cpmgs'
            },
            {
                category: 'thi-cong',
                groupLabel: 'Thi công cây xanh',
                title: 'Thi công trồng cây xanh công trình, cây bóng mát',
                imgId: '13gMQDguqvdSB9jTrnzMYjrMWUsj7ErEc'
            },
            {
                category: 'thi-cong',
                groupLabel: 'Thi công cây xanh',
                title: 'Thi công thảm cỏ, mảng xanh văn phòng, vườn tường đứng',
                imgId: '1pcLyF7lhiBgqRa4uagt1DkQ8BhzvXcgR'
            },
            {
                category: 'thi-cong',
                groupLabel: 'Thi công cây xanh',
                title: 'Thi công tiểu cảnh sân vườn, hồ cá Koi, hòn non bộ',
                imgId: '1K6GHu8Vxa7c0qGTca-qNleMMqdGbeNk5'
            },
            {
                category: 'cung-cap',
                groupLabel: 'Cung cấp cây & vật tư',
                title: 'Cung cấp cây công trình, cây bóng mát, cây ăn trái',
                imgId: '1BAb1IC-_xa7qjULPq9Zgy-pUwHD0hsNe'
            },
            {
                category: 'cung-cap',
                groupLabel: 'Cung cấp cây & vật tư',
                title: 'Cung cấp thảm cỏ (cỏ nhung nhật, cỏ lá gừng...)',
                imgId: '1Z1tbwY2gM3mMwbMxs7BGElkvq3b2N2Bd'
            },
            {
                category: 'cham-soc',
                groupLabel: 'Chăm sóc & bảo dưỡng',
                title: 'Cắt tỉa cây xanh, thảm cỏ, bón phân, phòng trừ sâu bệnh',
                imgId: '1cHrftO3Yhw2CWtOzwdOpYPSfWM59E8vK'
            },
            {
                category: 'cham-soc',
                groupLabel: 'Chăm sóc & bảo dưỡng',
                title: 'Dịch vụ cắt tỉa cây cao đô thị, xử lý cây ngã đổ',
                imgId: '1M4t61jAOHdR37YZFSmaWcGaSWeP2dFCb'
            }
        ];

        // ==================== DỮ LIỆU SẢN PHẨM CHUẨN FLATSOME ====================
        const productsData = [
            {
                id: 'sp-1',
                category: 'cay-bong-mat',
                catName: 'Cây bóng mát / Cây công trình',
                name: 'Cây Bàng Đài Loan công trình (Cao 3m - 4m)',
                oldPrice: 850000,
                price: 720000,
                discount: 15,
                unit: 'cây',
                imgId: '1mFudmHg2bx2LqNCi5vQrAPAE5KTbHk2w'
            },
            {
                id: 'sp-2',
                category: 'cay-bong-mat',
                catName: 'Cây bóng mát / Cây công trình',
                name: 'Cây Giáng Hương bóng mát đô thị (Đường kính 10-12cm)',
                oldPrice: 2200000,
                price: 1850000,
                discount: 16,
                unit: 'cây',
                imgId: '1BAb1IC-_xa7qjULPq9Zgy-pUwHD0hsNe'
            },
            {
                id: 'sp-3',
                category: 'cay-bong-mat',
                catName: 'Cây bóng mát / Cây công trình',
                name: 'Cây Lát Hoa công trình rễ khỏe, tán đều đẹp',
                oldPrice: 1450000,
                price: 1190000,
                discount: 18,
                unit: 'cây',
                imgId: '13gMQDguqvdSB9jTrnzMYjrMWUsj7ErEc'
            },
            {
                id: 'sp-4',
                category: 'cay-bui',
                catName: 'Cây bụi / Cây trồng viền',
                name: 'Cây bụi trồng viền cảnh quan (Chuỗi Ngọc, Ắc Ó, Hồng Lộc)',
                oldPrice: 25000,
                price: 18000,
                discount: 28,
                unit: 'bầu',
                imgId: '1OBqowMngvEkut1eHkn0ZNe0z3dkJGZAV'
            },
            {
                id: 'sp-5',
                category: 'cay-bui',
                catName: 'Cây bụi / Cây trồng viền',
                name: 'Cây Bụi Hoa Trang Thái / Dâm Bụt trồng hàng rào sân vườn',
                oldPrice: 45000,
                price: 35000,
                discount: 22,
                unit: 'bầu',
                imgId: '1OBqowMngvEkut1eHkn0ZNe0z3dkJGZAV'
            },
            {
                id: 'sp-6',
                category: 'cay-noi-that',
                catName: 'Cây nội thất / Cây văn phòng',
                name: 'Cây nội thất văn phòng (Kim Tiền, Trầu Bà, Lưỡi Hổ kèm chậu)',
                oldPrice: 420000,
                price: 350000,
                discount: 17,
                unit: 'chậu',
                imgId: '1h6rJ4EcqV8Kean-8CHC6TR5rWj0EE8nQ'
            },
            {
                id: 'sp-7',
                category: 'co-cong-trinh',
                catName: 'Các loại cỏ công trình',
                name: 'Thảm Cỏ Nhung Nhật xanh mướt trồng sân vườn, biệt thự',
                oldPrice: 65000,
                price: 52000,
                discount: 20,
                unit: 'm²',
                imgId: '1GlUAZ479OUZsqGN45jpJGUcFPiXCDZB4'
            },
            {
                id: 'sp-8',
                category: 'co-cong-trinh',
                catName: 'Các loại cỏ công trình',
                name: 'Cỏ Lá Gừng Thái / Cỏ Lá Gừng Thường phủ xanh công trình',
                oldPrice: 45000,
                price: 36000,
                discount: 20,
                unit: 'm²',
                imgId: '1Z1tbwY2gM3mMwbMxs7BGElkvq3b2N2Bd'
            }
        ];

        // ==================== DỮ LIỆU ẢNH THỰC TẾ (11 ẢNH GỐC, CHỈ HIỂN THỊ ẢNH KHÔNG GHI TÊN) ====================
        const realGalleryIds = [
            '1u9D-q5EcvzoH-1Dbga73dqsRhYLiJtCm',
            '1Lw_Pc_nkKOkFU1cME2e9zCJyDw6aEl34',
            '1qB4kgzGLXHybTiePHOM5ZB4z-LKAYRCN',
            '19Qqm2_lPRyksZzHaXvn6OwcMpyIDNSAI',
            '177dZa6XftFixx1-vnmAd6L3ORoM_ZhBh',
            '1egv_N3Qd1EFJ7koio79IdAXFyduPH_Xx',
            '1arAnFcWBwN1UacmWDUJPeMO3smjvbRrd',
            '1LDJPOWh8LM8JnH4jv0-cBCquUCMYKRNI',
            '1yVpqP4-9a9F6hczT7BaS6RVWP2CTWd8G',
            '1yxsgV_uvMRlBhRc3_t5Q7G63AhB9_Ejo',
            '1rUH8OYjK40frprIf6MNf1ofYR5FUA4N7'
        ];

        // ==================== DỮ LIỆU TIN TỨC TRANG CHỦ ====================
        const newsData = [
            {
                id: 1,
                date: '15/12/2026',
                title: 'Kinh nghiệm chọn cây bóng mát công trình chịu gió bão tốt tại Đà Nẵng',
                excerpt: 'Gợi ý các dòng cây công trình rễ bám sâu như Giáng Hương, Bàng Đài Loan, Lát Hoa phù hợp khí hậu miền Trung.',
                imgId: '1mFudmHg2bx2LqNCi5vQrAPAE5KTbHk2w',
                content: 'Đà Nẵng có khí hậu nắng nóng mùa hè và thường có gió bão vào cuối năm. Khi chọn cây công trình hoặc cây sân vườn, chủ đầu tư nên ưu tiên các giống cây có bộ rễ cọc bám chắc, tán gọn và được dâm ủ kỹ tại vườn ươm như Bàng Đài Loan, Giáng Hương, Lát Hoa, Chuông Vàng. Cây Xanh Hải Lê cung cấp cây đã qua dưỡng bầu chuẩn kỹ thuật giúp tỷ lệ sống đạt trên 98%.'
            },
            {
                id: 2,
                date: '08/12/2026',
                title: 'Quy trình trồng và chăm sóc thảm cỏ Nhung Nhật luôn xanh mướt quanh năm',
                excerpt: 'Hướng dẫn làm đất, xử lý thoát nước, tưới giữ ẩm và bón phân định kỳ giúp thảm cỏ sân vườn đẹp như mới.',
                imgId: '1GlUAZ479OUZsqGN45jpJGUcFPiXCDZB4',
                content: 'Để thảm cỏ Nhung Nhật phát triển dày và đều màu, khâu xử lý mặt bằng và đất trồng chiếm 50% thành công. Cần làm tơi lớp đất mặt, trộn tro trấu, xơ dừa, phân hữu cơ hoai mục, sau đó trải cỏ đều tay và đầm nhẹ cho rễ bám đất. Tưới đẫm nước 2 lần/ngày trong 15 ngày đầu và cắt tỉa định kỳ 30-45 ngày/lần.'
            },
            {
                id: 3,
                date: '29/11/2026',
                title: 'Xu hướng thiết kế sân vườn biệt thự kết hợp hồ cá Koi hiện đại',
                excerpt: 'Sự hài hòa giữa yếu tố nước, đá tự nhiên và cây xanh giúp không gian sống thêm thư thái, tăng giá trị thẩm mỹ.',
                imgId: '1K6GHu8Vxa7c0qGTca-qNleMMqdGbeNk5',
                content: 'Thiết kế tiểu cảnh sân vườn kết hợp hồ cá Koi đang được nhiều gia chủ tại Đà Nẵng ưa chuộng. Một hồ Koi đạt chuẩn không chỉ đẹp về bố cục đá và cây xanh xung quanh mà còn đòi hỏi hệ thống lọc nước chuẩn kỹ thuật, đảm bảo nước luôn trong sạch và cá phát triển khỏe mạnh lâu dài.'
            },
            {
                id: 4,
                date: '18/11/2026',
                title: 'Lợi ích của dịch vụ chăm sóc bảo dưỡng cảnh quan định kỳ cho nhà máy & resort',
                excerpt: 'Tối ưu chi phí nhân sự và đảm bảo khuôn viên xanh luôn gọn gàng, an toàn với đội ngũ chuyên nghiệp.',
                imgId: '1cHrftO3Yhw2CWtOzwdOpYPSfWM59E8vK',
                content: 'Mảng xanh trong khu công nghiệp, resort hay khách sạn cần được cắt tỉa cỏ, bón phân, phòng trừ sâu bệnh và tỉa cành định kỳ. Thuê dịch vụ bảo dưỡng trọn gói tại Cây Xanh Hải Lê giúp doanh nghiệp tiết kiệm chi phí đầu tư máy móc, nhân sự và luôn duy trì diện mạo khuôn viên xanh sạch chuyên nghiệp.'
            }
        ];

        // ==================== TRẠNG THÁI ỨNG DỤNG ====================
        let currentServiceCat = 'all';
        let currentProductCat = 'all';
        let currentSearchQuery = '';
        let cart = [];

        // Định dạng tiền VND chuẩn Flatsome
        function formatVND(amount) {
            return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
        }

        // ==================== RENDER DỊCH VỤ ====================
        function renderServices() {
            const container = document.getElementById('servicesGrid');
            const filtered = currentServiceCat === 'all'
                ? servicesData
                : servicesData.filter(s => s.category === currentServiceCat);

            container.innerHTML = filtered.map(item => `
                <article class="group bg-white rounded-xl overflow-hidden border border-slate-200/80 shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="aspect-[4/3] overflow-hidden bg-slate-100">
                        <img
                            src="${driveImg(item.imgId, 700)}"
                            data-drive-id="${item.imgId}"
                            onerror="handleImgError(this, '${item.groupLabel}', 500, 375)"
                            alt="${item.title}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                        >
                    </div>
                    <div class="p-3 flex-1 flex flex-col justify-between">
                        <div>
                            <div class="text-[11px] font-semibold text-brand-600 uppercase tracking-tight mb-1">${item.groupLabel}</div>
                            <h3 class="text-[12.5px] sm:text-[13.5px] font-semibold text-slate-800 group-hover:text-brand-700 leading-snug break-words">${item.title}</h3>
                        </div>
                        <a href="#bao-gia" onclick="prefillService('${item.title.replace(/'/g, "\\'")}')" class="mt-2.5 inline-flex items-center text-[11.5px] font-semibold text-brand-700 hover:underline">
                            Nhận báo giá →
                        </a>
                    </div>
                </article>
            `).join('');
        }

        function filterServices(cat) {
            currentServiceCat = cat;
            document.querySelectorAll('.service-tab').forEach(btn => {
                const isActive = btn.getAttribute('data-service-tab') === cat;
                btn.className = isActive
                    ? 'service-tab px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] font-semibold bg-brand-700 text-white transition'
                    : 'service-tab px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] font-medium bg-slate-100 text-slate-700 hover:bg-brand-50 hover:text-brand-700 transition';
            });
            renderServices();
        }

        function prefillService(serviceTitle) {
            const noteEl = document.getElementById('qNote');
            if (noteEl) {
                noteEl.value = `Tôi cần tư vấn và báo giá dịch vụ: ${serviceTitle}`;
            }
        }

        // ==================== RENDER SẢN PHẨM CHUẨN FLATSOME ====================
        function renderProducts() {
            const container = document.getElementById('productsGrid');
            const statusBar = document.getElementById('searchStatusBar');
            const statusText = document.getElementById('searchStatusText');

            let list = productsData;
            if (currentProductCat !== 'all') {
                list = list.filter(p => p.category === currentProductCat);
            }
            if (currentSearchQuery.trim() !== '') {
                const kw = currentSearchQuery.trim().toLowerCase();
                list = list.filter(p =>
                    p.name.toLowerCase().includes(kw) ||
                    p.catName.toLowerCase().includes(kw)
                );
                statusBar.classList.remove('hidden');
                statusText.textContent = `Kết quả tìm kiếm cho "${currentSearchQuery}" (${list.length} sản phẩm)`;
            } else {
                statusBar.classList.add('hidden');
            }

            if (list.length === 0) {
                container.innerHTML = `
                    <div class="col-span-2 md:col-span-3 lg:col-span-4 text-center py-10 bg-white rounded-xl border border-slate-200">
                        <p class="text-sm text-slate-500">Không tìm thấy sản phẩm phù hợp với từ khóa của bạn.</p>
                        <button type="button" onclick="clearSearch()" class="mt-3 px-4 py-2 rounded-full bg-brand-700 text-white text-xs font-semibold">Xem tất cả sản phẩm</button>
                    </div>
                `;
                return;
            }

            // Tên sản phẩm chữ nhỏ chuẩn Flatsome, không cắt mất chữ, giá và % giảm giá góc trái bên trên
            container.innerHTML = list.map(p => `
                <article class="group bg-white rounded-xl overflow-hidden border border-slate-200/80 shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="relative aspect-square overflow-hidden bg-slate-100">
                        <!-- Nhãn % giảm giá chuẩn Flatsome ở góc trái bên trên -->
                        <span class="absolute top-2 left-2 z-10 inline-flex items-center justify-center min-w-[38px] h-[38px] px-1.5 rounded-full bg-sale text-white text-[11px] font-bold shadow">
                            -${p.discount}%
                        </span>
                        <img
                            src="${driveImg(p.imgId, 700)}"
                            data-drive-id="${p.imgId}"
                            onerror="handleImgError(this, '${p.catName}', 500, 500)"
                            alt="${p.name}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                        <div>
                            <div class="text-[10.5px] uppercase tracking-wide text-slate-400 mb-1">${p.catName}</div>
                            <!-- Tên sản phẩm chữ nhỏ chuẩn Flatsome, đầy đủ không bị tràn hay thiếu chữ -->
                            <h3 class="text-[12.5px] sm:text-[13.5px] font-medium text-slate-800 group-hover:text-brand-700 leading-snug break-words">
                                ${p.name}
                            </h3>
                        </div>

                        <div class="mt-2.5 pt-2 border-t border-slate-100">
                            <!-- Giá gốc gạch ngang & giá giảm chuẩn Flatsome -->
                            <div class="flex flex-wrap items-baseline gap-x-2 gap-y-0.5 mb-2.5">
                                <span class="text-[11px] sm:text-xs text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
                                <span class="text-[13px] sm:text-[14.5px] font-bold text-brand-700">${formatVND(p.price)}<span class="text-[11px] font-normal text-slate-500">/${p.unit}</span></span>
                            </div>
                            <button
                                type="button"
                                onclick="addToCart('${p.id}')"
                                class="w-full py-2 px-2.5 rounded-lg bg-brand-50 hover:bg-brand-700 text-brand-800 hover:text-white border border-brand-200 hover:border-brand-700 text-[11.5px] sm:text-xs font-semibold transition"
                            >
                                + Thêm vào giỏ
                            </button>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function filterProducts(cat) {
            currentProductCat = cat;
            document.querySelectorAll('.product-tab').forEach(btn => {
                const isActive = btn.getAttribute('data-product-tab') === cat;
                btn.className = isActive
                    ? 'product-tab px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] font-semibold bg-brand-700 text-white transition'
                    : 'product-tab px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] font-medium bg-white border border-slate-200 text-slate-700 hover:border-brand-600 hover:text-brand-700 transition';
            });
            renderProducts();
        }

        // ==================== RENDER ẢNH THỰC TẾ (CHỈ ẢNH, KHÔNG GHI TÊN) ====================
        function renderRealGallery() {
            const container = document.getElementById('realGalleryGrid');
            container.innerHTML = realGalleryIds.map((id, idx) => `
                <button
                    type="button"
                    onclick="openLightbox('${id}')"
                    aria-label="Xem ảnh thực tế ${idx + 1}"
                    class="group relative aspect-[4/3] rounded-xl overflow-hidden bg-slate-100 border border-slate-200/80 shadow-sm hover:shadow-md transition focus:outline-none"
                >
                    <img
                        src="${driveImg(id, 800)}"
                        data-drive-id="${id}"
                        onerror="handleImgError(this, 'Ảnh Thực Tế', 600, 450)"
                        alt=""
                        loading="lazy"
                        class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                    >
                </button>
            `).join('');
        }

        // ==================== RENDER TIN TỨC TRANG CHỦ ====================
        function renderNews() {
            const container = document.getElementById('newsGrid');
            container.innerHTML = newsData.map(article => `
                <article class="group bg-white rounded-xl overflow-hidden border border-slate-200/80 shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] overflow-hidden bg-slate-100 cursor-pointer" onclick="openArticleModal(${article.id})">
                        <img
                            src="${driveImg(article.imgId, 700)}"
                            data-drive-id="${article.imgId}"
                            onerror="handleImgError(this, 'Tin Tức Cây Xanh', 600, 375)"
                            alt="${article.title}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                        >
                    </div>
                    <div class="p-4 flex-1 flex flex-col justify-between">
                        <div>
                            <div class="text-[11px] text-slate-400 font-medium mb-1.5">${article.date}</div>
                            <h3 onclick="openArticleModal(${article.id})" class="text-[13.5px] sm:text-sm font-bold text-slate-800 group-hover:text-brand-700 leading-snug cursor-pointer mb-2">
                                ${article.title}
                            </h3>
                            <p class="text-xs text-slate-500 leading-relaxed">${article.excerpt}</p>
                        </div>
                        <button type="button" onclick="openArticleModal(${article.id})" class="mt-3 text-left text-xs font-semibold text-brand-700 hover:underline">
                            Đọc tiếp →
                        </button>
                    </div>
                </article>
            `).join('');
        }

        // ==================== BANNER SLIDER TỰ TRƯỢT 3 GIÂY ====================
        let currentSlide = 0;
        const totalSlides = 3;
        let sliderTimer = null;

        function updateSlider() {
            const track = document.getElementById('sliderTrack');
            track.style.transform = `translateX(-${currentSlide * 100}%)`;
            document.querySelectorAll('.slider-dot').forEach((dot, i) => {
                dot.className = i === currentSlide
                    ? 'slider-dot w-6 h-2.5 rounded-full bg-white transition-all'
                    : 'slider-dot w-2.5 h-2.5 rounded-full bg-white/50 hover:bg-white/80 transition-all';
            });
        }

        function goToSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            updateSlider();
            resetSliderTimer();
        }

        function resetSliderTimer() {
            if (sliderTimer) clearInterval(sliderTimer);
            // Tự động trượt mỗi 3 giây (3000ms)
            sliderTimer = setInterval(() => {
                currentSlide = (currentSlide + 1) % totalSlides;
                updateSlider();
            }, 3000);
        }

        // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
        let touchStartX = 0;
        const heroSlider = document.getElementById('heroSlider');
        heroSlider.addEventListener('touchstart', (e) => {
            touchStartX = e.changedTouches[0].screenX;
        }, { passive: true });
        heroSlider.addEventListener('touchend', (e) => {
            const diff = touchStartX - e.changedTouches[0].screenX;
            if (Math.abs(diff) > 40) {
                goToSlide(diff > 0 ? currentSlide + 1 : currentSlide - 1);
            }
        }, { passive: true });

        document.getElementById('prevSlideBtn').addEventListener('click', () => goToSlide(currentSlide - 1));
        document.getElementById('nextSlideBtn').addEventListener('click', () => goToSlide(currentSlide + 1));

        // ==================== TÌM KIẾM ====================
        function executeSearch(query) {
            currentSearchQuery = query;
            currentProductCat = 'all';
            filterProducts('all');
            const sec = document.getElementById('san-pham');
            if (sec) sec.scrollIntoView({ behavior: 'smooth' });
        }

        function clearSearch() {
            currentSearchQuery = '';
            document.getElementById('desktopSearchInput').value = '';
            document.getElementById('mobileSearchInput').value = '';
            renderProducts();
        }

        document.getElementById('desktopSearchForm').addEventListener('submit', (e) => {
            e.preventDefault();
            executeSearch(document.getElementById('desktopSearchInput').value);
        });

        document.getElementById('mobileSearchForm').addEventListener('submit', (e) => {
            e.preventDefault();
            executeSearch(document.getElementById('mobileSearchInput').value);
            document.getElementById('mobileSearchBar').classList.add('hidden');
        });

        document.getElementById('mobileSearchToggle').addEventListener('click', () => {
            const bar = document.getElementById('mobileSearchBar');
            bar.classList.toggle('hidden');
            if (!bar.classList.contains('hidden')) {
                document.getElementById('mobileSearchInput').focus();
            }
        });

        // ==================== GIỎ HÀNG ====================
        function addToCart(productId) {
            const product = productsData.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(i => i.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${product.name}" vào giỏ hàng`);
        }

        function changeCartQty(productId, delta) {
            const item = cart.find(i => i.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(i => i.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const totalItems = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

            document.getElementById('cartCountBadge').textContent = totalItems;
            document.getElementById('cartTotalPrice').textContent = formatVND(totalPrice);

            const listEl = document.getElementById('cartItemsList');
            if (cart.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-12 text-slate-400 text-sm">
                        <p>Chưa có sản phẩm nào trong giỏ hàng.</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-slate-100 bg-slate-50/70">
                    <img src="${driveImg(item.imgId, 200)}" onerror="handleImgError(this, 'SP', 80, 80)" alt="${item.name}" class="w-16 h-16 rounded-md object-cover shrink-0 bg-white">
                    <div class="flex-1 min-w-0">
                        <h4 class="text-xs font-semibold text-slate-800 leading-snug break-words">${item.name}</h4>
                        <div class="text-xs font-bold text-brand-700 mt-1">${formatVND(item.price)}/${item.unit}</div>
                        <div class="flex items-center gap-2 mt-2">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 bg-white text-slate-700 font-bold text-xs flex items-center justify-center">-</button>
                            <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 bg-white text-slate-700 font-bold text-xs flex items-center justify-center">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCartDrawer() {
            document.getElementById('cartOverlay').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }

        function closeCartDrawer() {
            document.getElementById('cartOverlay').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        document.getElementById('openCartBtn').addEventListener('click', openCartDrawer);
        document.getElementById('closeCartBtn').addEventListener('click', closeCartDrawer);
        document.getElementById('cartOverlay').addEventListener('click', closeCartDrawer);

        document.getElementById('checkoutCartBtn').addEventListener('click', () => {
            if (cart.length === 0) {
                showToast('Giỏ hàng của bạn đang trống!');
                return;
            }
            const summary = cart.map(i => `${i.name} (x${i.qty} ${i.unit})`).join(', ');
            document.getElementById('qNote').value = `Đặt hàng từ giỏ hàng: ${summary}`;
            closeCartDrawer();
            document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã chuyển danh sách giỏ hàng sang Form báo giá!');
        });

        // ==================== MENU DI ĐỘNG ====================
        function openMobileDrawer() {
            document.getElementById('mobileDrawerOverlay').classList.remove('hidden');
            document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
        }
        function closeMobileDrawer() {
            document.getElementById('mobileDrawerOverlay').classList.add('hidden');
            document.getElementById('mobileDrawer').classList.add('-translate-x-full');
        }
        function toggleSubMenu(subId, btn) {
            const el = document.getElementById(subId);
            el.classList.toggle('hidden');
            const icon = btn.querySelector('svg');
            if (icon) icon.classList.toggle('rotate-180');
        }

        document.getElementById('mobileMenuBtn').addEventListener('click', openMobileDrawer);
        document.getElementById('closeDrawerBtn').addEventListener('click', closeMobileDrawer);
        document.getElementById('mobileDrawerOverlay').addEventListener('click', closeMobileDrawer);

        // ==================== LIGHTBOX & MODAL BÀI VIẾT ====================
        function openLightbox(driveId) {
            const modal = document.getElementById('lightboxModal');
            const img = document.getElementById('lightboxImg');
            img.setAttribute('data-drive-id', driveId);
            img.setAttribute('data-err-step', '0');
            img.src = driveImg(driveId, 1400);
            img.onerror = function() { handleImgError(this, 'Ảnh Thực Tế', 1000, 750); };
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeLightbox(e, force = false) {
            if (force || e.target.id === 'lightboxModal') {
                const modal = document.getElementById('lightboxModal');
                modal.classList.add('hidden');
                modal.classList.remove('flex');
            }
        }

        function openArticleModal(id) {
            const article = newsData.find(a => a.id === id);
            if (!article) return;
            const body = document.getElementById('articleModalBody');
            body.innerHTML = `
                <div class="text-xs text-slate-400">${article.date} • Cây Xanh Hải Lê</div>
                <h3 class="text-lg sm:text-xl font-bold text-slate-800 leading-snug">${article.title}</h3>
                <img src="${driveImg(article.imgId, 900)}" onerror="handleImgError(this, 'Tin Tức', 800, 450)" alt="${article.title}" class="w-full rounded-lg object-cover max-h-72">
                <p class="text-sm text-slate-600 leading-relaxed">${article.content}</p>
                <div class="pt-3 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2 text-xs">
                    <span class="text-slate-500">Cần tư vấn chi tiết? Gọi ngay <strong>0905.870.980</strong></span>
                    <a href="#bao-gia" onclick="closeArticleModal(event, true)" class="px-4 py-2 rounded-lg bg-brand-700 text-white font-semibold">Yêu cầu báo giá</a>
                </div>
            `;
            const modal = document.getElementById('articleModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeArticleModal(e, force = false) {
            if (force || e.target.id === 'articleModal') {
                const modal = document.getElementById('articleModal');
                modal.classList.add('hidden');
                modal.classList.remove('flex');
            }
        }

        // ==================== FORM YÊU CẦU BÁO GIÁ ====================
        document.getElementById('quoteForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const name = document.getElementById('qName').value.trim();
            const phone = document.getElementById('qPhone').value.trim();
            const service = document.getElementById('qService').value;
            const box = document.getElementById('quoteSuccessBox');

            box.textContent = `Cảm ơn ${name}! Cây Xanh Hải Lê đã tiếp nhận yêu cầu "${service}" qua SĐT ${phone} và sẽ liên hệ lại sớm nhất.`;
            box.classList.remove('hidden');
            this.reset();
            showToast('Gửi yêu cầu báo giá thành công!');
        });

        // ==================== TOAST THÔNG BÁO ====================
        let toastTimeout = null;
        function showToast(msg) {
            const box = document.getElementById('toastBox');
            box.textContent = msg;
            box.classList.remove('hidden');
            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                box.classList.add('hidden');
            }, 3000);
        }

        // ==================== KHỞI TẠO KHI TẢI TRANG ====================
        window.addEventListener('DOMContentLoaded', () => {
            renderServices();
            renderProducts();
            renderRealGallery();
            renderNews();
            updateCartUI();
            updateSlider();
            resetSliderTimer();
        });
    </script>
</body>
</html>
