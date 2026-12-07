# LAB 21 · Báo cáo (1 trang)

Nhóm: cá nhân, Nguyễn Đức Huân (2A202603690) · Máy: Colab T4 (train, compare, export); Windows CPU (mask audit) · Adapter: live, tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenDucHuan-2A202603690-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: adapter `n21-lora.zip`: https://drive.google.com/file/d/16xrUxSrQdKD6-MhBvLoG08qMNCXjvLdV/view?usp=sharing · GGUF `n21-Q4_K_M.gguf`: https://drive.google.com/file/d/12N2EZZSF3tmFVn9ZWaNlaBjAgUKX2Xpn/view?usp=sharing · Công cụ AI đã dùng: Claude Code (Claude Opus 5.5): đọc đề, hướng dẫn chạy Colab, xử lý lỗi OOM, soạn nháp phần chữ của mask audit và REPORT từ số trong `results/`

## 1 · Mask audit
Chỉ khối quyết định cuối của mỗi dòng (`<tool_call>…</tool_call><|im_end|>`) mang loss: 37/1194 token (3.1%) ở dòng mẫu A-0002, 3.08% trên toàn bộ dữ liệu train. System prompt, câu của user, các lượt trước và toàn bộ `<tool_response>` bị loại, vì tool result là dữ liệu thế giới trả về; train lên nó sẽ dạy model tự bịa observation. Prompt lúc inference là prefix của text train (script assert), còn render cả trajectory một lần thì chỉ 1/4 lượt khớp prefix, nên dữ liệu được tách mỗi quyết định thành một dòng.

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
Chạy lại 10 task dev đầu tiên của contract A, k = 3, prompt zero, qua `llama-server --jinja` (gửi `enable_thinking=false`), trên CPU của Colab (xem §5).

| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 10 task) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 1.00 |

Trên 10 task này export không làm mất điểm: cả f16 và Q4_K_M đều đạt pass^k 1.00, pass^1 1.00 và format 1.00, bằng adapter HF trước export, trong khi Q4_K_M nhỏ hơn f16 khoảng 3 lần (396.7 so với 1198.2 MB). Chat template nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự) và `same_task_ids: true`. Tuy vậy, 10 task đều là task adapter HF đã giải đúng cả 3 lượt, nên phép đo này chỉ cho thấy export không làm hỏng những ca dễ, chưa đủ để phát hiện một mức tụt nhỏ do lượng tử hoá Q4. Cột tok/solved của dòng "trước export" (3430) vẫn là số trên 60 task của §3, vì script chỉ tính lại pass^k và pass^1 trên tập con, nên không so trực tiếp được với 2983 của các file GGUF.

## 5 · Điều chúng tôi chưa chắc
- **Mẫu nhỏ:** 60 task dev mỗi contract, k = 3. Một task chiếm 0.017 pass^k, nên chênh 0.10 ở regression SQL chỉ là 6 task; không đủ để nói adapter giỏi SQL hơn.
- **Một lần train, một seed** (seed 21), một cấu hình cố định; chưa biết pass^k dao động bao nhiêu giữa các seed hay các lần sample (temperature 0.7).
- **Dev cùng phân phối với train:** split theo `task_id` nên không có task dev trong train (script assert), nhưng task đều sinh từ cùng thế giới LogiX synthetic, cùng 6 tool và 5 luật. pass^k 0.97 nói adapter làm tốt task *cùng kiểu*, không nói về câu hỏi lạ, người dùng thật hay luật mới.
- **Batch khi đánh giá:** lần chạy bước 3 đầu tiên (`--batch 16` mặc định) bị CUDA OOM ở run `base-tool-few` và đã được chạy lại **toàn bộ** với `--batch 4`; mọi số ở §3 là từ lần chạy lại này. Batch đổi seed sampling của từng chunk nên số có thể lệch nhẹ so với batch khác, nhưng 5 run dùng chung batch, cùng task, cùng k.
- **Export đo trên CPU, chỉ 10 task và 2 file:** bản llama.cpp CUDA tải về (b12977, `ubuntu-cuda-12.8`) có `libggml-cuda.so` nhưng `llama-server --list-devices` báo `(none)` trên Colab T4, kể cả khi thêm `/usr/lib64-nvidia` vào `LD_LIBRARY_PATH`; server âm thầm chạy CPU dù có `-ngl 99`. Lần chạy đầu (`--limit 30`, f16 + Q8_0 + Q4_K_M) quá chậm nên bị dừng, không ghi kết quả. Lần chạy được báo cáo dùng `--limit 10 --quants Q4_K_M` (bỏ Q8_0) để kịp deadline. Điểm "trước export" ở §4 được script tính lại trên đúng 10 task đó.
- **Phần cứng khác nhau giữa bước 3 và 4:** bước 3 chạy HF transformers (fp16, T4), bước 4 chạy llama-server với chat template trong GGUF; khác biệt điểm có thể đến từ template, sampling của server hoặc lượng tử hoá, không chỉ từ trọng số.
- **Checker đọc state cuối** của SQLite: nó không chấm cách nói với khách hàng hay số lượt thừa, chỉ chấm database có đúng không.
