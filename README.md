# CardTrade VN — Sàn giao dịch thẻ bài P2P

> *Nơi mua bán, trao đổi và định giá thẻ bài (Pokemon, Yu-Gi-Oh!, ...) minh bạch và an toàn nhất Việt Nam.*

<p align="center">
  <img src="./assets/teaser.png" alt="CardTrade VN — Gom tất cả về một nơi" width="480">
</p>

---

## 1. Ý tưởng cốt lõi

Thị trường thẻ bài sưu tầm ở Việt Nam hiện đang **phân mảnh và thiếu niềm tin**. Người chơi phải nhảy qua nhiều nơi khác nhau để hoàn tất một giao dịch:

- Tìm hàng và rao bán → trên trang cá nhân hoặc các **Facebook Group**.
- Kiểm tra giá thị trường → phải mở các **app nước ngoài**.
- Kiểm tra hàng thật/giả (check legit) → phải **giao dịch trực tiếp**.
- Xây uy tín → để lại **feedback rải rác** trên group hoặc trang cá nhân, dễ trôi và khó tra cứu.

**CardTrade VN gom tất cả về một chỗ.** Ứng dụng KHÔNG phải là người bán — nó là **nền tảng trung gian kết nối P2P** giữa những người mua và người bán, giúp họ tìm nhau, xây uy tín và giao dịch thuận tiện hơn.

Nói ngắn gọn: *một Facebook Group phiên bản gọn gàng, tập trung, có hồ sơ uy tín rõ ràng và tìm kiếm dễ hơn.*

---

## 2. Điểm khác biệt so với Facebook Group

| Trên Facebook Group | Trên CardTrade VN |
|---|---|
| Tin đăng trôi nhanh, khó tìm lại | Tìm kiếm & lọc theo game / set / độ hiếm / giá |
| Feedback rải rác, dễ mất | Feedback gom về **một profile** cố định |
| Không phân biệt người bán nghiêm túc và spam | Phí đăng bán lọc ra người bán nghiêm túc |
| Thông tin card lộn xộn, viết tự do | Dữ liệu card có cấu trúc, chuẩn hóa |
| Phải mở app nước ngoài để xem giá | **Biểu đồ giá & lịch sử giao dịch** ngay trong app (như SNKRDUNK/Collectr) |

---

## 3. Người dùng mục tiêu

- **Người mua / sưu tầm** — tìm đúng card, đúng tình trạng, giá hợp lý.
- **Người bán / trader** — bán nhanh, tiếp cận nhiều người mua hơn, xây uy tín.
- **Nhà đầu tư / flipper** — mua giữ chờ lên giá; cần dữ liệu giá tham khảo.

---

## 4. Mô hình vận hành & doanh thu

Nền tảng **không giữ tiền hàng, không xử lý thanh toán giữa hai bên** ở giai đoạn đầu — người mua và người bán tự giao dịch với nhau (như trên Facebook). Điều này giúp ứng dụng nhẹ gánh vận hành và pháp lý.

Nguồn thu duy nhất ở giai đoạn đầu: **phí người bán**.

- **Giai đoạn seed:** phí đăng bán = **0đ** để hút người dùng.
- **Khi đã đủ đông:** bật phí **10.000đ / tháng** cho người bán để được đăng bán và có profile nhận feedback.
- Người mua: **luôn miễn phí**.

> **Lưu ý chiến lược:** Giai đoạn seed chưa có doanh thu. Cần chuẩn bị tâm lý & ngân sách nuôi app vài tháng cho tới khi đủ đông để bật phí. Ưu tiên số một giai đoạn này là **có người dùng và có hàng đăng lên**, mọi thứ khác tính sau.

---

## 5. Tính năng

### 5.1. MVP — làm trước (bắt buộc để ra mắt)

- Đăng ký / đăng nhập (số điện thoại hoặc Google/Facebook login).
- Đăng tin bán: ảnh thật, tên card, game, set, độ hiếm, tình trạng (NM/LP/MP/HP), giá, mô tả.
- Tìm kiếm & lọc theo game / tên / set / độ hiếm / giá.
- Trang chi tiết tin đăng + nút liên hệ người bán (chat trong app, hoặc hiện Zalo/Facebook/SĐT).
- Trang profile người bán: gom tin đang bán + feedback + số giao dịch.
- Hệ thống feedback / đánh giá (chỉ tài khoản đã xác thực SĐT mới để lại được, tránh nick ảo).
- Danh mục game/set cố định để người bán **chọn** thay vì gõ tay (giữ dữ liệu sạch).

