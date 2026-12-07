# LAB 21 · Nhóm

Tên nhóm: cá nhân · Lớp: L3A · Repo: K5-L3A-Track3-Day21-NguyenDucHuan-2A202603690-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Nguyễn Đức Huân (trưởng nhóm) | 2A202603690 | làm toàn bộ (CP1–CP4, báo cáo) | chưa |

# Cá nhân

## NguyenDucHuan-2A202603690

- Checkpoint đã làm: CP1 / CP2 / CP3 / CP4
- Đã làm gì: Chạy mask audit trên máy Windows và đọc phần mang loss; train LoRA r=16 all-linear trên Colab T4 (1040 dòng, 11.3 phút). So sánh base (zero, few) với adapter trên cùng 60 task dev, k = 3, kèm regression trên SQL (chạy lại với `--batch 4` sau lỗi OOM), rồi export GGUF f16 / Q4_K_M và chạy lại 10 task dev trên llama-server (CPU, vì bản llama.cpp CUDA không nhận GPU); viết REPORT.
- Đóng góp: 100%
