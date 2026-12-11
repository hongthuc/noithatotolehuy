<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Nội Thất Ô Tô Lê Huy - Chuyên Độ Xe, Màn Hình Android, Camera 360 Đà Nẵng</title>
  <meta name="description" content="Nội thất ô tô Lê Huy - 172 Lê Đại Hành, Cẩm Lệ, Đà Nẵng. Chuyên Màn hình Android, Android Box, Loa Sub, Camera hành trình, Camera 360, Bọc ghế da Nappa, Độ đèn Bi Laser, Dán phim 3M chính hãng. Hotline: 0901.126.189." />

  <!-- Meta Thumbnail Chia Sẻ Link (Lấy Logo Trang Web Làm Ảnh Đại Diện) -->
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1F1MTqfWFqPg6SonzMOXIAzEwDA098JXR=w400" />
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Nội Thất Ô Tô Lê Huy" />
  <meta property="og:url" content="https://noithatotolehuy.com/" />
  <meta property="og:title" content="Nội Thất Ô Tô Lê Huy - Phụ Kiện & Đồ Chơi Ô Tô Chính Hãng Đà Nẵng" />
  <meta property="og:description" content="Địa chỉ: 172 Lê Đại Hành, Cẩm Lệ, Đà Nẵng. Hotline: 0901.126.189. Chuyên Màn hình Android, Camera 360, Độ loa, Bọc ghế da, Độ đèn Bi Laser, Phim cách nhiệt 3M." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1F1MTqfWFqPg6SonzMOXIAzEwDA098JXR=w1000" />
  <meta property="og:image:width" content="1000" />
  <meta property="og:image:height" content="1000" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Nội Thất Ô Tô Lê Huy - noithatotolehuy.com" />
  <meta name="twitter:description" content="Chuyên nâng cấp nội thất, màn hình Android, âm thanh, camera an toàn và độ đèn ô tô tại Đà Nẵng." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1F1MTqfWFqPg6SonzMOXIAzEwDA098JXR=w1000" />

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              red: '#C81E1E',
              redDark: '#9B1515',
              dark: '#14171C',
              charcoal: '#1E232B',
              gold: '#D4A017',
              lightBg: '#F6F7F9',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Thiết lập chuẩn chống tràn viền & không lệch sang phải trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      background-color: #ffffff;
      color: #222222;
      scroll-behavior: smooth;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
    .container-98 {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }
    @media (min-width: 1024px) {
      .container-98 {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Tiêu đề Section chuẩn Theme Flatsome */
    .flatsome-section-title {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #ececec;
      margin-bottom: 18px;
      gap: 12px;
    }
    .flatsome-section-title h2 {
      position: relative;
      display: inline-block;
      margin: 0;
      padding-bottom: 10px;
      font-size: 16px;
      font-weight: 700;
      text-transform: uppercase;
      color: #14171C;
      letter-spacing: 0.02em;
    }
    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 18px;
      }
    }
    .flatsome-section-title h2::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -2px;
      width: 100%;
      height: 2px;
      background-color: #C81E1E;
    }

    /* Banner chuẩn tỉ lệ: Điện thoại 300x250 (tỉ lệ 6:5), Máy tính 1920x1000 */
    .hero-banner-frame {
      position: relative;
      width: 100%;
      max-width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
      background-color: #14171C;
    }
    @media (min-width: 768px) {
      .hero-banner-frame {
        aspect-ratio: 1920 / 1000;
      }
    }

    /* Slide transition mượt mà */
    .banner-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
    }
    .banner-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    /* Menu Dropdown máy tính chuẩn Flatsome */
    .nav-item-dropdown {
      position: relative;
    }
    .nav-item-dropdown .dropdown-menu {
      display: none;
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 260px;
      background: #ffffff;
      border: 1px solid #e5e7eb;
      border-top: 2px solid #C81E1E;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
      z-index: 60;
      border-radius: 0 0 8px 8px;
      padding: 6px 0;
    }
    .nav-item-dropdown:hover .dropdown-menu {
      display: block;
    }

    /* Nhãn % giảm giá góc trái bên trên chuẩn Flatsome */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      width: 40px;
      height: 40px;
      border-radius: 9999px;
      background-color: #C81E1E;
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(200, 30, 30, 0.35);
      pointer-events: none;
    }
    @media (min-width: 768px) {
      .flatsome-sale-badge {
        width: 44px;
        height: 44px;
        font-size: 12px;
      }
    }

    /* Card sản phẩm chuẩn Flatsome */
    .product-card {
      background: #ffffff;
      border: 1px solid #ececec;
      border-radius: 8px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    }
    .product-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
      border-color: #d1d5db;
    }
    .product-img-wrap {
      position: relative;
      width: 100%;
      aspect-ratio: 1 / 1;
      background: #f9fafb;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .product-img-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.35s ease;
    }
    .product-card:hover .product-img-wrap img {
      transform: scale(1.04);
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền, không cắt thiếu chữ */
    .product-title {
      font-size: 12.5px;
      line-height: 1.4;
      font-weight: 500;
      color: #1f2937;
      word-break: break-word;
      overflow-wrap: break-word;
      margin: 0 0 6px 0;
    }
    @media (min-width: 768px) {
      .product-title {
        font-size: 13px;
      }
    }

    /* Hiệu ứng nổi bật nút Hotline / Zalo / Facebook */
    @keyframes pulseRing {
      0% { box-shadow: 0 0 0 0 rgba(200, 30, 30, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(200, 30, 30, 0); }
      100% { box-shadow: 0 0 0 0 rgba(200, 30, 30, 0); }
    }
    .hotline-pulse {
      animation: pulseRing 2s infinite;
    }

    /* Thanh cuộn danh mục mượt trên điện thoại */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-white text-gray-800 antialiased">

  <!-- ==================== HEADER (2 HÀNG: TRÊN LOGO - TÌM KIẾM - GIỎ HÀNG | DƯỚI DANH MỤC) ==================== -->
  <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm border-b border-gray-200 w-full">

    <!-- Hàng 1: Logo gọn nhỏ, Ô tìm kiếm, Nút giỏ hàng (Không có nút Gọi ngay để chống tràn viền) -->
    <div class="w-full bg-white">
      <div class="container-98 py-2.5 md:py-3 flex items-center justify-between gap-2 sm:gap-4">

        <!-- Nút mở menu trên điện thoại + Logo gọn nhỏ -->
        <div class="flex items-center gap-2 shrink-0">
          <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
            class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-brand-dark hover:bg-gray-100 transition">
            <i class="fa-solid fa-bars text-base"></i>
          </button>

          <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
            <img
              src="https://lh3.googleusercontent.com/d/1F1MTqfWFqPg6SonzMOXIAzEwDA098JXR=w400"
              data-drive-id="1F1MTqfWFqPg6SonzMOXIAzEwDA098JXR"
              alt="Logo Nội Thất Ô Tô Lê Huy"
              onerror="handleDriveImgError(this, 'Logo Le Huy')"
              class="h-9 sm:h-10 md:h-11 w-auto max-w-[125px] sm:max-w-[155px] object-contain rounded"
            />
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-xs md:text-sm font-extrabold tracking-tight text-brand-dark uppercase">Nội Thất Ô Tô Lê Huy</span>
              <span class="text-[10px] md:text-[11px] font-medium text-brand-red">noithatotolehuy.com</span>
            </div>
          </a>
        </div>

        <!-- Ô tìm kiếm ở giữa -->
        <div class="flex-1 max-w-xl mx-1 sm:mx-3 relative">
          <form id="searchForm" class="relative flex items-center w-full">
            <input
              id="searchInput"
              type="text"
              autocomplete="off"
              placeholder="Tìm màn hình, camera, loa, ghế da..."
              class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-gray-100 border border-gray-300 rounded-full focus:outline-none focus:bg-white focus:border-brand-red transition"
            />
            <button type="submit" aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-red hover:bg-brand-redDark text-white flex items-center justify-center transition">
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </form>
          <!-- Kết quả gợi ý tìm kiếm nhanh -->
          <div id="searchDropdown" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-gray-200 rounded-lg shadow-xl z-50 max-h-80 overflow-y-auto"></div>
        </div>

        <!-- Nút giỏ hàng bên phải -->
        <div class="flex items-center shrink-0">
          <button id="openCartBtn" type="button"
            class="relative inline-flex items-center gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-full border border-brand-red text-brand-red hover:bg-brand-red hover:text-white transition text-xs sm:text-sm font-semibold">
            <i class="fa-solid fa-cart-shopping text-sm"></i>
            <span class="hidden sm:inline">Giỏ hàng</span>
            <span id="cartCountBadge"
              class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold bg-brand-red text-white rounded-full">0</span>
          </button>
        </div>

      </div>
    </div>

    <!-- Hàng 2: Thanh Danh Mục Máy Tính (Chữ nhỏ gọn, viết liền không xuống dòng trong tên danh mục) -->
    <nav class="hidden lg:block w-full bg-brand-dark text-white border-t border-brand-charcoal">
      <div class="container-98">
        <ul class="flex flex-wrap items-center justify-center gap-x-1 xl:gap-x-2 py-0.5 text-[11px] xl:text-[12px] font-semibold uppercase tracking-tight">

          <li class="shrink-0">
            <a href="#trang-chu" class="block px-2 xl:px-2.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">Trang chủ</a>
          </li>

          <li class="shrink-0">
            <a href="#gioi-thieu" class="block px-2 xl:px-2.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">Giới thiệu</a>
          </li>

          <!-- Dropdown Tổng Hợp Sản Phẩm -->
          <li class="nav-item-dropdown shrink-0">
            <a href="#san-pham" class="flex items-center gap-1 px-2 xl:px-2.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">
              <span>Sản phẩm</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="dropdown-menu text-gray-800 normal-case font-normal text-xs">
              <a href="#cat-man-hinh-am-thanh" class="block px-4 py-2 hover:bg-red-50 hover:text-brand-red font-semibold">Màn hình &amp; Âm thanh</a>
              <a href="#cat-camera-an-toan" class="block px-4 py-2 hover:bg-red-50 hover:text-brand-red font-semibold">Camera &amp; Thiết bị an toàn</a>
              <a href="#cat-noi-that-tien-nghi" class="block px-4 py-2 hover:bg-red-50 hover:text-brand-red font-semibold">Nội thất &amp; Tiện nghi trong xe</a>
              <a href="#cat-do-den-ngoai-that" class="block px-4 py-2 hover:bg-red-50 hover:text-brand-red font-semibold">Độ đèn &amp; Ngoại thất</a>
            </div>
          </li>

          <!-- Danh mục 1: Màn hình & Âm thanh -->
          <li class="nav-item-dropdown shrink-0">
            <a href="#cat-man-hinh-am-thanh" class="flex items-center gap-1 px-2 xl:px-2.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">
              <span>Màn hình &amp; Âm thanh</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="dropdown-menu text-gray-800 normal-case font-normal text-xs">
              <button type="button" onclick="navigateToSub('cat-man-hinh-am-thanh', 'Màn hình Android ô tô')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes)</button>
              <button type="button" onclick="navigateToSub('cat-man-hinh-am-thanh', 'Android Box ô tô')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Android Box ô tô</button>
              <button type="button" onclick="navigateToSub('cat-man-hinh-am-thanh', 'Độ loa & Âm thanh')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Độ loa &amp; Âm thanh (Loa Sub, loa cánh, cách âm)</button>
            </div>
          </li>

          <!-- Danh mục 2: Camera & Thiết bị an toàn -->
          <li class="nav-item-dropdown shrink-0">
            <a href="#cat-camera-an-toan" class="flex items-center gap-1 px-2 xl:px-2.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">
              <span>Camera &amp; An toàn</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="dropdown-menu text-gray-800 normal-case font-normal text-xs">
              <button type="button" onclick="navigateToSub('cat-camera-an-toan', 'Camera hành trình')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Camera hành trình (Vietmap, 70mai)</button>
              <button type="button" onclick="navigateToSub('cat-camera-an-toan', 'Camera 360 độ ô tô')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Camera 360 độ ô tô</button>
              <button type="button" onclick="navigateToSub('cat-camera-an-toan', 'Cảm biến áp suất lốp')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Cảm biến áp suất lốp (TPMS)</button>
              <button type="button" onclick="navigateToSub('cat-camera-an-toan', 'Cảm biến va chạm')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Cảm biến va chạm / Cảnh báo điểm mù</button>
            </div>
          </li>

          <!-- Danh mục 3: Nội thất & Tiện nghi -->
          <li class="nav-item-dropdown shrink-0">
            <a href="#cat-noi-that-tien-nghi" class="flex items-center gap-1 px-2 xl:px-2.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">
              <span>Nội thất &amp; Tiện nghi</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="dropdown-menu text-gray-800 normal-case font-normal text-xs">
              <button type="button" onclick="navigateToSub('cat-noi-that-tien-nghi', 'Bọc ghế da ô tô')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Bọc ghế da ô tô (Da Nappa, da công nghiệp)</button>
              <button type="button" onclick="navigateToSub('cat-noi-that-tien-nghi', 'Thảm lót sàn')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Thảm lót sàn (Kata, Kardo, 360, TPE)</button>
              <button type="button" onclick="navigateToSub('cat-noi-that-tien-nghi', 'Độ trần sao')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Độ trần sao / Bọc trần da lộn</button>
              <button type="button" onclick="navigateToSub('cat-noi-that-tien-nghi', 'Cửa hít tự động')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Cửa hít tự động / Cốp điện tự động</button>
              <button type="button" onclick="navigateToSub('cat-noi-that-tien-nghi', 'Đề nổ từ xa Smartkey')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Đề nổ từ xa Smartkey</button>
            </div>
          </li>

          <!-- Danh mục 4: Độ đèn & Ngoại thất -->
          <li class="nav-item-dropdown shrink-0">
            <a href="#cat-do-den-ngoai-that" class="flex items-center gap-1 px-2 xl:px-2.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">
              <span>Độ đèn &amp; Ngoại thất</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="dropdown-menu text-gray-800 normal-case font-normal text-xs">
              <button type="button" onclick="navigateToSub('cat-do-den-ngoai-that', 'Độ đèn tăng sáng')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</button>
              <button type="button" onclick="navigateToSub('cat-do-den-ngoai-that', 'Đèn LED nội thất')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Đèn LED nội thất (Ambient Light)</button>
              <button type="button" onclick="navigateToSub('cat-do-den-ngoai-that', 'Dán phim cách nhiệt')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Dán phim cách nhiệt (3M, Llumar, Xpel)</button>
              <button type="button" onclick="navigateToSub('cat-do-den-ngoai-that', 'Phụ kiện trang trí')" class="w-full text-left block px-4 py-2 hover:bg-red-50 hover:text-brand-red">Phụ kiện trang trí (Vè che mưa, bệ bước)</button>
            </div>
          </li>

          <li class="shrink-0">
            <a href="#dich-vu" class="block px-2 xl:px-2.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">Dịch vụ lắp đặt</a>
          </li>

          <li class="shrink-0">
            <a href="#tin-tuc" class="block px-2 xl:px-2.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">Tin tức</a>
          </li>

          <li class="shrink-0">
            <a href="#lien-he" class="block px-2 xl:px-2.5 py-2.5 whitespace-nowrap hover:text-brand-gold transition">Liên hệ</a>
          </li>

        </ul>
      </div>
    </nav>

    <!-- Thanh truy cập nhanh danh mục gọn đẹp trên Điện Thoại -->
    <div class="lg:hidden w-full bg-brand-dark text-white border-t border-gray-800">
      <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-2.5 py-2 text-[11px] font-semibold uppercase">
        <a href="#trang-chu" class="shrink-0 px-2.5 py-1 rounded bg-brand-red text-white whitespace-nowrap">Trang chủ</a>
        <a href="#cat-man-hinh-am-thanh" class="shrink-0 px-2.5 py-1 rounded bg-white/10 hover:bg-brand-red whitespace-nowrap">Màn hình &amp; Loa</a>
        <a href="#cat-camera-an-toan" class="shrink-0 px-2.5 py-1 rounded bg-white/10 hover:bg-brand-red whitespace-nowrap">Camera &amp; An toàn</a>
        <a href="#cat-noi-that-tien-nghi" class="shrink-0 px-2.5 py-1 rounded bg-white/10 hover:bg-brand-red whitespace-nowrap">Nội thất &amp; Ghế da</a>
        <a href="#cat-do-den-ngoai-that" class="shrink-0 px-2.5 py-1 rounded bg-white/10 hover:bg-brand-red whitespace-nowrap">Độ đèn &amp; Phim 3M</a>
        <a href="#dich-vu" class="shrink-0 px-2.5 py-1 rounded bg-white/10 hover:bg-brand-red whitespace-nowrap">Dịch vụ</a>
        <a href="#tin-tuc" class="shrink-0 px-2.5 py-1 rounded bg-white/10 hover:bg-brand-red whitespace-nowrap">Tin tức</a>
        <a href="#lien-he" class="shrink-0 px-2.5 py-1 rounded bg-white/10 hover:bg-brand-red whitespace-nowrap">Liên hệ</a>
      </div>
    </div>

  </header>

  <!-- ==================== MOBILE MENU DRAWER ==================== -->
  <div id="mobileDrawerOverlay" class="fixed inset-0 bg-black/55 z-50 hidden">
    <div id="mobileDrawerPanel" class="w-[82%] max-w-[320px] h-full bg-white text-gray-800 flex flex-col shadow-2xl overflow-y-auto">
      <div class="flex items-center justify-between px-4 py-3 bg-brand-dark text-white">
        <div class="flex items-center gap-2">
          <img
            src="https://lh3.googleusercontent.com/d/1F1MTqfWFqPg6SonzMOXIAzEwDA098JXR=w300"
            data-drive-id="1F1MTqfWFqPg6SonzMOXIAzEwDA098JXR"
            alt="Logo Nội thất ô tô Lê Huy"
            onerror="handleDriveImgError(this, 'Logo')"
            class="h-8 w-auto object-contain rounded bg-white p-0.5"
          />
          <span class="text-xs font-bold uppercase tracking-wide">Danh mục sản phẩm</span>
        </div>
        <button id="closeMobileMenuBtn" type="button" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <div class="p-3 divide-y divide-gray-100 text-sm">
        <a href="#trang-chu" onclick="closeMobileMenu()" class="block py-2.5 font-semibold text-brand-dark">Trang chủ</a>
        <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block py-2.5 font-semibold text-brand-dark">Giới thiệu</a>

        <div class="py-2">
          <a href="#cat-man-hinh-am-thanh" onclick="closeMobileMenu()" class="block font-bold text-brand-red mb-1">Màn hình &amp; Âm thanh</a>
          <div class="pl-3 space-y-1 text-xs text-gray-600">
            <button type="button" onclick="navigateToSub('cat-man-hinh-am-thanh', 'Màn hình Android ô tô'); closeMobileMenu();" class="block py-1 text-left">• Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes)</button>
            <button type="button" onclick="navigateToSub('cat-man-hinh-am-thanh', 'Android Box ô tô'); closeMobileMenu();" class="block py-1 text-left">• Android Box ô tô</button>
            <button type="button" onclick="navigateToSub('cat-man-hinh-am-thanh', 'Độ loa & Âm thanh'); closeMobileMenu();" class="block py-1 text-left">• Độ loa &amp; Âm thanh (Loa Sub, loa cánh, cách âm)</button>
          </div>
        </div>

        <div class="py-2">
          <a href="#cat-camera-an-toan" onclick="closeMobileMenu()" class="block font-bold text-brand-red mb-1">Camera &amp; Thiết bị an toàn</a>
          <div class="pl-3 space-y-1 text-xs text-gray-600">
            <button type="button" onclick="navigateToSub('cat-camera-an-toan', 'Camera hành trình'); closeMobileMenu();" class="block py-1 text-left">• Camera hành trình (Vietmap, 70mai)</button>
            <button type="button" onclick="navigateToSub('cat-camera-an-toan', 'Camera 360 độ ô tô'); closeMobileMenu();" class="block py-1 text-left">• Camera 360 độ ô tô</button>
            <button type="button" onclick="navigateToSub('cat-camera-an-toan', 'Cảm biến áp suất lốp'); closeMobileMenu();" class="block py-1 text-left">• Cảm biến áp suất lốp (TPMS)</button>
            <button type="button" onclick="navigateToSub('cat-camera-an-toan', 'Cảm biến va chạm'); closeMobileMenu();" class="block py-1 text-left">• Cảm biến va chạm / Cảnh báo điểm mù</button>
          </div>
        </div>

        <div class="py-2">
          <a href="#cat-noi-that-tien-nghi" onclick="closeMobileMenu()" class="block font-bold text-brand-red mb-1">Nội thất &amp; Tiện nghi trong xe</a>
          <div class="pl-3 space-y-1 text-xs text-gray-600">
            <button type="button" onclick="navigateToSub('cat-noi-that-tien-nghi', 'Bọc ghế da ô tô'); closeMobileMenu();" class="block py-1 text-left">• Bọc ghế da ô tô (Da Nappa, da công nghiệp)</button>
            <button type="button" onclick="navigateToSub('cat-noi-that-tien-nghi', 'Thảm lót sàn'); closeMobileMenu();" class="block py-1 text-left">• Thảm lót sàn (Kata, Kardo, 360, TPE)</button>
            <button type="button" onclick="navigateToSub('cat-noi-that-tien-nghi', 'Độ trần sao'); closeMobileMenu();" class="block py-1 text-left">• Độ trần sao / Bọc trần da lộn</button>
            <button type="button" onclick="navigateToSub('cat-noi-that-tien-nghi', 'Cửa hít tự động'); closeMobileMenu();" class="block py-1 text-left">• Cửa hít tự động / Cốp điện tự động</button>
            <button type="button" onclick="navigateToSub('cat-noi-that-tien-nghi', 'Đề nổ từ xa Smartkey'); closeMobileMenu();" class="block py-1 text-left">• Đề nổ từ xa Smartkey</button>
          </div>
        </div>

        <div class="py-2">
          <a href="#cat-do-den-ngoai-that" onclick="closeMobileMenu()" class="block font-bold text-brand-red mb-1">Độ đèn &amp; Ngoại thất</a>
          <div class="pl-3 space-y-1 text-xs text-gray-600">
            <button type="button" onclick="navigateToSub('cat-do-den-ngoai-that', 'Độ đèn tăng sáng'); closeMobileMenu();" class="block py-1 text-left">• Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</button>
            <button type="button" onclick="navigateToSub('cat-do-den-ngoai-that', 'Đèn LED nội thất'); closeMobileMenu();" class="block py-1 text-left">• Đèn LED nội thất (Ambient Light)</button>
            <button type="button" onclick="navigateToSub('cat-do-den-ngoai-that', 'Dán phim cách nhiệt'); closeMobileMenu();" class="block py-1 text-left">• Dán phim cách nhiệt (3M, Llumar, Xpel)</button>
            <button type="button" onclick="navigateToSub('cat-do-den-ngoai-that', 'Phụ kiện trang trí'); closeMobileMenu();" class="block py-1 text-left">• Phụ kiện trang trí (Vè che mưa, ốp chống trầy)</button>
          </div>
        </div>

        <a href="#dich-vu" onclick="closeMobileMenu()" class="block py-2.5 font-semibold text-brand-dark">Dịch vụ lắp đặt &amp; Độ xe</a>
        <a href="#hinh-anh-thuc-te" onclick="closeMobileMenu()" class="block py-2.5 font-semibold text-brand-dark">Hình ảnh thực tế</a>
        <a href="#tin-tuc" onclick="closeMobileMenu()" class="block py-2.5 font-semibold text-brand-dark">Tin tức</a>
        <a href="#lien-he" onclick="closeMobileMenu()" class="block py-2.5 font-semibold text-brand-dark">Liên hệ &amp; Báo giá</a>
      </div>
    </div>
  </div>

  <!-- ==================== MAIN CONTENT ==================== -->
  <main id="trang-chu" class="w-full">

    <!-- ==================== BANNER TỰ TRƯỢT 2 SLIDE (DESKTOP 1920x1000 | MOBILE 300x250 | AUTOPLAY 3 GIÂY) ==================== -->
    <section aria-label="Banner khuyến mãi Nội thất ô tô Lê Huy" class="w-full bg-brand-dark">
      <div class="container-98 !px-0 lg:!px-0 py-0">
        <div id="heroSlider" class="hero-banner-frame md:rounded-b-xl shadow-md">

          <!-- SLIDE 1 -->
          <div class="banner-slide active">
            <!-- Nền ảnh thực tế được phủ gradient tối giúp chữ nổi bật hoàn toàn bên trong -->
            <img
              src="https://lh3.googleusercontent.com/d/1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F=w1600"
              data-drive-id="1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F"
              alt="Nội Thất Ô Tô Lê Huy Đà Nẵng"
              onerror="handleDriveImgError(this, 'Noi That O To Le Huy')"
              class="absolute inset-0 w-full h-full object-cover object-center opacity-35"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#0e1116]/95 via-[#141820]/85 to-[#7a1010]/65"></div>

            <!-- Nội dung căn cách xa viền (Safe-Zone Padding) đảm bảo không mất chữ trên Mobile 300x250 & Desktop 1920x1000 -->
            <div class="relative z-10 w-full h-full flex items-center justify-between px-7 py-6 sm:px-12 md:px-20 lg:px-28 xl:px-36 gap-6">
              <div class="w-full md:w-[58%] text-white flex flex-col justify-center">
                <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-semibold uppercase tracking-widest text-brand-gold mb-1.5 md:mb-3">
                  Nội Thất Ô Tô Lê Huy • 172 Lê Đại Hành, Đà Nẵng
                </p>
                <h1 class="text-[17px] sm:text-2xl md:text-4xl lg:text-5xl xl:text-[54px] font-extrabold leading-[1.2] tracking-tight mb-2 md:mb-4">
                  NÂNG CẤP NỘI THẤT &amp; CÔNG NGHỆ Ô TÔ CHÍNH HÃNG
                </h1>
                <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-200 leading-snug md:leading-relaxed mb-3.5 md:mb-6 max-w-2xl">
                  Chuyên lắp đặt Màn hình Android Zestech, Teyes, Camera 360, Độ loa Audison và Bọc ghế da Nappa chuẩn kỹ thuật, bảo hành điện tử dài hạn.
                </p>
                <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#san-pham"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wide transition shadow-lg">
                    <span>Xem sản phẩm</span>
                    <i class="fa-solid fa-arrow-right text-[10px]"></i>
                  </a>
                  <a href="#form-bao-gia"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold transition">
                    <span>Nhận báo giá</span>
                  </a>
                </div>
              </div>

              <!-- Khung hình ảnh minh họa nổi bật trên máy tính (nằm gọn hoàn toàn bên trong banner) -->
              <div class="hidden md:flex md:w-[38%] h-[74%] items-center justify-center">
                <div class="w-full h-full rounded-xl overflow-hidden border-2 border-white/20 shadow-2xl bg-black/30">
                  <img
                    src="https://lh3.googleusercontent.com/d/1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv=w1000"
                    data-drive-id="1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv"
                    alt="Màn hình Android ô tô cao cấp"
                    onerror="handleDriveImgError(this, 'Man hinh Android')"
                    class="w-full h-full object-cover"
                  />
                </div>
              </div>
            </div>
          </div>

          <!-- SLIDE 2 -->
          <div class="banner-slide">
            <img
              src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz=w1600"
              data-drive-id="14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz"
              alt="Dịch vụ độ xe chuyên nghiệp Nội thất ô tô Lê Huy"
              onerror="handleDriveImgError(this, 'Dich vu do xe Le Huy')"
              class="absolute inset-0 w-full h-full object-cover object-center opacity-35"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#11141a]/95 via-[#181d26]/85 to-[#9b1515]/60"></div>

            <!-- Nội dung căn cách xa viền (Safe-Zone Padding) -->
            <div class="relative z-10 w-full h-full flex items-center justify-between px-7 py-6 sm:px-12 md:px-20 lg:px-28 xl:px-36 gap-6">
              <div class="w-full md:w-[58%] text-white flex flex-col justify-center">
                <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-semibold uppercase tracking-widest text-brand-gold mb-1.5 md:mb-3">
                  Xưởng Thi Công Chuyên Nghiệp Tại Cẩm Lệ, Đà Nẵng
                </p>
                <h2 class="text-[17px] sm:text-2xl md:text-4xl lg:text-5xl xl:text-[54px] font-extrabold leading-[1.2] tracking-tight mb-2 md:mb-4">
                  ĐỘ ĐÈN BI LASER, PHIM 3M &amp; BỌC GHẾ DA CAO CẤP
                </h2>
                <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-200 leading-snug md:leading-relaxed mb-3.5 md:mb-6 max-w-2xl">
                  Tăng sáng an toàn với Xlight F+ Ultra, chống nóng tuyệt đối cùng Phim 3M Crystalline, lắp đặt cắm giắc zin 100%, ưu đãi giảm đến 17%.
                </p>
                <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#cat-do-den-ngoai-that"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wide transition shadow-lg">
                    <span>Khám phá ưu đãi</span>
                    <i class="fa-solid fa-arrow-right text-[10px]"></i>
                  </a>
                  <a href="#dich-vu"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold transition">
                    <span>Dịch vụ lắp đặt</span>
                  </a>
                </div>
              </div>

              <!-- Khung hình ảnh minh họa nổi bật trên máy tính -->
              <div class="hidden md:flex md:w-[38%] h-[74%] items-center justify-center">
                <div class="w-full h-full rounded-xl overflow-hidden border-2 border-white/20 shadow-2xl bg-black/30">
                  <img
                    src="https://lh3.googleusercontent.com/d/1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm=w1000"
                    data-drive-id="1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm"
                    alt="Độ đèn Bi Laser Xlight F+ Ultra"
                    onerror="handleDriveImgError(this, 'Do den Bi Laser')"
                    class="w-full h-full object-cover"
                  />
                </div>
              </div>
            </div>
          </div>

          <!-- Nút chuyển slide trái / phải (Gọn sát mép, không che chữ) -->
          <button id="prevSlideBtn" type="button" aria-label="Slide trước"
            class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition">
            <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
          </button>
          <button id="nextSlideBtn" type="button" aria-label="Slide tiếp theo"
            class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition">
            <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
          </button>

          <!-- Chấm tròn chỉ báo slide -->
          <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" onclick="goToSlide(0)" aria-label="Slide 1"
              class="slider-dot w-6 h-1.5 rounded-full bg-brand-red transition-all"></button>
            <button type="button" onclick="goToSlide(1)" aria-label="Slide 2"
              class="slider-dot w-2.5 h-1.5 rounded-full bg-white/50 transition-all"></button>
          </div>

        </div>
      </div>
    </section>

    <!-- ==================== GIỚI THIỆU NGẮN (UX BUILDER 2 CỘT ĐƠN GIẢN) ==================== -->
    <section id="gioi-thieu" class="py-7 md:py-10 bg-brand-lightBg border-b border-gray-200">
      <div class="container-98">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-8 items-center">
          <div class="lg:col-span-7">
            <div class="flatsome-section-title">
              <h2>Về Nội Thất Ô Tô Lê Huy</h2>
            </div>
            <p class="text-sm md:text-[15px] text-gray-700 leading-relaxed mb-3">
              <strong>Nội Thất Ô Tô Lê Huy</strong> (<span class="text-brand-red font-medium">noithatotolehuy.com</span>) tọa lạc tại <strong>172 Lê Đại Hành, Cẩm Lệ, Đà Nẵng</strong> là trung tâm nâng cấp nội thất, đồ chơi và công nghệ ô tô chính hãng hàng đầu khu vực miền Trung.
            </p>
            <p class="text-sm md:text-[15px] text-gray-700 leading-relaxed mb-4">
              Chúng tôi cam kết phân phối sản phẩm chính hãng từ các thương hiệu lớn như <strong>Zestech, OledPro, Gotech, Teyes, Vietmap, 70mai, TexPad, Audison, Rainbow, Xlight, 3M</strong> cùng đội ngũ kỹ thuật viên tay nghề cao, thi công cắm giắc zin an toàn tuyệt đối cho hệ thống điện xe.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 text-center">
              <div class="bg-white rounded-lg p-3 border border-gray-200">
                <i class="fa-solid fa-shield-halved text-brand-red text-lg mb-1"></i>
                <p class="text-xs font-bold text-brand-dark">Chính hãng 100%</p>
              </div>
              <div class="bg-white rounded-lg p-3 border border-gray-200">
                <i class="fa-solid fa-wrench text-brand-red text-lg mb-1"></i>
                <p class="text-xs font-bold text-brand-dark">Lắp đặt chuẩn zin</p>
              </div>
              <div class="bg-white rounded-lg p-3 border border-gray-200">
                <i class="fa-solid fa-award text-brand-red text-lg mb-1"></i>
                <p class="text-xs font-bold text-brand-dark">Bảo hành điện tử</p>
              </div>
              <div class="bg-white rounded-lg p-3 border border-gray-200">
                <i class="fa-solid fa-headset text-brand-red text-lg mb-1"></i>
                <p class="text-xs font-bold text-brand-dark">Hỗ trợ 24/7</p>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5">
            <div class="rounded-xl overflow-hidden border border-gray-200 shadow-sm bg-white aspect-[16/10]">
              <img
                src="https://lh3.googleusercontent.com/d/1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG=w1000"
                data-drive-id="1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG"
                alt="Không gian xưởng Nội thất ô tô Lê Huy"
                onerror="handleDriveImgError(this, 'Xuong Noi That O To Le Huy')"
                class="w-full h-full object-cover"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== KHU VỰC KẾT QUẢ TÌM KIẾM (ẨN KHI KHÔNG TÌM) ==================== -->
    <section id="searchResultSection" class="hidden py-8 bg-red-50/40 border-b border-red-100">
      <div class="container-98">
        <div class="flatsome-section-title">
          <h2 id="searchResultTitle">Kết quả tìm kiếm</h2>
          <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-brand-red hover:underline pb-2">
            Đóng kết quả <i class="fa-solid fa-xmark ml-1"></i>
          </button>
        </div>
        <div id="searchResultGrid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- ==================== KHU VỰC SẢN PHẨM THEO DANH MỤC (CHUẨN FLATSOME) ==================== -->
    <div id="san-pham" class="w-full">

      <!-- DANH MỤC 1: MÀN HÌNH & ÂM THANH -->
      <section id="cat-man-hinh-am-thanh" class="py-7 md:py-9 border-b border-gray-100">
        <div class="container-98">
          <div class="flatsome-section-title flex-wrap">
            <h2>Màn hình &amp; Âm thanh</h2>
            <div class="flex flex-wrap gap-1.5 pb-2" data-filter-group="cat-man-hinh-am-thanh">
              <button type="button" onclick="filterCategory('cat-man-hinh-am-thanh', 'all', this)" class="cat-tab active px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-brand-red text-white">Tất cả</button>
              <button type="button" onclick="filterCategory('cat-man-hinh-am-thanh', 'Màn hình Android ô tô', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200">Màn hình Android</button>
              <button type="button" onclick="filterCategory('cat-man-hinh-am-thanh', 'Android Box ô tô', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200">Android Box</button>
              <button type="button" onclick="filterCategory('cat-man-hinh-am-thanh', 'Độ loa & Âm thanh', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200">Độ loa &amp; Âm thanh</button>
            </div>
          </div>
          <div id="grid-cat-man-hinh-am-thanh" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- DANH MỤC 2: CAMERA & THIẾT BỊ AN TOÀN -->
      <section id="cat-camera-an-toan" class="py-7 md:py-9 bg-brand-lightBg border-b border-gray-200">
        <div class="container-98">
          <div class="flatsome-section-title flex-wrap">
            <h2>Camera &amp; Thiết bị an toàn</h2>
            <div class="flex flex-wrap gap-1.5 pb-2" data-filter-group="cat-camera-an-toan">
              <button type="button" onclick="filterCategory('cat-camera-an-toan', 'all', this)" class="cat-tab active px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-brand-red text-white">Tất cả</button>
              <button type="button" onclick="filterCategory('cat-camera-an-toan', 'Camera hành trình', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:bg-gray-100">Camera hành trình</button>
              <button type="button" onclick="filterCategory('cat-camera-an-toan', 'Camera 360 độ ô tô', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:bg-gray-100">Camera 360 độ</button>
              <button type="button" onclick="filterCategory('cat-camera-an-toan', 'Cảm biến áp suất lốp', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:bg-gray-100">Áp suất lốp</button>
              <button type="button" onclick="filterCategory('cat-camera-an-toan', 'Cảm biến va chạm', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:bg-gray-100">Cảm biến va chạm</button>
            </div>
          </div>
          <div id="grid-cat-camera-an-toan" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- DANH MỤC 3: NỘI THẤT & TIỆN NGHI TRONG XE -->
      <section id="cat-noi-that-tien-nghi" class="py-7 md:py-9 border-b border-gray-100">
        <div class="container-98">
          <div class="flatsome-section-title flex-wrap">
            <h2>Nội thất &amp; Tiện nghi trong xe</h2>
            <div class="flex flex-wrap gap-1.5 pb-2" data-filter-group="cat-noi-that-tien-nghi">
              <button type="button" onclick="filterCategory('cat-noi-that-tien-nghi', 'all', this)" class="cat-tab active px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-brand-red text-white">Tất cả</button>
              <button type="button" onclick="filterCategory('cat-noi-that-tien-nghi', 'Bọc ghế da ô tô', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200">Bọc ghế da</button>
              <button type="button" onclick="filterCategory('cat-noi-that-tien-nghi', 'Thảm lót sàn', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200">Thảm lót sàn</button>
              <button type="button" onclick="filterCategory('cat-noi-that-tien-nghi', 'Độ trần sao', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200">Độ trần sao</button>
              <button type="button" onclick="filterCategory('cat-noi-that-tien-nghi', 'Cửa hít tự động', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200">Cửa hít / Cốp điện</button>
              <button type="button" onclick="filterCategory('cat-noi-that-tien-nghi', 'Đề nổ từ xa Smartkey', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200">Smartkey</button>
            </div>
          </div>
          <div id="grid-cat-noi-that-tien-nghi" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- DANH MỤC 4: ĐỘ ĐÈN & NGOẠI THẤT -->
      <section id="cat-do-den-ngoai-that" class="py-7 md:py-9 bg-brand-lightBg border-b border-gray-200">
        <div class="container-98">
          <div class="flatsome-section-title flex-wrap">
            <h2>Độ đèn &amp; Ngoại thất</h2>
            <div class="flex flex-wrap gap-1.5 pb-2" data-filter-group="cat-do-den-ngoai-that">
              <button type="button" onclick="filterCategory('cat-do-den-ngoai-that', 'all', this)" class="cat-tab active px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-brand-red text-white">Tất cả</button>
              <button type="button" onclick="filterCategory('cat-do-den-ngoai-that', 'Độ đèn tăng sáng', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:bg-gray-100">Độ đèn tăng sáng</button>
              <button type="button" onclick="filterCategory('cat-do-den-ngoai-that', 'Đèn LED nội thất', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:bg-gray-100">LED Ambient Light</button>
              <button type="button" onclick="filterCategory('cat-do-den-ngoai-that', 'Dán phim cách nhiệt', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:bg-gray-100">Phim cách nhiệt</button>
              <button type="button" onclick="filterCategory('cat-do-den-ngoai-that', 'Phụ kiện trang trí', this)" class="cat-tab px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:bg-gray-100">Phụ kiện trang trí</button>
            </div>
          </div>
          <div id="grid-cat-do-den-ngoai-that" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

    </div>

    <!-- ==================== DỊCH VỤ LẮP ĐẶT & ĐỘ XE ==================== -->
    <section id="dich-vu" class="py-8 md:py-10 bg-white border-b border-gray-200">
      <div class="container-98">
        <div class="flatsome-section-title">
          <h2>Dịch vụ lắp đặt &amp; Độ xe</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-6">
            <div class="rounded-xl overflow-hidden border border-gray-200 shadow-sm aspect-[16/10] bg-gray-100">
              <img
                src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz=w1200"
                data-drive-id="14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz"
                alt="Dịch vụ lắp đặt và độ xe chuyên nghiệp tại Nội thất ô tô Lê Huy"
                onerror="handleDriveImgError(this, 'Dich vu lap dat do xe')"
                class="w-full h-full object-cover"
              />
            </div>
          </div>

          <div class="lg:col-span-6 space-y-3.5">
            <h3 class="text-lg md:text-xl font-bold text-brand-dark">Quy trình thi công tiêu chuẩn tại Xưởng Lê Huy</h3>
            <p class="text-sm text-gray-600 leading-relaxed">
              Mọi hạng mục nâng cấp tại <strong>Nội Thất Ô Tô Lê Huy</strong> đều được kiểm tra xe trước và sau lắp đặt, thi công bằng bộ giắc cắm zin theo từng dòng xe, giữ nguyên bảo hành hãng.
            </p>
            <ul class="space-y-2.5 text-sm text-gray-700">
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-circle-check text-brand-red mt-1 shrink-0"></i>
                <span><strong>Nâng cấp màn hình &amp; âm thanh:</strong> Lắp đặt màn hình Android, Android Box, căn chỉnh DSP, độ loa Sub &amp; cách âm chống ồn toàn xe.</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-circle-check text-brand-red mt-1 shrink-0"></i>
                <span><strong>Hệ thống an toàn chủ động:</strong> Căn chỉnh bạt Camera 360 chuẩn xác từng centimet, lắp Camera hành trình, TPMS và cảm biến điểm mù.</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-circle-check text-brand-red mt-1 shrink-0"></i>
                <span><strong>Bọc da &amp; Cá nhân hóa nội thất:</strong> May đo bọc ghế da Nappa, da công nghiệp, thảm sàn Kata/Kardo, độ trần sao rơi, cửa hít và cốp điện.</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-circle-check text-brand-red mt-1 shrink-0"></i>
                <span><strong>Độ đèn tăng sáng &amp; Phim cách nhiệt:</strong> Canh chỉnh đèn Bi Laser bằng bảng canh chuyên dụng không gây chói, phòng dán phim 3M tiêu chuẩn khép kín.</span>
              </li>
            </ul>
            <div class="pt-2">
              <a href="#form-bao-gia"
                class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-sm font-semibold transition shadow">
                <i class="fa-regular fa-calendar-check"></i>
                <span>Đặt lịch lắp đặt ngay</span>
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== HÌNH ẢNH THỰC TẾ THI CÔNG TẠI XƯỞNG (10 ẢNH THỰC TẾ) ==================== -->
    <section id="hinh-anh-thuc-te" class="py-8 md:py-10 bg-brand-lightBg border-b border-gray-200">
      <div class="container-98">
        <div class="flatsome-section-title">
          <h2>Hình ảnh lắp đặt thực tế tại Lê Huy</h2>
          <span class="text-xs text-gray-500 pb-2 hidden sm:inline">Nhấn vào ảnh để phóng to</span>
        </div>
        <div id="realPhotosGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-2.5 sm:gap-3.5"></div>
      </div>
    </section>

    <!-- ==================== DANH MỤC BÀI VIẾT TIN TỨC TRANG CHỦ ==================== -->
    <section id="tin-tuc" class="py-8 md:py-10 bg-white border-b border-gray-200">
      <div class="container-98">
        <div class="flatsome-section-title">
          <h2>Tin tức &amp; Kinh nghiệm độ xe</h2>
        </div>
        <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      </div>
    </section>

    <!-- ==================== LIÊN HỆ TRANG CHỦ: FORM BÁO GIÁ + GOOGLE MAPS + FANPAGE ==================== -->
    <section id="lien-he" class="py-8 md:py-12 bg-brand-lightBg">
      <div class="container-98">
        <div class="flatsome-section-title">
          <h2>Liên hệ, Báo giá &amp; Bản đồ chỉ đường</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-6 items-stretch">

          <!-- Cột 1: Form Yêu Cầu & Báo Giá Trang Chủ -->
          <div id="form-bao-gia" class="lg:col-span-4 bg-white rounded-xl border border-gray-200 p-5 shadow-sm flex flex-col justify-between">
            <div>
              <h3 class="text-base md:text-lg font-bold text-brand-dark mb-1">Yêu cầu tư vấn &amp; Báo giá</h3>
              <p class="text-xs text-gray-500 mb-4">Để lại thông tin dòng xe, kỹ thuật viên Lê Huy sẽ liên hệ báo giá tốt nhất trong 5 phút.</p>

              <form id="quoteForm" class="space-y-3">
                <div>
                  <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                  <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-red" />
                </div>
                <div>
                  <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="qPhone" type="tel" required placeholder="Ví dụ: 0901 126 189"
                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-red" />
                </div>
                <div>
                  <label for="qCar" class="block text-xs font-semibold text-gray-700 mb-1">Dòng xe &amp; Đời xe</label>
                  <input id="qCar" type="text" placeholder="Ví dụ: Mazda CX-5 2024, Xpander 2023..."
                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-red" />
                </div>
                <div>
                  <label for="qCategory" class="block text-xs font-semibold text-gray-700 mb-1">Danh mục quan tâm</label>
                  <select id="qCategory"
                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-brand-red">
                    <option value="Màn hình & Âm thanh">Màn hình Android / Android Box / Độ loa</option>
                    <option value="Camera & Thiết bị an toàn">Camera hành trình / Camera 360 / Cảm biến</option>
                    <option value="Nội thất & Tiện nghi">Bọc ghế da / Thảm lót sàn / Trần sao / Cửa hít</option>
                    <option value="Độ đèn & Ngoại thất">Độ đèn Bi Laser / LED Ambient / Phim cách nhiệt 3M</option>
                    <option value="Dịch vụ lắp đặt & Độ xe">Tư vấn gói độ xe trọn gói</option>
                  </select>
                </div>
                <div>
                  <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu</label>
                  <textarea id="qNote" rows="2" placeholder="Nhập sản phẩm hoặc nhu cầu cần báo giá..."
                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-red"></textarea>
                </div>

                <button type="submit"
                  class="w-full py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold uppercase tracking-wide transition shadow">
                  Gửi yêu cầu báo giá
                </button>
              </form>

              <!-- Thông báo gửi form thành công (Thay cho alert) -->
              <div id="quoteSuccessBox" class="hidden mt-3 p-3 rounded-lg bg-green-50 border border-green-200 text-green-800 text-xs leading-relaxed">
                <i class="fa-solid fa-circle-check text-green-600 mr-1"></i>
                <strong>Đã nhận yêu cầu!</strong> Nội Thất Ô Tô Lê Huy sẽ gọi lại tư vấn và báo giá chi tiết cho bạn trong ít phút.
              </div>
            </div>
          </div>

          <!-- Cột 2: Google Map Trực Tiếp Ra Ngoài Trang Chủ -->
          <div class="lg:col-span-4 bg-white rounded-xl border border-gray-200 p-4 shadow-sm flex flex-col">
            <div class="mb-3">
              <h3 class="text-base md:text-lg font-bold text-brand-dark">Bản đồ chỉ đường Google Maps</h3>
              <p class="text-xs text-gray-600 mt-0.5">
                <i class="fa-solid fa-location-dot text-brand-red mr-1"></i>172 Lê Đại Hành, Cẩm Lệ, Đà Nẵng
              </p>
            </div>
            <div class="flex-1 min-h-[280px] rounded-lg overflow-hidden border border-gray-200">
              <iframe
                title="Bản đồ Nội Thất Ô Tô Lê Huy - 172 Lê Đại Hành, Cẩm Lệ, Đà Nẵng"
                src="https://maps.google.com/maps?q=172%20L%C3%AA%20%C4%90%E1%BA%A1i%20H%C3%A0nh,%20C%E1%BA%A9m%20L%E1%BB%87,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0; min-height: 280px;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade">
              </iframe>
            </div>
            <a href="https://maps.google.com/?q=172+Lê+Đại+Hành,+Cẩm+Lệ,+Đà+Nẵng" target="_blank" rel="noopener noreferrer"
              class="mt-3 inline-flex items-center justify-center gap-2 py-2 px-3 rounded-lg bg-gray-100 hover:bg-gray-200 text-xs font-semibold text-brand-dark transition">
              <i class="fa-solid fa-diamond-turn-right text-brand-red"></i>
              <span>Mở chỉ đường trên Google Maps</span>
            </a>
          </div>

          <!-- Cột 3: Fanpage Facebook Ra Ngoài Trang Chủ -->
          <div class="lg:col-span-4 bg-white rounded-xl border border-gray-200 p-4 shadow-sm flex flex-col">
            <div class="mb-3">
              <h3 class="text-base md:text-lg font-bold text-brand-dark">Fanpage Facebook Chính Thức</h3>
              <p class="text-xs text-gray-500 mt-0.5">Cập nhật hình ảnh độ xe thực tế mỗi ngày tại Đà Nẵng</p>
            </div>

            <!-- Khung Fanpage Facebook trực quan, tương thích 100% mọi trình duyệt -->
            <div class="flex-1 rounded-lg overflow-hidden border border-gray-200 flex flex-col bg-gray-50">
              <div class="relative h-36 bg-brand-dark overflow-hidden">
                <img
                  src="https://lh3.googleusercontent.com/d/1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8=w800"
                  data-drive-id="1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8"
                  alt="Ảnh bìa Fanpage Nội thất ô tô Lê Huy"
                  onerror="handleDriveImgError(this, 'Fanpage Le Huy')"
                  class="w-full h-full object-cover opacity-75"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
                <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                  <img
                    src="https://lh3.googleusercontent.com/d/1F1MTqfWFqPg6SonzMOXIAzEwDA098JXR=w300"
                    data-drive-id="1F1MTqfWFqPg6SonzMOXIAzEwDA098JXR"
                    alt="Avatar Fanpage Nội thất ô tô Lê Huy"
                    onerror="handleDriveImgError(this, 'Le Huy')"
                    class="w-12 h-12 rounded-lg object-contain bg-white p-1 border border-white shadow"
                  />
                  <div class="text-white min-w-0">
                    <h4 class="text-sm font-bold truncate">Nội Thất Ô Tô Lê Huy</h4>
                    <p class="text-[11px] text-gray-200 truncate">172 Lê Đại Hành, Cẩm Lệ, Đà Nẵng</p>
                  </div>
                </div>
              </div>

              <div class="p-3.5 flex-1 flex flex-col justify-between bg-white">
                <div class="space-y-2.5 text-xs text-gray-600">
                  <div class="flex items-center justify-between border-b border-gray-100 pb-2">
                    <span class="font-medium text-gray-800"><i class="fa-brands fa-facebook text-[#1877F2] mr-1.5"></i>Trang chính thức</span>
                    <span class="text-[11px] text-gray-500">Đang hoạt động</span>
                  </div>
                  <p class="leading-relaxed">
                    Theo dõi Fanpage <strong>Nội Thất Ô Tô Lê Huy</strong> để xem video test thực tế Màn hình Android, Camera 360, Độ đèn Bi Laser và nhận ưu đãi lắp đặt hàng tuần.
                  </p>
                  <div class="grid grid-cols-3 gap-1.5 pt-1">
                    <img src="https://lh3.googleusercontent.com/d/1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3=w400" data-drive-id="1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3" onerror="handleDriveImgError(this, 'Anh 1')" alt="Ảnh fanpage 1" class="w-full h-16 object-cover rounded" />
                    <img src="https://lh3.googleusercontent.com/d/1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ=w400" data-drive-id="1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ" onerror="handleDriveImgError(this, 'Anh 2')" alt="Ảnh fanpage 2" class="w-full h-16 object-cover rounded" />
                    <img src="https://lh3.googleusercontent.com/d/1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv=w400" data-drive-id="1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv" onerror="handleDriveImgError(this, 'Anh 3')" alt="Ảnh fanpage 3" class="w-full h-16 object-cover rounded" />
                  </div>
                </div>

                <div class="grid grid-cols-2 gap-2 mt-4">
                  <a href="https://www.facebook.com/search/top?q=N%E1%BB%99i%20th%E1%BA%A5t%20%C3%B4%20t%C3%B4%20L%C3%AA%20Huy" target="_blank" rel="noopener noreferrer"
                    class="inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold transition">
                    <i class="fa-brands fa-facebook-f"></i>
                    <span>Theo dõi Trang</span>
                  </a>
                  <a href="https://zalo.me/0901126189" target="_blank" rel="noopener noreferrer"
                    class="inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-gray-100 hover:bg-gray-200 text-gray-800 text-xs font-semibold transition">
                    <i class="fa-solid fa-comment-dots text-[#0068FF]"></i>
                    <span>Nhắn tin tư vấn</span>
                  </a>
                </div>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="w-full bg-brand-dark text-gray-300 pt-10 pb-6 border-t-4 border-brand-red">
    <div class="container-98">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-gray-800">

        <!-- Cột 1: Thông tin cửa hàng -->
        <div>
          <div class="flex items-center gap-2.5 mb-3">
            <img
              src="https://lh3.googleusercontent.com/d/1F1MTqfWFqPg6SonzMOXIAzEwDA098JXR=w400"
              data-drive-id="1F1MTqfWFqPg6SonzMOXIAzEwDA098JXR"
              alt="Logo Nội thất ô tô Lê Huy"
              onerror="handleDriveImgError(this, 'Logo Le Huy')"
              class="h-10 w-auto object-contain bg-white rounded p-1"
            />
            <div>
              <h4 class="text-sm font-extrabold text-white uppercase">Nội Thất Ô Tô Lê Huy</h4>
              <p class="text-[11px] text-brand-gold">noithatotolehuy.com</p>
            </div>
          </div>
          <ul class="space-y-2 text-xs leading-relaxed">
            <li class="flex items-start gap-2">
              <i class="fa-solid fa-location-dot text-brand-red mt-0.5"></i>
              <span><strong>Địa chỉ:</strong> 172 Lê Đại Hành, Cẩm Lệ, Đà Nẵng</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-phone text-brand-red"></i>
              <span><strong>Hotline:</strong> <a href="tel:0901126189" class="text-white font-semibold hover:text-brand-gold">0901.126.189</a></span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-globe text-brand-red"></i>
              <span><strong>Website:</strong> noithatotolehuy.com</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-regular fa-clock text-brand-red"></i>
              <span><strong>Giờ mở cửa:</strong> 07:30 - 18:30 (Thứ 2 - Chủ Nhật)</span>
            </li>
          </ul>
        </div>

        <!-- Cột 2: Danh mục sản phẩm -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-2 border-b border-gray-800">Danh mục sản phẩm</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#cat-man-hinh-am-thanh" class="hover:text-white transition">• Màn hình &amp; Âm thanh</a></li>
            <li><a href="#cat-camera-an-toan" class="hover:text-white transition">• Camera &amp; Thiết bị an toàn</a></li>
            <li><a href="#cat-noi-that-tien-nghi" class="hover:text-white transition">• Nội thất &amp; Tiện nghi trong xe</a></li>
            <li><a href="#cat-do-den-ngoai-that" class="hover:text-white transition">• Độ đèn &amp; Ngoại thất</a></li>
            <li><a href="#dich-vu" class="hover:text-white transition">• Dịch vụ lắp đặt &amp; Độ xe</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-2 border-b border-gray-800">Chính sách &amp; Hỗ trợ</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#gioi-thieu" class="hover:text-white transition">• Giới thiệu Nội thất ô tô Lê Huy</a></li>
            <li><a href="#form-bao-gia" class="hover:text-white transition">• Yêu cầu tư vấn &amp; Báo giá nhanh</a></li>
            <li><a href="#dich-vu" class="hover:text-white transition">• Chính sách bảo hành điện tử</a></li>
            <li><a href="#hinh-anh-thuc-te" class="hover:text-white transition">• Hình ảnh thi công thực tế</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition">• Tin tức &amp; Kinh nghiệm chăm sóc xe</a></li>
          </ul>
        </div>

        <!-- Cột 4: Kết nối nhanh -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-2 border-b border-gray-800">Kết nối với Lê Huy</h4>
          <p class="text-xs text-gray-400 mb-3 leading-relaxed">Liên hệ trực tiếp qua Hotline, Zalo hoặc Facebook để được kỹ thuật viên tư vấn sản phẩm phù hợp nhất cho xe của bạn.</p>
          <div class="flex items-center gap-2.5">
            <a href="tel:0901126189" class="px-3 py-2 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs font-bold inline-flex items-center gap-1.5 transition">
              <i class="fa-solid fa-phone"></i> 0901.126.189
            </a>
            <a href="https://zalo.me/0901126189" target="_blank" rel="noopener noreferrer" class="w-9 h-9 rounded-lg bg-[#0068FF] hover:opacity-90 text-white flex items-center justify-center text-xs font-extrabold transition">
              Zalo
            </a>
            <a href="https://www.facebook.com/search/top?q=N%E1%BB%99i%20th%E1%BA%A5t%20%C3%B4%20t%C3%B4%20L%C3%AA%20Huy" target="_blank" rel="noopener noreferrer" class="w-9 h-9 rounded-lg bg-[#1877F2] hover:opacity-90 text-white flex items-center justify-center text-sm transition">
              <i class="fa-brands fa-facebook-f"></i>
            </a>
          </div>
        </div>

      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-gray-400">
        <p>© 2026 <strong>Nội Thất Ô Tô Lê Huy</strong> (noithatotolehuy.com). Tất cả các quyền được bảo lưu.</p>
        <p>172 Lê Đại Hành, Cẩm Lệ, Đà Nẵng • Hotline: 0901.126.189</p>
      </div>
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
  <div class="fixed right-2.5 sm:right-4 bottom-4 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Lên Đầu Trang -->
    <button id="backToTopBtn" type="button" aria-label="Lên đầu trang"
      class="hidden w-10 h-10 rounded-full bg-brand-dark/90 hover:bg-brand-dark text-white shadow-lg flex items-center justify-center transition">
      <i class="fa-solid fa-chevron-up text-xs"></i>
    </button>

    <!-- Nút Facebook -->
    <a href="https://www.facebook.com/search/top?q=N%E1%BB%99i%20th%E1%BA%A5t%20%C3%B4%20t%C3%B4%20L%C3%AA%20Huy" target="_blank" rel="noopener noreferrer" aria-label="Facebook Nội thất ô tô Lê Huy"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
      <i class="fa-brands fa-facebook-f w-5 h-5 flex items-center justify-center text-base"></i>
      <span class="hidden md:inline text-xs font-bold pr-1">Facebook</span>
    </a>

    <!-- Nút Zalo -->
    <a href="https://zalo.me/0901126189" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0901126189"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-600 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
      <span class="w-5 h-5 flex items-center justify-center text-[11px] font-extrabold tracking-tighter">Zalo</span>
      <span class="hidden md:inline text-xs font-bold pr-1">Chat Zalo</span>
    </a>

    <!-- Nút Hotline Nổi Bật -->
    <a href="tel:0901126189" aria-label="Gọi Hotline 0901.126.189"
      class="hotline-pulse flex items-center gap-2 bg-brand-red hover:bg-brand-redDark text-white rounded-full shadow-xl p-3 sm:px-4 sm:py-2.5 transition">
      <i class="fa-solid fa-phone-volume w-5 h-5 flex items-center justify-center text-base"></i>
      <span class="hidden sm:inline text-xs font-extrabold tracking-wide pr-0.5">0901.126.189</span>
    </a>
  </div>

  <!-- ==================== NGĂN KÉO GIỎ HÀNG (CART DRAWER) ==================== -->
  <div id="cartDrawerOverlay" class="fixed inset-0 bg-black/55 z-50 hidden justify-end">
    <div class="w-full max-w-md bg-white h-full flex flex-col shadow-2xl">
      <div class="px-4 py-3.5 bg-brand-dark text-white flex items-center justify-between">
        <div class="flex items-center gap-2">
          <i class="fa-solid fa-cart-shopping text-brand-gold"></i>
          <h3 class="text-sm font-bold uppercase">Giỏ hàng của bạn</h3>
        </div>
        <button id="closeCartBtn" type="button" class="w-8 h-8 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

      <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
        <div class="flex items-center justify-between text-sm">
          <span class="font-medium text-gray-600">Tạm tính:</span>
          <span id="cartTotalPrice" class="text-base font-extrabold text-brand-red">0₫</span>
        </div>

        <form id="quickOrderForm" class="space-y-2 hidden">
          <input id="orderCustomerName" type="text" required placeholder="Họ tên người đặt *" class="w-full px-3 py-2 text-xs border border-gray-300 rounded-lg focus:outline-none focus:border-brand-red" />
          <input id="orderCustomerPhone" type="tel" required placeholder="Số điện thoại liên hệ *" class="w-full px-3 py-2 text-xs border border-gray-300 rounded-lg focus:outline-none focus:border-brand-red" />
          <button type="submit" class="w-full py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs font-bold uppercase transition">
            Xác nhận đặt hàng / Đặt lịch lắp
          </button>
        </form>

        <div id="orderConfirmMsg" class="hidden p-3 rounded-lg bg-green-50 border border-green-200 text-green-800 text-xs">
          <i class="fa-solid fa-circle-check text-green-600 mr-1"></i>
          Đặt hàng thành công! Nhân viên Lê Huy sẽ liên hệ xác nhận trong ít phút.
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL XEM NHANH SẢN PHẨM (QUICK VIEW) ==================== -->
  <div id="productModal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3">
    <div class="bg-white rounded-xl max-w-2xl w-full overflow-hidden shadow-2xl relative max-h-[90vh] overflow-y-auto">
      <button type="button" onclick="closeProductModal()" aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="productModalBody" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- ==================== MODAL XEM ẢNH THỰC TẾ PHÓNG TO (LIGHTBOX) ==================== -->
  <div id="lightboxModal" class="fixed inset-0 bg-black/85 z-50 hidden items-center justify-center p-3" onclick="closeLightbox()">
    <button type="button" aria-label="Đóng ảnh"
      class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-white/30 text-white flex items-center justify-center">
      <i class="fa-solid fa-xmark text-lg"></i>
    </button>
    <img id="lightboxImage" src="" alt="Hình ảnh thực tế phóng to" class="max-w-full max-h-[88vh] rounded-lg shadow-2xl object-contain" onclick="event.stopPropagation()" />
  </div>

  <!-- ==================== MODAL ĐỌC BÀI VIẾT TIN TỨC ==================== -->
  <div id="articleModal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3">
    <div class="bg-white rounded-xl max-w-2xl w-full overflow-hidden shadow-2xl relative max-h-[90vh] overflow-y-auto">
      <button type="button" onclick="closeArticleModal()" aria-label="Đóng bài viết"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-white/90 hover:bg-gray-200 text-gray-800 flex items-center justify-center shadow">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="articleModalBody"></div>
    </div>
  </div>

  <!-- ==================== THÔNG BÁO TOAST NHANH ==================== -->
  <div id="toastNotice" class="fixed bottom-20 left-1/2 -translate-x-1/2 z-50 hidden bg-brand-dark text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-full shadow-xl border border-white/10">
    Đã thêm sản phẩm vào giỏ hàng
  </div>

  <!-- ==================== JAVASCRIPT LOGIC ==================== -->
  <script>
    /**
     * Hàm chuyển đổi Google Drive File ID sang URL ảnh trực tiếp ổn định nhất
     */
    function driveImgUrl(id, size = 800) {
      return `https://lh3.googleusercontent.com/d/${id}=w${size}`;
    }

    /**
     * Cơ chế dự phòng 2 lớp nếu ảnh Google Drive gặp sự cố tải tạm thời
     */
    function handleDriveImgError(imgEl, label) {
      const step = parseInt(imgEl.dataset.fallbackStep || '0', 10);
      const id = imgEl.dataset.driveId;
      if (step === 0 && id) {
        imgEl.dataset.fallbackStep = '1';
        imgEl.src = `https://drive.google.com/thumbnail?id=${id}&sz=w800`;
      } else {
        imgEl.onerror = null;
        imgEl.src = `https://placehold.co/600x600/f3f4f6/374151?text=${encodeURIComponent(label || 'Noithatotolehuy')}`;
      }
    }

    /**
     * Định dạng tiền tệ VNĐ chuẩn Flatsome
     */
    function formatVND(amount) {
      return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
    }

    /**
     * Tính phần trăm giảm giá làm tròn
     */
    function calcDiscount(orig, sale) {
      if (!orig || orig <= sale) return 0;
      return Math.round(((orig - sale) / orig) * 100);
    }

    /**
     * DANH SÁCH TOÀN BỘ SẢN PHẨM CHÍNH XÁC THEO DANH MỤC & ẢNH THỰC TẾ
     */
    const PRODUCTS = [
      // === 1. MÀN HÌNH & ÂM THANH ===
      {
        id: 'p1',
        categoryId: 'cat-man-hinh-am-thanh',
        categoryName: 'Màn hình & Âm thanh',
        subCategory: 'Màn hình Android ô tô',
        name: 'Màn Hình Z100 Zestech',
        driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
        originalPrice: 8400000,
        salePrice: 7400000,
        desc: 'Màn hình Android Zestech Z100 chính hãng, điều khiển giọng nói Kiki, tích hợp bản đồ Vietmap, tặng kèm phụ kiện và bảo hành điện tử 2 năm.'
      },
      {
        id: 'p2',
        categoryId: 'cat-man-hinh-am-thanh',
        categoryName: 'Màn hình & Âm thanh',
        subCategory: 'Màn hình Android ô tô',
        name: 'Màn Hình DVD Android OledPro A3 PlaTinum',
        driveId: '1tZC9e54fy_V52g31HKq3MqvNLmComkRC',
        originalPrice: 5500000,
        salePrice: 4800000,
        desc: 'Màn hình DVD Android OledPro A3 Platinum tấm nền QLED sắc nét, cấu hình mượt mà, hỗ trợ chia đôi màn hình và kết nối 4G/Bluetooth ổn định.'
      },
      {
        id: 'p3',
        categoryId: 'cat-man-hinh-am-thanh',
        categoryName: 'Màn hình & Âm thanh',
        subCategory: 'Màn hình Android ô tô',
        name: 'Màn hình ô tô thông minh Gotech G3',
        driveId: '14rvKFzdePxGGwnTkt-nEpg1_Q_9NoPvF',
        originalPrice: 8800000,
        salePrice: 7900000,
        desc: 'Màn hình ô tô thông minh Gotech G3 giao diện độc quyền, trợ lý Gotech GPT thông minh, tích hợp Apple CarPlay không dây và bảo hành 1 đổi 1.'
      },
      {
        id: 'p4',
        categoryId: 'cat-man-hinh-am-thanh',
        categoryName: 'Màn hình & Âm thanh',
        subCategory: 'Màn hình Android ô tô',
        name: 'Màn Hình Teyes CC4 Pro',
        driveId: '1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv',
        originalPrice: 25990000,
        salePrice: 23990000,
        desc: 'Siêu phẩm màn hình Teyes CC4 Pro cấu hình mạnh mẽ, màn hình độ phân giải siêu nét, chip xử lý âm thanh DSP cao cấp cùng hiệu ứng 3D sống động.'
      },
      {
        id: 'p5',
        categoryId: 'cat-man-hinh-am-thanh',
        categoryName: 'Màn hình & Âm thanh',
        subCategory: 'Android Box ô tô',
        name: 'Android Box Texpad TP650 Plus',
        driveId: '1lzzCpPziESmFucaObp6M-ZVho3eYKE8q',
        originalPrice: 6500000,
        salePrice: 5800000,
        desc: 'Android Box Texpad TP650 Plus biến màn hình zin có CarPlay thành màn hình Android thông minh chỉ qua 1 cổng USB, giữ nguyên zin 100%.'
      },
      {
        id: 'p6',
        categoryId: 'cat-man-hinh-am-thanh',
        categoryName: 'Màn hình & Âm thanh',
        subCategory: 'Độ loa & Âm thanh',
        name: 'Loa Sub ô tô Audison APBX 10DS',
        driveId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
        originalPrice: 11500000,
        salePrice: 10200000,
        desc: 'Loa Sub hơi Audison APBX 10DS thương hiệu Ý danh tiếng, âm trầm sâu chắc, thiết kế thùng siêu gọn tối ưu không gian cốp xe.'
      },
      {
        id: 'p7',
        categoryId: 'cat-man-hinh-am-thanh',
        categoryName: 'Màn hình & Âm thanh',
        subCategory: 'Độ loa & Âm thanh',
        name: 'Loa cánh Rainbow SL C6.2',
        driveId: '1lFGu32Ejw8_AWZ4Ip2LHSZwxm7kz-GNt',
        originalPrice: 7000000,
        salePrice: 6600000,
        desc: 'Bộ loa cánh phân tần 2 đường tiếng Rainbow SL C6.2 công nghệ Đức, tái tạo giọng hát trung thực và dải treble tơi sáng rõ nét.'
      },

      // === 2. CAMERA & THIẾT BỊ AN TOÀN ===
      {
        id: 'p8',
        categoryId: 'cat-camera-an-toan',
        categoryName: 'Camera & Thiết bị an toàn',
        subCategory: 'Camera hành trình',
        name: 'Camera hành trình Vietmap S720',
        driveId: '1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR',
        originalPrice: 3890000,
        salePrice: 3590000,
        desc: 'Camera hành trình Vietmap S720 ghi hình 4K sắc nét, cảnh báo biển báo tốc độ bằng giọng nói, kết nối Wi-Fi 6 truyền tải video siêu nhanh.'
      },
      {
        id: 'p9',
        categoryId: 'cat-camera-an-toan',
        categoryName: 'Camera & Thiết bị an toàn',
        subCategory: 'Camera hành trình',
        name: 'Camera hành trình 70mai A800SE SpeedEye',
        driveId: '1y7tzFaEj9B0_47ZOA7vFBUIIRW_DzdW-',
        originalPrice: 3690000,
        salePrice: 3290000,
        desc: 'Camera hành trình 70mai A800SE SpeedEye quay đêm siêu nét, tích hợp GPS, cảnh báo an toàn ADAS và giám sát đỗ xe 24/7.'
      },
      {
        id: 'p10',
        categoryId: 'cat-camera-an-toan',
        categoryName: 'Camera & Thiết bị an toàn',
        subCategory: 'Camera 360 độ ô tô',
        name: 'Camera 360 ô tô TexPad Zone 4 Plus',
        driveId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
        originalPrice: 9800000,
        salePrice: 8800000,
        desc: 'Camera 360 ô tô TexPad Zone 4 Plus 4 mắt Sony siêu nét, hiển thị toàn cảnh xóa tan điểm mù, tự động bật góc nhìn theo xi-nhan.'
      },
      {
        id: 'p11',
        categoryId: 'cat-camera-an-toan',
        categoryName: 'Camera & Thiết bị an toàn',
        subCategory: 'Cảm biến áp suất lốp',
        name: 'Cảm Biến Áp Suất Lốp Ô Tô TexPad TX900',
        driveId: '1grVSNuxtImpuFVIvnDrUikuaaJ00GA2Q',
        originalPrice: 2800000,
        salePrice: 2400000,
        desc: 'Cảm biến áp suất lốp van trong TexPad TX900 theo dõi chính xác áp suất và nhiệt độ 4 lốp theo thời gian thực, cảnh báo rò rỉ tức thì.'
      },
      {
        id: 'p12',
        categoryId: 'cat-camera-an-toan',
        categoryName: 'Camera & Thiết bị an toàn',
        subCategory: 'Cảm biến va chạm',
        name: 'Cảm biến lùi TexPad Zone 3 Sensor',
        driveId: '1QrWiXWd-GC15sU3o5Y8jpiheFbtMyVTp',
        originalPrice: 1800000,
        salePrice: 1500000,
        desc: 'Cảm biến lùi TexPad Zone 3 Sensor phát hiện vật cản chính xác, cảnh báo bằng âm thanh và vạch khoảng cách giúp lùi đỗ xe an toàn.'
      },

      // === 3. NỘI THẤT & TIỆN NGHI TRONG XE ===
      {
        id: 'p13',
        categoryId: 'cat-noi-that-tien-nghi',
        categoryName: 'Nội thất & Tiện nghi trong xe',
        subCategory: 'Bọc ghế da ô tô',
        name: 'Bọc Ghế Da Ô Tô Nappa',
        driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
        originalPrice: 9500000,
        salePrice: 8200000,
        desc: 'Bọc ghế da Nappa cao cấp bề mặt mịn màng, thoáng khí, không mùi, đường may tinh tế ôm chuẩn form ghế nâng tầm sang trọng khoang lái.'
      },
      {
        id: 'p14',
        categoryId: 'cat-noi-that-tien-nghi',
        categoryName: 'Nội thất & Tiện nghi trong xe',
        subCategory: 'Bọc ghế da ô tô',
        name: 'Bọc ghế da công nghiệp cho ô tô',
        driveId: '1Nb5-cO3brIj2ezYl0DM2FeToraLmQPUN',
        originalPrice: 6200000,
        salePrice: 5400000,
        desc: 'Bọc ghế da công nghiệp loại 1 độ bền cao, chống thấm nước, dễ dàng vệ sinh, đa dạng màu sắc phối theo nội thất xe.'
      },
      {
        id: 'p15',
        categoryId: 'cat-noi-that-tien-nghi',
        categoryName: 'Nội thất & Tiện nghi trong xe',
        subCategory: 'Thảm lót sàn',
        name: 'Thảm Lót Sàn ô tô Kata',
        driveId: '1lg3cEcllr-CQMEXT4vCo3EIiejl74Ip2',
        originalPrice: 2290000,
        salePrice: 1990000,
        desc: 'Thảm lót sàn ô tô Kata làm từ PVC nguyên sinh an toàn tuyệt đối, không mùi, chống trơn trượt, thiết kế cắt CNC chuẩn khít sàn từng dòng xe.'
      },
      {
        id: 'p16',
        categoryId: 'cat-noi-that-tien-nghi',
        categoryName: 'Nội thất & Tiện nghi trong xe',
        subCategory: 'Thảm lót sàn',
        name: 'Thảm lót sàn ô tô Kardo',
        driveId: '1AWSosI9HzvhRmlz5FkRY0CCtgurHa-A6',
        originalPrice: 2450000,
        salePrice: 2150000,
        desc: 'Thảm lót sàn đúc khuôn TPE Kardo viền cao chống tràn nước và bụi bẩn hiệu quả, chất liệu bền bỉ, vệ sinh nhanh chóng chỉ trong 2 phút.'
      },
      {
        id: 'p17',
        categoryId: 'cat-noi-that-tien-nghi',
        categoryName: 'Nội thất & Tiện nghi trong xe',
        subCategory: 'Độ trần sao',
        name: 'Led trần sao rơi (360 bóng)',
        driveId: '1DG7Gt4dP9Zhkc4D1NexfMX48CtneVjOA',
        originalPrice: 5500000,
        salePrice: 4800000,
        desc: 'Bộ LED trần sao rơi 360 điểm sao lấp lánh kèm hiệu ứng sao băng đa sắc điều khiển qua App điện thoại, tạo không gian đẳng cấp như xe sang.'
      },
      {
        id: 'p18',
        categoryId: 'cat-noi-that-tien-nghi',
        categoryName: 'Nội thất & Tiện nghi trong xe',
        subCategory: 'Cửa hít tự động',
        name: 'Cửa hít ô tô tự động Master Door',
        driveId: '1Yu_EACTGqjhRSOd1hFlC5PZKncWrW1nW',
        originalPrice: 16500000,
        salePrice: 14500000,
        desc: 'Cửa hít tự động Master Door đóng cửa nhẹ nhàng êm ái, tích hợp cảm biến chống kẹt thông minh, lắp đặt theo ngàm khóa zin từng xe.'
      },
      {
        id: 'p19',
        categoryId: 'cat-noi-that-tien-nghi',
        categoryName: 'Nội thất & Tiện nghi trong xe',
        subCategory: 'Đề nổ từ xa Smartkey',
        name: 'Smartkey Ô Tô DSmart - Chìa Khóa Thông Minh Thế Hệ Mới',
        driveId: '16-iOHohmiLJS43Rglte04zGcrSRyZvlT',
        originalPrice: 4800000,
        salePrice: 4200000,
        desc: 'Hệ thống Smartkey DSmart hỗ trợ đề nổ từ xa làm mát khoang xe trước khi lên, tự động chốt cửa khi đi xa và mở cửa khi lại gần.'
      },

      // === 4. ĐỘ ĐÈN & NGOẠI THẤT ===
      {
        id: 'p20',
        categoryId: 'cat-do-den-ngoai-that',
        categoryName: 'Độ đèn & Ngoại thất',
        subCategory: 'Độ đèn tăng sáng',
        name: 'Đèn bi Laser Mini Xlight F+ Ultra',
        driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
        originalPrice: 10500000,
        salePrice: 9500000,
        desc: 'Đèn Bi Laser Mini Xlight F+ Ultra kích thước 1.8 inch siêu gọn cho các dòng xe chóa hẹp, ánh sáng Cos rộng bám đường và Pha Laser chiếu xa vượt trội.'
      },
      {
        id: 'p21',
        categoryId: 'cat-do-den-ngoai-that',
        categoryName: 'Độ đèn & Ngoại thất',
        subCategory: 'Đèn LED nội thất',
        name: 'Bộ đèn LED khoang nội thất Ambient light V3 cao cấp',
        driveId: '1RyV6gmXqICgSLpfOFsGL2SHiPeZ6agkx',
        originalPrice: 4500000,
        salePrice: 3900000,
        desc: 'Đèn LED nội thất Ambient Light V3 64 màu chạy hiệu ứng chào mừng, đổi màu theo nhịp nhạc và tùy chỉnh linh hoạt ngay trên điện thoại.'
      },
      {
        id: 'p22',
        categoryId: 'cat-do-den-ngoai-that',
        categoryName: 'Độ đèn & Ngoại thất',
        subCategory: 'Dán phim cách nhiệt',
        name: 'Phim Cách Nhiệt 3M CR20 Cho Kính Sườn Giữa Xe Ô Tô',
        driveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
        originalPrice: 2800000,
        salePrice: 2450000,
        desc: 'Phim cách nhiệt 3M Crystalline CR20 quang học 200 lớp cản tia UV 99.9%, giảm chói lóa và cách nhiệt vượt trội, bảo hành điện tử 10 năm.'
      },
      {
        id: 'p23',
        categoryId: 'cat-do-den-ngoai-that',
        categoryName: 'Độ đèn & Ngoại thất',
        subCategory: 'Phụ kiện trang trí',
        name: 'Vè che mưa xe Chevrolet Aveo (2011-2025) ABS cao cấp viền Inox',
        driveId: '1ulCe8i9-TnMJLsFirqc7Wa8p4zA3Q61I',
        originalPrice: 450000,
        salePrice: 380000,
        desc: 'Vè che mưa nhựa ABS nguyên sinh phối chỉ Inox sáng bóng cho Chevrolet Aveo (2011-2025), ngăn nước mưa hắt khi hé kính và tăng nét thể thao.'
      }
    ];

    /**
     * 10 HÌNH ẢNH THI CÔNG THỰC TẾ TẠI NỘI THẤT Ô TÔ LÊ HUY
     */
    const REAL_PHOTOS = [
      { id: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', title: 'Thi công thực tế tại Nội thất ô tô Lê Huy 1' },
      { id: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG', title: 'Thi công thực tế tại Nội thất ô tô Lê Huy 2' },
      { id: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', title: 'Thi công thực tế tại Nội thất ô tô Lê Huy 3' },
      { id: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3', title: 'Thi công thực tế tại Nội thất ô tô Lê Huy 4' },
      { id: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ', title: 'Thi công thực tế tại Nội thất ô tô Lê Huy 5' },
      { id: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv', title: 'Thi công thực tế tại Nội thất ô tô Lê Huy 6' },
      { id: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx', title: 'Thi công thực tế tại Nội thất ô tô Lê Huy 7' },
      { id: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-', title: 'Thi công thực tế tại Nội thất ô tô Lê Huy 8' },
      { id: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm', title: 'Thi công thực tế tại Nội thất ô tô Lê Huy 9' },
      { id: '152EvEMm724f4NKb5hm0b65odkey_FCYX', title: 'Thi công thực tế tại Nội thất ô tô Lê Huy 10' }
    ];

    /**
     * BÀI VIẾT TIN TỨC & KINH NGHIỆM ĐỘ XE TRANG CHỦ
     */
    const ARTICLES = [
      {
        id: 'a1',
        title: 'Kinh nghiệm chọn màn hình Android ô tô phù hợp nhu cầu sử dụng',
        date: '10/12/2026',
        driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
        excerpt: 'So sánh chi tiết Zestech, OledPro, Gotech và Teyes để giúp chủ xe chọn cấu hình chuẩn, mượt mà và tối ưu chi phí nhất.',
        content: 'Khi nâng cấp màn hình Android ô tô, chủ xe nên quan tâm đến 4 tiêu chí quan trọng: kích thước màn hình phù hợp taplo, cấu hình RAM/ROM ổn định từ 4GB trở lên, khả năng tích hợp camera 360 cùng bản đồ cảnh báo tốc độ Vietmap, và chế độ bảo hành điện tử chính hãng. Tại Nội Thất Ô Tô Lê Huy (172 Lê Đại Hành, Đà Nẵng), khách hàng được trải nghiệm trực tiếp các dòng Zestech Z100, OledPro A3 Platinum, Gotech G3 và Teyes CC4 Pro trước khi lắp đặt.'
      },
      {
        id: 'a2',
        title: 'Có nên độ đèn Bi Laser Xlight F+ Ultra khi thường xuyên đi đêm?',
        date: '08/12/2026',
        driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
        excerpt: 'Đánh giá khả năng bám đường, mặt cắt ánh sáng chống chói và độ bền thực tế của đèn Bi Laser Mini Xlight F+ Ultra.',
        content: 'Với các tuyến đường cao tốc hoặc đèo dốc thiếu ánh sáng, hệ thống đèn zin thường không đủ tầm quan sát. Đèn Bi Laser Mini Xlight F+ Ultra sở hữu kích thước nhỏ gọn 1.8 inch lắp vừa vặn nhiều dòng xe chóa hẹp mà không cần cắt khoét nhiều, tạo đường cắt Cos sắc nét không gây chói xe đối diện và tâm Pha Laser chiếu xa rõ ràng ngay cả trong điều kiện mưa lớn.'
      },
      {
        id: 'a3',
        title: 'Phân biệt da Nappa và da công nghiệp khi bọc ghế da ô tô',
        date: '04/12/2026',
        driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
        excerpt: 'Nên chọn bọc ghế da Nappa hay da công nghiệp? Xem ngay ưu nhược điểm, độ thoáng khí và báo giá mới nhất tại Đà Nẵng.',
        content: 'Da Nappa nổi bật với độ mềm mịn vượt trội, thoáng khí tốt giúp ngồi lái đường dài không bị bí lưng và nâng cao vẻ sang trọng của khoang nội thất. Trong khi đó, da công nghiệp loại 1 lại có lợi thế về mức giá dễ tiếp cận, chống thấm tốt và dễ lau chùi cho xe gia đình hoặc xe chạy dịch vụ. Xưởng Nội Thất Ô Tô Lê Huy cung cấp sẵn bảng mẫu da thực tế để khách hàng chạm tay kiểm chứng trước khi may đo.'
      },
      {
        id: 'a4',
        title: 'Lợi ích khi lắp Camera 360 kết hợp Cảm biến áp suất lốp TPMS',
        date: '01/12/2026',
        driveId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
        excerpt: 'Bộ đôi trang bị an toàn giúp quan sát toàn cảnh 4 phía khi vào hẻm nhỏ và kiểm soát tình trạng 4 bánh xe chủ động.',
        content: 'Camera 360 TexPad Zone 4 Plus loại bỏ hoàn toàn các góc khuất xung quanh xe, đặc biệt hữu ích khi đỗ xe song song hoặc di chuyển qua khu vực đông đúc. Khi kết hợp cùng Cảm biến áp suất lốp TexPad TX900 van trong, người lái sẽ nắm bắt ngay nhiệt độ và áp suất từng lốp, phòng tránh rủi ro nổ lốp khi di chuyển tốc độ cao.'
      }
    ];

    // Trạng thái giỏ hàng
    let cart = [];

    /**
     * Render 1 thẻ sản phẩm chuẩn Theme Flatsome:
     * - % giảm giá ở góc trái bên trên
     * - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền, không cắt thiếu chữ
     * - Giá gốc gạch ngang & giá khuyến mãi nổi bật
     */
    function createProductCardHTML(p) {
      const discount = calcDiscount(p.originalPrice, p.salePrice);
      return `
        <article class="product-card group">
          <div class="product-img-wrap cursor-pointer" onclick="openProductModal('${p.id}')">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img
              src="${driveImgUrl(p.driveId, 600)}"
              data-drive-id="${p.driveId}"
              alt="${p.name}"
              loading="lazy"
              onerror="handleDriveImgError(this, '${p.name.replace(/'/g, '')}')"
            />
          </div>
          <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between">
            <div>
              <p class="text-[10px] text-gray-400 uppercase tracking-wide mb-1 truncate">${p.subCategory}</p>
              <h3 class="product-title cursor-pointer hover:text-brand-red transition" onclick="openProductModal('${p.id}')">
                ${p.name}
              </h3>
            </div>
            <div class="mt-2 pt-2 border-t border-gray-100">
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                <span class="text-[11px] sm:text-xs text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                <span class="text-[13px] sm:text-sm font-bold text-brand-red">${formatVND(p.salePrice)}</span>
              </div>
              <button type="button" onclick="addToCart('${p.id}')"
                class="w-full py-1.5 px-2 rounded-md border border-brand-red text-brand-red hover:bg-brand-red hover:text-white text-[11px] sm:text-xs font-semibold transition flex items-center justify-center gap-1">
                <i class="fa-solid fa-cart-plus text-[11px]"></i>
                <span>Thêm vào giỏ</span>
              </button>
            </div>
          </div>
        </article>
      `;
    }

    /**
     * Render danh sách sản phẩm cho từng danh mục
     */
    function renderCategoryProducts(categoryId, subFilter = 'all') {
      const container = document.getElementById(`grid-${categoryId}`);
      if (!container) return;
      const filtered = PRODUCTS.filter(p =>
        p.categoryId === categoryId && (subFilter === 'all' || p.subCategory === subFilter)
      );
      container.innerHTML = filtered.map(createProductCardHTML).join('');
    }

    /**
     * Lọc danh mục con theo nút tab
     */
    function filterCategory(categoryId, subCategory, btnEl) {
      const group = document.querySelector(`[data-filter-group="${categoryId}"]`);
      if (group) {
        group.querySelectorAll('.cat-tab').forEach(btn => {
          btn.classList.remove('active', 'bg-brand-red', 'text-white', 'font-semibold');
          btn.classList.add('bg-gray-100', 'text-gray-700', 'font-medium');
        });
      }
      if (btnEl) {
        btnEl.classList.remove('bg-gray-100', 'bg-white', 'text-gray-700', 'font-medium');
        btnEl.classList.add('active', 'bg-brand-red', 'text-white', 'font-semibold');
      }
      renderCategoryProducts(categoryId, subCategory);
    }

    /**
     * Điều hướng từ Menu Dropdown đến đúng danh mục & lọc đúng nhóm con
     */
    function navigateToSub(categoryId, subCategory) {
      const section = document.getElementById(categoryId);
      const group = document.querySelector(`[data-filter-group="${categoryId}"]`);
      if (group) {
        const tabs = Array.from(group.querySelectorAll('.cat-tab'));
        const matchedTab = tabs.find(t => (t.getAttribute('onclick') || '').includes(`'${subCategory}'`));
        filterCategory(categoryId, subCategory, matchedTab || tabs[0]);
      }
      if (section) {
        section.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    /**
     * Render 10 hình ảnh thi công thực tế
     */
    function renderRealPhotos() {
      const grid = document.getElementById('realPhotosGrid');
      if (!grid) return;
      grid.innerHTML = REAL_PHOTOS.map((photo, idx) => `
        <div class="rounded-lg overflow-hidden border border-gray-200 bg-white aspect-square cursor-pointer group relative shadow-sm"
             onclick="openLightbox('${photo.id}', '${photo.title}')">
          <img
            src="${driveImgUrl(photo.id, 600)}"
            data-drive-id="${photo.id}"
            alt="${photo.title}"
            loading="lazy"
            onerror="handleDriveImgError(this, 'Anh thuc te ${idx + 1}')"
            class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
          />
          <div class="absolute inset-0 bg-black/0 group-hover:bg-black/25 transition flex items-center justify-center">
            <i class="fa-solid fa-magnifying-glass-plus text-white opacity-0 group-hover:opacity-100 text-lg transition"></i>
          </div>
        </div>
      `).join('');
    }

    /**
     * Render bài viết tin tức trang chủ
     */
    function renderArticles() {
      const grid = document.getElementById('newsGrid');
      if (!grid) return;
      grid.innerHTML = ARTICLES.map(a => `
        <article class="bg-white rounded-lg border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="aspect-[16/10] bg-gray-100 overflow-hidden cursor-pointer" onclick="openArticleModal('${a.id}')">
            <img
              src="${driveImgUrl(a.driveId, 600)}"
              data-drive-id="${a.driveId}"
              alt="${a.title}"
              loading="lazy"
              onerror="handleDriveImgError(this, 'Tin tuc Le Huy')"
              class="w-full h-full object-cover hover:scale-105 transition duration-300"
            />
          </div>
          <div class="p-3.5 flex-1 flex flex-col justify-between">
            <div>
              <p class="text-[11px] text-gray-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${a.date}</p>
              <h3 class="text-sm font-bold text-brand-dark leading-snug mb-2 cursor-pointer hover:text-brand-red transition" onclick="openArticleModal('${a.id}')">
                ${a.title}
              </h3>
              <p class="text-xs text-gray-600 leading-relaxed mb-3">${a.excerpt}</p>
            </div>
            <button type="button" onclick="openArticleModal('${a.id}')"
              class="text-xs font-semibold text-brand-red hover:underline text-left inline-flex items-center gap-1">
              <span>Đọc chi tiết</span>
              <i class="fa-solid fa-arrow-right text-[10px]"></i>
            </button>
          </div>
        </article>
      `).join('');
    }

    // ==================== SLIDER BANNER TỰ TRƯỢT 3 GIÂY ====================
    let currentSlide = 0;
    let sliderTimer = null;

    function showSlide(index) {
      const slides = document.querySelectorAll('#heroSlider .banner-slide');
      const dots = document.querySelectorAll('#heroSlider .slider-dot');
      if (!slides.length) return;
      currentSlide = (index + slides.length) % slides.length;
      slides.forEach((s, i) => s.classList.toggle('active', i === currentSlide));
      dots.forEach((d, i) => {
        if (i === currentSlide) {
          d.classList.remove('w-2.5', 'bg-white/50');
          d.classList.add('w-6', 'bg-brand-red');
        } else {
          d.classList.remove('w-6', 'bg-brand-red');
          d.classList.add('w-2.5', 'bg-white/50');
        }
      });
    }

    function startSliderAutoplay() {
      stopSliderAutoplay();
      sliderTimer = setInterval(() => {
        showSlide(currentSlide + 1);
      }, 3000); // Tự trượt đúng 3 giây
    }

    function stopSliderAutoplay() {
      if (sliderTimer) {
        clearInterval(sliderTimer);
        sliderTimer = null;
      }
    }

    function goToSlide(index) {
      showSlide(index);
      startSliderAutoplay();
    }

    // ==================== GIỎ HÀNG ====================
    function addToCart(productId, qty = 1) {
      const product = PRODUCTS.find(p => p.id === productId);
      if (!product) return;
      const existing = cart.find(item => item.id === productId);
      if (existing) {
        existing.qty += qty;
      } else {
        cart.push({ ...product, qty });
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

    function removeFromCart(productId) {
      cart = cart.filter(i => i.id !== productId);
      updateCartUI();
    }

    function updateCartUI() {
      const totalCount = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalPrice = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

      document.getElementById('cartCountBadge').textContent = totalCount;
      document.getElementById('cartTotalPrice').textContent = formatVND(totalPrice);

      const container = document.getElementById('cartItemsContainer');
      const quickOrderForm = document.getElementById('quickOrderForm');

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-12 text-gray-400">
            <i class="fa-solid fa-cart-shopping text-4xl mb-3 opacity-40"></i>
            <p class="text-sm font-medium">Chưa có sản phẩm nào trong giỏ hàng</p>
            <p class="text-xs mt-1">Hãy chọn sản phẩm cần lắp đặt để nhận ưu đãi ngay.</p>
          </div>
        `;
        quickOrderForm.classList.add('hidden');
      } else {
        quickOrderForm.classList.remove('hidden');
        container.innerHTML = cart.map(item => `
          <div class="flex gap-3 p-2.5 rounded-lg border border-gray-200 bg-white">
            <img
              src="${driveImgUrl(item.driveId, 200)}"
              data-drive-id="${item.driveId}"
              alt="${item.name}"
              onerror="handleDriveImgError(this, 'SP')"
              class="w-16 h-16 rounded object-cover shrink-0 border border-gray-100"
            />
            <div class="flex-1 min-w-0">
              <h4 class="text-xs font-semibold text-gray-800 leading-snug break-words">${item.name}</h4>
              <p class="text-xs font-bold text-brand-red mt-1">${formatVND(item.salePrice)}</p>
              <div class="flex items-center justify-between mt-2">
                <div class="inline-flex items-center border border-gray-200 rounded">
                  <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 text-xs hover:bg-gray-100">-</button>
                  <span class="px-2 text-xs font-semibold">${item.qty}</span>
                  <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 text-xs hover:bg-gray-100">+</button>
                </div>
                <button type="button" onclick="removeFromCart('${item.id}')" class="text-xs text-gray-400 hover:text-brand-red">
                  <i class="fa-regular fa-trash-can"></i>
                </button>
              </div>
            </div>
          </div>
        `).join('');
      }
    }

    function showToast(message) {
      const toast = document.getElementById('toastNotice');
      toast.textContent = message;
      toast.classList.remove('hidden');
      clearTimeout(window.__toastTimeout);
      window.__toastTimeout = setTimeout(() => {
        toast.classList.add('hidden');
      }, 2400);
    }

    // ==================== XEM NHANH SẢN PHẨM ====================
    function openProductModal(productId) {
      const p = PRODUCTS.find(item => item.id === productId);
      if (!p) return;
      const discount = calcDiscount(p.originalPrice, p.salePrice);
      const body = document.getElementById('productModalBody');
      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-center">
          <div class="relative rounded-lg overflow-hidden border border-gray-200 aspect-square bg-gray-50">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img
              src="${driveImgUrl(p.driveId, 800)}"
              data-drive-id="${p.driveId}"
              alt="${p.name}"
              onerror="handleDriveImgError(this, '${p.name.replace(/'/g, '')}')"
              class="w-full h-full object-cover"
            />
          </div>
          <div>
            <p class="text-[11px] font-semibold uppercase text-brand-red mb-1">${p.categoryName} • ${p.subCategory}</p>
            <h3 class="text-base sm:text-lg font-bold text-brand-dark leading-snug mb-2">${p.name}</h3>
            <div class="flex items-baseline gap-2 mb-3">
              <span class="text-sm text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
              <span class="text-xl font-extrabold text-brand-red">${formatVND(p.salePrice)}</span>
            </div>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed mb-4">${p.desc}</p>
            <div class="bg-gray-50 border border-gray-200 rounded-lg p-3 text-xs text-gray-700 space-y-1 mb-4">
              <p><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Lắp đặt trực tiếp tại 172 Lê Đại Hành, Cẩm Lệ, Đà Nẵng</p>
              <p><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Sản phẩm chính hãng, bảo hành điện tử theo hãng</p>
              <p><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Hỗ trợ tư vấn kỹ thuật 24/7: <strong>0901.126.189</strong></p>
            </div>
            <div class="grid grid-cols-2 gap-2">
              <button type="button" onclick="addToCart('${p.id}'); closeProductModal();"
                class="py-2.5 px-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs font-bold uppercase transition">
                <i class="fa-solid fa-cart-plus mr-1"></i>Thêm vào giỏ
              </button>
              <a href="https://zalo.me/0901126189" target="_blank" rel="noopener noreferrer"
                class="py-2.5 px-3 rounded-lg bg-[#0068FF] hover:bg-blue-700 text-white text-xs font-bold uppercase text-center transition">
                Tư vấn qua Zalo
              </a>
            </div>
          </div>
        </div>
      `;
      const modal = document.getElementById('productModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeProductModal() {
      const modal = document.getElementById('productModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // ==================== LIGHTBOX ẢNH THỰC TẾ ====================
    function openLightbox(driveId, title) {
      const img = document.getElementById('lightboxImage');
      img.dataset.driveId = driveId;
      img.dataset.fallbackStep = '0';
      img.alt = title;
      img.src = driveImgUrl(driveId, 1400);
      img.onerror = function() { handleDriveImgError(this, title); };

      const modal = document.getElementById('lightboxModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeLightbox() {
      const modal = document.getElementById('lightboxModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // ==================== MODAL ĐỌC BÀI VIẾT ====================
    function openArticleModal(articleId) {
      const a = ARTICLES.find(item => item.id === articleId);
      if (!a) return;
      document.getElementById('articleModalBody').innerHTML = `
        <div class="aspect-[16/9] bg-gray-100 overflow-hidden">
          <img
            src="${driveImgUrl(a.driveId, 1000)}"
            data-drive-id="${a.driveId}"
            alt="${a.title}"
            onerror="handleDriveImgError(this, 'Tin tuc')"
            class="w-full h-full object-cover"
          />
        </div>
        <div class="p-5 sm:p-6">
          <p class="text-xs text-gray-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${a.date} • Nội Thất Ô Tô Lê Huy</p>
          <h3 class="text-lg sm:text-xl font-bold text-brand-dark mb-3">${a.title}</h3>
          <p class="text-sm text-gray-700 leading-relaxed mb-4">${a.content}</p>
          <div class="p-3.5 rounded-lg bg-red-50 border border-red-100 text-xs text-gray-800">
            Cần tư vấn chi tiết hơn cho dòng xe của bạn? Liên hệ ngay Hotline / Zalo <strong>0901.126.189</strong> hoặc ghé trực tiếp <strong>172 Lê Đại Hành, Cẩm Lệ, Đà Nẵng</strong>.
          </div>
        </div>
      `;
      const modal = document.getElementById('articleModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeArticleModal() {
      const modal = document.getElementById('articleModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // ==================== TÌM KIẾM SẢN PHẨM ====================
    function executeSearch(query) {
      const q = (query || '').trim().toLowerCase();
      const section = document.getElementById('searchResultSection');
      const grid = document.getElementById('searchResultGrid');
      const title = document.getElementById('searchResultTitle');
      const dropdown = document.getElementById('searchDropdown');
      dropdown.classList.add('hidden');

      if (!q) {
        section.classList.add('hidden');
        return;
      }

      const matched = PRODUCTS.filter(p =>
        p.name.toLowerCase().includes(q) ||
        p.subCategory.toLowerCase().includes(q) ||
        p.categoryName.toLowerCase().includes(q)
      );

      title.textContent = `Kết quả tìm kiếm cho "${query}" (${matched.length} sản phẩm)`;
      if (matched.length === 0) {
        grid.innerHTML = `<p class="col-span-full text-sm text-gray-600 py-4">Không tìm thấy sản phẩm phù hợp. Quý khách vui lòng gọi <strong>0901.126.189</strong> để được kiểm tra hàng nhanh nhất.</p>`;
      } else {
        grid.innerHTML = matched.map(createProductCardHTML).join('');
      }
      section.classList.remove('hidden');
      section.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function clearSearch() {
      document.getElementById('searchInput').value = '';
      document.getElementById('searchResultSection').classList.add('hidden');
    }

    // ==================== MENU ĐIỆN THOẠI ====================
    function openMobileMenu() {
      document.getElementById('mobileDrawerOverlay').classList.remove('hidden');
    }
    function closeMobileMenu() {
      document.getElementById('mobileDrawerOverlay').classList.add('hidden');
    }

    // ==================== KHỞI TẠO KHI TẢI TRANG ====================
    document.addEventListener('DOMContentLoaded', () => {
      // Render 4 danh mục sản phẩm
      renderCategoryProducts('cat-man-hinh-am-thanh');
      renderCategoryProducts('cat-camera-an-toan');
      renderCategoryProducts('cat-noi-that-tien-nghi');
      renderCategoryProducts('cat-do-den-ngoai-that');

      // Render 10 ảnh thực tế & bài viết tin tức
      renderRealPhotos();
      renderArticles();
      updateCartUI();

      // Khởi chạy slider 3 giây
      showSlide(0);
      startSliderAutoplay();

      document.getElementById('prevSlideBtn').addEventListener('click', () => goToSlide(currentSlide - 1));
      document.getElementById('nextSlideBtn').addEventListener('click', () => goToSlide(currentSlide + 1));

      // Tạm dừng khi rê chuột vào banner trên máy tính
      const heroSlider = document.getElementById('heroSlider');
      heroSlider.addEventListener('mouseenter', stopSliderAutoplay);
      heroSlider.addEventListener('mouseleave', startSliderAutoplay);

      // Mobile menu events
      document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
      document.getElementById('closeMobileMenuBtn').addEventListener('click', closeMobileMenu);
      document.getElementById('mobileDrawerOverlay').addEventListener('click', (e) => {
        if (e.target.id === 'mobileDrawerOverlay') closeMobileMenu();
      });

      // Cart drawer events
      const cartOverlay = document.getElementById('cartDrawerOverlay');
      document.getElementById('openCartBtn').addEventListener('click', () => {
        cartOverlay.classList.remove('hidden');
        cartOverlay.classList.add('flex');
      });
      document.getElementById('closeCartBtn').addEventListener('click', () => {
        cartOverlay.classList.add('hidden');
        cartOverlay.classList.remove('flex');
      });
      cartOverlay.addEventListener('click', (e) => {
        if (e.target.id === 'cartDrawerOverlay') {
          cartOverlay.classList.add('hidden');
          cartOverlay.classList.remove('flex');
        }
      });

      // Đóng modal khi click vùng tối bên ngoài
      document.getElementById('productModal').addEventListener('click', (e) => {
        if (e.target.id === 'productModal') closeProductModal();
      });
      document.getElementById('articleModal').addEventListener('click', (e) => {
        if (e.target.id === 'articleModal') closeArticleModal();
      });

      // Sự kiện tìm kiếm nhanh & gợi ý
      const searchInput = document.getElementById('searchInput');
      const searchDropdown = document.getElementById('searchDropdown');

      document.getElementById('searchForm').addEventListener('submit', (e) => {
        e.preventDefault();
        executeSearch(searchInput.value);
      });

      searchInput.addEventListener('input', () => {
        const q = searchInput.value.trim().toLowerCase();
        if (q.length < 2) {
          searchDropdown.classList.add('hidden');
          return;
        }
        const matches = PRODUCTS.filter(p =>
          p.name.toLowerCase().includes(q) || p.subCategory.toLowerCase().includes(q)
        ).slice(0, 6);

        if (!matches.length) {
          searchDropdown.innerHTML = `<div class="p-3 text-xs text-gray-500">Không tìm thấy sản phẩm cho "${searchInput.value}"</div>`;
        } else {
          searchDropdown.innerHTML = matches.map(p => `
            <button type="button" onclick="openProductModal('${p.id}'); document.getElementById('searchDropdown').classList.add('hidden');"
              class="w-full text-left flex items-center gap-2.5 p-2.5 hover:bg-gray-50 border-b border-gray-100 last:border-b-0">
              <img src="${driveImgUrl(p.driveId, 120)}" data-drive-id="${p.driveId}" onerror="handleDriveImgError(this, 'SP')" alt="${p.name}" class="w-10 h-10 rounded object-cover shrink-0" />
              <div class="min-w-0">
                <p class="text-xs font-medium text-gray-800 truncate">${p.name}</p>
                <p class="text-xs font-bold text-brand-red">${formatVND(p.salePrice)}</p>
              </div>
            </button>
          `).join('');
        }
        searchDropdown.classList.remove('hidden');
      });

      document.addEventListener('click', (e) => {
        if (!e.target.closest('#searchForm') && !e.target.closest('#searchDropdown')) {
          searchDropdown.classList.add('hidden');
        }
      });

      // Xử lý Form Yêu cầu báo giá trên trang chủ
      document.getElementById('quoteForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const box = document.getElementById('quoteSuccessBox');
        box.classList.remove('hidden');
        e.target.reset();
        setTimeout(() => box.classList.add('hidden'), 8000);
      });

      // Xử lý Form Đặt hàng nhanh trong Giỏ hàng
      document.getElementById('quickOrderForm').addEventListener('submit', (e) => {
        e.preventDefault();
        cart = [];
        updateCartUI();
        e.target.reset();
        const msg = document.getElementById('orderConfirmMsg');
        msg.classList.remove('hidden');
        setTimeout(() => msg.classList.add('hidden'), 6000);
      });

      // Nút cuộn lên đầu trang
      const backBtn = document.getElementById('backToTopBtn');
      window.addEventListener('scroll', () => {
        if (window.scrollY > 360) {
          backBtn.classList.remove('hidden');
        } else {
          backBtn.classList.add('hidden');
        }
      });
      backBtn.addEventListener('click', () => {
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });
    });
  </script>
</body>
</html>