### 5.2. Giai đoạn sau (không làm bây giờ)

- Thu phí người bán 10.000đ/tháng + cổng thanh toán (MoMo, ZaloPay, VNPay).
- **Biểu đồ giá & lịch sử giao dịch** (xem chi tiết mục 5.4).
- Fetch số liệu thống kê giá từ các nguồn nước ngoài (gọi định kỳ, lưu lại, xem điều khoản nguồn trước khi làm).
- Đấu giá (auction) cho card hiếm.
- Trao đổi card đổi card (trade).

### 5.3. Tầm nhìn xa (nếu dự án thành công)

- Escrow (giữ tiền đảm bảo giao dịch).
- Check legit qua kho trung gian cho card giá trị cao.
- Hợp tác dịch vụ grading (PSA/BGS/CGC).
- Marketplace phụ kiện, cộng đồng/diễn đàn trong app.

### 5.4. Biểu đồ giá & giao dịch (lấy cảm hứng từ SNKRDUNK và Collectr)

Đây là tính năng tạo khác biệt lớn nhất so với Facebook Group — biến app từ "chợ đăng tin" thành "nơi vừa mua bán vừa tra cứu giá trị". Chia thành ba lớp:

**a) Biểu đồ giá theo từng card (kiểu SNKRDUNK)**
- Mỗi card có một trang riêng hiển thị **biểu đồ biến động giá theo thời gian** (như biểu đồ chứng khoán).
- Chọn khoảng thời gian: 1 ngày / 7 ngày / 1 tháng / 3 tháng / 6 tháng / tất cả.
- Kèm **lịch sử giao dịch gần đây** của card đó (giá bao nhiêu, khi nào) — minh bạch, giúp người mua/bán định giá.

**b) Bảng xu hướng thị trường (kiểu SNKRDUNK Top-100)**
- Danh sách card **giao dịch nhiều nhất / tăng giá mạnh nhất / giảm mạnh nhất** trong 30 ngày.
- Giúp người dùng nắm nhịp thị trường và tăng thời gian ở lại app.

**c) Theo dõi bộ sưu tập kiểu danh mục đầu tư (kiểu Collectr)**
- Người dùng thêm card mình đang sở hữu vào "bộ sưu tập".
- App tính **tổng giá trị bộ sưu tập theo thời gian**, lãi/lỗ, card tăng/giảm mạnh nhất.
- Đây là tính năng giữ chân người dùng rất mạnh, kể cả người *không* mua bán.

**Nguồn dữ liệu cho biểu đồ (điểm cốt lõi cần hiểu rõ):**
1. **Ưu tiên: giao dịch thật hoàn tất trên chính app** — càng nhiều giao dịch, dữ liệu càng chuẩn và độc quyền. Đây là tài sản dài hạn không ai sao chép được.
2. **Bổ sung ban đầu: dữ liệu tham khảo từ nguồn ngoài** (SNKRDUNK, Collectr, PriceCharting, TCGPlayer...) khi app chưa có đủ giao dịch — nhưng **phải kiểm tra API chính thức & điều khoản của họ trước** (nhiều nguồn cấm crawl).

> **Lưu ý quan trọng về thứ tự:** Ở giai đoạn seed, app **chưa có giao dịch** nên chưa có dữ liệu để vẽ biểu đồ giá nội bộ. Vì vậy đây là **tính năng Giai đoạn 2**, không phải MVP. Giai đoạn đầu cần tập trung tích lũy dữ liệu giao dịch trước (hoặc dùng tạm dữ liệu tham khảo ngoài), rồi mới bật biểu đồ khi đã đủ "chất liệu".

---

## 6. Kiến trúc kỹ thuật

Thiết kế **tách Backend và Frontend riêng** ngay từ đầu, vì cả web, admin panel và app mobile (sau này) sẽ cùng gọi về **một backend duy nhất**. Viết logic một lần, dùng cho tất cả.

```
                  ┌─────────────────┐
                  │    DATABASE     │
                  │  (PostgreSQL)   │
                  └────────▲────────┘
                           │
                  ┌────────┴────────┐
                  │   BACKEND API   │  ← toàn bộ logic ở đây
                  │  (Spring Boot)  │
                  └──▲────▲──────▲──┘
                     │    │      │
        ┌────────────┘    │      └────────────┐
        │                 │                   │
 ┌──────┴──────┐  ┌───────┴──────┐   ┌────────┴───────┐
 │  Web người  │  │ Admin Panel  │   │  App Mobile    │
 │    dùng     │  │   (cho admin)│   │  (sau này)     │
 │  React+TS   │  │  React+TS    │   │ (React Native) │
 │  +Tailwind  │  │  +Tailwind   │   │                │
 └─────────────┘  └──────────────┘   └────────────────┘
```

