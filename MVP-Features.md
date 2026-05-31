# Tính năng MVP (MVP Features)

## Tổng quan

Trang này phân tích và phân loại các tính năng của Smart Parking Application (SPA) dựa trên **Ma trận Tác động - Nỗ lực (Impact-Effort Matrix)** để xác định tính năng ưu tiên cho phiên bản MVP đầu tiên.

---

## Ma trận Tác động - Nỗ lực (Impact-Effort Matrix)

```
                    ↑ Impact (Tác động)
                    |
    ┌───────────────┼───────────────┐
    │               │               │
    │  Major        │  Quick        │
    │  Projects     │  Wins         │
    │  (Làm sau)    │  (Làm trước)  │
    │               │               │
    ├───────────────┼───────────────┤
    │               │               │
    │  Thankless    │  Fill-ins     │
    │  Tasks        │  (Làm cuối)   │
    │  (Tránh)      │               │
    │               │               │
    └───────────────┼───────────────┘
                    │
                    → Effort (Nỗ lực)
```

---

## Phân loại Tính năng

### 🎯 Quick Wins (Tác động cao, Nỗ lực thấp) - PRIORITY 1

#### 1. **Xác thực cơ bản (Basic Authentication)**
- **Tính năng:** Đăng ký/Đăng nhập bằng email & password
- **Tác động:** ⭐⭐⭐⭐⭐ (Rất cao - Bảo mật dữ liệu người dùng)
- **Nỗ lực:** ⚡⚡ (Thấp - Sử dụng Passport.js + JWT)
- **Lý do chọn MVP:**
  - Bắt buộc cho bất kỳ ứng dụng nào có dữ liệu cá nhân
  - Backend NestJS có sẵn module AuthModule
  - Công nghệ đã được chuẩn hóa (JWT, bcrypt)
  - Thời gian phát triển: 2-3 ngày

#### 2. **Tìm kiếm bãi đỗ xe cơ bản (Basic Parking Search)**
- **Tính năng:** Hiển thị danh sách bãi đỗ xe với bộ lọc đơn giản
- **Tác động:** ⭐⭐⭐⭐⭐ (Rất cao - Chức năng cốt lõi)
- **Nỗ lực:** ⚡⚡ (Thấp - REST API + FlatList)
- **Lý do chọn MVP:**
  - Giá trị cốt lõi của ứng dụng
  - Không cần GPS phức tạp trong giai đoạn đầu
  - Có thể seed database với 50 bãi đỗ thực tế tại TP.HCM
  - Thời gian phát triển: 2-3 ngày

#### 3. **Xem chi tiết bãi đỗ (Parking Details View)**
- **Tính năng:** Hiển thị thông tin chi tiết: số slots, giá, địa chỉ, giờ mở cửa
- **Tác động:** ⭐⭐⭐⭐⭐ (Rất cao - Người dùng cần thông tin trước khi đặt)
- **Nỗ lực:** ⚡ (Rất thấp - Chỉ cần UI components)
- **Lý do chọn MVP:**
  - Thiết yếu để người dùng quyết định
  - UI đơn giản, không có logic phức tạp
  - Thời gian phát triển: 1-2 ngày

#### 4. **Guest Mode (Chế độ khách)**
- **Tính năng:** Cho phép xem danh sách bãi đỗ mà không cần đăng nhập
- **Tác động:** ⭐⭐⭐⭐ (Cao - Tăng tỷ lệ người dùng thử nghiệm)
- **Nỗ lực:** ⚡ (Rất thấp - Chỉ cần kiểm tra auth state)
- **Lý do chọn MVP:**
  - Giảm rào cản người dùng mới
  - Cho phép khám phá ứng dụng trước khi cam kết
  - Thời gian phát triển: 1 ngày

---

### 🚀 Major Projects (Tác động cao, Nỗ lực cao) - PRIORITY 2

#### 5. **Đặt chỗ và Quản lý phiên (Booking & Session Management)**
- **Tính năng:** Check-in, check-out, hủy phiên
- **Tác động:** ⭐⭐⭐⭐⭐ (Rất cao - Tính năng giao dịch cốt lõi)
- **Nỗ lực:** ⚡⚡⚡⚡ (Cao - Cần pessimistic locking, validation)
- **Lý do chọn MVP:**
  - Chức năng cốt lõi tạo ra giá trị thực
  - Cần xử lý race condition khi nhiều người đặt cùng slot
  - Yêu cầu SessionModule phức tạp
  - Thời gian phát triển: 5-7 ngày

