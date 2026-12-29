<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Trường THPT Lê Duẩn - Tây Ninh</title>
<style>
:root { --navy:#0a2e5c; --blue:#1565c0; --gold:#fbbf24; --rose:#e11d48; --bg:#eef4fb; --card:#fff; --text:#0f172a; --muted:#64748b; --radius:16px; --shadow:0 12px 30px rgba(10,46,92,.1); }
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:"Segoe UI",Roboto,Arial,sans-serif;background:radial-gradient(circle at top right,#dbeafe,var(--bg) 45%);color:var(--text);line-height:1.65}
.hero{background:linear-gradient(125deg,#071d3a 0%,var(--navy) 48%,var(--blue) 100%);color:#fff;padding:34px 20px}
.hero-inner{max-width:1120px;margin:0 auto;display:flex;align-items:center;justify-content:center;gap:18px;flex-wrap:wrap;text-align:center}
.logo-box{width:78px;height:78px;border-radius:50%;background:linear-gradient(135deg,#fde047,#f59e0b);color:#0a2e5c;font-weight:900;font-size:1rem;display:flex;align-items:center;justify-content:center;border:3px solid #fff;flex-shrink:0}
.hero h1{font-size:2rem}
.hero p{opacity:.95;margin-top:4px}
.badge-row{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;margin-top:12px}
.badge{background:rgba(255,255,255,.15);border:1px solid rgba(255,255,255,.3);padding:4px 12px;border-radius:999px;font-size:.82rem;font-weight:600}
nav{background:rgba(7,29,58,.96);padding:10px 16px;position:sticky;top:0;z-index:200;display:flex;flex-wrap:wrap;justify-content:center;gap:8px}
nav a{color:#e2e8f0;text-decoration:none;font-weight:600;font-size:.88rem;padding:7px 13px;border-radius:999px}
nav a:hover{background:rgba(255,255,255,.16);color:#fff}
nav a.ext-link{background:linear-gradient(135deg,#fde047,var(--gold));color:#0f172a}
main{max-width:1120px;margin:26px auto;padding:0 16px 48px}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:14px;margin-bottom:24px}
.stat-card{background:var(--card);border-radius:14px;padding:16px 18px;box-shadow:var(--shadow);border-bottom:4px solid var(--blue)}
.stat-card strong{display:block;font-size:1.18rem;color:var(--navy)}
.stat-card span{font-size:.86rem;color:var(--muted)}
section{background:var(--card);border-radius:var(--radius);padding:26px;margin-bottom:24px;box-shadow:var(--shadow);scroll-margin-top:68px}
h2{color:var(--navy);font-size:1.38rem;display:flex;align-items:center;gap:10px;margin-bottom:16px;padding-bottom:10px;border-bottom:2px solid #e2e8f0}
h2::before{content:"";width:6px;height:24px;border-radius:4px;background:linear-gradient(180deg,var(--rose),var(--gold))}
h3{color:var(--blue);font-size:1.08rem;margin:14px 0 8px}
p{margin-bottom:10px}
mark{background:#fef08a;padding:2px 7px;border-radius:5px}
blockquote{background:#f0f7ff;border-left:4px solid var(--blue);padding:14px 18px;margin:14px 0;font-style:italic;color:var(--navy);border-radius:0 12px 12px 0}
ul,ol{padding-left:24px;margin-bottom:12px}
li{margin-bottom:6px}
.btn-link{display:inline-block;margin-top:6px;padding:10px 18px;background:linear-gradient(135deg,var(--blue),var(--navy));color:#fff;text-decoration:none;font-weight:600;border-radius:10px;word-break:break-all}
.table-wrap{overflow-x:auto;border-radius:12px;border:1px solid #dbeafe}
table{width:100%;border-collapse:collapse;min-width:560px}
th,td{padding:12px 14px;text-align:left;border-bottom:1px solid #e2e8f0}
thead th{background:linear-gradient(135deg,var(--navy),var(--blue));color:#fff}
tbody tr:nth-child(even){background:#f8fbff}
fieldset{border:2px solid #bfdbfe;border-radius:14px;padding:20px;background:#f8fbff}
legend{color:var(--navy);font-weight:700;padding:0 10px}
.form-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:14px}
.form-group{margin-bottom:14px}
label.field-label{display:block;font-weight:600;margin-bottom:6px;color:var(--navy)}
input[type="text"],input[type="email"],input[type="date"],select,textarea{width:100%;padding:11px 13px;border:1.5px solid #cbd5e1;border-radius:10px;font-size:.95rem;font-family:inherit;background:#fff}
.inline-options{display:flex;flex-wrap:wrap;gap:16px}
.inline-options label{display:flex;align-items:center;gap:6px;cursor:pointer}
.form-actions{display:flex;flex-wrap:wrap;gap:12px;margin-top:8px}
button[type="submit"],input[type="reset"]{padding:11px 22px;border:none;border-radius:10px;font-weight:700;font-size:.95rem;cursor:pointer;font-family:inherit}
button[type="submit"]{background:linear-gradient(135deg,var(--blue),var(--navy));color:#fff}
input[type="reset"]{background:#e2e8f0;color:#0f172a}
.form-msg{display:none;margin-top:14px;padding:12px 16px;background:#dcfce7;color:#166534;border:1px solid #86efac;border-radius:10px;font-weight:600}
.gallery{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:18px;margin-top:12px}
.gallery figure{background:#f8fafc;border:1px solid #e2e8f0;border-radius:14px;overflow:hidden;cursor:pointer;transition:.2s}
.gallery figure:hover{transform:translateY(-3px)}
.photo-slot{position:relative;height:190px;background:linear-gradient(135deg,var(--g1,#0a2e5c),var(--g2,#1565c0));overflow:hidden}
.photo-slot img{width:100%;height:100%;object-fit:cover;display:block}
.photo-fallback{display:none;height:100%;padding:18px;color:#fff;flex-direction:column;justify-content:space-between}
.photo-file{font-size:.78rem;background:rgba(0,0,0,.28);padding:4px 10px;border-radius:999px;align-self:flex-start}
.photo-title{font-size:1.15rem;font-weight:800;line-height:1.25}
.photo-slot.missing img{display:none}
.photo-slot.missing .photo-fallback{display:flex}
.gallery figcaption{padding:12px;font-size:.9rem;font-weight:600;color:var(--navy)}
.lightbox{display:none;position:fixed;inset:0;background:rgba(2,6,23,.9);z-index:2000;align-items:center;justify-content:center;padding:20px}
.lightbox.active{display:flex}
.lightbox img{max-width:92%;max-height:85vh;border-radius:12px}
.lightbox-close{position:absolute;top:18px;right:24px;font-size:2.2rem;color:#fff;background:none;border:none;cursor:pointer}
.iframe-container{width:100%;height:420px;border:2px solid #cbd5e1;border-radius:14px;overflow:hidden;margin-top:12px;background:#f1f5f9}
iframe{width:100%;height:100%;border:0}
.note{font-size:.86rem;color:var(--muted);margin-top:10px}
footer{background:linear-gradient(135deg,#071d3a,var(--navy));color:#e2e8f0;text-align:center;padding:24px 16px;font-size:.92rem}
footer a{color:var(--gold);text-decoration:none;font-weight:600;word-break:break-all}
</style>
</head>
<body>

<header class="hero">
  <div class="hero-inner">
    <div class="logo-box">LĐ</div>
    <div>
      <h1>TRƯỜNG THPT LÊ DUẨN</h1>
      <p><b>Ấp Tân Tây, xã Tân Phú, tỉnh Tây Ninh</b> — <i>Tiền thân: Trường THPT Tân Hưng (đổi tên 2026)</i></p>
      <div class="badge-row">
        <span class="badge">28 phòng học</span>
        <span class="badge">&gt; 700 học sinh</span>
        <span class="badge">MST: 3900831820</span>
        <span class="badge">ĐT: 066 3753 348</span>
      </div>
    </div>
  </div>
</header>

<nav aria-label="Điều hướng chính">
  <a href="#gioi-thieu">Giới thiệu</a>
  <a href="#doan-truong">Đoàn trường</a>
  <a href="#bang-thong-tin">Nhân sự</a>
  <a href="#danh-sach">Hoạt động &amp; 3 Tốt</a>
  <a href="#dang-ky">Đăng ký</a>
  <a href="#thu-vien-anh">Thư viện ảnh</a>
  <a href="#nhung-trang">Iframe</a>
  <a class="ext-link" href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">Cổng thông tin trường ↗</a>
</nav>

<main>
  <div class="stats">
    <div class="stat-card"><strong>Thầy Lê Huy Hồng</strong><span>Hiệu trưởng (từ 10/2026)</span></div>
    <div class="stat-card"><strong>28 Phòng học</strong><span>Hơn 700 học sinh (3 khối)</span></div>
    <div class="stat-card"><strong>02/10/2009</strong><span>Hoạt động · Mã F574+XWG</span></div>
    <div class="stat-card"><strong>4 Mảng lớn</strong><span>Phong trào &amp; Đoàn thể</span></div>
  </div>

  <section id="gioi-thieu">
    <h2>1. Giới Thiệu Chung Về Nhà Trường</h2>
    <p>
      <b>Lịch sử &amp; Vị thế:</b> Trường THPT Lê Duẩn (tiền thân là <u>Trường THPT Tân Hưng</u>, chính thức đổi tên năm 2026)
      đi vào hoạt động từ ngày <b>02/10/2009</b>, là cơ sở giáo dục công lập trọng điểm tại <mark>ấp Tân Tây, xã Tân Phú, tỉnh Tây Ninh</mark>
      (địa chỉ bản đồ: <b>F574+XWG</b>, tham khảo khoảng 36 phút lái xe).
    </p>
    <p>
      <b>Cơ sở vật chất &amp; Quy mô:</b> Khuôn viên khang trang với <b>28 phòng học kiên cố</b>, đầy đủ phòng chức năng, phòng thực hành bộ môn
      và trang thiết bị phục vụ dạy – học, thi cử cho <b>hơn 700 học sinh</b> ở cả 3 khối lớp.
    </p>
    <p>
      <b>Tổ chuyên môn &amp; Hồ sơ:</b> Tổ chức theo các nhóm bộ môn (Tổ Toán – Tin học, Tổ Sinh – Ngữ văn – Lịch sử – Địa lí...) nhằm nâng cao chất lượng ôn thi THPT và bồi dưỡng học sinh giỏi.
      MST: <b>3900831820</b> (Thuế cơ sở 10 tỉnh Tây Ninh) · ĐT: <b>066 3753 348</b>.
    </p>
    <blockquote>“Vì lợi ích mười năm thì phải trồng cây, vì lợi ích trăm năm thì phải trồng người.” — Hồ Chí Minh</blockquote>
    <p>
      Cổng thông tin chính thức:
      <a class="btn-link" href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">
        http://thptleduan.giaoductayninh.vn/
      </a>
    </p>
  </section>

  <section id="doan-truong">
    <h2>2. Tổ Chức Đoàn TNCS Hồ Chí Minh Nhà Trường</h2>
    <ul>
      <li><b>Ban Chấp hành đương nhiệm:</b> Bí thư Đoàn trường <b>Thầy Nguyễn Tuấn Tuyến</b>; Phó Bí thư <b>Cô Trần Thị Thùy Dương</b>.</li>
      <li><b>Vai trò nòng cốt:</b> Cầu nối giữa Ban Giám hiệu với đoàn viên, học sinh; phụ trách giáo dục tư tưởng, nề nếp tác phong học đường, quản lý các CLB sở thích và điều phối hoạt động ngoại khóa.</li>
      <li><b>Kênh thông tin chính thức:</b> Kế hoạch, lịch thi, tuyển sinh lớp 10 (2026–2027), 3 công khai và tin tức cập nhật trên <i>Fanpage Đoàn Trường THPT Lê Duẩn - Tân Phú - Tây Ninh</i>.</li>
    </ul>
  </section>

  <section id="bang-thong-tin">
    <h2>3. Bộ Máy Lãnh Đạo &amp; Đoàn Trường</h2>
    <div class="table-wrap">
      <table>
        <thead>
          <tr><th>STT</th><th>Chức vụ</th><th>Họ và tên</th><th>Ghi chú</th></tr>
        </thead>
        <tbody>
          <tr><td>1</td><td>Hiệu trưởng</td><td>Thầy Lê Huy Hồng</td><td>Ban Giám hiệu (từ 10/2026, thay thầy Nguyễn Hải Nguyên)</td></tr>
          <tr><td>2</td><td>Phó Hiệu trưởng</td><td>Thầy Nguyễn Thịnh Hùng</td><td>Ban Giám hiệu đương nhiệm</td></tr>
          <tr><td>3</td><td>Phó Hiệu trưởng</td><td>Cô Hoàng Thị Thanh Vân</td><td>Ban Giám hiệu đương nhiệm</td></tr>
          <tr><td>4</td><td>Bí thư Đoàn trường</td><td>Thầy Nguyễn Tuấn Tuyến</td><td>Ban Chấp hành Đoàn trường</td></tr>
          <tr><td>5</td><td>Phó Bí thư Đoàn trường</td><td>Cô Trần Thị Thùy Dương</td><td>Ban Chấp hành Đoàn trường</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <section id="danh-sach">
    <h2>4. Các Hoạt Động Phong Trào Tiêu Biểu &amp; “Học Sinh 3 Tốt”</h2>
    <h3>A. 4 mảng hoạt động chính (&lt;ul&gt;)</h3>
    <ul>
      <li><b>Văn hóa – Văn nghệ &amp; CLB:</b> CLB Âm nhạc và đội nhóm năng khiếu, góp mặt tại Gala Chung kết Liên hoan nghệ thuật <i>"Sóng Xanh"</i> tỉnh Tây Ninh lần thứ II (12/2026); hội thi văn nghệ, báo tường, sản phẩm sáng tạo chào mừng 20/11, 26/3.</li>
      <li><b>Tình nguyện vì cộng đồng &amp; An sinh xã hội:</b> Tiếp sức mùa thi (tuyển sinh 10 &amp; THPT); phối hợp Đoàn xã Tân Phú vệ sinh môi trường, hưởng ứng ngày ASEAN phòng, chống sốt xuất huyết, đền ơn đáp nghĩa.</li>
      <li><b>Khuyến học – Khuyến tài &amp; Hướng nghiệp:</b> Phối hợp Quỹ học bổng <i>Ánh Sáng Tân Hưng</i> và <i>Vietcombank</i>; tư vấn tuyển sinh, định hướng nghề nghiệp, kỹ năng sống cho khối 10, 11, 12.</li>
      <li><b>Học tập &amp; Rèn luyện kỹ năng:</b> Thi đua "Học tốt – Rèn luyện chăm", danh hiệu "Học sinh 3 tốt"; giải bóng đá, bóng chuyền, cầu lông và trải nghiệm truyền thống.</li>
    </ul>
    <h3>B. Tiêu chí xét danh hiệu “Học sinh 3 tốt” (&lt;ol&gt;)</h3>
    <ol>
      <li><b>Đạo đức tốt:</b> Rèn luyện tốt, tích cực hoạt động Đoàn – Hội.</li>
      <li><b>Học tập tốt:</b> Kết quả học tập cao, chủ động sáng tạo.</li>
      <li><b>Thể lực tốt:</b> Đạt chuẩn rèn luyện thể chất hoặc giải thể thao.</li>
    </ol>
  </section>

  <section id="dang-ky">
    <h2>5. Phiếu Đăng Ký Tham Gia Hoạt Động Đoàn (Form)</h2>
    <form id="registerForm">
      <fieldset>
        <legend>Thông tin đoàn viên / học sinh</legend>
        <div class="form-grid">
          <div class="form-group"><label class="field-label" for="hoten">Họ và tên:</label><input type="text" id="hoten" name="hoten" placeholder="Nhập họ và tên" required /></div>
          <div class="form-group"><label class="field-label" for="email">Email liên hệ:</label><input type="email" id="email" name="email" placeholder="example@gmail.com" required /></div>
          <div class="form-group"><label class="field-label" for="ngaysinh">Ngày sinh:</label><input type="date" id="ngaysinh" name="ngaysinh" /></div>
          <div class="form-group"><label class="field-label" for="lop">Lớp / Khối:</label><select id="lop" name="lop"><option value="10">Khối 10</option><option value="11">Khối 11</option><option value="12" selected>Khối 12</option></select></div>
        </div>
        <div class="form-group"><span class="field-label">Giới tính:</span><div class="inline-options"><label><input type="radio" name="gioitinh" value="nam" /> Nam</label><label><input type="radio" name="gioitinh" value="nu" checked /> Nữ</label></div></div>
        <div class="form-group"><span class="field-label">Hoạt động muốn tham gia:</span><div class="inline-options"><label><input type="checkbox" name="hd" value="vannghe" /> Văn nghệ / Sóng Xanh</label><label><input type="checkbox" name="hd" value="thethao" /> Bóng đá / Bóng chuyền / Cầu lông</label><label><input type="checkbox" name="hd" value="tinhnguyen" /> Tiếp sức mùa thi</label><label><input type="checkbox" name="hd" value="hocbong" /> Hướng nghiệp &amp; Học bổng</label></div></div>
        <div class="form-group"><label class="field-label" for="ghichu">Ghi chú / Đề xuất:</label><textarea id="ghichu" name="ghichu" rows="3" placeholder="Nhập lời nhắn hoặc câu hỏi..."></textarea></div>
        <div class="form-actions"><button type="submit">Gửi đăng ký</button><input type="reset" value="Nhập lại" /></div>
        <div class="form-msg" id="formMsg">Đăng ký thành công! Cảm ơn bạn đã gửi thông tin.</div>
      </fieldset>
    </form>
  </section>

  <section id="thu-vien-anh">
    <h2>6. Thư Viện Hình Ảnh (10 tư liệu)</h2>
    <p>Nhấn vào ảnh để phóng to. Lưu ý đổi <code>IMG_7067.heic</code> thành <code>IMG_7067.jpg</code> khi up lên GitHub.</p>
    <div class="gallery">
      <figure style="--g1:#0a2e5c;--g2:#1565c0">
        <div class="photo-slot">
          <img src="IMG_7407.jpeg" alt="Lễ Khai giảng năm học 2026 – 2027" />
          <div class="photo-fallback"><span class="photo-file">IMG_7407.jpeg</span><div class="photo-title">Lễ Khai giảng 2026 – 2027</div></div>
        </div>
        <figcaption>Lễ Khai giảng năm học 2026 – 2027</figcaption>
      </figure>
      <figure style="--g1:#9d174d;--g2:#f43f5e">
        <div class="photo-slot">
          <img src="IMG_7406.jpeg" alt="Ánh Sáng Tân Hưng" />
          <div class="photo-fallback"><span class="photo-file">IMG_7406.jpeg</span><div class="photo-title">Ánh Sáng Tân Hưng</div></div>
        </div>
        <figcaption>Hướng nghiệp &amp; Học bổng "Ánh Sáng Tân Hưng"</figcaption>
      </figure>
      <figure style="--g1:#065f46;--g2:#10b981">
        <div class="photo-slot">
          <img src="IMG_7403.jpeg" alt="Tuyên truyền pháp luật" />
          <div class="photo-fallback"><span class="photo-file">IMG_7403.jpeg</span><div class="photo-title">Tuyên truyền pháp luật</div></div>
        </div>
        <figcaption>Sinh hoạt tuyên truyền pháp luật tại sân trường</figcaption>
      </figure>
      <figure style="--g1:#1e3a8a;--g2:#06b6d4">
        <div class="photo-slot">
          <img src="IMG_7402.jpeg" alt="Chọn ngành nghề" />
          <div class="photo-fallback"><span class="photo-file">IMG_7402.jpeg</span><div class="photo-title">Chọn ngành nghề</div></div>
        </div>
        <figcaption>Tư vấn chọn ngành nghề trong kỷ nguyên số</figcaption>
      </figure>
      <figure style="--g1:#7c2d12;--g2:#f59e0b">
        <div class="photo-slot">
          <img src="IMG_7401.jpeg" alt="Giai Điệu Tuổi Hồng" />
          <div class="photo-fallback"><span class="photo-file">IMG_7401.jpeg</span><div class="photo-title">Giai Điệu Tuổi Hồng</div></div>
        </div>
        <figcaption>Văn nghệ "Giai Điệu Tuổi Hồng" 20/11</figcaption>
      </figure>
      <figure style="--g1:#1d4ed8;--g2:#38bdf8">
        <div class="photo-slot">
          <img src="IMG_7400.jpeg" alt="Tiếp sức mùa thi 2026" />
          <div class="photo-fallback"><span class="photo-file">IMG_7400.jpeg</span><div class="photo-title">Tiếp sức mùa thi 2026</div></div>
        </div>
        <figcaption>Chiến dịch Tiếp sức mùa thi 2026</figcaption>
      </figure>
      <figure style="--g1:#312e81;--g2:#6366f1">
        <div class="photo-slot">
          <img src="IMG_7399.jpeg" alt="Đại hội Đoàn trường" />
          <div class="photo-fallback"><span class="photo-file">IMG_7399.jpeg</span><div class="photo-title">Đại hội Đoàn trường</div></div>
        </div>
        <figcaption>Đại hội Đại biểu Đoàn trường</figcaption>
      </figure>
      <figure style="--g1:#14532d;--g2:#22c55e">
        <div class="photo-slot">
          <img src="IMG_7398.jpeg" alt="Sinh hoạt giao lưu" />
          <div class="photo-fallback"><span class="photo-file">IMG_7398.jpeg</span><div class="photo-title">Sinh hoạt giao lưu</div></div>
        </div>
        <figcaption>Sinh hoạt giao lưu cùng lực lượng vũ trang</figcaption>
      </figure>
      <figure style="--g1:#0f172a;--g2:#475569">
        <div class="photo-slot">
          <img src="IMG_7067.jpg" alt="Lưu niệm tập thể lớp" />
          <div class="photo-fallback"><span class="photo-file">IMG_7067.jpg</span><div class="photo-title">Lưu niệm tập thể lớp</div></div>
        </div>
        <figcaption>Lưu niệm tập thể lớp &amp; khen thưởng</figcaption>
      </figure>
      <figure style="--g1:#991b1b;--g2:#ef4444">
        <div class="photo-slot">
          <img src="IMG_6111.jpeg" alt="Hội thao kéo co" />
          <div class="photo-fallback"><span class="photo-file">IMG_6111.jpeg</span><div class="photo-title">Hội thao kéo co</div></div>
        </div>
        <figcaption>Hội thao kéo co tại sân trường</figcaption>
      </figure>
    </div>
  </section>

  <section id="nhung-trang">
    <h2>7. Nhúng Cổng Thông Tin Nhà Trường (Iframe)</h2>
    <p>Khung <code>&lt;iframe&gt;</code> liên kết tới <a href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">http://thptleduan.giaoductayninh.vn/</a>.</p>
    <div class="iframe-container"><iframe src="http://thptleduan.giaoductayninh.vn/" title="Cổng thông tin Trường THPT Lê Duẩn"></iframe></div>
    <p class="note">* Nếu khung bị chặn trên GitHub Pages do khác giao thức HTTPS/HTTP, bấm nút <b>Cổng thông tin trường ↗</b> ở thanh menu.</p>
  </section>
</main>

<div class="lightbox" id="lightbox" role="dialog" aria-modal="true" aria-label="Xem ảnh phóng to">
  <button class="lightbox-close" id="lightboxClose" aria-label="Đóng">&times;</button>
  <img id="lightboxImg" src="" alt="Ảnh phóng to" />
</div>

<footer>
  <p>&copy; 2026 Trường THPT Lê Duẩn – Ấp Tân Tây, xã Tân Phú, Tây Ninh · MST: 3900831820 · ĐT: 066 3753 348</p>
  <p>Trang chính thức: <a href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">http://thptleduan.giaoductayninh.vn/</a></p>
</footer>

<script>
const registerForm = document.getElementById("registerForm");
const formMsg = document.getElementById("formMsg");
registerForm.addEventListener("submit", function (e) { e.preventDefault(); formMsg.style.display = "block"; });
registerForm.addEventListener("reset", function () { formMsg.style.display = "none"; });

document.querySelectorAll(".photo-slot img").forEach(function (img) {
  const slot = img.closest(".photo-slot");
  img.addEventListener("error", function () {
    if (slot) slot.classList.add("missing");
  });
});

const lightbox = document.getElementById("lightbox");
const lightboxImg = document.getElementById("lightboxImg");
document.querySelectorAll(".gallery figure").forEach(function (fig) {
  fig.addEventListener("click", function () {
    const slot = fig.querySelector(".photo-slot");
    const img = fig.querySelector("img");
    if (slot && !slot.classList.contains("missing") && img && img.complete && img.naturalWidth > 0) {
      lightboxImg.src = img.currentSrc || img.src;
      lightboxImg.style.display = "block";
    } else {
      lightboxImg.style.display = "none";
    }
    lightbox.classList.add("active");
  });
});
function closeLightbox() { lightbox.classList.remove("active"); lightboxImg.src = ""; }
document.getElementById("lightboxClose").addEventListener("click", closeLightbox);
lightbox.addEventListener("click", function (e) { if (e.target === lightbox) closeLightbox(); });
document.addEventListener("keydown", function (e) { if (e.key === "Escape") closeLightbox(); });
</script>
</body>
</html>
