<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset=".github/media/zago-mobile-dark.webp">
    <source media="(max-width: 600px)" srcset=".github/media/zago-mobile-light.webp">
    <source media="(prefers-color-scheme: dark)" srcset=".github/media/zago-dark.webp">
    <img src=".github/media/zago-light.webp" width="100%" alt="ZAGO — Nhắn tin gọn hơn. Kết nối gần hơn.">
  </picture>
</p>

<p align="center">
  <strong>Nhiều tài khoản Zalo trong một ứng dụng.</strong><br>
  Nhắn tin, gọi video và dùng trợ lý AI cục bộ trên Windows và Linux.
</p>

<p align="center">
  <a href="https://github.com/zuong-mew-mew/zago-releases/releases/latest/download/ZAGO-setup.exe"><img src=".github/media/windows.webp" width="258" alt="Tải ZAGO cho Windows x64 (EXE)"></a>
  <a href="https://github.com/zuong-mew-mew/zago-releases/releases/latest/download/zago.x86_64.rpm"><img src=".github/media/fedora.webp" width="258" alt="Tải ZAGO cho Fedora 45 x86_64 (RPM)"></a>
</p>

<p align="center">
  <a href="#khám-phá-zago">Xem giao diện</a> &nbsp;·&nbsp;
  <a href="https://github.com/zuong-mew-mew/zago-releases/releases">Các phiên bản</a> &nbsp;·&nbsp;
  <a href="#hỗ-trợ">Báo lỗi</a>
</p>

## Cài đặt

[![Phiên bản ZAGO mới nhất](https://img.shields.io/github/v/release/zuong-mew-mew/zago-releases?label=ZAGO&labelColor=17365d&color=0969da)](https://github.com/zuong-mew-mew/zago-releases/releases/latest) &nbsp; [Có gì mới?](https://github.com/zuong-mew-mew/zago-releases/releases/latest)

### Windows x64

1. Tải [ZAGO-setup.exe](https://github.com/zuong-mew-mew/zago-releases/releases/latest/download/ZAGO-setup.exe). Nếu đang cập nhật, hãy lưu bản nháp rồi nhấn <kbd>Ctrl</kbd> + <kbd>Q</kbd> để thoát hẳn ZAGO.
2. Chạy bộ cài, làm theo hướng dẫn rồi mở **ZAGO** từ menu **Start**.

### Fedora 45 · x86_64

Tải [gói RPM](https://github.com/zuong-mew-mew/zago-releases/releases/latest/download/zago.x86_64.rpm) hoặc dán cả hai dòng sau vào Terminal để cài và mở ZAGO.

```bash
zago_repo=https://github.com/zuong-mew-mew/zago-releases
sudo dnf install "$zago_repo/releases/latest/download/zago.x86_64.rpm" && zago --gui
```

<details>
<summary><strong>Ubuntu, Debian và các bản Linux khác</strong></summary>

Trên Linux x86_64 có giao diện đồ họa, bạn có thể dùng **Podman** và **Distrobox 1.8 trở lên** để chạy bản Fedora 45. Lần cài đầu tiên sẽ tải thêm môi trường Fedora.

Sau khi cài hai công cụ này, chạy các lệnh sau bằng tài khoản thường. Xác nhận khi DNF hỏi.

```bash
zago_repo=https://github.com/zuong-mew-mew/zago-releases
zago_rpm="$zago_repo/releases/latest/download/zago.x86_64.rpm"
distrobox create --yes --no-entry --name zago-f45 \
  --image registry.fedoraproject.org/fedora-toolbox:45 &&
distrobox enter zago-f45 -- sudo dnf install "$zago_rpm" &&
distrobox enter zago-f45 -- distrobox-export \
  --app /usr/share/applications/zago.desktop &&
distrobox enter zago-f45 -- zago --gui
```

Lần sau, mở **ZAGO** từ menu ứng dụng của máy.

</details>

## Khám phá ZAGO

Mở Zalo trên điện thoại, quét mã QR trong cửa sổ ZAGO rồi xác nhận đăng nhập.

<p align="center">
  <picture>
    <source media="(max-width: 520px)" srcset=".github/media/studio-an-compact.webp">
    <img src=".github/media/studio-an.webp" alt="Giao diện ZAGO với dữ liệu mẫu của nhóm Studio An, khung trả lời và nhãn dán" width="820">
  </picture>
</p>

| Thao tác | Cách thực hiện |
| :-- | :-- |
| **Tài&nbsp;khoản** | Bấm ảnh đại diện → **Thêm tài khoản**. Bấm lại ảnh để chuyển tài khoản. |
| **Tìm&nbsp;kiếm** | Gõ tên, dùng <kbd>↑</kbd> <kbd>↓</kbd> để chọn, nhấn <kbd>Enter</kbd> để mở hội thoại. |
| **Soạn&nbsp;tin** | Trong cuộc trò chuyện, nhấn <kbd>/</kbd> để chuyển đến ô nhắn tin. |
| **Nhãn&nbsp;dán** | Mở kho nhãn dán, chọn **Tạo từ ảnh** để tách nền ngay trên máy. |
| **AI&nbsp;cục&nbsp;bộ** | Vào **Cài đặt → Tiện ích → Trợ lý AI (LLM)**, nhập địa chỉ máy chủ Ollama và tên mô hình đang chạy rồi chọn **Kiểm tra kết nối**. |

## Hỗ trợ

[Xem các lỗi đã báo](https://github.com/zuong-mew-mew/zago-releases/issues) hoặc [tạo báo cáo mới](https://github.com/zuong-mew-mew/zago-releases/issues/new). Ghi rõ phiên bản ZAGO, hệ điều hành và cách tái hiện lỗi. Nếu đính kèm ảnh, hãy che số điện thoại, mã QR đăng nhập và tin nhắn riêng tư.

---

ZAGO là dự án cộng đồng phát triển từ ctdozlite, hoạt động độc lập với Zalo và VNG.
