**Ngôn ngữ:** [English](./README.md) | Tiếng Việt

# AgentSkillKit

Bộ Agent Skills gọn nhẹ, dễ dùng lại cho các quy trình làm việc hằng ngày—xây dựng theo chuẩn mở [agentskills.io](https://agentskills.io) (`SKILL.md`), tương thích với **Antigravity**, **Claude Code**, **Codex CLI**, **Cursor**, **Gemini CLI**, và các trình quản lý đa agent như **T3 Code**.

## Danh sách Skill

> **Các cột Quota** ước tính chi phí tương đương API cho toàn bộ lượt chạy của skill. Phần **in đậm** đánh dấu trạng thái gọi phổ biến hơn của skill đó. Xem chi tiết tại [Tiêu chuẩn mức sử dụng Quota](#quota-usage-standard) bên dưới.
>
> **Cách gọi:** Mọi skill đều kích hoạt bằng **ngôn ngữ tự nhiên** trên các harness (nhờ mô tả có điều kiện kích hoạt rõ ràng, tránh tự chạy nhầm giữa phiên làm việc), hoặc gọi trực tiếp theo cú pháp nếu harness hỗ trợ (`/<tên-skill>` trên Claude Code/Cursor, `$<tên-skill>` trên Codex CLI, hoặc nêu trực tiếp tên skill trong prompt).
>
> **Prompt tiếng Việt / ngôn ngữ khác:** Các model hiện đại vẫn nhận diện tốt yêu cầu bằng tiếng Việt khi ý định rõ ràng; riêng với các skill dễ diễn đạt theo nhiều cách như `handoff`, `resync`, hoặc `second-opinion`, nên kèm trực tiếp tên skill tiếng Anh trong câu (vd: *"dùng `second-opinion` phản biện lại plan này"*) hoặc dùng `/<tên-skill>` / `$<tên-skill>` để kích hoạt chắc chắn nhất.

| Skill | Quota (Warm/Fresh) | Quota (Cold) | Cách gọi (ngôn ngữ tự nhiên) | Mục đích |
| :--- | :---: | :---: | :--- | :--- |
| [auto-setup](./skills/auto-setup/SKILL.md) | **High** | XHigh | Nhờ model thiết lập và chạy thử repo lần đầu | Tự động thiết lập lần đầu trong môi trường cô lập (có bước duyệt kế hoạch trước khi thay đổi) và kiểm tra chạy thử |
| [handoff](./skills/handoff/SKILL.md) | **Low** | Medium | Nhờ model tách việc / tạo file handoff sang luồng mới | Đóng gói trạng thái phiên làm việc đã xác minh thành file gọn cho agent khác tiếp nhận ở luồng mới (hoặc harness khác) |
| [how-to-run](./skills/how-to-run/SKILL.md) | **Low** | Medium | Hỏi model cách cài và chạy một repo | Tạo hướng dẫn chạy từng bước đã đối chiếu với repo và cấu hình máy hiện tại (chỉ đọc, không sửa file hay cài gói) |
| [recap](./skills/recap/SKILL.md) | Minimal | **Low** | Nhờ model tóm tắt nhanh luồng chat đang làm tới đâu | Tạo bản tóm tắt ngắn gọn, dễ quét bằng mắt để nhanh chóng nắm lại ngữ cảnh khi quay lại luồng cũ |
| [resync](./skills/resync/SKILL.md) | Low | **Medium** | Nhờ model đồng bộ lại các chỉnh sửa ngoài luồng chat | Đối chiếu lại bộ nhớ và kế hoạch của agent với trạng thái thực tế hiện có trên ổ đĩa / git |
| [safety-audit](./skills/safety-audit/SKILL.md) | **High** | XHigh | Nhờ model kiểm tra độ an toàn của repo trước khi chạy | Rà soát rủi ro mã độc/chuỗi cung ứng và tác động lên máy/dữ liệu trước khi cài đặt hay chạy repo |
| [second-opinion](./skills/second-opinion/SKILL.md) | **XHigh** | XHigh | Nhờ model lấy "second opinion" (phản biện độc lập) | Khởi chạy subagent chỉ-đọc ở ngữ cảnh mới để phản biện kế hoạch, diff, tài liệu hoặc quyết định cho tới khi hội tụ (tự chuyển sang xuất brief trung lập nếu harness không hỗ trợ subagent) |

## Cài đặt & Tương thích

Mỗi thư mục trong [`skills/`](./skills/) là một skill độc lập theo chuẩn `agentskills.io`. Bạn chỉ cần copy hoặc symlink `skills/` vào thư mục skill của harness đang dùng:

| Harness | Vị trí nạp `skills/` | Cú pháp gọi trực tiếp (tuỳ chọn) |
| :--- | :--- | :--- |
| **Antigravity** | Khai báo đường dẫn `skills/` trong `~/.gemini/config/skills.json`, hoặc copy/symlink vào `.agents/skills/` | Nêu tên skill trong prompt (vd: `"chạy handoff"`) |
| **Claude Code** | Copy hoặc symlink vào `.claude/skills/` (theo dự án) hoặc `~/.claude/skills/` (toàn cục) | `/<tên-skill>` |
| **Codex CLI** | Copy hoặc symlink vào `.agents/skills/` (theo dự án) hoặc thư mục skills toàn cục | `$<tên-skill>` hoặc `/skills` |
| **Cursor / Gemini CLI** | Copy hoặc symlink vào `.agents/skills/` (hoặc `.cursor/skills/`) | `/<tên-skill>` (nếu hỗ trợ) |
| **T3 Code** | Nạp vào các CLI harness chạy bên dưới (Claude Code / Codex CLI) — cùng một bộ skill dùng chung được cho cả hai | Theo harness bên dưới |

<a id="quota-usage-standard"></a>
## Tiêu chuẩn mức sử dụng Quota

Mức ước tính quota phản ánh **chi phí tương đương API** (không chỉ tính theo thời gian chạy hay độ dài câu trả lời). Chi phí phụ thuộc chính vào **trạng thái prompt cache**, **số lượt gọi tool của agent** (mỗi lượt gửi lại toàn bộ ngữ cảnh hội thoại), **khối lượng file đọc/xuất**, và **vòng lặp subagent hoặc sửa lỗi**.

* **Warm / Fresh:** Gọi khi prompt cache còn ấm (thường trong khoảng ~5–15 phút, tùy nhà cung cấp/harness) *hoặc* bắt đầu ở một luồng hội thoại mới tinh (ngữ cảnh ban đầu nhỏ).
* **Cold:** Gọi trên một luồng hội thoại cũ sau khi prompt cache đã hết hạn, khiến lượt đầu tiên phải nạp lại toàn bộ tiền tố hội thoại không qua cache.

| Mức | Đặc trưng chi phí điển hình |
| :--- | :--- |
| **Minimal** | 1–2 lượt trên luồng ngắn còn ấm hoặc luồng mới; đọc rất ít file và đầu ra ngắn. |
| **Low** | 1–5 lượt: tác vụ xuất một file khi cache ấm, tóm tắt 1–2 lượt khi cache nguội, hoặc quét nhanh cấu hình/manifest trên luồng mới. |
| **Medium** | 3–8 lượt: kiểm tra diff thực tế hoặc nhiều file mã nguồn/cấu hình, thường chạy trên luồng đã có sẵn (hay ở trạng thái nguội). |
| **High** | 8–20+ lượt: kiểm tra sâu nhiều bề mặt của repo theo checklist, hoặc thực thi nhiều pha gồm cài đặt, build và vòng lặp xử lý lỗi. |
| **XHigh** | Quy trình đa agent / subagent khởi chạy nguội (đọc lại file trong ngữ cảnh mới) và trao đổi qua lại nhiều vòng (hoặc skill mức `High` chạy nguội trên luồng rất dài). |

**Hệ số điều chỉnh theo quy mô (±1 bậc):** Repo siêu nhỏ một file hoặc kiểm tra nhanh một kế hoạch ngắn trong 1 vòng có thể giảm 1 bậc (vd: `second-opinion` cho một bản kế hoạch văn bản ngắn ≈ `High`; `auto-setup` cho repo rất đơn giản ≈ `Medium`), ngược lại monorepo lớn hoặc luồng cũ quá dài (200k+ token) ở trạng thái nguội có thể tăng thêm 1 bậc.
