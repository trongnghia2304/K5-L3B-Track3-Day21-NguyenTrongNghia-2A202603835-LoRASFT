# LAB 21 · Báo cáo (1 trang)

Nguyễn Trọng Nghĩa - 2A202603835 · Máy: Kaggle 2× T4, chỉ dùng 1 GPU (`CUDA_VISIBLE_DEVICES=0`); mask audit chạy trên CPU máy cá nhân · Adapter: live, tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-NguyenTrongNghia-2A202603835-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF (Google Drive): [adapter n21-lora.zip](https://drive.google.com/file/d/1p-rOXY6l50_7jma5Ffl3HWHEd0shaQmv/view?usp=sharing) · [n21-f16.gguf](https://drive.google.com/file/d/1rM3-2KWprHWaMXBhR9oYV5ylWHkTQJgW/view?usp=drive_link) · [n21-Q8_0.gguf](https://drive.google.com/file/d/1cjm2-4eGoa_y0rlE4S3nahuQWkdh9CBt/view?usp=drive_link) · [n21-Q4_K_M.gguf](https://drive.google.com/file/d/1k1bY-Wk8TI6-qQ76iPju16P2NcfmGUgK/view?usp=drive_link)
Công cụ AI đã dùng: Claude (Claude Code): chạy lệnh, sửa lỗi môi trường Kaggle.

## 1 · Mask audit

Ở mode `decision`, chỉ 37/1194 token (3,1%) mang loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` của quyết định đang train. System prompt, câu của user, các lượt gọi tool trước và mọi `<tool_response>` chỉ là context, vì tool result là dữ liệu môi trường trả về; train lên nó là dạy model tự bịa observation. Render cả trajectory thành một dòng thì chỉ 1/4 lượt có prompt inference là prefix của text train (template Qwen3 bỏ khối `<think>` ở lượt cũ), nên pipeline tách mỗi quyết định thành một dòng.

## 2 · Train

Config: r=16, α=32, all-linear (10.092.544 tham số train được, 1,67%), lr 2e-4, 1 epoch, fp16 · rows: 1040 (1058 trajectory → 782 sau lọc verdict → 727 sau khử trùng → 1040 dòng quyết định; 34.400 token supervised, 3,08%) · thời gian: 11,4 phút (130 step).
Loss giảm rất nhanh (0,65 ở step 5 → 0,0039 ở step 130, train_loss trung bình 0,0587). Loss thấp chỉ nói model chép lại được 3% token đích trên dữ liệu train, không nói model gọi tool đúng trên task dev chưa thấy, nên kết luận dựa vào bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev mỗi contract, temperature 0,7, tất cả run là `live`.

|                              | prompt         | pass^k      | tokens / solved |
| ---------------------------- | -------------- | ----------- | --------------- |
| base (prompt tốt nhất)       | few            | 0.27        | 13283           |
| adapted                      | zero           | 0.97        | 3432            |
| regression: contract còn lại | base → adapted | 0.17 → 0.28 |                 |

(Base zero-shot: pass^k 0.07, 16631 token / task giải được. Regression đo contract SQL, cả hai bên dùng prompt few.)

Kết luận: trên contract tool-call, adapter (prompt zero) thắng prompt tốt nhất của base (few-shot) rất rõ: pass^k 0.27 → 0.97, và tốn ít hơn khoảng 4 lần token cho mỗi task giải được vì không cần ví dụ trong prompt. Trên contract SQL không được train, pass^k không giảm (0.17 → 0.28), nên không thấy dấu hiệu adapter làm hỏng thứ khác. Cái giá phải trả là thời gian train, một adapter riêng cần quản lý, và model chỉ được kiểm trên đúng phân phối task LogiX.

## 4 · Export

| file              | MB     | pass^k |
| ----------------- | ------ | ------ |
| trước export (HF) | —      | 0.97   |
| n21-f16.gguf      | 1198.2 | 1.00   |
| n21-Q8_0.gguf     | 639.4  | 0.97   |
| n21-Q4_K_M.gguf   | 396.7  | 1.00   |

Chạy lại trên 30 task dev đầu (k = 3), cùng task IDs với dòng HF. Export không làm mất điểm: cả ba file ngang hoặc cao hơn bản HF; chênh 1 task / 30 là nhiễu lấy mẫu, không phải quantize tốt hơn. Chat template có nằm trong GGUF (4168 ký tự), server chạy với `--jinja` và có gửi `enable_thinking=false`.

## 5 · Điều chưa chắc

- Mỗi contract chỉ 60 task dev, k = 3, một seed train, temperature 0,7: mức tăng regression SQL (0.17 → 0.28) có thể là nhiễu, chưa đủ để nói adapter giúp SQL.
- Export chỉ đo trên 30/60 task; Q8_0 và Q4_K_M chưa được đo trên đủ 60 task.
- Lần chạy bước 3 đầu tiên bị hết bộ nhớ GPU ở base few-shot; kết quả trong `results/` là lần chạy lại với `--batch 4` (chỉ đổi kích thước lô, không đổi cách chấm).
- Bước 4 trên Kaggle cần đặt `N21_GPU_LAYERS=99` và thêm thư viện CUDA của PyTorch vào `LD_LIBRARY_PATH` để `llama-server` chạy trên GPU; điều này không đổi cách chấm.
- Mask audit chạy trên máy cá nhân, train và đánh giá chạy trên Kaggle: cùng tokenizer và cùng phiên bản thư viện trong `requirements.txt`, nhưng khác máy.
- Chưa so với adapter `recorded` của GV.
