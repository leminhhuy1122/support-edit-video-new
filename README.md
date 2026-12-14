# Support Edit Video V2 (v2.1.1) — Windows & macOS Studio

**Support Edit Video V2** là ứng dụng **AI Studio biên tập & sản xuất video tự động trên Windows và macOS**, chạy trên kiến trúc **OpenMontage** — hỗ trợ dựng Talking-Head chuyên nghiệp, **cắt Clip dọc 9:16 từ Link YouTube dài**, **tạo video quảng cáo Web App bằng HyperFrames + lồng tiếng Việt**, **chat chỉnh sửa trực tiếp với AI**, **AI Visual & Audio QA** và **sản xuất video hàng loạt**.

---

## ⬇️ Tải xuống — Bản All-in-One (Windows & macOS)

> **Bản All-in-One:** Đã tích hợp sẵn mọi động cơ cốt lõi (FFmpeg có `libass`, Whisper tiếng Việt cục bộ, nhận diện khuôn mặt ONNX UltraFace, 6 Skill OpenMontage + Kho 13 Pipeline & 5 Style Playbooks). Tải đúng **1 file cài đặt** tương ứng hệ điều hành, cài xong dùng ngay — **không cần tải thêm mô hình hay thuê VPS**.

| Hệ điều hành | Link tải trực tiếp (v2.1.1) | Dành cho máy |
| :--- | :--- | :--- |
| **Windows (64-bit)** | [**⬇️ Support-Edit-Video-2.1.1-setup-x64.exe**](https://github.com/leminhhuy1122/support-edit-video-new/releases/download/v2.1.1/Support-Edit-Video-2.1.1-setup-x64.exe) | Windows 10 / 11 (x64) |
| **macOS Apple Silicon** | [**⬇️ Support-Edit-Video-2.1.1-mac-arm64.dmg**](https://github.com/leminhhuy1122/support-edit-video-new/releases/download/v2.1.1/Support-Edit-Video-2.1.1-mac-arm64.dmg) | Mac chip **M1 / M2 / M3 / M4** *(có tăng tốc Metal GPU)* |
| **macOS Intel** | [**⬇️ Support-Edit-Video-2.1.1-mac-x64.dmg**](https://github.com/leminhhuy1122/support-edit-video-new/releases/download/v2.1.1/Support-Edit-Video-2.1.1-mac-x64.dmg) | Mac chip **Intel** |
| **Tất cả phiên bản** | [**📦 Xem trang Releases**](https://github.com/leminhhuy1122/support-edit-video-new/releases/latest) | Luôn cập nhật đồng thời cả Windows & macOS |

> **🔑 Lấy License Key & Hỗ trợ:** Nếu bạn muốn lấy Key kích hoạt sử dụng ứng dụng, vui lòng liên hệ qua Zalo tại đây: [**💬 Zalo: 0987653801**](https://zalo.me/0987653801)

---

## 🚀 Hướng dẫn cài đặt nhanh

### Trên Windows
1. Tải file **`Support-Edit-Video-2.1.1-setup-x64.exe`** ở bảng trên.
2. Nhấn đúp cài đặt *(nếu đang mở bản cũ, tắt app trước khi cài đè — **giữ nguyên 100%** License Key & API Key)*.
3. Mở app → nhập **License Key** → dán **API Key** trong Cài đặt và bắt đầu dựng video.

### Trên macOS (Apple Silicon & Intel)
1. Tải đúng bản **`.dmg`** phù hợp với máy Mac của bạn *(kiểm tra tại **Menu Apple  → Giới thiệu về máy Mac này** — thấy chữ **Apple M1/M2/M3/M4** thì chọn bản **Apple Silicon**; thấy **Intel** thì chọn bản **Intel**)*.
2. Mở file `.dmg` và kéo biểu tượng **Support Edit Video** vào thư mục **Applications**.
3. **Lần mở đầu tiên** *(nếu macOS hiện cảnh báo ứng dụng chưa được Apple xác minh)*:
   - Mở **Terminal** và dán đúng 1 dòng lệnh sau rồi bấm Enter:
     ```bash
     xattr -cr "/Applications/Support Edit Video.app"
     ```
   - Sau đó mở **Support Edit Video** bình thường từ Launchpad / Applications → nhập **License Key** & **API Key** là dùng y hệt trên Windows!

> **Đồng bộ cập nhật cả 2 hệ điều hành:** Mỗi khi có phiên bản mới, cả Windows và macOS đều được phát hành cùng lúc và tự hiện thông báo cập nhật ngay trong ứng dụng. Cài đè bản mới luôn **giữ nguyên 100%** License Key, API Key và dự án đã lưu.

---

## ✨ Tính năng chính (Giống nhau 100% trên Windows & macOS)

### 1. Giao diện Studio 3 vùng & System Doctor
- **Sidebar Thư viện Dự án:** Lưu trữ, quản lý và mở xem lại nhanh mọi video/clip đã sản xuất.
- **Sân khấu Preview trực tiếp (`9:16` / `16:9`):** Tự dựng nhanh bản xem trước 540p ngay trong app trước khi xuất HD.
- **System Doctor (Cài đặt):** Kiểm tra nhanh trạng thái công cụ (`FFmpeg`, `Whisper`, `yt-dlp`, `HyperFrames`, `CIT Voice`).

### 2. Bộ 6 Skill chuẩn OpenMontage + Kho Skill 3 tầng
Kèm **13 Pipeline Definitions**, **5 Style Playbooks**, trình duyệt **Kho Skill** trực tiếp trong app và nút **`+ Tạo Skill mới`**:

| Skill tích hợp sẵn | Chuyên dụng cho |
| :--- | :--- |
| **OpenMontage · Talking-Head Pro** | Cắt khoảng lặng giữ nhịp thở, zoom bám khuôn mặt, phụ đề Kinetic & thẻ dữ liệu gọn gàng |
| **OpenMontage · YouTube Clip Factory** | Lọc đoạn cao trào từ video YouTube & Podcast dài, chia khung dọc `9:16` kèm Hook & SFX |
| **OpenMontage · Quảng Cáo HyperFrames** | Tạo video quảng cáo Web App / sản phẩm bằng HyperFrames chuẩn `premium-minimalist` |
| **OpenMontage · Explainer & Dữ Liệu** | Giải thích kiến thức, tài chính, biểu đồ & sơ đồ trực quan dễ hiểu |
| **OpenMontage · Cinematic & Story** | Kể chuyện, vlog, phim tài liệu ngắn với cân màu điện ảnh & nhịp dựng giàu cảm xúc |
| **OpenMontage · Việt Hóa & Lồng Tiếng** | Chuẩn hóa dịch thuật, đồng bộ phụ đề tiếng Việt & lồng tiếng mượt mà |

### 3. Bốn dây chuyền sản xuất ngay trên máy tính
1. **Biên tập `1 Video` (4 bước + Chat AI Bước 4):** Nhắn thẳng tiếng Việt (*hạ phụ đề, đổi cỡ chữ, cắt đoạn nói nhầm, đổi nhạc nền...*) → AI sửa thật và tự dựng lại bản xem trước ngay lập tức, có nút **Hoàn tác** 1 chạm.
2. **Sản xuất `Hàng loạt (Batch)`:** Chọn nhiều video, chạy tuần tự tự dọn RAM/tệp tạm sau từng video, hỗ trợ chạy lại file lỗi.
3. **`YouTube → Clip 9:16`:** Dán link YouTube dài → AI lọc đoạn đắt giá nhất, chỉ tải đúng phân đoạn cần cắt và dựng thành clip dọc `9:16`.
4. **`Quảng Cáo Trang Web / Sản Phẩm`:** Tự chụp giao diện thật (Desktop & Mobile) từ URL trang web, tạo 3 hướng Hook A/B/C, dựng chuyển động `1080×1920`, chọn 6 bản nhạc nền BGM + SFX chuẩn `-14 LUFS`, xuất kèm phụ đề `.srt` (chạy độc lập 100% trên cả Windows & macOS).

### 4. AI Visual & Audio QA + Bảo mật cục bộ
- **AI Visual & Audio QA:** Tự rà soát 4 khung hình đầu/giữa/cuối để phát hiện lỗi hiển thị và đo chuẩn âm lượng `-14 LUFS` trước khi xuất bản.
- **100% xử lý cục bộ, bảo mật tuyệt đối:** Video gốc không bao giờ bị ghi đè hay tải lên máy chủ ngoài. API Key được mã hóa bằng **Windows DPAPI** (Windows) hoặc **macOS Keychain** (Mac), gắn riêng theo **License Key KHO KEY**.
