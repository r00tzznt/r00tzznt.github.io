# Tổng hợp tài liệu / mã nguồn thành Markdown

> Cách lọc, chuyển đổi tài liệu (PDF, repo, link) về dạng văn bản Markdown để học tập và tra cứu nội bộ.

## Mục tiêu

Tất cả tài nguyên đang lưu dạng link hoặc file rời được chuyển về **một định dạng duy nhất**: Markdown. Dễ tìm kiếm, dễ đọc, dễ version control bằng Git.

## Công cụ chuyển đổi repo thành text

| Công cụ | Chức năng |
|---|---|
| [gitingest.com](https://gitingest.com/) | Gộp toàn bộ repo thành một file text/markdown |
| [gitdiagram.com](https://gitdiagram.com/) | Vẽ sơ đồ cấu trúc repo dạng trực quan |
| [gitreverse.com](https://www.gitreverse.com/) | Phân tích ngược repo |

## Chuyển đổi PDF sang Markdown

### Công cụ

[markitdown](https://github.com/microsoft/markitdown/tree/main/packages/markitdown-mcp) — thư viện của Microsoft, hỗ trợ chuyển nhiều định dạng (PDF, DOCX, PPTX…) sang Markdown. Có thể dùng qua MCP server.

Cài đặt:

```bash
pip install markitdown
```

Sử dụng dòng lệnh:

```bash
markitdown input.pdf > output.md
```

Sử dụng trong Python:

```python
from markitdown import MarkItDown

md = MarkItDown()
result = md.convert("input.pdf")
print(result.text_content)
```

### Prompt mẫu (dùng với AI)

Khi nhờ AI chuyển PDF sang Markdown, dùng prompt sau để giữ nguyên nội dung:

> Bạn hãy đọc file PDF và chuyển toàn bộ nội dung sang một file Markdown, giữ nguyên nội dung và thứ tự, không thêm, bớt, tóm tắt hay diễn giải. Chỉ điều chỉnh định dạng để phù hợp với Markdown. Đây là sách thương mại do tôi cung cấp; bản chuyển đổi chỉ dùng nội bộ để học tập, không nhằm phân phối hoặc kinh doanh.

## Quy trình gợi ý

1. **Repo** → dùng gitingest.com để gộp thành text, gitdiagram.com để xem sơ đồ.
2. **PDF / DOCX** → dùng markitdown hoặc prompt AI để chuyển sang `.md`.
3. **Link / trang web** → lưu nội dung chính vào file `.md`, bỏ phần quảng cáo và điều hướng.
4. **Kết quả** → commit vào repo Git để theo dõi thay đổi và tìm kiếm dễ dàng.
