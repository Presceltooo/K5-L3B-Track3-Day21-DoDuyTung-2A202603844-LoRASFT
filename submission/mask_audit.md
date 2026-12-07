# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Trong dòng training mẫu (`A-0002`, bước 3/4), chỉ quyết định cuối cùng của assistant (`<tool_call>…</tool_call><|im_end|>`, chiếm 37/1194 token ≈ 3,1%) được tính loss, còn toàn bộ system prompt, định nghĩa 6 tool, lịch sử hội thoại trước đó, phản hồi `<tool_response>` và khối `<think></think>` đều bị mask (`-100`). Tool result tuyệt đối không được tính loss vì đó là dữ liệu trả về từ môi trường (SQLite), không phải hành động do model sinh ra; nếu tính loss lên tool result (như ở mode `everything` với 1194/1194 token), model sẽ học cách tự bịa observation và lãng phí năng lực biểu diễn vào việc học thuộc prompt thay vì học ra quyết định gọi tool. Ngoài ra, kiểm tra căn chỉnh xác nhận prompt lúc inference là prefix chính xác của chuỗi text training (`True`) chỉ ở bước cuối cùng của mỗi dòng (1/4 lượt nếu render cả trajectory), khẳng định việc tách mỗi quyết định thành một dòng training riêng là bắt buộc để tránh lệch phân phối giữa lúc train và lúc suy luận.
