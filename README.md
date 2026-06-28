# Longpt Skills

Thư viện **Agent Skill** công khai cho Claude Code / Claude — các skill hội thoại và sản xuất nội dung theo phương pháp **Phạm Thành Long**.

Mỗi skill là một thư mục chứa `SKILL.md` (bộ điều phối + frontmatter) và thư mục `references/` (hướng dẫn chi tiết tải theo nhu cầu).

## Danh sách skill

| Skill | Mô tả |
|---|---|
| [`hoi-thay-long`](hoi-thay-long/) | Bot hội thoại dẫn dắt người dùng **xây một câu hỏi hoàn chỉnh để gửi tới thầy Phạm Thành Long**. Hỏi từng câu một (ân cần, nghiêm túc, động viên) để làm rõ 5 mảnh — mục tiêu, hiện trạng, rào cản, việc đã làm, hướng đi; tự rẽ nhánh hỏi con số khi vấn đề thuộc kinh doanh; kết phiên bằng bảng tóm tắt + câu hỏi soạn sẵn để gửi thầy. |

## Cài đặt

**Claude Code (terminal/IDE):** copy thư mục skill vào `~/.claude/skills/`

```bash
git clone https://github.com/wwwlongvn/longpt-skills.git
cp -R longpt-skills/hoi-thay-long ~/.claude/skills/
```

Khởi động lại Claude Code, gõ `/hoi-thay-long` để dùng.

**Claude Desktop / web (claude.ai):** nén thư mục skill thành `.zip` rồi upload trong phần Skills/Capabilities.

## Giấy phép

Nội dung phương pháp thuộc về Phạm Thành Long. Skill chia sẻ cho mục đích học tập và sử dụng cá nhân.
