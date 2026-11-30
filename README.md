# DevTool-AOV

Công cụ kiểm tra và phân tích runtime **Unity IL2CPP** & **XLua** trên nền tảng **iOS (`arm64`, Non-Jailbreak)**, sử dụng giao diện **UIKit Native** tối giản (Obsidian Monolith) kết hợp **AI Agent** hỗ trợ tra cứu metadata và thử nghiệm Lua/Hook tự động.

> **Mục đích sử dụng:** Dự án được xây dựng thuần túy cho **mục đích học tập, nghiên cứu kiến trúc Unity IL2CPP, cơ chế XLua VM, kỹ thuật hook ARM64 trên iOS và phát triển UIKit overlay**. Vui lòng không sử dụng mã nguồn cho các hành vi vi phạm điều khoản dịch vụ hoặc gây ảnh hưởng đến hệ thống trực tuyến của bên thứ ba.

---

## Tải về (Download)

> **Lưu ý:** Vui lòng tải bản phát hành (`.dylib` / `.deb` / `.ipa`) trực tiếp tại mục **[Releases](https://github.com/HHNiOS/DevTool-AOV/releases)** của repository.

---

## Tính năng chính

- **Explorer (All-DLL Inspector)**
  - Duyệt danh sách Assembly (`.dll`), Class, Field (`+Offset`), Method (`RVA`).
  - Tìm kiếm xuyên suốt toàn bộ DLL với bộ lọc phạm vi (`All` / `Meth` / `Fld`), hiển thị rõ **RVA/Offset** và **Class/DLL sở hữu** để phân biệt các tên trùng nhau.
  - Thu gọn / mở rộng danh sách `FIELDS` và `METHODS`, chạm để copy snippet hoặc gắn hook nhanh.
- **Hooks Manager (6 Slots — Non-JB ARM64)**
  - Gắn / gỡ hook trực tiếp tại RVA (`RET TRUE`, `RET FALSE`, `RET VOID`, `RET INT`, `RET FLOAT`, `LOG CALLS`).
  - Theo dõi bộ đếm `calls` theo thời gian thực và phân biệt rõ hook do `[USER]` hay `[AI]` tạo.
- **Lua Runner (XLua VM)**
  - Thực thi mã Lua trực tiếp trong XLua VM (được bọc `pcall` an toàn).
  - Hỗ trợ đọc/nạp file `.lua` từ `Documents/DevToolLua/`, `Paste & Run`, và hiển thị nguồn chạy gần nhất (`AI` / `User`).
- **AI Agent tích hợp**
  - Tự động gọi công cụ nội bộ (`[TOOL:SEARCH]`, `[TOOL:DUMP]`, `[TOOL:LUA]`, `[TOOL:HOOK]`, `[TOOL:UNHOOK]`) và tự sửa lỗi theo log trả về.
  - Tự động render Markdown (tiêu đề, bảng, code block có nút `Copy` / `Run Lua`), gom & thu gọn phần `Thinking & Tools`, và tự lưu lịch sử hội thoại (`ai_chat_history.json`).
- **Settings & Contact**
  - Tách riêng cấu hình API (`Harbor 5-Key` / `Custom API`), Model, `Agent ON/OFF`, và trình chỉnh sửa `System Prompt` (chọn preset có sẵn hoặc tự dán prompt).
  - Giao diện `Contact` hiển thị thông tin tác giả ở chế độ chỉ đọc.

---

## Thông tin & Liên hệ

- **Website:** [https://hhnios.io.vn](https://hhnios.io.vn)
- **Group Telegram:** [https://t.me/hhn_ios](https://t.me/hhn_ios)
- **Telegram:** `@vaicaunoicokhiennguoithay_doi`

---

## Giấy phép (License)

Phát hành theo **MIT License**.

```text
MIT License

Copyright (c) 2026 HHN iOS

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
