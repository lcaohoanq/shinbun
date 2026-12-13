---
title: Pacman vs Yay vs Paru - So sánh các Package Manager trên Arch Linux
published: 2026-12-13
description: 'Tìm hiểu sự khác nhau giữa Pacman, Yay và Paru trên Arch Linux. Ba công cụ quản lý package phổ biến và cách lựa chọn công cụ phù hợp.'
image: "pacman-yay-paru.png"
tags: [Linux, Arch Linux, Package Manager]
category: 'Linux'
draft: true
lang: 'vi'
---

# Pacman

**Pacman** (Package Manager) là trình quản lý package mặc định của Arch Linux. Đây là công cụ cốt lõi được sử dụng để cài đặt, cập nhật, gỡ bỏ và quản lý các package từ repository chính thức của Arch Linux.

Một số lệnh Pacman thường dùng:

```bash
# Đồng bộ database và cập nhật toàn bộ hệ thống
sudo pacman -Syu

# Cài đặt package
sudo pacman -S package_name

# Gỡ bỏ package
sudo pacman -R package_name

# Tìm kiếm package
pacman -Ss package_name

# Kiểm tra package đã cài đặt
pacman -Qs package_name
```

Điểm hạn chế của Pacman là nó không hỗ trợ trực tiếp việc cài đặt package từ **AUR (Arch User Repository)**. Nếu muốn sử dụng AUR, bạn cần tự tải source và build package hoặc sử dụng một AUR helper.

# Yay

**Yay (Yet Another Yogurt)** là một AUR helper được viết bằng Go, giúp đơn giản hóa việc tìm kiếm, cài đặt và cập nhật package từ AUR.

Điểm tiện lợi của Yay là nó hoạt động tương tự Pacman. Bạn có thể sử dụng những lệnh quen thuộc mà không cần thay đổi quá nhiều thói quen.

Ví dụ:

```bash
# Cập nhật hệ thống và package từ AUR
yay -Syu

# Cài đặt package
yay -S package_name

# Tìm kiếm package
yay -Ss package_name

# Gỡ bỏ package
yay -R package_name

# Cập nhật package từ AUR
yay -Sua
```

Yay phù hợp với những người muốn một công cụ đơn giản, dễ sử dụng và có trải nghiệm gần giống Pacman.

# Paru

**Paru** là một AUR helper được viết bằng Rust. Tương tự Yay, Paru hỗ trợ quản lý package từ cả repository chính thức và AUR.

Paru cũng cung cấp các lệnh tương tự Pacman:

```bash
# Cập nhật hệ thống
paru -Syu

# Cài đặt package
paru -S package_name

# Tìm kiếm package
paru -Ss package_name

# Gỡ bỏ package
paru -R package_name

# Chỉ cập nhật package từ AUR
paru -Sua
```

Một điểm đáng chú ý của Paru là khả năng hiển thị và xem lại các thay đổi trong PKGBUILD trước khi tiến hành build package. Điều này hữu ích khi bạn muốn kiểm tra những gì đang được thực thi trong quá trình cài đặt từ AUR.

# Pacman vs Yay vs Paru

| Tiêu chí | Pacman | Yay | Paru |
|---|---|---|---|
| Loại công cụ | Package Manager | AUR Helper | AUR Helper |
| Ngôn ngữ | C | Go | Rust |
| Official Repository | Yes | Yes | Yes |
| AUR Support | No | Yes | Yes |
| Dependency Resolution | Yes | Yes | Yes |
| Giao diện CLI | Yes | Yes | Yes |

## Nên sử dụng công cụ nào?

- **Pacman:** Lựa chọn mặc định để quản lý package từ repository chính thức. Đây là công cụ mà mọi người dùng Arch Linux nên biết.
- **Yay:** Phù hợp nếu bạn muốn một AUR helper đơn giản, quen thuộc và dễ sử dụng.
- **Paru:** Phù hợp nếu bạn thích Rust và muốn có thêm khả năng kiểm tra PKGBUILD trong quá trình cài đặt.

## Kết luận

Pacman, Yay và Paru không hoàn toàn là ba công cụ cạnh tranh trực tiếp với nhau.

Pacman là nền tảng quản lý package của Arch Linux, trong khi Yay và Paru mở rộng trải nghiệm đó bằng cách hỗ trợ AUR.

Cá nhân mình nghĩ bạn không cần cài đặt cả Yay và Paru cùng lúc. Hãy chọn một AUR helper phù hợp với workflow của mình. Dù sử dụng công cụ nào, hãy luôn kiểm tra PKGBUILD trước khi cài đặt package từ AUR vì đây là các package do cộng đồng đóng góp, không được Arch Linux chính thức kiểm duyệt như repository chính thức.
