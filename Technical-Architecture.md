# Kiến trúc Hệ thống (Technical Architecture)

## Tổng quan

Smart Parking Application được xây dựng theo mô hình **Client-Server Multi-layer Architecture**, bao gồm:
- **Mobile Application (Frontend)**: React Native (Expo)
- **Backend API Server**: NestJS
- **Database Layer**: PostgreSQL
- **Cloud Services**: Google Maps API, Firebase, Render.com

---

## Sơ đồ Kiến trúc Tổng thể

```
┌─────────────────────────────────────────────────────────────────┐
│                      USER (Mobile App)                          │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌────────────────────────────────────────────────────────────────┐
│              MOBILE APPLICATION (Frontend)                      │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  React Native (Expo Router)                              │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │  • UI Components                                         │  │
│  │  • Maps (react-native-maps)                              │  │
│  │  • HTTP Client (Axios)                                   │  │
│  │  • AsyncStorage                                          │  │
│  │  • Push Notifications                                    │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────┬────────────────────────────────────────────────┘
                 │ HTTP/HTTPS (REST API)
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│              BACKEND API SERVER (NestJS)                         │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  MODULES                                                 │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │  • AuthModule       (Login, Register, JWT)               │  │
│  │  • UserModule       (User management)                    │  │
│  │  • ParkingModule    (Parking locations & slots)          │  │
│  │  • SessionModule    (Check-in/Check-out)                 │  │
│  │  • WalletModule     (E-wallet & transactions)            │  │
│  │  • FavouriteModule  (Saved parking spots)                │  │
│  │  • NotificationModule (Push notifications)               │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────┬────────────────────────────────────────────────┘
                 │ TypeORM (ORM)
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                 DATABASE LAYER (PostgreSQL)                      │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  TABLES                                                  │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │  • users           • parking_locations                   │  │
│  │  • parking_slots   • sessions                            │  │
│  │  • wallets         • transactions                        │  │
│  │  • favourites      • notifications                       │  │
│  │  • refresh_tokens                                        │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│              EXTERNAL SERVICES & CLOUD                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  • Google Maps API (Geolocation, Maps rendering)         │  │
│  │  • Firebase Cloud Messaging (Push notifications)         │  │
│  │  • Render.com (Backend hosting)                          │  │
│  │  • Expo EAS (Mobile build & distribution)                │  │
│  │  • GitHub Actions (CI/CD Pipeline)                       │  │
│  │  • SonarCloud (Code quality & security)                  │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Luồng Hoạt động Cơ bản

| Bước | Thành phần | Mô tả |
|------|------------|-------|
| 1 | Người dùng | Thao tác trên ứng dụng di động |
| 2 | Frontend (Axios) | Gửi HTTP request đến REST API |
| 3 | Backend (NestJS) | Xử lý business logic và xác thực JWT |
| 4 | TypeORM + PostgreSQL | Thực hiện truy vấn và lưu trữ dữ liệu |
| 5 | Backend → Frontend | Trả dữ liệu JSON để hiển thị cho người dùng |

---

## Backend Modules

### 1. AuthModule
**Chức năng:** Xác thực người dùng
- Đăng nhập, đăng ký
- JWT Access Token (30 phút)
- Refresh Token (7 ngày)
- Auto-refresh flow

### 2. UserModule
**Chức năng:** Quản lý thông tin người dùng
- CRUD user profile
- Update avatar, name, email

### 3. ParkingModule
**Chức năng:** Quản lý bãi đỗ và slot
- CRUD parking locations
- CRUD parking slots
- GPS search (Haversine)
- Filters & sorting

### 4. SessionModule
**Chức năng:** Quản lý phiên gửi xe
- Create booking
- Check-in / Check-out
- Cancel session
- Pessimistic locking

### 5. WalletModule
**Chức năng:** Ví điện tử
- Top-up wallet
- Deduct balance
- Transaction history
- Pessimistic locking

### 6. FavouriteModule
**Chức năng:** Danh sách yêu thích
- Add/Remove favourites
- List favourites

### 7. NotificationModule
**Chức năng:** Gửi thông báo
- Push notifications
- In-app notifications

---

## Đặc điểm Kiến trúc

### 1. Tách biệt rõ ràng (Separation of Concerns)
- **Presentation Layer:** React Native Mobile App
- **Business Logic Layer:** NestJS Modules
- **Data Access Layer:** TypeORM + PostgreSQL

### 2. Dependency Injection
NestJS sử dụng DI để quản lý dependencies, dễ test và maintain.

### 3. Modular Architecture
Mỗi module độc lập, dễ mở rộng và bảo trì.

### 4. Stateless Authentication
JWT không lưu session trên server, dễ scale horizontal.

### 5. Pessimistic Locking
Sử dụng PostgreSQL `FOR UPDATE` để tránh race condition khi booking.

---

## Database Design Highlights

### Key Tables
- **users:** Thông tin người dùng
- **parking_locations:** Bãi đỗ xe
- **parking_slots:** Các slot trong bãi đỗ
- **sessions:** Phiên gửi xe (booking + check-in/out)
- **wallets:** Ví điện tử
- **transactions:** Giao dịch tài chính
- **favourites:** Danh sách yêu thích
- **refresh_tokens:** Token refresh

### Relationships
- `users` 1:1 `wallets`
- `parking_locations` 1:N `parking_slots`
- `users` 1:N `sessions`
- `parking_slots` 1:N `sessions`
- `users` N:M `parking_locations` (favourites)

---

## Security Features

✅ **Password Hashing:** bcrypt với salt rounds 10  
✅ **JWT Authentication:** Access Token + Refresh Token  
✅ **HTTPS:** Sử dụng HTTPS cho production  
✅ **Input Validation:** class-validator + class-transformer  
✅ **SQL Injection Protection:** TypeORM parameterized queries  
✅ **CORS:** Cấu hình CORS cho mobile app

---

## Scalability & Performance

### Current Optimizations
- **Indexes:** Tạo index cho các cột thường query (email, location GPS)
- **Pagination:** List endpoints có pagination
- **Caching:** (Future) Redis cho frequently accessed data

### Future Improvements
- **Microservices:** Tách modules thành microservices
- **Load Balancer:** Nginx load balancer cho API servers
- **CDN:** CloudFront cho static assets
- **Database Replication:** Master-Slave replication

---

## Deployment Architecture

### Development
```
Local Machine
├── Backend: localhost:3000
├── Frontend: Expo Go App
└── Database: PostgreSQL (local)
```

### Production
```
Render.com
├── Backend: spa-parking-api.onrender.com
└── Database: PostgreSQL (managed by Render)

