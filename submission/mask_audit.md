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

- Ở mode `decision`, chỉ 37/1194 token (3.1%) mang loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` của quyết định thứ 3 (`assign_vehicle`). System prompt (luật + schema tool), câu của user, hai lượt gọi tool trước và mọi `<tool_response>` đều là context: model nhìn thấy nhưng không bị chấm.
- Tool result không được tính loss vì đó là dữ liệu do môi trường (SQLite) trả về, không phải thứ model sinh ra. Nếu train trên nó, model học cách tự bịa observation (ví dụ tự viết ra danh sách xe), thay vì gọi tool rồi chờ kết quả thật.
- Token `<|im_end|>` nằm trong phần supervised để model học dừng đúng chỗ sau tool call; thiếu nó, lúc inference model có thể sinh tiếp sang lượt `tool`/`user` giả.
- Mode `everything` đẩy loss lên 1194/1194 token (100%), tool result cũng bị tính. Phần lớn gradient khi đó dồn vào việc chép lại system prompt dài và JSON kết quả của tool, còn tín hiệu cho quyết định thật chỉ là ~3%. Mode `all-assistant` (106 token) ở giữa: không học observation, nhưng học lại cả các lượt cũ.
- Prompt lúc inference là prefix của text training (True), nhưng nếu render cả trajectory thành một dòng thì chỉ 1/4 lượt có prefix đúng: chat template của Qwen3 bỏ khối `<think></think>` ở các lượt assistant cũ. Vì vậy pipeline tách mỗi quyết định thành một dòng riêng. Pool dữ liệu: 1058 trajectory → 782 sau lọc verdict → 727 sau khử trùng.
