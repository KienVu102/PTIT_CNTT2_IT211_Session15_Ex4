# Phần 1: Phân tích logic

## 1. Vai trò của UserDetailsService và PasswordEncoder trong Spring Security

Trong kiến trúc bảo mật của Spring Security, `UserDetailsService` và `PasswordEncoder` là hai thành phần cốt lõi tham gia trực tiếp vào quá trình xác thực người dùng (Authentication Process).

### UserDetailsService

#### Vai trò

Là cầu nối giữa Spring Security và nguồn lưu trữ dữ liệu người dùng như Database, LDAP hoặc File.

#### Chức năng

`UserDetailsService` chỉ định nghĩa một phương thức duy nhất:

```java
UserDetails loadUserByUsername(String username)
```

Khi người dùng thực hiện đăng nhập, Spring Security sẽ truyền giá trị `username` vào phương thức này.

Nhiệm vụ của phương thức:

1. Truy vấn cơ sở dữ liệu để tìm kiếm người dùng.
2. Lấy thông tin tài khoản tương ứng.
3. Chuyển đổi dữ liệu thành đối tượng `UserDetails`.

Đối tượng `UserDetails` thường bao gồm:

* Username
* Password đã được mã hóa (Password Hash)
* Danh sách quyền hạn (`GrantedAuthority`)
* Trạng thái tài khoản (enabled, locked, expired,...)

Nhờ đó Spring Security có thể sử dụng dữ liệu này để thực hiện xác thực và phân quyền.

### PasswordEncoder

#### Vai trò

Chịu trách nhiệm xử lý toàn bộ các tác vụ liên quan đến bảo mật mật khẩu.

#### Chức năng

PasswordEncoder cung cấp hai chức năng chính:

##### Mã hóa mật khẩu

Khi người dùng đăng ký tài khoản:

```java
passwordEncoder.encode(rawPassword);
```

Mật khẩu sẽ được chuyển đổi thành chuỗi Hash trước khi lưu vào Database.

##### Kiểm tra mật khẩu

Khi đăng nhập:

```java
passwordEncoder.matches(rawPassword, encodedPassword);
```

Spring Security sẽ so sánh mật khẩu người dùng nhập với chuỗi Hash đã lưu trong cơ sở dữ liệu mà không cần giải mã mật khẩu.

Nhờ đó hệ thống không bao giờ phải lưu hoặc xử lý mật khẩu dưới dạng văn bản thuần túy.

---

## 2. Sự nguy hiểm của Plain Text / NoOpPasswordEncoder và ưu điểm của BCrypt

### Tại sao Plain Text và NoOpPasswordEncoder nguy hiểm?

`NoOpPasswordEncoder` thực chất không thực hiện bất kỳ thao tác mã hóa nào.

Ví dụ:

```text
Mật khẩu người dùng: 123456
Dữ liệu lưu trong DB: 123456
```

Điều này dẫn đến nhiều rủi ro nghiêm trọng.

### Rủi ro từ bên trong (Insider Threats)

Những người có quyền truy cập vào hệ thống như:

* Quản trị viên cơ sở dữ liệu
* Kỹ sư vận hành
* Nhân viên hỗ trợ kỹ thuật

đều có thể đọc trực tiếp mật khẩu của người dùng.

### SQL Injection và Data Breach

Nếu hệ thống gặp các lỗ hổng như:

* SQL Injection
* Rò rỉ dữ liệu
* Lộ file backup

thì toàn bộ mật khẩu sẽ bị lộ ngay lập tức.

Kẻ tấn công không cần thực hiện bất kỳ bước giải mã nào.

### Hiệu ứng Domino

Nhiều người dùng có thói quen sử dụng cùng một mật khẩu cho:

* Email
* Ngân hàng điện tử
* Mạng xã hội
* Các dịch vụ trực tuyến khác

Do đó việc lộ mật khẩu tại một hệ thống có thể kéo theo việc mất quyền kiểm soát nhiều tài khoản khác.

---

## Tại sao BCryptPasswordEncoder được khuyến nghị?

BCrypt là thuật toán băm mật khẩu một chiều (One-way Hashing) dựa trên thuật toán Blowfish.

Đây là một trong những chuẩn bảo mật phổ biến nhất hiện nay.

### Cơ chế Salt tự động

Mỗi lần mã hóa cùng một mật khẩu:

```text
password123
```

BCrypt sẽ tạo ra chuỗi Hash khác nhau.

Ví dụ:

```text
$2a$10$Abc...
$2a$10$Xyz...
```

Mặc dù đều được tạo từ cùng một mật khẩu.

Điều này giúp ngăn chặn hiệu quả các cuộc tấn công bằng Rainbow Table.

### Adaptive Hashing (Work Factor)

BCrypt cho phép cấu hình độ mạnh thông qua tham số:

```java
new BCryptPasswordEncoder(strength);
```

