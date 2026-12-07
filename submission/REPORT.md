# LAB 21 · Báo cáo (1 trang)

Thành viên: Vũ Xuân Bách (2A202603803) · Đường: LogiX · Model: `Qwen/Qwen3-0.6B`

Repo: `K5-L3B-Track3-Day21-VuXuanBach-2A202603803-LoRASFT` · Đóng góp: xem `TEAM.md`

CP0–CP1 chạy trên MacBook Air M1 8 GB. Adapter được tự train trên Colab Tesla T4 qua Antigravity, dùng FP16. Các lượt CP3–CP4 mang nhãn `live`.

[Google Drive · Thư mục nộp chung](https://drive.google.com/drive/folders/10304EBSghRPLpajZLD6oLlmIDV5MtXjm?hl=vi)

- Adapter LoRA (`adapters/n21-lora/`). [Thư mục adapter](https://drive.google.com/drive/folders/1uUyrbvN9jHDMTEBbYAPuYalFUTUDyZlZ?hl=vi)
- Ba bản GGUF (`n21-f16.gguf`, `n21-Q8_0.gguf`, `n21-Q4_K_M.gguf`). [Thư mục GGUF](https://drive.google.com/drive/folders/1v5eqMQJQ87UZKVGZYacpM6WtG8QVkzDz?hl=vi)

Công cụ AI đã dùng: Codex (OpenAI) hỗ trợ cài môi trường, chạy test, kiểm tra file kết quả và soạn bản nháp diễn giải.

## 1 · Mask audit
Ở quyết định thứ 3 của task `A-0002`, mask `decision` tính loss trên 37/1.194 token (3,1%), gồm lời gọi `assign_vehicle` và token kết thúc. Kết quả `find_vehicles` cung cấp danh sách xe làm ngữ cảnh, nên đưa phần đó vào loss sẽ dạy model sinh lại dữ liệu do công cụ cung cấp. Prompt suy luận khớp với phần đầu của dòng train đã audit.

## 2 · Train
Chỉ train contract tool-call, với `r=16`, `alpha=32`, `all-linear`, learning rate `2e-4` và 1 epoch. Lượt train dùng **1.040 dòng**, chạy 130 bước trong **668,7 giây (11 phút 09 giây)**. Sau lọc verdict và khử trùng, các trajectory train được tách thành một dòng cho mỗi quyết định, giữ dev ngoài train theo `task_id`. [Metadata](../results/train_meta.json)

Loss được ghi ở bước 5 là 0,6451 và ở bước 130 là 0,0044. Mức giảm phản ánh khả năng dự đoán token được giám sát trên tập train. Chất lượng thực hiện tác vụ được đo riêng bằng checker trên dev.

## 3 · So sánh trên cùng dev task IDs (k = 3)

| Run | Prompt | pass³ | Token / lượt PASS |
|---|---|---|---|
| Base tool-call (prompt tốt nhất) | few | 26,67% (0.27) | 13.283 |
| Adapted tool-call | zero | 100% (1.00) | 3.396 |
| SQL regression (base → adapted) | few cho cả hai | 16,67% → 25,00% | 1.816 → 1.501 |

Với tool-call, adapter giải ổn định cả 60 task trong ba lượt, so với 16/60 của base few-shot, đồng thời giảm khoảng **74,4%** token trên mỗi lượt PASS. Trên 60 task SQL, kỹ năng ngoài tập train, số task qua cả ba lượt tăng từ 10 lên 15. Mức tăng SQL trên tập này nhỏ hơn mức tăng ở tool-call. [So sánh](../results/compare.json)

## 4 · Export
| File | MB | pass³ trên cùng 30 task |
|---|---|---|
| Adapted trước export (HF) | — | 100% |
| `n21-f16.gguf` | 1.198,2 | 96,67% |
| `n21-Q8_0.gguf` | 639,4 | 96,67% |
| `n21-Q4_K_M.gguf` | 396,7 | 100% |

Chat template có trong GGUF. Trên cùng lát cắt dev, F16 và Q8_0 đạt 29/30 task qua cả ba lượt, còn Q4_K_M đạt 30/30 và cho file nhỏ nhất. Kết quả này ghi nhận sự khác biệt của từng bản trong lượt đo. [Kết quả export](../results/export.json)

## 5 · Điều chúng tôi chưa chắc
CP3 có 60 task mỗi contract, CP4 có 30 task tool-call, mỗi task chạy ba lần ở nhiệt độ 0,7. Adapter được train một lần với seed 21. Cần thêm lượt đánh giá để biết chênh lệch một task sau export có lặp lại hay không.
