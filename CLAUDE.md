# Project: Landing Page — Authentication Pages

## Mục lục
- [Tổng quan](#tổng-quan)
- [Trang Login](#trang-login)
- [Trang Register](#trang-register)
- [Design System](#design-system)
- [Quy tắc chung cho trang tương lai](#quy-tắc-chung-cho-trang-tương-lai)

---

## Tổng quan

**Mục đích:** Xây dựng trang đăng nhập (login) và đăng ký (register) cho landing page.

**Công nghệ sử dụng:**
- Tailwind CSS (CDN)
- Lucide Icons
- Google Fonts: Poppins (heading/bold) + Inter (body/regular)
- Vanilla JavaScript

**Theme:** Dark mode toàn bộ, màu chủ đạo cam (#DF6B33), nền tối (#090A14).

---

## Trang Login

**File:** `login.html`

### Thành phần
1. Logo + tiêu đề "Welcome Back" + mô tả
2. Trường **Email** — bắt buộc, format `@gmail.com`
3. Trường **Password** — bắt buộc, tối thiểu 6 ký tự
4. Toggle hiện/ẩn password (Lucide `eye` / `eye-off`)
5. Checkbox **Remember me** (tùy chọn)
6. Liên kết **Forgot password?** (màu cam)
7. Nút **Sign In** (CTA cam, hover glow effect)
8. Divider "Or continue with"
9. Nút social login: **Google**, **GitHub**, **Facebook**
10. Liên kết chuyển sang **Create account** → `register.html`

### Validation
- Email: regex `/^[a-zA-Z0-9._%+-]+@gmail\.com$/`
- Password: tối thiểu 6 ký tự
- Validation trigger: `onblur` (khi rời ô) và `onsubmit`
- Error: border đỏ + glow đỏ + thông báo bên dưới ô nhập (không popup)
- Valid: border xanh + glow xanh
- Submit thành công: spinner → icon check xanh → quay lại trạng thái ban đầu

---

## Trang Register

**File:** `register.html`

### Thành phần
1. Logo + tiêu đề "Create Account" + mô tả
2. Trường **Full Name** — bắt buộc, tối thiểu 2 ký tự
3. Trường **Email** — bắt buộc, format `@gmail.com`
4. Trường **Phone Number** — tùy chọn, đúng 10 chữ số
5. Trường **Gender** — tùy chọn, dropdown (Male / Female / Other / Prefer not to say)
6. Trường **Address** — tùy chọn
7. Trường **Password** — bắt buộc, tối thiểu 6 ký tự
8. Trường **Confirm Password** — bắt buộc, phải trùng với password
9. Toggle hiện/ẩn password cho cả 2 trường
10. Checkbox **I agree to the Terms of Service and Privacy Policy** — bắt buộc
11. Nút **Create Account** (CTA cam, hover glow effect)
12. Divider "Or sign up with"
13. Nút social login: **Google**, **GitHub**, **Facebook**
14. Liên kết quay lại **Sign in** → `login.html`

### Validation
- Full Name: bắt buộc, ≥ 2 ký tự
- Email: regex `/^[a-zA-Z0-9._%+-]+@gmail\.com$/`
- Phone: tùy chọn, đúng 10 chữ số `[0-9]{10}`
- Password: bắt buộc, ≥ 6 ký tự
- Confirm Password: bắt buộc, phải trùng với password
- Terms: bắt buộc check
- Validation trigger: `onblur` (khi rời ô) và `onsubmit`
- Error: border đỏ + thông báo bên dưới ô nhập (không popup)
- Valid: border xanh + glow xanh
- Submit thành công: spinner → icon check xanh → redirect sang `login.html` sau 2s

---

## Design System

### Màu sắc
| Vai trò | Giá trị |
|---|---|
| Background | `#090A14` |
| Card / Surface | `#111827` → `#0d1117` (gradient) |
| Border | `#1f2937` |
| Primary / CTA | `#DF6B33` |
| Primary Hover | `#C25A27` |
| Text Primary | `#f9fafb` |
| Text Secondary | `#6b7280` |
| Text Muted | `#4b5563` |
| Error | `#ef4444` |
| Valid | `#22c55e` |

### Font chữ
| Loại | Font | Weight |
|---|---|---|
| Tiêu đề, nút | Poppins | 700–800 |
| Nội dung, label | Inter | 400–500 |

### CSS Classes tùy chỉnh
```
.input-field       — trường nhập mặc định (nền tối, viền xám)
.input-field:focus — viền cam khi focus
.input-field.error — viền đỏ + glow đỏ
.input-field.input-valid — viền xanh + glow xanh

.primary-btn       — nút CTA cam
.primary-btn:hover — hover: nền đậm hơn + glow effect
.primary-btn:active — scale 0.98

.card              — card form (gradient nền, viền mỏng, shadow)

.social-btn        — nút social login (nền tối, viền xám)
.social-btn:hover  — hover: viền sáng hơn, nền nhạt

.checkbox-custom   — checkbox tùy chỉnh (khi checked: nền cam)

.glow-effect       — glow effect màu cam quanh logo

.float-1/2/3      — animation float cho background blobs
```

### Lucide Icons sử dụng
| Icon | Dùng cho |
|---|---|
| `zap` | Logo login |
| `user-plus` | Logo register |
| `mail` | Trường email |
| `lock` | Trường password |
| `eye` / `eye-off` | Toggle hiện/ẩn password |
| `shield-check` | Confirm password |
| `user` | Full name |
| `phone` | Phone number |
| `heart` | Gender |
| `map-pin` | Address |
| `alert-circle` | Thông báo lỗi |
| `arrow-right` | Icon trong nút CTA |
| `chevron-down` | Dropdown gender |

---

## Quy tắc chung cho trang tương lai

### 1. Theme màu sắc
- Luôn sử dụng `background-color: #090A14` cho body
- Luôn sử dụng màu `#DF6B33` cho CTA buttons và accent
- Luôn dùng gradient `#111827 → #0d1117` cho card surfaces
- Luôn dùng `border: 1px solid #1f2937` cho card và input

### 2. Font chữ
- Tiêu đề (h1, h2, nút): `font-family: 'Poppins'` với `font-weight: 700–800`
- Nội dung (label, text): `font-family: 'Inter'` với `font-weight: 400–500`

### 3. Responsive
- Sử dụng Tailwind utility classes
- Container chính: `w-full max-w-md` (hoặc `max-w-lg` cho form rộng hơn)
- Body: `min-h-screen flex items-center justify-center p-4`
- Register page: `overflow-y-auto` trên body để scroll nếu cần

### 4. Lucide Icons
- Import: `<script src="https://unpkg.com/lucide@latest/dist/umd/lucide.min.js"></script>`
- Init: `lucide.createIcons();` ngay đầu script
- Khi thay đổi icon động (vd: toggle): gọi lại `lucide.createIcons();`

### 5. Validation
- Validation trigger: **chỉ** `onblur` và `onsubmit`, **không dùng** `oninput` vì gây lag UX
- Error hiển thị: border đỏ + thông báo bên dưới field (không alert/popup)
- Valid state: border xanh + glow xanh
- Cần import CSS classes: `.error`, `.input-valid`, `.input-field`

### 6. Liên kết giữa các trang
- Login ↔ Register: `href="login.html"` / `href="register.html"`
- Tất cả link dạng CTA dùng màu `#DF6B33`, hover `#C25A27`

### 7. Hiệu ứng
- Background blobs: 3 divs với animation `float` và `radial-gradient(circle, #DF6B33, transparent)`
- Hover buttons: `box-shadow: 0 4px 20px rgba(223, 107, 51, 0.35)`
- Active buttons: `transform: scale(0.98)`
- Input transitions: `transition: border-color 0.2s ease, box-shadow 0.2s ease`