Expo EAS
├── iOS Build: .ipa
└── Android Build: .apk / .aab

GitHub Actions
├── CI: Test + Lint + SonarCloud
└── CD: Deploy to Render on push to main
```

---

## Tech Decisions & Trade-offs

### Why NestJS?
✅ TypeScript native  
✅ Modular architecture  
✅ Built-in DI container  
✅ Great documentation  
✅ Enterprise-ready

### Why PostgreSQL?
✅ ACID compliance  
✅ Support JSON columns  
✅ Powerful query capabilities  
✅ Free tier on Render.com

### Why Expo (not bare React Native)?
✅ Faster development  
✅ OTA updates  
✅ Built-in modules (camera, location, notifications)  
✅ Expo EAS for CI/CD  
❌ Trade-off: Larger app size (~50MB)

---

## API Design Principles

### RESTful API
- **Endpoints:** `/api/v1/resource`
- **HTTP Methods:** GET, POST, PUT, PATCH, DELETE
- **Status Codes:** 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 404 Not Found, 500 Internal Server Error

### API Versioning
- `/api/v1/...` để hỗ trợ backwards compatibility

### Response Format
```json
{
  "data": { ... },
  "message": "Success",
  "statusCode": 200
}
```

### Error Format
```json
{
  "error": "Error message",
  "message": ["Validation error 1", "Validation error 2"],
  "statusCode": 400
}
```

---

## Monitoring & Logging

### Current
- Console logs (development)
- Error tracking: Try-catch blocks
- Firebase Analytics: User behavior

### Future
- **Sentry:** Error tracking & monitoring
- **Winston Logger:** Structured logging
- **Grafana + Prometheus:** Metrics & dashboards

---

## Tài liệu liên quan

- [Database Schema](Database-Schema) - Sơ đồ cơ sở dữ liệu
- [API Documentation](API-Documentation) - Chi tiết API endpoints
- [Deployment Guide](Deployment-Guide) - Hướng dẫn deployment

---

[⬅️ Quay lại Home](Home)
