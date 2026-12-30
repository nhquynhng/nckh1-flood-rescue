# Hướng dẫn Human Review — 100 câu

## Reviewer dùng file nào?

Chỉ dùng:

`HUMAN_REVIEW_100_REVIEWER_SAFE.xlsx`

Không mở:
- `human_review_key_100_DO_NOT_SHARE.csv`
- `scenario_bank_200.csv`
- source label / Dataverse record trong lúc gán nhãn.

Mục tiêu là đánh giá độc lập từ câu văn đang thấy.

## Reviewer đọc gì trước khi làm?

Đọc sheet `HUONG_DAN` trong file Excel, sau đó làm sheet `REVIEW_100`.

Reviewer chỉ cần đọc cột `text` và điền:

1. `human_naturalness`
2. `human_label`
3. `human_rewrite_if_needed`
4. `human_comment`

## Naturalness

- `PASS`: câu tự nhiên/chấp nhận được như ghi chú người dùng.
- `FAIL`: gượng, máy móc, quá template hoặc khó hiểu.
- `UNSURE`: chưa chắc.

Nếu FAIL, viết lại trong `human_rewrite_if_needed`.
Không được thêm dữ kiện mới.

## Label

### non_flood
Câu nói rõ hiện tại không ngập hoặc đã hết ngập.

### low
Có bằng chứng ngập nhẹ / mới xuất hiện / giới hạn, chưa có ảnh hưởng đáng kể.

### medium
Ngập ảnh hưởng rõ đến đi lại, xe cộ, tiếp cận hoặc sinh hoạt.

### high
Có bằng chứng ngập nặng/nguy hiểm như rất sâu, nước lên nhanh, dòng mạnh,
đường không thể qua, phải lên tầng cao do nước.

### context_only
Câu có thông tin hữu ích nhưng không đủ bằng chứng xác định mức ngập.

### UNSURE
Không đủ chắc chắn để quyết định.

## Quy tắc quan trọng

- Chỉ gán nhãn dựa trên nội dung text.
- Không đoán thêm dữ liệu ngoài câu.
- Từ “cứu”, “gấp”, “bị thương”, “mắc kẹt” không tự động làm severity = high.
- Câu chỉ có vị trí như “Ở đường X” → context_only.
- Không xem source label trước khi review.
- Không cố ép nhãn nếu không chắc.

## Sau khi làm xong

Gửi lại chính file Excel đã điền.
70 câu sẽ dùng để calibration; 30 câu còn lại được giữ làm locked validation.
Reviewer không cần biết câu nào thuộc nhóm nào.
