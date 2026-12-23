# Phân tích lỗi: bộ nhớ đệm báo giá

## 1. Chạy tay kịch bản (mã hiện tại)

Trong code cũ, khóa được tạo bằng `int(distance_km)`, nên các quãng đường 5,2 km, 5,8 km và 5,24 km đều có khóa là `5`
Khóa cũng không có loại xe nên Bike và Car bị dùng chung giá


| Lần hỏi    | Khóa | Gọi dịch vụ? | _cache sau lần hỏi |
| ------------ | ----- | --------------- | -------------------- |
| Bike 5,2 km  | 5     | Có             | {5: 35400}           |
| Car 5,2 km   | 5     | Không          | {5: 35400}           |
| Bike 5,8 km  | 5     | Không          | {5: 35400}           |
| Bike 5,24 km | 5     | Không          | {5: 35400}           |

Do lần đầu lưu giá Bike 5,2 km, các lần hỏi sau có cùng khóa đều lấy giá 35400, kể cả khi khách chọn Car

## 2. Khóa thiếu loại xe; vì sao không dùng list

Khóa cũ chỉ có quãng đường, chưa có loại xe. Trong khi giá Bike và Car khác nhau nên phải đưa cả hai thông tin vào khóa

Khóa đúng là tuple:

- Bike 5,2 km: (5.2, "Bike")
- Car 5,2 km: (5.2, "Car")

Hai khóa này khác nhau nên không bị dùng chung giá

Không dùng list `[quãng đường, loại xe]` làm khóa dict vì list có thể thay đổi nội dung nên không hashable
Tuple không thay đổi được sau khi tạo nên có thể dùng làm khóa dict

## 3. int hay round

`int()` bỏ phần thập phân, còn `round(distance_km, 1)` làm tròn đến một chữ số sau dấu phẩy


| Quãng đường | `int()` | `round(..., 1)` |
| --------------- | ------: | --------------: |
| 5,2 km          |       5 |             5,2 |
| 5,24 km         |       5 |             5,2 |
| 5,8 km          |       5 |             5,8 |
| 5,25 km         |       5 |             5,2 |

Với `int()`, cả bốn giá trị đều thành khóa 5

Với `round(..., 1)`, 5,2; 5,24 và 5,25 cùng làm tròn thành 5,2, còn 5,8 thành 5,8
Vì vậy cách dùng `round()` phù hợp với yêu cầu của đề bài

## 4. Gọi dịch vụ với quãng đường nào

Theo đặc tả, dịch vụ phải nhận quãng đường đã làm tròn đến 0,1 km

Nếu truyền quãng đường gốc vào dịch vụ, giá lưu trong cache sẽ phụ thuộc vào lần hỏi đầu tiên của khóa đó

Ví dụ với Bike:

- Hỏi 5,2 km trước: dịch vụ tính giá 35400 và lưu vào khóa 5,2
- Hỏi 5,24 km trước: dịch vụ tính giá từ quãng đường 5,24 km, ra giá 35500 rồi lưu vào khóa 5,2

## 5. clear và clear()

`self._cache.clear` chỉ lấy tham chiếu đến phương thức clear, chứ chưa thực hiện xóa dữ liệu

Python không báo lỗi vì đây là cách viết hợp lệ: chương trình chỉ lấy phương thức mà không gọi nó

Cách sửa:
self._cache.clear()

## 6. Số lần gọi dịch vụ, thời gian tiết kiệm

Sau khi sửa, trong kịch bản:

- Bike 5,2 km: gọi dịch vụ
- Car 5,2 km: gọi dịch vụ
- Bike 5,8 km: gọi dịch vụ
- Bike 5,24 km: dùng lại giá Bike 5,2 km
- Hỏi lại Car 5,2 km 1.000 lần: không gọi thêm
- Sau khi đổi hệ số giờ cao điểm và reset: gọi dịch vụ thêm một lần

Tổng cộng, cả kịch bản gọi dịch vụ 4 lần. Riêng dòng thống kê trước khi reset hiển thị 3 lần
Nếu không có cache, tổng cộng sẽ gọi 1.005 lần
Số lần gọi tiết kiệm được:
1005 - 4 = 1001 lần

Mỗi lần gọi mất 300 ms nên thời gian tiết kiệm:
1001 × 300 = 300300 ms = 300,3 giây

## 7. Kích thước bộ nhớ đệm

Bộ nhớ đệm có thể lớn dần nếu có nhiều yêu cầu khác nhau và không được reset hoặc giới hạn kích thước

Quãng đường từ 0,1 km đến 50 km, mỗi bước 0,1 km có:
50 / 0,1 = 500 mức quãng đường

Có 2 loại xe Bike và Car nên số khóa tối đa là:
500 × 2 = 1000 khóa

Cache không đáng dùng khi hầu hết yêu cầu đều khác nhau, ít khi được hỏi lại hoặc chi phí gọi dịch vụ không đáng kể so với chi phí lưu trữ và quản lý cache

## 8. Bộ dữ liệu thử


| Dữ liệu                                                        | Kết quả mong đợi                                         | Sau khi sửa |
| ---------------------------------------------------------------- | ------------------------------------------------------------ | ------------ |
| Cùng 5,2 km nhưng chọn Bike và Car                           | Bike = 35400, Car = 90700; gọi dịch vụ 2 lần             | Đạt        |
| Bike 5,2 km rồi Bike 5,24 km                                    | Cùng giá 35400; lần thứ hai không gọi dịch vụ        | Đạt        |
| Hỏi Car 5,2 km, đổi surge thành 1,5 rồi reset và hỏi lại | Giá mới = 136100; cache được xóa trước khi hỏi lại | Đạt        |
| Đổi surge nhưng không reset rồi hỏi lại cùng khóa       | Vẫn nhận giá cũ 90700 vì cache chưa bị xóa           | Đạt        |
| Hỏi cùng khóa Car 3,0 km 1.000 lần                           | Chỉ gọi dịch vụ 1 lần, cache có 1 giá                 | Đạt        |

Kết quả kiểm thử tự động: 4 passed
