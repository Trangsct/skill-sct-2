# skill-sct-2 — Marketplace plugin thứ 2 của Sở Công Thương Lào Cai

Tách từ repo [`skill-sct`](https://github.com/Trangsct/skill-sct) ngày 25/7/2026. Lý do: marketplace `skill-sct` trên claude.ai **chỉ cập nhật nội dung 12 plugin đã cài từ lần Add đầu tiên, không nạp thêm entry mới** (đã thử đủ: nâng version, đổi thứ tự, Remove → Add lại — 6 plugin bổ sung sau không bao giờ xuất hiện). Giải pháp: đưa 6 plugin đó vào marketplace mới tinh để lần Add nhận trọn danh sách.

**Cách dùng trên claude.ai:** Settings → Plugins → Add → nhập `Trangsct/skill-sct-2` → Sync → bật 6 plugin. Add song song với `Trangsct/skill-sct` (12 plugin) để đủ bộ 18.

## 6 plugin trong marketplace này

| Plugin | Nội dung |
|---|---|
| `bpb-sct-vn` | Bài phát biểu, tham luận, diễn văn cho lãnh đạo Sở; 11 bài mẫu gốc + script dựng docx 15pt |
| `dacn-sct-vn` | Danh mục dự án công nghiệp + điều hành chỉ tiêu tăng trưởng theo NQ 169/NQ-CP; phân tích IIP hằng tháng, cảnh báo sớm |
| `pccc-sct-vn` | PCCC 8 lĩnh vực ngành Công Thương; giải pháp kỹ thuật công trình hiện hữu (QĐ 1074/QĐ-BXD, QĐ 1609/QĐ-BCT) |
| `quy-hoach-ct-vn` | Quy hoạch 4 ngành Công Thương: khoáng sản, điện - năng lượng, KCN, CCN (QĐ 525, Điện VIII, QĐ 866, QĐ 1626) |
| `sct-laocai-org-vn` | Cơ cấu tổ chức, phân công BGĐ và chuyên viên — nguồn chuẩn nhân sự cho toàn hệ sinh thái plugin |
| `vbhc-pdf-reader-vn` | Trích metadata PDF văn bản hành chính (GATE đọc công văn đến) |

12 plugin còn lại (bvmt, hc, hl-vlncn, hnh, kccn, kho-vlncn, qlks, sd-vlncn, tkm, vbhc, xd, xp-hc-vlncn) ở marketplace `skill-sct`.

## Quy tắc vận hành (giống skill-sct)

- Nguồn sự thật là repo; mỗi lần sửa plugin: nâng `version` trong `plugin.json` **và chạy đồng bộ lại `marketplace.json` từ plugin.json** (không sửa tay entry).
- Giới hạn validate: `plugin.json` description ≤ 500 ký tự; `SKILL.md` description ≤ 1024 ký tự; đường dẫn 100% ASCII.
- **Plugin MỚI sau này thêm vào marketplace nào thì phải Remove → Add lại marketplace đó trên claude.ai** (sync thường không nhận entry mới); mỗi marketplace nên giữ ≤ 12 plugin.
- Liên kết chéo giữa plugin hai repo (ví dụ `sct-laocai-org-vn` ↔ `vbhc-vn`) vẫn hoạt động bình thường khi cả hai marketplace cùng được cài.