### Tech stack

| Thành phần | Công nghệ | Ghi chú |
|---|---|---|
| **Backend (API)** | **Spring Boot** (Java 21+) | Trái tim hệ thống, expose REST API. Thế mạnh sẵn có + hợp gu DDD/tách tầng |
| **Database** | PostgreSQL + Spring Data JPA | Dữ liệu có cấu trúc rõ ràng |
| **Web người dùng** | React + TypeScript + Tailwind CSS | Xem ghi chú SEO bên dưới |
| **Admin panel** | React + TypeScript + Tailwind CSS | Cùng stack với web, cắm vào cùng API |
| **Biểu đồ (chart)** | Recharts hoặc Chart.js | Vẽ biểu đồ giá & giao dịch (mục 5.4) |
| **Mobile (sau)** | React Native | Tái dùng kiến thức React từ web |
| **Xác thực** | JWT | Stateless — dùng chung cho cả web & mobile |
| **Lưu ảnh** | Cloudflare R2 (hoặc S3) | DB chỉ giữ link ảnh, không nhét ảnh vào DB |
| **API docs** | springdoc (Swagger UI) | Tự sinh tài liệu + test API |
| **Host giai đoạn đầu** | Máy nhà + Cloudflare Tunnel | Tiết kiệm; xem là tạm thời |
| **Tổ chức code** | Monorepo | api / web / admin / mobile trong một repo |

> **Ghi chú về SEO cho web:** React + TypeScript + Tailwind là stack tốt và thống nhất giữa web/admin/mobile. Nhưng React thuần (dạng SPA, ví dụ dựng bằng Vite) **yếu về SEO** — Google khó index, mất kênh kéo người dùng miễn phí qua tìm kiếm mà kế hoạch đang dựa vào. Hai cách xử lý:
> - **Khuyến nghị:** dùng **Next.js** cho phần *web người dùng* — bản chất nó vẫn là React + TypeScript + Tailwind (không phải công nghệ khác), chỉ thêm khả năng render phía server để SEO tốt. Admin panel thì React thuần (Vite) là đủ vì không cần SEO.
> - Hoặc chấp nhận React thuần cho cả hai nếu ba xác định kéo người dùng chủ yếu qua Facebook Group/cộng đồng thay vì Google. Đây là đánh đổi có ý thức, không sai — chỉ cần ba biết mình đang chọn gì.

### Nguyên tắc kiến trúc (để sau này dễ mở rộng mà không cần làm gì thêm bây giờ)

- Backend **stateless** (JWT) → sau này nhân nhiều server song song chỉ là "copy thêm".
- Database **tách riêng**, không chung máy với backend.
- Ảnh để **dịch vụ lưu trữ ngoài**, không để máy nhà phục vụ.
- Đóng gói **Docker** từ đầu → dễ chuyển từ máy nhà lên cloud sau này.

> **Triết lý:** *Thiết kế để CÓ THỂ mở rộng, nhưng đừng XÂY SẴN sự mở rộng.* Giai đoạn đầu chưa cần distributed system — 99% dự án chết vì không có người dùng, không phải vì quá đông.

### Tổ chức backend theo module nghiệp vụ (gu DDD)

```
src/main/java/.../
├── user/          → domain, repository, service, controller
├── listing/       → domain, repository, service, controller
├── feedback/      → domain, repository, service, controller
├── pricing/       → card, transaction, price-history, collection (biểu đồ giá) — Giai đoạn 2
└── shared/        → cấu hình chung, tiện ích dùng chung
```

> Giữ tinh thần DDD (tách tầng vừa đủ sạch), nhưng **liều lượng hợp quy mô** — nghiệp vụ giai đoạn đầu còn đơn giản, đừng over-engineer. Ưu tiên vẫn là ra mắt.

### Ghi chú về nỗi lo "Spring Boot nặng RAM"

- Giới hạn heap JVM (vd `-Xmx384m`).
- Chỉ thêm dependency thật sự cần.
- Dùng Java 21+ (GC đời mới tiết kiệm hơn).
- Nếu muốn nhẹ tối đa về sau: cân nhắc GraalVM Native Image.
- Máy 8GB RAM trở lên: chạy thoải mái.

---

## 7. Mô hình dữ liệu tối thiểu

**User** — id, tên, SĐT, email, ảnh đại diện, link liên hệ (Zalo/FB), ngày tạo, trạng thái trả phí (miễn phí / đã đóng + ngày hết hạn).