Ví dụ:

```java
new BCryptPasswordEncoder(10);
new BCryptPasswordEncoder(12);
new BCryptPasswordEncoder(14);
```

Giá trị càng cao thì số vòng tính toán càng lớn.

Ưu điểm:

* Người dùng gần như không cảm nhận được độ trễ.
* Kẻ tấn công phải tiêu tốn lượng tài nguyên khổng lồ để brute-force.

Nhờ đó BCrypt vẫn duy trì hiệu quả bảo mật ngay cả khi phần cứng ngày càng mạnh hơn.

---

# Phần 2: Thực thi

## Sơ đồ luồng xác thực hệ thống

```mermaid
graph TD
    A[Client / Login Request] -->|1. Gửi username & password thô| B(UsernamePasswordAuthenticationFilter)
    B -->|2. Tạo Authentication Token| C(AuthenticationManager)
    C -->|3. Ủy quyền xác thực| D(DaoAuthenticationProvider)

    D -->|4. Gọi loadUserByUsername| E(CustomUserDetailsService)
    E -->|5. Truy vấn dữ liệu người dùng| F[(Database)]
    F -->|6. Trả về thông tin User entity| E
    E -->|7. Chuyển đổi thành UserDetails object| D

    D -->|8. Truyền mật khẩu thô & Password Hash| G(BCryptPasswordEncoder)
    G -->|9. Thực hiện kiểm tra matches| G
    G -->|10. Trả về kết quả khớp/không khớp| D

    D -->|11. Trả về Authentication Object đã xác thực| C
    C -->|12. Lưu thông tin vào SecurityContext| B
    B -->|13. Phản hồi đăng nhập thành công| A

    style E fill:#f9f,stroke:#333,stroke-width:2px
    style G fill:#bbf,stroke:#333,stroke-width:2px
    style F fill:#f96,stroke:#333,stroke-width:2px
```

## Giải thích các thành phần trong sơ đồ

### UsernamePasswordAuthenticationFilter

Đây là bộ lọc đầu tiên tiếp nhận yêu cầu đăng nhập.

Nhiệm vụ:

1. Chặn HTTP POST Request gửi tới endpoint đăng nhập.
2. Đọc username và password từ form.
3. Tạo Authentication Token ban đầu.
4. Chuyển yêu cầu sang AuthenticationManager.

---

### AuthenticationManager và DaoAuthenticationProvider

Đây là trung tâm điều phối quá trình xác thực.

#### AuthenticationManager

* Nhận yêu cầu xác thực.
* Chuyển tiếp đến Provider phù hợp.

#### DaoAuthenticationProvider

* Thực hiện xác thực bằng dữ liệu từ Database.
* Gọi `UserDetailsService` để lấy thông tin người dùng.
* Gọi `PasswordEncoder` để kiểm tra mật khẩu.
* Trả về Authentication đã xác thực thành công.

---

### CustomUserDetailsService

Đây là thành phần được lập trình viên tự xây dựng.

Nhiệm vụ:

1. Nhận username từ DaoAuthenticationProvider.
2. Truy vấn Repository hoặc Database.
3. Lấy thông tin tài khoản.
4. Chuyển đổi thành đối tượng UserDetails.

Ví dụ quyền hạn có thể bao gồm:

```text
ROLE_USER
ROLE_LIBRARIAN
ROLE_ADMIN
```

Các quyền này sẽ được Spring Security sử dụng trong quá trình phân quyền truy cập.

---

### BCryptPasswordEncoder

Đây là thành phần chịu trách nhiệm kiểm tra mật khẩu.

Quá trình hoạt động:

1. Nhận mật khẩu người dùng vừa nhập.
2. Nhận chuỗi Hash đọc từ Database.
3. Thực hiện:

```java
passwordEncoder.matches(rawPassword, encodedPassword);
```

4. Trả về kết quả:

* `true` nếu khớp
* `false` nếu không khớp

Nhờ cơ chế này, hệ thống không cần giải mã mật khẩu và luôn đảm bảo mật khẩu được bảo vệ an toàn trong cơ sở dữ liệu.

---

## Kết luận

Trong Spring Security, `UserDetailsService` và `PasswordEncoder` là hai thành phần trọng tâm của quá trình xác thực người dùng.

* `UserDetailsService` chịu trách nhiệm truy xuất dữ liệu tài khoản từ Database.
* `PasswordEncoder` chịu trách nhiệm mã hóa và kiểm tra mật khẩu một cách an toàn.
* Việc sử dụng `BCryptPasswordEncoder` giúp chống lại các cuộc tấn công như Rainbow Table và Brute Force.
* Toàn bộ quy trình được điều phối thông qua `AuthenticationManager`, `DaoAuthenticationProvider` và `SecurityContext`, tạo thành một cơ chế xác thực hoàn chỉnh, an toàn và phù hợp cho các hệ thống quản lý hiện đại.
