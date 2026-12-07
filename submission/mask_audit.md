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

Ở mode `decision`, chỉ 37/1194 token (3.1%) mang loss: đúng một khối `<tool_call>` gọi `assign_vehicle(LX-0260 → XL-89)` kèm `<|im_end|>`; system prompt, luật vận hành, câu hỏi của user, các lượt gọi tool trước đó và mọi `<tool_response>` chỉ là context. Tool result bị loại khỏi loss vì đó là dữ liệu do database/thế giới trả về chứ không phải lời của model; nếu train lên nó, model sẽ học cách tự bịa observation (ví dụ tự sinh ra danh sách xe XL-89, XL-87) thay vì chờ tool trả kết quả thật. Mode `everything` đẩy loss lên toàn bộ 1194 token, nên khoảng 97% gradient dùng để học chép lại system prompt và JSON của tool, làm loãng tín hiệu của đúng quyết định cần học và còn dạy model sinh cả lượt `user`/`tool`. Prompt lúc inference phải là prefix của text train để model gặp đúng ngữ cảnh đã thấy khi học; dòng `whole-trajectory render: 1/4` cho thấy nếu render cả trajectory một lần thì chỉ 1/4 lượt khớp prefix (chat template Qwen3 bỏ khối `<think>` của các lượt assistant cũ), đó là lý do pipeline tách mỗi quyết định thành một dòng riêng.
