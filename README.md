<div align="center">

# 🍏 gibMacOS
**Py2/Py3 script to download macOS components direct from Apple**

[![GitHub Stars](https://img.shields.io/github/stars/corpnewt/gibMacOS?style=for-the-badge&color=ffd700)](https://github.com/corpnewt/gibMacOS/stargazers)
[![Python Version](https://img.shields.io/badge/python-2.7%20%7C%203.x-3776ab?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey?style=for-the-badge)](https://github.com/corpnewt/gibMacOS)

---

Bộ script mạnh mẽ cho phép tải trực tiếp các thành phần cài đặt macOS từ máy chủ Apple. Đặc biệt hỗ trợ tạo USB cài đặt Internet Recovery ngay trên Windows bằng công cụ `dd` và `7zip`.

[📥 Features](#-features) • [⚠️ Important Notes](#-important-notes) • [🚀 Quick Start](#-quick-start) • [🙌 Credits](#-thanks-to)

</div>

---

## ✨ Features

- **Tải trực tiếp từ Apple:** Lấy dữ liệu từ máy chủ chính thức của Apple, đảm bảo tính nguyên bản và an toàn.
- **Hỗ trợ đa nền tảng:** Chạy tốt trên cả Windows (thông qua Python), macOS và Linux.
- **Tạo USB Recovery (Windows):** Tích hợp công cụ giúp người dùng Windows có thể tạo USB mồi (Internet Recovery) để cài đặt macOS trên máy Hackintosh.

---

## ⚠️ Important Notes

> [!WARNING]
> ### Thay đổi từ macOS 11 (Big Sur) trở đi:
> * **Internet Recovery USB:** Apple đã thay đổi cách phân phối hệ điều hành. Do đó, **không thể** tạo USB Internet Recovery cho Big Sur trở lên thông qua `MakeInstall` trên Windows.
> * **Hỗ trợ ngược:** Các phiên bản từ **Catalina trở về trước** vẫn hoạt động bình thường với phương pháp này.

> [!NOTE]
> ### Phân phối qua InstallAssistant.pkg:
> Kể từ Big Sur, Apple phân phối OS qua tệp `InstallAssistant.pkg`.
> * Bạn **không cần** sử dụng `BuildmacOSInstallApp.command` để tạo ứng dụng cài đặt nữa.
> * Chỉ cần chạy tệp `.pkg` này trên macOS, ứng dụng cài đặt sẽ tự động được đưa vào thư mục `/Applications`.

---

## 🚀 Quick Start

1. **Tải script:** Clone hoặc tải ZIP từ repository này.
2. **Chạy script:**
   - Trên **Windows**: Chạy `gibMacOS.bat`.
   - Trên **macOS/Linux**: Chạy `gibMacOS.command` hoặc `python gibMacOS.py`.
3. **Chọn phiên bản:** Nhập số tương ứng với phiên bản macOS bạn muốn tải (ví dụ: 10.15 cho Catalina).
4. **Tạo USB (Chỉ dành cho Catalina trở xuống):**
   - Chạy `MakeInstall.bat` với quyền Administrator.
   - Làm theo hướng dẫn để format USB và ghi đĩa.

---

## 🙌 Thanks To

Dự án này được xây dựng dựa trên sự đóng góp và ý tưởng từ:
* **FoxletFox**: Dự án *FetchMacOS* và sơ đồ thiết lập URL.
* **munki**: Các *macadmin-scripts* hữu ích.
* **timsutton**: Dự án *brigadier*.
* **wolfmannight**: Dự án *manOSDownloader_rc* - nền tảng của `BuildmacOSInstallApp.command`.

---

<div align="center">

**Congtuhaixinhzai**

[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://facebook.com/macforce2601)
[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/lzhoang2601)

</div>
