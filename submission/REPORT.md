# LAB 21 · Báo cáo (1 trang)

Nhóm: [điền tên thành viên] · Máy: [điền: Colab T4 / GPU / Mac / CPU] · Adapter: [điền: live do nhóm train / recorded của GV]
Đường: [điền: LogiX / tự do: dữ liệu của nhóm, benchmark của nhóm, hay cả hai] · Model: [điền: Qwen3-0.6B hoặc model nhóm chọn]
Repo: [điền tên repo theo SUBMISSION.md] · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: adapter `n21-lora.zip`: https://drive.google.com/file/d/16xrUxSrQdKD6-MhBvLoG08qMNCXjvLdV/view?usp=sharing · GGUF: [điền link Drive sau CP4] · Công cụ AI đã dùng: [điền, hoặc "không"]

## 1 · Mask audit
[viết 2–3 câu: phần nào được tính loss, phần nào bị loại, vì sao]

## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, target all-linear, lr 2e-4, 1 epoch, effective batch 8, max_length 1536, warmup 10, seed 21, mask `last` · trainable 10,092,544 / 606,142,464 params (≈ 1.7%) · rows: 1040 (pool 1058 → lọc verdict 782 → khử trùng 727 → tách mỗi quyết định một dòng 1040; supervised 34,400 / 1,118,648 token = 3.08%) · 130 step · thời gian: 11.3 phút (Colab T4, fp16).
Loss giảm từ 0.6448 (step 5) xuống 0.0044 (step 130): model đã học thuộc gần như hoàn toàn khối `<tool_call>` trên dữ liệu train. Con số này không dùng để kết luận được, vì loss chỉ đo khả năng lặp lại đúng token của các quyết định đã thấy (teacher forcing), không đo việc model tự chạy nhiều lượt, gọi tool thật và đưa database về đúng state cuối trên task dev chưa thấy; loss gần 0 còn có thể là dấu hiệu overfit. Câu trả lời nằm ở pass^k trên dev ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev mỗi contract × 3 lượt = 180 episode mỗi run, temperature 0.7, cả 5 run chạy trong một lệnh (`--batch 4`), toàn bộ `live`.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.97 | 3430 |
| regression: contract còn lại (SQL) | base → adapted | 0.17 → 0.27 | |

Base được thử hai prompt: `zero` đạt pass^k 0.07, `few` (4 ví dụ) đạt 0.27, nên baseline cần thắng là `few`.

Kết luận: trên contract A (tool-call), adapter chạy prompt zero thắng rõ prompt mạnh nhất của base: pass^k 0.27 → 0.97 (pass^1 0.30 → 0.98), tức là gần như mọi task dev đều PASS cả 3 lượt. Đồng thời chi phí giảm khoảng 3.9 lần: 13283 → 3430 token cho mỗi task giải được, vì prompt không còn phải mang 4 ví dụ (1920 → 1055 token/call) và ít lượt hỏng phải trả token hơn. Regression trên contract B (SQL, không được train, cùng prompt few-shot) không bị giảm mà tăng 0.17 → 0.27 (delta +0.10). Phần tăng này chủ yếu đến từ định dạng (format 0.68 → 0.98: base hay không trả đúng khối ```` ```sql ````), chứ không chắc là adapter giỏi SQL hơn; với 60 task và k=3, chênh 0.10 tương đương 6 task, nên chỉ nên đọc là "không thấy regression". Cái giá phải trả: adapter là một artifact riêng cần lưu, version và export (§4), và chỉ được kiểm trên đúng phân phối task LogiX.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