#### 6. **Tìm kiếm GPS (GPS-based Search)**
- **Tính năng:** Tìm bãi đỗ gần vị trí hiện tại của người dùng
- **Tác động:** ⭐⭐⭐⭐⭐ (Rất cao - Tiện lợi cho người dùng)
- **Nỗ lực:** ⚡⚡⚡⚡ (Cao - Tích hợp Haversine, expo-location)
- **Lý do chọn MVP:**
  - Giá trị lớn: giúp người dùng tìm bãi nhanh
  - Cần tính toán khoảng cách GPS chính xác
  - Xử lý permissions location trên iOS/Android
  - Thời gian phát triển: 3-4 ngày

#### 7. **Ví điện tử & Giao dịch (Wallet & Transactions)**
- **Tính năng:** Nạp tiền, thanh toán, xem lịch sử giao dịch
- **Tác động:** ⭐⭐⭐⭐⭐ (Rất cao - Thu nhập cho hệ thống)
- **Nỗ lực:** ⚡⚡⚡⚡⚡ (Rất cao - Xử lý tài chính an toàn)
- **Lý do chọn MVP:**
  - Cần thiết để hoàn thành luồng booking
  - Yêu cầu bảo mật cao (transaction isolation)
  - WalletModule với pessimistic locking
  - Thời gian phát triển: 5-7 ngày

#### 8. **Bản đồ tương tác (Interactive Map)**
- **Tính năng:** Hiển thị markers bãi đỗ trên bản đồ
- **Tác động:** ⭐⭐⭐⭐ (Cao - Trải nghiệm trực quan)
- **Nỗ lực:** ⚡⚡⚡⚡ (Cao - react-native-maps, custom markers)
- **Lý do chọn MVP:**
  - Cải thiện UX đáng kể so với danh sách
  - Cần tối ưu hiệu năng với nhiều markers
  - Thời gian phát triển: 4-5 ngày

---

### 📦 Fill-ins (Tác động thấp, Nỗ lực thấp) - PRIORITY 3

#### 9. **Yêu thích (Favorites)**
- **Tính năng:** Lưu bãi đỗ yêu thích
- **Tác động:** ⭐⭐ (Thấp - Tiện lợi nhưng không thiết yếu)
- **Nỗ lực:** ⚡⚡ (Thấp - CRUD đơn giản)
- **Lý do đưa vào MVP:**
  - Dễ implement với FavouriteModule có sẵn
  - Tăng tính cá nhân hóa
  - Thời gian phát triển: 2 ngày

#### 10. **Push Notifications (Thông báo đẩy)**
- **Tính năng:** Nhắc nhở thời gian gửi xe, vị trí
- **Tác động:** ⭐⭐⭐ (Trung bình - Tăng engagement)
- **Nỗ lực:** ⚡⚡ (Thấp - expo-notifications)
- **Lý do đưa vào MVP:**
  - Sử dụng expo-notifications (đơn giản)
  - Tăng retention người dùng
  - Thời gian phát triển: 2-3 ngày

---

### 🚫 Thankless Tasks (Tác động thấp, Nỗ lực cao) - TẠM HOÃN

#### 11. **Cloud Sync (Push/Pull)**
- **Tính năng:** Đồng bộ dữ liệu offline sang server
- **Tác động:** ⭐⭐ (Thấp - Hầu hết người dùng online)
- **Nỗ lực:** ⚡⚡⚡⚡⚡ (Rất cao - Conflict resolution)
- **Lý do KHÔNG đưa vào MVP:**
  - Phức tạp: cần xử lý conflict khi merge
  - Giá trị thấp trong TP.HCM (luôn có 4G/Wifi)
  - Nên để cho phiên bản sau

#### 12. **Find My Car (Lưu vị trí xe)**
- **Tính năng:** GPS + ảnh + ghi chú vị trí đỗ xe
- **Tác động:** ⭐⭐ (Thấp - Chỉ hữu ích ở bãi lớn)
- **Nỗ lực:** ⚡⚡⚡⚡ (Cao - GPS, camera, storage)
- **Lý do KHÔNG đưa vào MVP:**
  - Không phải vấn đề lớn ở Việt Nam
  - Cần nhiều permissions (camera, location background)
  - Tốn storage cho ảnh

