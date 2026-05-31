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

### 💻 Development
- **[Setup Guide](Setup-Guide)** - Hướng dẫn cài đặt môi trường
- **[Coding Conventions](Coding-Conventions)** - Quy ước lập trình
- **[Testing Strategy](Testing-Strategy)** - Chiến lược kiểm thử

### 🚀 Deployment
- **[Deployment Guide](Deployment-Guide)** - Hướng dẫn triển khai
- **[CI/CD Pipeline](CI-CD-Pipeline)** - Quy trình CI/CD

---

## 🎯 Tổng quan Dự án

### Giới thiệu

**Smart Parking Application (SPA)** là ứng dụng di động giúp người dùng tìm kiếm, đặt chỗ và thanh toán phí đỗ xe một cách nhanh chóng và tiện lợi tại Thành phố Hồ Chí Minh.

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
3. Tham khảo [Features Overview](Features-Overview) để nắm toàn bộ chức năng

### Cho Developers
1. Bắt đầu với [Setup Guide](Setup-Guide) để cài đặt môi trường
2. Đọc [Technical Architecture](Technical-Architecture) để hiểu kiến trúc
3. Tham khảo [API Documentation](API-Documentation) khi phát triển
4. Tuân thủ [Coding Conventions](Coding-Conventions) khi code

### Cho Testers / QA
1. Xem [User Flows](User-Flows) để hiểu test scenarios
2. Đọc [Testing Strategy](Testing-Strategy) để biết chiến lược
3. Tham khảo [API Documentation](API-Documentation) cho API testing

### Cho DevOps
1. Đọc [Deployment Guide](Deployment-Guide) để triển khai
2. Xem [CI/CD Pipeline](CI-CD-Pipeline) để hiểu workflow
3. Theo dõi [Technical Architecture](Technical-Architecture) cho infrastructure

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
