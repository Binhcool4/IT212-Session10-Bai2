
---

# BÀI 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng (Dạng Tối ưu Prompt)

### 1. Nội dung Prompt Tối Ưu

Prompt dưới đây được thiết kế theo cấu trúc 5 thành phần (Role, Goal, Context, Constraints, Format) và cài cắm các bẫy dữ liệu khắt khe để đảm bảo AI sinh ra một tài liệu đặc tả chuẩn xác:

> **[Role]** Hãy đóng vai trò là một Senior Business Analyst (BA) kết hợp System Security Expert.
> **[Goal]** Nhiệm vụ của bạn là đọc mã nguồn và viết tài liệu Đặc tả Yêu cầu Chức năng (Functional Requirements - FR) chuẩn doanh nghiệp cho module Authentication (Đăng nhập) của dự án Shop AI.
> **[Context]** Dự án Shop AI hiện đang sử dụng tiêu chuẩn bảo mật JWT (JSON Web Token) để quản lý phiên đăng nhập và RBAC (Role-Based Access Control) để phân quyền người dùng. 
> **[Constraints]** Tài liệu đặc tả bắt buộc phải xử lý triệt để và mô tả rõ cách hệ thống phản hồi đối với 3 trường hợp ngoại lệ (Edge Cases) sau:
> 1. Người dùng nhập sai mật khẩu quá 5 lần liên tiếp.
> 2. Token JWT hết hạn (expired) trong khi phiên làm việc (session) của người dùng đang diễn ra.
> 3. Tài khoản người dùng đang ở trạng thái khóa (Inactive) nhưng cố tình thực hiện hành động đăng nhập.
> **[Format]** Trình bày bằng văn bản Markdown chuyên nghiệp, cấu trúc rõ ràng bao gồm: Tên chức năng, Tác nhân (Actor), Tiền điều kiện (Pre-conditions), Luồng cơ bản (Main Flow), Luồng ngoại lệ (Exception Flows - tập trung xử lý 3 rủi ro trên), và Hậu điều kiện (Post-conditions).

---

### 2. Tài liệu Functional Requirements (Kết quả do AI sinh ra)

Dưới đây là tài liệu đặc tả yêu cầu chức năng do AI sinh ra khi chạy prompt tối ưu trên:

```text
# ĐẶC TẢ YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS)
**Module:** Authentication (Đăng nhập)
**Dự án:** Shop AI
**Cơ chế bảo mật:** JWT (JSON Web Token) & RBAC (Role-Based Access Control)

## FR-AUTH-01: Chức năng Đăng nhập Hệ thống

### 1. Tác nhân (Actor)
- Người dùng chưa xác thực (Guest/Unauthenticated User)
- Hệ thống Shop AI (System)

### 2. Tiền điều kiện (Pre-conditions)
- Người dùng đã có tài khoản được đăng ký trên hệ thống Shop AI.
- Hệ thống mạng và cơ sở dữ liệu hoạt động bình thường.

### 3. Luồng cơ bản (Main Flow)
1. Người dùng truy cập vào trang Đăng nhập và nhập thông tin `Username/Email` cùng `Password`.
2. Người dùng nhấn nút "Đăng nhập".
3. Hệ thống tiếp nhận payload và tiến hành kiểm tra (validate) định dạng dữ liệu đầu vào.
4. Hệ thống truy vấn cơ sở dữ liệu, băm (hash) mật khẩu đầu vào và so sánh với mật khẩu đã lưu.
5. Xác thực thành công, hệ thống kiểm tra Role của người dùng (Admin, Manager, Customer) dựa trên RBAC.
6. Hệ thống tạo và trả về một cặp Token (Access Token chứa thông tin Role/ID sống trong thời gian ngắn, và Refresh Token sống trong thời gian dài).
7. Giao diện lưu Token (vào HttpOnly Cookie hoặc Local Storage) và điều hướng người dùng vào trang chủ tương ứng với quyền hạn (Role) của họ.

### 4. Luồng ngoại lệ & Bẫy dữ liệu (Exception Flows)

**E1: Người dùng nhập sai mật khẩu quá 5 lần liên tiếp**
- *Mô tả:* Chống tấn công dò mật khẩu (Brute-force attack).
- *Xử lý:* Hệ thống sử dụng cơ chế Rate Limiting/Counter. Nếu bộ đếm ghi nhận người dùng nhập sai mật khẩu lần thứ 5:
  - Hệ thống tự động chuyển trạng thái tài khoản sang "Tạm khóa" (Temporarily Locked) trong vòng 30 phút.
  - Trả về mã lỗi HTTP 429 (Too Many Requests) hoặc HTTP 403 (Forbidden) kèm thông báo: *"Tài khoản của bạn đã bị tạm khóa do nhập sai mật khẩu quá 5 lần. Vui lòng thử lại sau 30 phút hoặc sử dụng tính năng Quên Mật Khẩu."*
  - Ghi log cảnh báo bảo mật (Security Warning) vào hệ thống giám sát.

**E2: Token JWT hết hạn (expired) trong lúc phiên làm việc đang diễn ra**
- *Mô tả:* Access Token của JWT hết hạn (thường sau 15-30 phút) khi người dùng đang thao tác click/chuyển trang trên Shop AI.
- *Xử lý:* - Khách hàng không bị văng ra ngoài ngay lập tức. Khi gọi API thất bại với mã lỗi HTTP 401 (Unauthorized) do TokenExpiredError.
  - Frontend (Client) sẽ tự động bắt lỗi 401 này và chạy cơ chế "Silent Refresh". Nó sẽ gửi `Refresh Token` hiện có lên endpoint `/api/auth/refresh`.
  - Hệ thống kiểm tra Refresh Token:
    - Nếu hợp lệ: Cấp phát một Access Token mới và trả về cho Client. Client dùng token mới gọi lại API bị lỗi trước đó (Người dùng không hề hay biết quá trình này).
    - Nếu Refresh Token cũng đã hết hạn hoặc bị thu hồi (Revoked): Hệ thống xóa session cục bộ, điều hướng người dùng về trang Đăng nhập và hiển thị thông báo: *"Phiên đăng nhập đã hết hạn, vui lòng đăng nhập lại."*

**E3: Tài khoản ở trạng thái khóa (Inactive) cố tình đăng nhập**
- *Mô tả:* Người dùng đã bị admin cấm hoặc vô hiệu hóa tài khoản (Status = INACTIVE / BANNED) nhập đúng username và password.
- *Xử lý:* - Ngay tại bước 4 của luồng cơ bản, sau khi xác nhận đúng mật khẩu, hệ thống kiểm tra trường `status` của tài khoản.
  - Vì trạng thái là INACTIVE, hệ thống từ chối cấp JWT.
  - Trả về mã lỗi HTTP 403 (Forbidden) kèm thông báo: *"Tài khoản của bạn đã bị vô hiệu hóa. Vui lòng liên hệ Bộ phận Hỗ trợ Khách hàng (Support) để biết thêm chi tiết."*
  - Không khởi tạo bất kỳ phiên làm việc nào.

### 5. Hậu điều kiện (Post-conditions)
- **Thành công:** Trạng thái đăng nhập của người dùng được duy trì hợp lệ qua JWT, các API được gọi bằng Access Token sẽ bị kiểm soát quyền truy cập chặt chẽ bởi RBAC Interceptor.
- **Thất bại:** Hệ thống giữ nguyên trạng thái Unauthenticated, không rò rỉ bất kỳ thông tin nào về cấu trúc DB hay Token.