#### 13. **Admin Panel (Quản lý bãi đỗ)**
- **Tính năng:** CRUD parking locations, slots, pricing
- **Tác động:** ⭐⭐ (Thấp - Có thể quản lý qua database trực tiếp)
- **Nỗ lực:** ⚡⚡⚡⚡⚡ (Rất cao - Tạo toàn bộ admin UI)
- **Lý do KHÔNG đưa vào MVP:**
  - Seed data ban đầu đủ cho testing
  - Có thể dùng database tools (pgAdmin)
  - Nên tập trung vào user-facing features

#### 14. **IoT/AI Vision Integration**
- **Tính năng:** Camera AI nhận diện biển số, tự động check-in
- **Tác động:** ⭐⭐⭐ (Trung bình - Wow factor nhưng không cần thiết)
- **Nỗ lực:** ⚡⚡⚡⚡⚡⚡ (Cực cao - ML, hardware, WebSocket)
- **Lý do KHÔNG đưa vào MVP:**
  - Cần hardware đắt đỏ (camera IoT)
  - Machine Learning model training
  - Quá phức tạp cho MVP

---

## Roadmap MVP

### Phase 1: Core Features (Tuần 1-2)
✅ **Sprint 1-2: Authentication & Core Infrastructure**
- [ ] Authentication (Email/Password, JWT, Refresh Token)
- [ ] Guest Mode
- [ ] Basic Parking Search (List View)
- [ ] Parking Details View
- [ ] Database seeding (50 parking locations TP.HCM)

**Deliverable:** Người dùng có thể đăng ký, đăng nhập, xem danh sách và chi tiết bãi đỗ

---

### Phase 2: Transactional Features (Tuần 3-4)
✅ **Sprint 3-4: Booking & Wallet**
- [ ] Wallet Module (Nạp tiền, xem số dư)
- [ ] Session Module (Check-in, Check-out, Cancellation)
- [ ] Booking Flow với pessimistic locking
- [ ] Transaction history

**Deliverable:** Người dùng có thể đặt chỗ, check-in, thanh toán và hoàn thành phiên gửi xe

---

### Phase 3: UX Enhancement (Tuần 5-6)
✅ **Sprint 5-6: Location & Favorites**
- [ ] GPS-based Search (Haversine formula)
- [ ] Interactive Map với markers
- [ ] Filters (price, distance, vehicle type)
- [ ] Favorites Management

**Deliverable:** Trải nghiệm người dùng mượt mà với bản đồ và tìm kiếm thông minh

---

### Phase 4: Engagement (Tuần 7-8)
✅ **Sprint 7-8: Notifications & Polish**
- [ ] Push Notifications (thời gian gửi xe, vị trí)
- [ ] UI/UX polish
- [ ] Mobile deployment (Expo EAS)
- [ ] Bug fixes & Testing

**Deliverable:** Ứng dụng hoàn chỉnh sẵn sàng cho người dùng thử nghiệm

---

## Tổng kết

### Tính năng MVP Cuối cùng

| Tính năng | Ưu tiên | Thời gian | Lý do |
|-----------|---------|-----------|-------|
| ✅ Authentication (Email/Password) | P1 | 2-3 ngày | Bảo mật bắt buộc |
| ✅ Guest Mode | P1 | 1 ngày | Giảm rào cản user |
| ✅ Parking Search (List) | P1 | 2-3 ngày | Core value |
| ✅ Parking Details | P1 | 1-2 ngày | Thông tin quyết định |
| ✅ GPS Search | P2 | 3-4 ngày | Tiện lợi cao |
| ✅ Interactive Map | P2 | 4-5 ngày | UX tốt hơn |
| ✅ Booking & Session | P2 | 5-7 ngày | Core transaction |
| ✅ Wallet & Payment | P2 | 5-7 ngày | Thanh toán |
| ✅ Favorites | P3 | 2 ngày | Nice to have |
| ✅ Push Notifications | P3 | 2-3 ngày | Engagement |
| ❌ Cloud Sync | Hoãn | - | Phức tạp, giá trị thấp |
| ❌ Find My Car | Hoãn | - | Không phổ biến VN |
| ❌ Admin Panel | Hoãn | - | Dùng DB tools |
| ❌ IoT/AI Vision | Hoãn | - | Quá phức tạp |

**Tổng thời gian ước tính MVP:** 6-8 tuần (8 sprints)

---

## Tài liệu liên quan

- [User Flows](User-Flows) - Biểu đồ luồng người dùng
- [Technical Architecture](Technical-Architecture) - Kiến trúc hệ thống
- [API Documentation](API-Documentation) - Tài liệu API

---

[⬅️ Quay lại Home](Home)
