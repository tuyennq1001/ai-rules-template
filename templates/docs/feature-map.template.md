# Feature Map

> Bản đồ ngắn giúp AI agent và thành viên mới đi thẳng tới đúng file, API, điều kiện nền và lệnh kiểm chứng cho từng tính năng. Cập nhật dòng tương ứng mỗi khi thêm hoặc thay đổi kiến trúc tính năng.

## Quy ước môi trường kiểm chứng (Dev)
- **URL / App Dev**: `http://127.0.0.1:<DEV_PORT>` hoặc `<App Name> Dev.app`
- **Thư mục dữ liệu Dev**: `<data-dev/>` (tuyệt đối không dùng dữ liệu Prod)
- **Lệnh kiểm thử chuẩn**: `<./scripts/parity_gate.sh>`

## Bản đồ tính năng

| Tính năng | Entrypoints / Files | API / CLI / Selectors | Điều kiện nền (Preconditions) | Kiểm chứng (Tests / Runtime Check) |
| --- | --- | --- | --- | --- |
| `<Tên tính năng 1>` | `<src/feature_a.*>` | `<GET /api/..., #selector>` | `<Ví dụ: cần dữ liệu mẫu trong data-dev/>` | `<pytest tests/test_a.py + chụp màn hình>` |
| `<Tên tính năng 2>` | `<src/feature_b.*>` | `<POST /api/..., #selector>` | `<Ví dụ: cần mock AI provider>` | `<pytest tests/test_b.py>` |

## Guardrails & Evals cố định
- `<Liệt kê các ràng buộc tự động đã khóa trong test/CI để tránh lỗi lặp lại>`
- `<Liệt kê đường dẫn bộ golden fixtures / eval nếu dự án có dùng AI/LLM>`
