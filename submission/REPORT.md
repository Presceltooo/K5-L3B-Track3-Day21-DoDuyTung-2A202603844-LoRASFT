# LAB 21 · Báo cáo (1 trang)

Nhóm: Đỗ Duy Tùng (cá nhân, MSSV 2A202603844) · Máy: Colab T4 · Adapter: live do học viên train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-DoDuyTung-2A202603844-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1WOLR5-UL0Qg2dU7Plf8dFuY9uai1PoOR?usp=sharing · Công cụ AI đã dùng: Antigravity (hỗ trợ tạo notebook Colab, kiểm tra script và rà soát trình bày báo cáo; toàn bộ số liệu chạy live từ `results/`)

## 1 · Mask audit
Trong dòng training mẫu (`A-0002`, quyết định 3/4), chỉ quyết định cuối của assistant (`<tool_call>…</tool_call><|im_end|>`, 37/1194 token ≈ 3,1%) được tính loss; toàn bộ system prompt, định nghĩa 6 tool, lịch sử hội thoại, `<tool_response>` và `<think></think>` đều bị loại (`-100`). Tool result không bao giờ được tính loss vì đó là phản hồi của môi trường SQLite chứ không phải hành động của model — train lên nó (như mode `everything` 1194/1194 token) sẽ dạy model tự bịa observation. Kiểm tra căn chỉnh xác nhận prompt lúc inference là prefix chính xác của chuỗi text training (`prompt_alignment_ok = True`), chỉ đúng ở bước cuối khi tách mỗi quyết định thành một dòng riêng.

## 2 · Train
Config: `r=16`, `α=32`, `target_modules=all-linear` (10,092,544 tham số train = 1.67%), `lr=2e-4`, `epochs=1.0`, contract `tool` · rows: 1040 (từ 1058 trajectory → 782 đạt verdict → 727 sau khử trùng; 3.1% token supervised; split theo `task_id` không rò rỉ dev) · thời gian: 11.8 phút trên Tesla T4 (`fp16`).
Training loss giảm từ `0.6449` (step 5) xuống `0.0044` (step 130, trung bình `train_loss = 0.05755`), nhưng loss chỉ phản ánh độ khớp token trên tập train chứ không chứng minh model gọi đúng chuỗi tool và đạt đúng state cuối trên SQLite — nên không dùng loss để kết luận mà phải chấm held-out ở bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 30 dev tasks/contract)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.37 | 10599 |
| adapted | zero | 1.00 | 2986 |
| regression: contract còn lại (SQL) | base → adapted (`few`) | 0.13 → 0.13 | 2271 → 2180 |

Kết luận: LoRA SFT thắng vượt trội baseline prompt tốt nhất của base (`few`, vốn đã tăng mạnh so với `zero` là `0.13`) trên contract `tool`, đưa `pass^3` từ `0.37` (`0.3667`) lên `1.00` (`1.0000`) đồng thời giảm chi phí xuống còn `2986` token/task giải được (tiết kiệm ~3,5× so với `10599` vì không cần nhồi 4 ví dụ few-shot và không tốn lượt hỏng). Trên contract không được train (`sql`, dùng cùng prompt `few`), `pass^3` giữ nguyên `0.13 → 0.13` (`delta = 0.0`, `pass^1` tăng nhẹ `0.22 → 0.23`, `format` tăng `0.66 → 0.80`), cho thấy adapter không gây catastrophic forgetting trên SQL.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 0.97 |
| n21-Q8_0.gguf | 639.4 | 0.97 |
| n21-Q4_K_M.gguf | 396.7 | 0.93 |

Export sang GGUF làm giảm nhẹ `pass^3` trên cùng 30 dev tasks: `f16` và `Q8_0` giữ `0.97` (`0.9667`, `pass^1 = 0.9889`, giảm 0.03 điểm so với HF trước export do khác biệt runtime/sampling giữa `llama-server` và HF), còn `Q4_K_M` giảm thêm xuống `0.93` (`0.9333`, `pass^1 = 0.9778`) do sai số lượng tử hoá 4-bit đổi lấy dung lượng gọn hơn ~3× (`396.7 MB`). Chat template đã được đóng gói bên trong file GGUF (`template_in_gguf = true`, `same_task_ids = true`, `template_kwargs_sent = true`), tỉ lệ đúng format đạt `1.00` ở mọi phiên bản.

## 5 · Điều chúng tôi chưa chắc
Phép đo mới chạy trên lát cắt 30 dev tasks mỗi contract (`--limit 30`, `--batch 4` để tránh OOM VRAM T4 15GB khi chạy `base-tool-few`), với `k = 3`, một seed train cố định (`seed = 21`) và dữ liệu synthetic của LogiX-VN nên chưa kiểm chứng độ ổn định qua nhiều seed hay dữ liệu ngoài phân phối. Ngoài ra, chưa chạy so sánh thêm `base` với `--many` (many-shot) và chưa chạy thí nghiệm bonus `--no-template-kwargs` / `--target q_proj,v_proj` hoàn chỉnh do giới hạn thời gian GPU Colab.
