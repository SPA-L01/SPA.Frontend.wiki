# Luồng Người dùng (User Flows)

## Tổng quan

Trang này mô tả chi tiết các luồng người dùng (User Flows) quan trọng nhất của Smart Parking Application, giúp hiểu rõ hành trình và tương tác của người dùng với hệ thống.

---

## 📋 Danh sách User Flows

1. [Luồng Xác thực (Authentication Flow)](#1-luồng-xác-thực-authentication-flow)
2. [Luồng Tìm kiếm & Đặt chỗ (Booking Flow)](#2-luồng-tìm-kiếm--đặt-chỗ-booking-flow)
3. [Luồng Thanh toán & Nạp ví (Payment Flow)](#3-luồng-thanh-toán--nạp-ví-payment-flow)

---

## 1. Luồng Xác thực (Authentication Flow)

### Mô tả
Luồng xác thực cho phép người dùng:
- Đăng ký tài khoản mới
- Đăng nhập vào hệ thống
- Sử dụng chế độ khách (Guest Mode)

### Biểu đồ luồng

```mermaid
flowchart TD
    Start([Mở ứdụng SPA Mobile]) --> CheckLogin{Đã từng<br/>đăng nhập?}
    
    CheckLogin -->|Có| AutoLogin[Tự động đăng nhập<br/>bằng Refresh Token]
    CheckLogin -->|Không| WelcomeScreen[Màn hình Chào Mừng]
    
    AutoLogin --> ValidateToken{Token<br/>hợp lệ?}
    ValidateToken -->|Có| HomePage[Trang chủ<br/>Tìm kiếm bãi đỗ]
    ValidateToken -->|Không| WelcomeScreen
    
    WelcomeScreen --> ChoiceAuth{Chọn hành động}
    ChoiceAuth -->|Đăng nhập| LoginScreen[Màn hình Đăng nhập]
    ChoiceAuth -->|Đăng ký| RegisterScreen[Màn hình Đăng ký]
    ChoiceAuth -->|Khách| GuestMode[Chế độ Khách<br/>Limited Features]
    
    %% Login Flow
    LoginScreen --> InputLogin[Nhập Email & Password]
    InputLogin --> SubmitLogin{Thông tin<br/>đúng?}
    SubmitLogin -->|Không| ErrorLogin[Hiển thị lỗi<br/>Thử lại]
    ErrorLogin --> InputLogin
    SubmitLogin -->|Có| GenerateTokens[Tạo Access Token<br/>+ Refresh Token]
    GenerateTokens --> SaveTokens[Lưu tokens<br/>vào AsyncStorage]
    SaveTokens --> HomePage
    
    %% Register Flow
    RegisterScreen --> InputRegister[Nhập Tên, Email,<br/>Password]
    InputRegister --> ValidateInput{Validation<br/>OK?}
    ValidateInput -->|Không| ErrorRegister[Hiển thị lỗi validation]
    ErrorRegister --> InputRegister
    ValidateInput -->|Có| CheckEmailExists{Email đã<br/>tồn tại?}
    CheckEmailExists -->|Có| ErrorEmailExists[Lỗi: Email đã được sử dụng]
    ErrorEmailExists --> InputRegister
    CheckEmailExists -->|Không| HashPassword[Hash password<br/>với bcrypt]
    HashPassword --> CreateUser[Tạo User record<br/>trong DB]
    CreateUser --> AutoGenerateTokens[Tự động tạo tokens]
    AutoGenerateTokens --> SaveTokens
    
    %% Guest Mode
    GuestMode --> GuestHomePage[Trang chủ Khách<br/>Xem bãi đỗ only]
    GuestHomePage --> GuestPrompt{Muốn đặt chỗ?}
    GuestPrompt -->|Có| LoginScreen
    GuestPrompt -->|Không| ContinueBrowse[Tiếp tục xem]
    
    style Start fill:#4CAF50,color:#fff
    style HomePage fill:#2196F3,color:#fff
    style GuestHomePage fill:#FF9800,color:#fff
    style ErrorLogin fill:#f44336,color:#fff
    style ErrorRegister fill:#f44336,color:#fff
    style ErrorEmailExists fill:#f44336,color:#fff
```

### Key Points

✅ **Auto-refresh Token**
- Access Token: hết hạn sau 30 phút
- Refresh Token: hết hạn sau 7 ngày
- Tự động làm mới token khi Access Token hết hạn

✅ **Guest Mode**
- Cho phép xem danh sách bãi đỗ
- Không thể đặt chỗ, thanh toán
- Chuyển đổi sang đăng nhập khi cần

✅ **Bảo mật**
- Password được hash bằng bcrypt (salt rounds: 10)
- JWT tokens được lưu trong AsyncStorage (secure)
- Email validation trước khi tạo account

---

## 2. Luồng Tìm kiếm & Đặt chỗ (Booking Flow)

### Mô tả
Luồng đặt chỗ bao gồm:
- Tìm kiếm bãi đỗ xe (GPS hoặc danh sách)
- Xem chi tiết bãi đỗ và chọn slot
- Đặt chỗ và nhận xác nhận

### Biểu đồ luồng

```mermaid
flowchart TD
    Start([Từ Trang chủ / Đăng nhập thành công]) --> HomeScreen[Màn hình Trang chủ<br/>Bạn cần tìm chỗ đỗ xe ở đâu?]
    
    HomeScreen --> SearchMethod{Phương thức tìm kiếm}
    
    %% GPS Search Branch
    SearchMethod -->|GPS| CheckPermission{Location<br/>Permission?}
    CheckPermission -->|Từ chối| RequestPermission[Yêu cầu<br/>cấp quyền]
    RequestPermission --> CheckPermission
    CheckPermission -->|Cho phép| GetLocation[Lấy vị trí hiện tại<br/>expo-location]
    GetLocation --> CalculateDistance[Tính khoảng cách<br/>Haversine Formula]
    CalculateDistance --> ShowNearby[Hiển thị bãi đỗ gần nhất<br/>Sắp xếp theo khoảng cách]
    
    %% List/Filter Search Branch
    SearchMethod -->|Danh sách| ShowList[Hiển thị tất cả bãi đỗ]
    SearchMethod -->|Bản đồ| ShowMap[Hiển thị Map với Markers]
    SearchMethod -->|Bộ lọc| ApplyFilters[Áp dụng bộ lọc<br/>Giá, Loại xe, Khoảng cách]
    
    ShowList --> ParkingListView[Danh sách Bãi đỗ]
    ShowNearby --> ParkingListView
    ShowMap --> MapView[Bản đồ Tương tác]
    ApplyFilters --> ParkingListView
    
    MapView --> SelectMarker{Chọn marker}
    SelectMarker --> ParkingDetails
    
    ParkingListView --> SelectParking[Chọn một bãi đỗ]
    SelectParking --> ParkingDetails[Màn hình Chi tiết Bãi đỗ]
    
    %% Parking Details & Slot Selection
    ParkingDetails --> ViewInfo[Xem thông tin:<br/>- Tên, Địa chỉ<br/>- Giá tiền<br/>- Số slot trống<br/>- Giờ mở cửa]
    ViewInfo --> Decision{Quyết định}
    Decision -->|Quay lại| HomeScreen
    Decision -->|Đặt chỗ| CheckSlots{Còn slot<br/>trống?}
    
    CheckSlots -->|Không| SoldOut[Thông báo Hết chỗ]
    SoldOut --> HomeScreen
    CheckSlots -->|Có| SelectSlot[Chọn loại xe & slot cụ thể]
    
    SelectSlot --> ViewSlotLayout[Xem sơ đồ bãi đỗ<br/>Chọn vị trí slot]
    ViewSlotLayout --> ConfirmSlot{Xác nhận<br/>slot?}
    ConfirmSlot -->|Không| SelectSlot
    ConfirmSlot -->|Có| CreateBooking[Tạo Booking]
    
    %% Booking Creation with Locking
    CreateBooking --> CheckWalletBalance{Số dư Ví<br/>đủ?}
    CheckWalletBalance -->|Không| InsufficientFund[Thông báo thiếu tiền<br/>Yêu cầu nạp ví]
    InsufficientFund --> TopUpWallet[Chuyển đến Nạp ví]
    TopUpWallet --> CheckWalletBalance
    
    CheckWalletBalance -->|Có| PessimisticLock[Pessimistic Locking<br/>Lock slot trong DB]
    PessimisticLock --> DoubleCheck{Slot vẫn<br/>available?}
    DoubleCheck -->|Không| RaceCondition[Lỗi: Slot vừa được đặt<br/>bởi người khác]
    RaceCondition --> SelectSlot
    DoubleCheck -->|Có| CalculateFee[Tính phí giữ slot<br/>2 giờ = miễn phí<br/>Phí theo giờ]
    
    CalculateFee --> DeductWallet[Trừ tiền từ Ví]
    DeductWallet --> CreateSession[Tạo Session record<br/>Status: pending]
    CreateSession --> UnlockSlot[Unlock slot<br/>Status: booked]
    UnlockSlot --> SendNotification[Gửi Push Notification<br/>Đặt chỗ thành công]
    
    SendNotification --> BookingSuccess[✅ Màn hình Đặt chỗ thành công]
    BookingSuccess --> ShowBookingDetails[Hiển thị:<br/>- Booking ID<br/>- Vị trí slot<br/>- Thời gian<br/>- Giá tiền]
    
    ShowBookingDetails --> NextActions{Hành động tiếp theo}
    NextActions -->|Lưu vị trí xe| SaveCarLocation[Chuyển đến Find My Car]
    NextActions -->|Điều hướng| OpenNavigation[Mở Maps App<br/>Chỉ đường đến bãi đỗ]
    NextActions -->|Xem chi tiết| ViewSessionDetails[Màn hình Lịch sử Đặt chỗ]
    NextActions -->|Quay lại| HomeScreen
    
    style Start fill:#4CAF50,color:#fff
    style BookingSuccess fill:#4CAF50,color:#fff
    style SoldOut fill:#f44336,color:#fff
    style InsufficientFund fill:#FF9800,color:#fff
    style RaceCondition fill:#f44336,color:#fff
    style PessimisticLock fill:#2196F3,color:#fff
```

### Key Points

✅ **Pessimistic Locking**
- Sử dụng `FOR UPDATE` lock trong PostgreSQL
- Tránh race condition khi nhiều người đặt cùng slot
- Rollback transaction nếu slot đã bị đặt

✅ **Multi-search Options**
- GPS-based: tính khoảng cách bằng Haversine formula
- List view: hiển thị tất cả với filters
- Map view: markers tương tác trên react-native-maps

✅ **Slot Availability Check**
- Kiểm tra real-time từ database
- Hiển thị số slot trống
- Block slot ngay khi booking tạo

---

## 3. Luồng Thanh toán & Nạp ví (Payment Flow)

### Mô tả
Luồng thanh toán bao gồm:
- Nạp tiền vào ví điện tử
- Thanh toán phí gửi xe
- Xem lịch sử giao dịch

### Biểu đồ luồng

```mermaid
flowchart TD
    Start([Từ bước Xác nhận Đặt chỗ]) --> CheckBalance{Số dư Ví<br/>đủ thanh toán?}
    
    %% Insufficient Balance Branch
    CheckBalance -->|Không| NotEnoughBalance[Thông báo số dư không đủ]
    NotEnoughBalance --> PromptTopUp{Muốn nạp tiền<br/>ngay?}
    PromptTopUp -->|Không| CancelBooking[Hủy Booking<br/>Release slot]
    CancelBooking --> End1([Kết thúc])
    
    PromptTopUp -->|Có| WalletScreen[Màn hình Ví điện tử]
    WalletScreen --> SelectTopUpAmount[Chọn số tiền nạp:<br/>50k, 100k, 200k, 500k<br/>Hoặc nhập số tiền tùy chỉnh]
    
    SelectTopUpAmount --> SelectPaymentMethod{Chọn phương thức}
    SelectPaymentMethod -->|VietQR| GenerateQR[Tạo mã QR<br/>SePay API]
    SelectPaymentMethod -->|Momo| OpenMomo[Mở Momo App<br/>Deep link]
    SelectPaymentMethod -->|Thẻ ATM| InputCard[Nhập thông tin thẻ<br/>Payment Gateway]
    
    %% QR Payment Flow
    GenerateQR --> DisplayQR[Hiển thị mã QR<br/>Thời gian: 10 phút]
    DisplayQR --> WaitPayment[Chờ thanh toán<br/>Polling webhook]
    WaitPayment --> PaymentStatus{Trạng thái}
    
    PaymentStatus -->|Timeout| ExpiredQR[Hết hạn QR<br/>Yêu cầu tạo lại]
    ExpiredQR --> WalletScreen
    
    PaymentStatus -->|Thành công| UpdateWallet[Cập nhật số dư Ví]
    PaymentStatus -->|Thất bại| PaymentError[Lỗi thanh toán<br/>Thử lại]
    PaymentError --> WalletScreen
    
    %% Momo Flow
    OpenMomo --> MomoPayment[Thanh toán trên Momo]
    MomoPayment --> MomoCallback{Callback}
    MomoCallback -->|Thành công| UpdateWallet
    MomoCallback -->|Thất bại| PaymentError
    
    %% Card Payment Flow  
    InputCard --> ValidateCard{Validate<br/>thông tin thẻ}
    ValidateCard -->|Không hợp lệ| CardError[Lỗi thông tin thẻ]
    CardError --> InputCard
    ValidateCard -->|Hợp lệ| ProcessCard[Xử lý thanh toán<br/>Payment Gateway]
    ProcessCard --> CardStatus{Trạng thái}
    CardStatus -->|Thành công| UpdateWallet
    CardStatus -->|Thất bại| PaymentError
    
    %% Update Wallet
    UpdateWallet --> CreateTransaction[Tạo Transaction record<br/>Type: top_up<br/>Amount: +X VND]
    CreateTransaction --> IncrementBalance[Tăng số dư Ví<br/>Pessimistic Locking]
    IncrementBalance --> TopUpSuccess[✅ Nạp tiền thành công]
    TopUpSuccess --> NotifyTopUp[Gửi notification<br/>Ví đã được cộng tiền]
    
    NotifyTopUp --> ReturnToBooking{Quay lại<br/>Booking?}
    ReturnToBooking -->|Có| CheckBalance
    ReturnToBooking -->|Không| ViewWallet[Xem Ví & Lịch sử]
    
    %% Sufficient Balance Branch
    CheckBalance -->|Có| CalculateFee[Tính phí gửi xe<br/>Dựa trên loại xe & thời gian]
    CalculateFee --> DisplayFee[Hiển thị tổng tiền:<br/>Phí giữ chỗ: 0đ<br/>Ước tính 4 giờ: 40,000đ]
    
    DisplayFee --> ConfirmPayment{Xác nhận<br/>thanh toán?}
    ConfirmPayment -->|Không| CancelBooking
    ConfirmPayment -->|Có| DeductWallet[Trừ tiền từ Ví<br/>Pessimistic Locking]
    
    DeductWallet --> CreatePaymentTx[Tạo Transaction<br/>Type: payment<br/>Amount: -X VND]
    CreatePaymentTx --> UpdateSessionStatus[Cập nhật Session<br/>Status: confirmed<br/>Payment: paid]
    UpdateSessionStatus --> PaymentSuccess[✅ Thanh toán thành công]
    
    PaymentSuccess --> GenerateReceipt[Tạo hóa đơn điện tử]
    GenerateReceipt --> SendReceipt[Gửi email receipt<br/>+ Push notification]
    SendReceipt --> BookingComplete[Hoàn tất Booking]
    
    BookingComplete --> NextStep{Tiếp theo}
    NextStep -->|Check-in| CheckInFlow[Luồng Check-in<br/>Quét QR tại bãi đỗ]
    NextStep -->|Xem chi tiết| SessionDetails[Màn hình Chi tiết Session]
    NextStep -->|Lịch sử giao dịch| ViewWallet
    NextStep -->|Quay lại| End2([Về Trang chủ])
    
    style Start fill:#4CAF50,color:#fff
    style TopUpSuccess fill:#4CAF50,color:#fff
    style PaymentSuccess fill:#4CAF50,color:#fff
    style UpdateWallet fill:#2196F3,color:#fff
    style NotEnoughBalance fill:#FF9800,color:#fff
    style PaymentError fill:#f44336,color:#fff
    style ExpiredQR fill:#FF9800,color:#fff
    style CardError fill:#f44336,color:#fff
    style DeductWallet fill:#2196F3,color:#fff
```

### Key Points

✅ **Wallet System**
- Lưu số dư trong database với pessimistic locking
- Transaction history đầy đủ (type, amount, timestamp)
- Rollback tự động nếu thanh toán thất bại

✅ **Multiple Payment Methods**
- VietQR (SePay): QR code payment
- Momo: Deep link integration
- Thẻ ATM/Visa: Payment gateway

✅ **Security**
- Pessimistic locking khi cập nhật số dư
- Transaction log đầy đủ cho audit
- Email receipt + push notification

---

## 4. Luồng Check-in & Check-out (Session Flow)

### Biểu đồ luồng tóm tắt

```mermaid
flowchart LR
    Booking[Booking<br/>Confirmed] --> Arrive[Đến bãi đỗ]
    Arrive --> ScanQR[Quét QR code<br/>tại cổng vào]
    ScanQR --> CheckIn[✅ Check-in<br/>Session: active]
    CheckIn --> ParkCar[Gửi xe]
    ParkCar --> Later[...]
    Later --> ScanOut[Quét QR<br/>tại cổng ra]
    ScanOut --> CalculateFinal[Tính tiền<br/>theo thời gian thực tế]
    CalculateFinal --> Deduct[Trừ tiền<br/>từ Ví]
    Deduct --> CheckOut[✅ Check-out<br/>Session: completed]
    CheckOut --> Receipt[Nhận hóa đơn]
    
    style CheckIn fill:#4CAF50,color:#fff
    style CheckOut fill:#4CAF50,color:#fff
```

### Tính năng đặc biệt

✅ **QR Code Check-in**
- Mỗi booking có QR code riêng
- Quét QR để check-in tự động
- Không cần can thiệp nhân viên

✅ **Tính phí theo thời gian thực**
- Ghi nhận check-in time
- Tính tiền khi check-out
- Refund nếu gửi ngắn hơn dự kiến

---

## Tổng kết các User Flows

### So sánh độ phức tạp

| Flow | Bước | Độ phức tạp | Công nghệ chính |
|------|------|-------------|-----------------|
| Authentication | 5-8 | ⭐⭐ | JWT, bcrypt, AsyncStorage |
| Booking | 10-15 | ⭐⭐⭐⭐⭐ | Pessimistic Locking, GPS, Haversine |
| Payment | 8-12 | ⭐⭐⭐⭐ | Payment Gateway, Webhooks, Transaction |
| Check-in/out | 4-6 | ⭐⭐⭐ | QR Code, Real-time calculation |

### Critical Paths (Happy Path)

1. **Khách mới lần đầu:**
   ```
   Mở app → Đăng ký → Tìm bãi GPS → Xem chi tiết → 
   Nạp ví → Đặt chỗ → Thanh toán → Nhận QR → Check-in
   ```

2. **Khách quay lại:**
   ```
   Mở app → Auto-login → Tìm bãi (từ Favorites) → 
   Đặt chỗ → Thanh toán (Ví có sẵn) → Check-in
   ```

3. **Khách vãng lai:**
   ```
   Mở app → Guest Mode → Xem danh sách → 
   Muốn đặt → Đăng ký → ... (như khách mới)
   ```

---

## Tài liệu liên quan

- [MVP Features](MVP-Features) - Tính năng MVP với Impact-Effort Matrix
- [Technical Architecture](Technical-Architecture) - Kiến trúc hệ thống
- [API Documentation](API-Documentation) - Tài liệu API

---

[⬅️ Quay lại Home](Home)