**Listing** (tin đăng) — id, id người bán, tên card, game, set, độ hiếm, tình trạng, giá, mô tả, danh sách ảnh, trạng thái (đang bán / đã bán / ẩn), ngày đăng.

**Feedback** — id, id người được đánh giá, id người đánh giá, số sao, nội dung, ngày tạo.

**Category / Game** — danh mục game và set cố định để người bán chọn (giữ dữ liệu chuẩn, tìm kiếm chính xác).

**Card** (danh mục card chuẩn hóa — phục vụ biểu đồ) — id, tên, game, set, độ hiếm, mã số card. Đây là "danh tính" của một card để gom mọi tin đăng và mọi giao dịch của cùng một card về một chỗ mà vẽ biểu đồ.

**Transaction** (giao dịch — nguồn dữ liệu cho biểu đồ) — id, id card, id người mua, id người bán, giá, tình trạng card, ngày giao dịch. *Đây là bảng quan trọng nhất cho tính năng biểu đồ.*

**PriceHistory** (giá tham khảo theo thời gian) — id, id card, tình trạng, giá, nguồn (nội bộ / tên nguồn ngoài), ngày. Dùng lưu điểm giá để vẽ biểu đồ, gồm cả dữ liệu tham khảo từ nguồn ngoài.

**CollectionItem** (card trong bộ sưu tập của người dùng — kiểu Collectr) — id, id người dùng, id card, tình trạng, số lượng, giá mua vào (để tính lãi/lỗ), ngày thêm.

---

## 8. Lộ trình phát triển

### Giai đoạn 1 — Seed (mục tiêu: có người dùng)
- Ra mắt web với tính năng MVP, phí **0đ**.
- Tập trung 100% kéo người dùng: **mời admin group & người bán uy tín sẵn có** lên app đầu tiên (họ mang theo cả tệp người dùng và sự tin tưởng).

### Giai đoạn 2 — Khi đã đông
- Bật phí **10.000đ/tháng** + cổng thanh toán.
- **Biểu đồ giá & lịch sử giao dịch theo từng card** (kiểu SNKRDUNK) — dựa trên dữ liệu giao dịch đã tích lũy.
- **Bảng xu hướng thị trường** (top giao dịch / tăng / giảm mạnh).
- **Theo dõi bộ sưu tập kiểu danh mục đầu tư** (kiểu Collectr).
- Fetch dữ liệu giá tham khảo từ nguồn nước ngoài (bổ trợ khi dữ liệu nội bộ còn ít).
- Ra mắt admin panel hoàn chỉnh.

### Giai đoạn 3 — Mở rộng (nếu thành công)
- App mobile (React Native).
- Escrow, check legit, đấu giá, grading.

---

## 9. Thứ tự bắt tay code

1. Dựng backend Spring Boot + kết nối PostgreSQL.
2. Làm đăng ký / đăng nhập (JWT).
3. API cho Listing (đăng tin, danh sách, tìm kiếm/lọc, chi tiết).
4. API Feedback + profile người bán.
5. Test bằng Postman, gắn Swagger (springdoc).
6. Làm web (React + TypeScript + Tailwind, hoặc Next.js nếu ưu tiên SEO) gọi vào API.
7. Làm admin panel (nhanh — cùng stack React, chỉ cắm vào API sẵn có).
8. *(Sau)* Chức năng thu phí + cổng thanh toán.
9. *(Sau)* Tính năng biểu đồ giá & giao dịch (khi đã có dữ liệu giao dịch tích lũy).
10. *(Sau)* App mobile.

> **Backend là trái tim — làm chắc nó trước, mọi client khác chỉ là cắm vào.**

---

## 10. Rủi ro cần lưu ý

- **Con gà - quả trứng:** không có người bán thì không có người mua và ngược lại → cần seed người bán uy tín trước.
- **Chưa có doanh thu giai đoạn seed** → chuẩn bị ngân sách nuôi app.
- **Host máy nhà có giới hạn:** cần bật 24/7, phụ thuộc đường truyền & IP nhà mạng, cần chú ý bảo mật → xem là giải pháp tạm thời.
- **Feedback khống:** ràng buộc chỉ tài khoản xác thực mới đánh giá được.
- **Cạnh tranh thói quen "giao dịch chùa" miễn phí trên Facebook** → phải chứng minh giá trị (tập trung, uy tín, dễ tìm) đủ lớn.
- **Nguồn dữ liệu nước ngoài:** kiểm tra API chính thức & điều khoản trước khi fetch, tránh bị chặn hoặc vướng pháp lý.
