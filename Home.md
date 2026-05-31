# 🅿️ Smart Parking Application (SPA) - Wiki

<div align="center">

![SPA Logo](https://via.placeholder.com/200x200/2196F3/FFFFFF?text=SPA+Parking)

**Ứng dụng Đỗ xe Thông minh cho Thành phố Hồ Chí Minh**

[![React Native](https://img.shields.io/badge/React%20Native-0.81-61DAFB?logo=react)](https://reactnative.dev/)
[![NestJS](https://img.shields.io/badge/NestJS-10-E0234E?logo=nestjs)](https://nestjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql)](https://www.postgresql.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript)](https://www.typescriptlang.org/)

</div>

---

## 📚 Mục lục

### 🎯 Product & Planning
- **[Tính năng MVP](MVP-Features)** - Ma trận Tác động - Nỗ lực & Roadmap
- **[User Flows](User-Flows)** - Biểu đồ luồng người dùng chi tiết
- **[Features Overview](Features-Overview)** - Tổng quan tính năng hệ thống

### 🏗️ Architecture & Design
- **[Technical Architecture](Technical-Architecture)** - Kiến trúc hệ thống
- **[Database Schema](Database-Schema)** - Sơ đồ cơ sở dữ liệu
- **[API Documentation](API-Documentation)** - Tài liệu API endpoints

---

## 🎯 Tổng quan Dự án (Project Overview)

**Tên dự án:** Smart Parking Application (SPA Mobile)  
**Slogan:** *"Đỗ xe thông minh, hành trình thảnh thơi"*  

### Mục đích (Purpose)
Xây dựng một nền tảng ứng dụng di động kết nối người lái xe với các bãi đỗ xe trên toàn thành phố. Giúp giải quyết bài toán khó khăn trong việc tìm kiếm bãi đỗ xe trống, giảm thiểu ùn tắc giao thông, và mang lại trải nghiệm thanh toán không tiền mặt mượt mà, tiện lợi.

### Mục tiêu (Objectives)
- **Cho người dùng (Tài xế):** Tìm kiếm và đặt chỗ đỗ xe nhanh chóng dưới 1 phút. Cung cấp thông tin giá cả minh bạch và thanh toán tiện lợi qua các ví điện tử.
- **Cho chủ bãi đỗ:** Tối ưu hoá công suất sử dụng bãi đỗ, quản lý doanh thu tự động và minh bạch thông qua hệ thống quản lý.
- **Về mặt kỹ thuật:** Xây dựng hệ thống backend chịu tải cao với NestJS, app mobile mượt mà với React Native, đảm bảo tính bảo mật và khả năng mở rộng.

### Vấn đề giải quyết

Tại các siêu đô thị như TP.HCM, với lượng phương tiện cá nhân đăng ký lên đến **8 triệu xe** (trong đó có khoảng 2 triệu ô tô), bài toán đỗ xe đang trở thành một trong những điểm nghẽn nghiêm trọng nhất của hạ tầng giao thông:

❌ **Lãng phí thời gian:** Người dùng thường phải mất **15-20 phút** để tìm chỗ đỗ  
❌ **Thiếu thông tin:** Không biết trước giá, số chỗ trống, giờ hoạt động  
❌ **Thanh toán thủ công:** Chỉ nhận tiền mặt, không minh bạch  
❌ **Khó quản lý:** Chủ bãi không tối ưu hóa công suất

### Giải pháp SPA

✅ **Tìm kiếm thông minh:** GPS + bộ lọc giúp tìm bãi đỗ phù hợp trong vài giây  
✅ **Đặt chỗ trước:** Đảm bảo có chỗ đỗ khi đến, tiết kiệm thời gian  
✅ **Thanh toán điện tử:** Ví điện tử tích hợp, tự động trừ tiền  
✅ **Minh bạch:** Biết trước giá, thời gian, vị trí chính xác  
✅ **Tích hợp IoT/AI:** Camera AI nhận diện biển số, tự động check-in (tương lai)

---

## 📊 Nghiên cứu thị trường (Market Research)

### 1. Phân tích sản phẩm tương tự

Dưới đây là bảng phân tích 5 ứng dụng/sản phẩm có tính năng tương tự trên thị trường (tập trung vào thị trường Việt Nam và ứng dụng phổ biến).

| Tiêu chí | MyParking | iParking | VETC (Tính năng gửi xe) | Eparking | Parkopedia |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tìm kiếm bãi đỗ** | Tốt (Mạng lưới Viettel) | Khá (Tập trung Hà Nội) | Cơ bản | Khá | Rất tốt (Toàn cầu) |
| **Đặt chỗ trước** | Không hỗ trợ rõ ràng | Có | Không | Có | Chỉ thông tin, ít đặt chỗ ở VN |
| **Thanh toán Online** | ViettelPay, Bank | Thẻ cào, Bank | Ví VETC | Momo, Bank | Tùy bãi (nước ngoài) |
| **Nhận diện biển số (ALPR)** | Không có tích hợp app | Có ở một số bãi | Tích hợp sâu RFID | Nhận diện tự động | Không |
| **UX/UI** | Cũ, hơi phức tạp | Khá cũ | Hiện đại nhưng nhồi nhét | Hiện đại | Mang tính thông tin nhiều hơn |
| **Đối tượng** | Đa dạng | Ô tô | Xe ô tô đã dán Etag | Ô tô / Xe máy | Ô tô (Quốc tế) |

### 2. Cơ hội và Khoảng trống thị trường (Market Gap)

Từ bảng phân tích trên, dự án **Smart Parking Application (SPA Mobile)** nhận thấy các cơ hội và khoảng trống sau:

1. **UX/UI Trải nghiệm người dùng:** Đa số các app hiện tại (trừ một số app mới) có giao diện khá cũ, khó thao tác khi đang lái xe. Cơ hội cho SPA là tạo ra giao diện tối giản, **Dark Mode** hiện đại, luồng đặt chỗ (book) cực kỳ nhanh chỉ với 2-3 chạm.

2. **Hệ sinh thái Thanh toán đa dạng:** Thay vì ép người dùng dùng một ví cụ thể, SPA sẽ mở rộng tích hợp trực tiếp **Momo, ZaloPay, VNPay** và thẻ tín dụng, tạo sự tiện lợi tối đa.

3. **Đánh giá và Review thực tế:** Thiếu hụt hệ thống review chất lượng bãi đỗ (có bóng râm không, bảo vệ có nhiệt tình không, an ninh không). SPA sẽ đưa hệ thống Review vào để tăng độ tin cậy.

4. **Tích hợp linh hoạt với phần cứng:** Thay vì yêu cầu thay toàn bộ phần cứng bãi đỗ, SPA có thể cung cấp ứng dụng cho nhân viên bãi đỗ (Staff App) để quản lý mã QR, giúp bãi đỗ nhỏ lẻ cũng có thể tham gia hệ thống dễ dàng (mô hình Uber cho bãi đỗ xe).

---

## 💼 Business Model Canvas

Dưới đây là Mô hình kinh doanh của **Smart Parking Application (SPA Mobile)** được trình bày dưới dạng bảng:

| 🤝 **Key Partners** (Đối tác chính) | ⚙️ **Key Activities** (Hoạt động chính) | 🎁 **Value Propositions** (Giá trị cốt lõi) | ❤️ **Customer Relationships** (Quan hệ KH) | 🎯 **Customer Segments** (Phân khúc KH) |
| :--- | :--- | :--- | :--- | :--- |
| - Chủ bãi đỗ xe (tư nhân, tòa nhà, TTTM)<br>- Cổng thanh toán (Momo, VNPay, ZaloPay)<br>- Đơn vị cung cấp bản đồ (Google Maps / Mapbox)<br>- Đơn vị cung cấp thiết bị IoT/Camera (nếu mở rộng) | - Phát triển & Bảo trì nền tảng App/Web<br>- Xây dựng mạng lưới bãi đỗ (Sales/Marketing)<br>- Hỗ trợ khách hàng và xử lý sự cố<br>- Quản lý giao dịch thanh toán | **Dành cho Tài xế:**<br>- Tìm chỗ đỗ nhanh, tiết kiệm thời gian.<br>- Minh bạch giá cả, không sợ chặt chém.<br>- Thanh toán không tiền mặt tiện lợi.<br><br>**Dành cho Chủ bãi:**<br>- Tăng công suất lấp đầy bãi.<br>- Quản lý doanh thu tự động, chống thất thoát.<br>- Tiết kiệm chi phí nhân sự. | - Hỗ trợ qua App (Chat/Hotline 24/7)<br>- Tự động hóa trải nghiệm (Self-service)<br>- Chương trình thành viên, ưu đãi tích điểm (Loyalty)<br>- Hệ thống Đánh giá & Phản hồi | - **Tài xế:** Người sở hữu ô tô cá nhân ở các thành phố lớn (Hà Nội, TP.HCM), nhân viên văn phòng cần gửi xe theo tháng/ngày.<br>- **Chủ bãi đỗ:** Các bãi đỗ tự phát, bãi đỗ bệnh viện, trường học, chung cư, TTTM muốn số hóa quản lý. |
| | 💎 **Key Resources** (Nguồn lực chính) | | 🌍 **Channels** (Kênh phân phối) | |
| | - Nền tảng công nghệ (App Mobile, Backend Server)<br>- Dữ liệu bản đồ & bãi đỗ (Database)<br>- Đội ngũ Kỹ sư phần mềm & Sales | | - Chợ ứng dụng (App Store, Google Play)<br>- Mạng xã hội (Facebook, TikTok Ads)<br>- Tiếp thị trực tiếp (B2B cho chủ bãi đỗ)<br>- SEO / Website | |
| 💰 **Cost Structure** (Cấu trúc chi phí) | | | | 💵 **Revenue Streams** (Dòng doanh thu) |
| - Chi phí server, cloud (AWS, Google Maps API)<br>- Lương nhân sự (Dev, Sales, CSKH)<br>- Chi phí Marketing & Khuyến mãi (User Acquisition)<br>- Phí giao dịch của cổng thanh toán | | | | - **Phí hoa hồng (Commission):** Chiết khấu % trên mỗi giao dịch đặt chỗ thành công.<br>- **Gói đăng ký (Subscription):** Bán gói phần mềm quản lý cho Chủ bãi đỗ (SaaS).<br>- **Quảng cáo (Ads):** Hiển thị quảng cáo các dịch vụ chăm sóc xe trên App. |

---

## 🎨 Tính năng Chính

### 🔐 1. Xác thực & Bảo mật
- Đăng ký / Đăng nhập email & password
- JWT Access Token (30 phút) + Refresh Token (7 ngày)
- Guest Mode: xem danh sách không cần đăng nhập

### 📍 2. Tìm kiếm & Khám phá
- **GPS-based Search:** Tìm bãi đỗ gần nhất (Haversine formula)
- **Filters:** Lọc theo giá, loại xe, khoảng cách, giờ mở cửa
- **Interactive Map:** Bản đồ với markers bãi đỗ (react-native-maps)
- **List View:** Danh sách chi tiết với hình ảnh

### 🎫 3. Đặt chỗ & Phiên gửi xe
- **Chọn slot:** Xem sơ đồ bãi đỗ, chọn vị trí cụ thể
- **Check-in/Check-out:** Quét QR code tại cổng
- **Real-time Status:** Cập nhật trạng thái slot theo thời gian thực
- **Pessimistic Locking:** Tránh race condition khi đặt chỗ

### 💰 4. Ví điện tử & Thanh toán
- **Top-up:** Nạp tiền qua VietQR, Momo, Thẻ ATM
- **Auto-payment:** Tự động trừ tiền khi check-out
- **Transaction History:** Lịch sử giao dịch chi tiết
- **E-Receipt:** Hóa đơn điện tử qua email

### 🚗 5. Tiện ích bổ sung
- **Find My Car:** Lưu vị trí đỗ xe (GPS + ảnh + ghi chú)
- **Favorites:** Lưu bãi đỗ yêu thích
- **Push Notifications:** Nhắc nhở thời gian gửi xe, vị trí
- **History & Bookmarks:** Xem lịch sử và danh sách yêu thích

---

## 🏗️ Tech Stack

### Frontend (Mobile App)
```
React Native (Expo SDK 54)
├── Navigation: Expo Router (file-based)
├── State: React Context (Auth, Wallet, Booking)
├── Maps: react-native-maps (Mapbox GL)
├── Storage: AsyncStorage
├── HTTP: Axios + Auto-refresh interceptor
└── Testing: Jest + React Native Testing Library
```

### Backend (API Server)
```
NestJS 10 (Express Platform)
├── Database: PostgreSQL 16 + TypeORM 0.3
├── Auth: Passport.js (Local + JWT + Refresh)
├── Validation: class-validator + class-transformer
├── Docs: Swagger / OpenAPI
└── Deployment: Render.com (free tier)
```

### Infrastructure
```
├── Version Control: GitHub (Monorepo - Polyrepo hybrid)
├── CI/CD: GitHub Actions + SonarCloud
├── Mobile Build: Expo EAS (iOS + Android)
└── Cloud Services: Google Maps API, Firebase Cloud Messaging
```

---

## 👥 Team Members

| STT | Tên | MSSV | Vai trò | Hoàn thành |
|-----|-----|------|---------|------------|
| 1 | Mai Huy Hiệp | 2211045 | Kiến trúc hệ thống, User flow | 100% |
| 2 | Võ Thành Long | 2211913 | Frontend, Bảo mật, Database | 100% |
| 3 | Ngô Hoàng Hải | 2210888 | Backend, Testing, Database | 100% |
| 4 | Lê Thị Thu Thuỷ | 2213379 | Backend, Báo cáo, Survey analysis | 100% |
| 5 | Trần Ngọc Hà | 2210850 | Frontend, Báo cáo, Testing | 100% |

**Giảng viên hướng dẫn:** Th.s Hoàng Lê Hải Thanh  
**Nhóm thực hiện:** L01 Smart Parking App

---

## 📊 Project Timeline

### Phase 1-2: Core Infrastructure (Tuần 1-2)
✅ Authentication (Email/Password, JWT)  
✅ Guest Mode  
✅ Parking Search (List View)  
✅ Parking Details  
✅ Database seeding (50 locations TP.HCM)

### Phase 3-4: Transactional Features (Tuần 3-4)
✅ Wallet Module  
✅ Session Management (Check-in/out)  
✅ Booking Flow với Pessimistic Locking  
✅ Transaction History

### Phase 5-6: UX Enhancement (Tuần 5-6)
✅ GPS-based Search (Haversine)  
✅ Interactive Map với markers  
✅ Filters & Advanced Search  
✅ Favorites Management

### Phase 7-8: Polish & Deploy (Tuần 7-8)
✅ Push Notifications  
✅ UI/UX Polish  
✅ Mobile Deployment (Expo EAS)  
✅ Testing & Bug Fixes

---

## 🎯 Key Metrics

### Code Quality
- **Backend Coverage:** 81.57% (Statement)  
- **Frontend Coverage:** ~70% (Components)  
- **SonarCloud Quality Gate:** Passed ✅

### Performance
- **API Response Time:** < 200ms (avg)  
- **Map Rendering:** < 1s (100 markers)  
- **App Size:** < 50MB (.apk)

### User Analytics (Firebase)
- **App Open Rate:** Tracked  
- **Booking Conversion:** create_booking / view_parking_detail  
- **Payment Success Rate:** payment_success / (payment_success + payment_failed)

---

## 🔗 Quick Links

### Repositories
- **Frontend:** [SPA.Frontend](https://github.com/SPA-L01/SPA.Frontend)
- **Backend:** [SPA.Backend](https://github.com/SPA-L01/SPA.Backend)

### Documentation
- **API Base URL:** `http://localhost:3000/api/v1`
- **Swagger UI:** `/api/v1/docs`
- **Database ERD:** [View on dbdiagram.io](https://dbdiagram.io/)

### Resources
- **Figma Design:** (link nếu có)
- **Google Drive:** [Tài liệu dự án](https://drive.google.com/)
- **Demo Video:** (link nếu có)

---

## 📖 How to Use This Wiki

### Cho Product Managers / Designers
1. Đọc [MVP Features](MVP-Features) để hiểu ưu tiên tính năng
2. Xem [User Flows](User-Flows) để hiểu hành trình người dùng
3. Tham khảo [Technical Architecture](Technical-Architecture) để nắm kiến trúc hệ thống

### Cho Developers / Technical Team
1. Đọc [Technical Architecture](Technical-Architecture) để hiểu kiến trúc tổng thể
2. Xem [User Flows](User-Flows) để hiểu nghiệp vụ và luồng xử lý
3. Tham khảo [MVP Features](MVP-Features) để biết roadmap và ưu tiên

---

## 🤝 Contributing

Dự án này được phát triển bởi nhóm L01 - Smart Parking App cho môn **Phát triển Ứng dụng Trên Thiết bị Di động (CO3043)** tại Đại học Bách Khoa TP.HCM.

Mọi đóng góp, góp ý xin gửi về:
- Email nhóm: spa.parking.l01@gmail.com
- GitHub Issues: [SPA.Frontend/issues](https://github.com/SPA-L01/SPA.Frontend/issues)

---

## 📜 License

© 2026 L01 Smart Parking App - All Rights Reserved

Dự án mang tính chất giáo dục, không dùng cho mục đích thương mại.

---

<div align="center">

**Cảm ơn bạn đã ghé thăm wiki của chúng tôi!** 🙏

Nếu có câu hỏi, hãy liên hệ qua [GitHub Issues](https://github.com/SPA-L01/SPA.Frontend/issues)

[⬆️ Về đầu trang](#-smart-parking-application-spa---wiki)

</div>
