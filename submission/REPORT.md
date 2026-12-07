# LAB 21 · Báo cáo cá nhân

**Nguyễn Hoàng Ân · L3B · 2A202604025**

- **Đường LogiX** · Qwen3-0.6B · Colab Tesla T4 · Adapter tự train, kết quả đánh giá live.
- **Repo** `K5-L3B-Track3-Day21-NguyenHoangAn-2A202604025-LoRASFT`
- **Link adapter/GGUF** [Thư mục Google Drive chứa adapter và các bản GGUF](https://drive.google.com/drive/folders/1xFhPJMYpvqYmt8YZAxIIdiwpujJ10X3n?usp=sharing).
- **Công cụ AI đã dùng** ChatGPT để hướng dẫn chạy, phân tích lỗi OOM và tổng hợp báo cáo. Claude để đọc yêu cầu, hướng dẫn cài đặt và chạy lab, rồi rà soát bài làm.

## 1 · Mask audit

Ở quyết định 3 của task A-0002, 37/1.194 token (3,1%) chịu loss, gồm lời gọi `assign_vehicle` và token kết thúc lượt. Tool response chỉ làm ngữ cảnh. Prompt inference khớp phần đầu của mẫu train. [Mask audit](mask_audit.md)

## 2 · Train

SFT trên contract tool-call JSON với LoRA `r=16`, `alpha=32`, `all-linear`, learning rate `2e-4`, 1 epoch và batch hiệu dụng 8. Pool N19 có 1.058 trajectory, còn 782 sau lọc PASS và 727 sau khử trùng. Chia theo `task_id` và dùng 1.040 mẫu quyết định của contract tool trong tập train. Thời gian train là 688,1 giây (11,5 phút). Loss theo dõi độ khớp mẫu train. Hiệu quả trên tác vụ được đo ở tập dev. [Kết quả train](../results/train_meta.json)

## 3 · So sánh trên dev

Cùng 60 task dev mỗi contract, 3 lượt/task, temperature 0,7. CP3 chạy lại với `--batch 4` sau lỗi OOM.

| Cấu hình | Prompt | pass^3 | Token/lượt PASS |
|---|---|---:|---:|
| Base tool | Zero-shot | 0.0667 | 16.631 |
| Base tool tốt nhất | 4-shot | 0.2667 (0.27) | 13.283 |
| Adapter tool | Zero-shot | 1.00 | 3.396 |
| Regression SQL, base → adapter | 4-shot cho cả hai | 0.1667 → 0.2667 | 1.816 → 1.420 |

Adapter đạt 60/60 task tool đúng cả ba lượt, so với 16/60 của base 4-shot, và dùng ít token hơn trên mỗi lượt PASS. **Chưa thấy regression trên SQL trong lượt đo này:** `pass^3` là 10/60 ở base và 16/60 ở adapter. Tỷ lệ đầu ra gồm đúng một khối SQL mà SQLite phân tích được tăng từ 67,78% lên 91,67%. Phép đo này chưa đủ để kết luận adapter cải thiện độ đúng của truy vấn. [Kết quả so sánh](../results/compare.json) · [Bảng chi tiết](../results/summary.md)

## 4 · Export

So trên cùng 30 task tool, ba lượt mỗi task. GGUF có chat template và lượt chấm có gửi tham số template.

| Bản | MB | pass^3 |
|---|---:|---:|
| Trước export (HF) | — | 1.0000 |
| `f16` | 1.198,2 | 0.9667 |
| `Q8_0` | 639,4 | 0.9667 |
| `Q4_K_M` | 396,7 | 0.9667 |

Cả ba bản GGUF đạt 29/30 task đúng cả ba lượt, với 89/90 lượt PASS mỗi bản. `f16` và `Q8_0` đều hỏng một lượt ở A-0044, còn `Q4_K_M` hỏng một lượt ở A-0084. Mức giảm điểm đã xuất hiện ở `f16`. Lượt chấm dùng sampling ở temperature 0,7 và chuyển từ Transformers sang `llama-server`, nên chưa xác định được đóng góp riêng của sampling hay lượng tử hóa. [Kết quả sau export](../results/export.json)

## 5 · Giới hạn

Train và dev tool dùng chung sáu họ tác vụ tổng hợp của LogiX. Việc chia theo `task_id` bảo đảm các ID dev nằm ngoài tập train. `pass^3 = 1.00` cho thấy adapter đáp ứng contract trên các tác vụ LogiX đã đo. Khả năng tổng quát hóa ra ngoài phân phối này vẫn chưa được kiểm tra. Thí nghiệm dùng một lần train và một cấu hình đánh giá. CP4 chỉ chấm 30 task dev tool đầu tiên.
