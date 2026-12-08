# Phân tích lỗi: trò chơi "Mã may mắn"

## 1\. Chạy tay reverse\_code("ABC")

Chạy tay theo mã nguồn hiện tại (return code\[0\] + reverse\_code(code\[1:\])):

| Lời gọi | Gọi tiếp | Giá trị trả về |
| --- | --- | --- |
| reverse\_code("ABC") | A" + reverse\_code("BC") | "A" + "BC" = "ABC" |
| reverse\_code("BC") | "B" + reverse\_code("C") | "B" + "C" = "BC" |
| reverse\_code("C") | "C" + reverse\_code("") | "C" + "" = "C" |
| reverse\_code("") | Không gọi tiếp (chạm cơ sở) | "" |

*   Vì sao kết quả không đổi: Phần ghép đang đặt ký tự đầu code\[0\] ở phía trước kết quả đảo của phần còn lại (code\[0\] + reverse\_code(code\[1:\])), nên khi quay ngược lên các ký tự được nối lại đúng y thứ tự ban đầu là "ABC".
*   Cách sửa phần ghép: Đưa ký tự đầu code\[0\] xuống cuối, sau kết quả đảo của phần còn lại: return reverse\_code(code\[1:\]) + code\[0\].

## 2\. Chạy tay is\_symmetric("7887")

Chạy tay theo mã nguồn hiện tại (cơ sở chỉ có len(code) == 1):

| Lời gọi | Chuỗi | Ghi chú |
| --- | --- | --- |
| 1 | "7887" | Độ dài 4 khác 1; đầu "7" bằng cuối "7" nên gọi tiếp is\_symmetric("88") |
| 2 | "88" | Độ dài 2 khác 1; đầu "8" bằng cuối "8" nên gọi tiếp is\_symmetric("") |
| 3 | "" | Độ dài 0 khác 1 nên không dừng; xuống dòng kiểm tra code\[0\] != code\[-1\] gây lỗi IndexError |

*   Lời gọi gây lỗi là lời gọi thứ 3 với chuỗi rỗng "".
*   Vì sao: Chuỗi độ dài chẵn sau mỗi lần cắt 2 ký tự hai đầu (4 -> 2 -> 0) sẽ rút về chuỗi rỗng "". Điều kiện dừng chỉ kiểm tra len(code) == 1 nên bỏ sót độ dài 0, khiến chương trình truy cập code\[0\] trên chuỗi rỗng và báo IndexError: string index out of range.

## 3\. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm

*   Vì sao "121" vẫn đúng: "121" có độ dài 3 (số lẻ). Lời gọi 1 so sánh "1" == "1" rồi cắt 2 đầu còn "2" (độ dài 1). Lời gọi 2 có len("2") == 1 nên chạm đúng trường hợp cơ sở và trả về True. Mọi chuỗi độ dài lẻ đối xứng khi giảm 2 ký tự mỗi bước đều đi về độ dài 1 nên không bị lỗi.
*   Thử thêm mã độ dài lẻ không đối xứng:
    *   "12345": Lời gọi 1 thấy "1" != "5" nên trả về False ngay lập tức.
    *   "12351": Lời gọi 1 thấy "1" == "1" -> gọi "235"; lời gọi 2 thấy "2" != "5" nên trả về False.

## 4\. Cơ sở mới; kiểm tra với "", "11", "12"

*   Sửa trường hợp cơ sở của is\_symmetric thành: if len(code) \<= 1: return True (bao phủ cả chuỗi rỗng độ dài 0 và chuỗi 1 ký tự độ dài 1).
*   Kiểm tra lại:
    *   is\_symmetric(""): len("") bằng 0 \<= 1 nên trả về True.
    *   is\_symmetric("11"): "1" == "1" -> gọi is\_symmetric("") -> len("") \<= 1 nên trả về True.
    *   is\_symmetric("12"): len("12") bằng 2 > 1, kiểm tra "1" != "2" nên trả về False.

## 5\. Ba câu hỏi kiểm tra sau khi sửa

Với hàm reverse\_code(code):

1.  Trường hợp cơ sở trả đúng chưa: Đúng, chuỗi rỗng "" đảo ngược vẫn là "".
2.  Ghép kết quả đúng chưa: Đúng, nếu reverse\_code(code\[1:\]) đã đảo đúng phần đuôi thì ghép ký tự đầu code\[0\] vào cuối sẽ cho ra đúng chuỗi đảo của cả code.
3.  Mỗi lần gọi có tiến về cơ sở không: Có, mỗi lần gọi cắt bớt 1 ký tự (code\[1:\]), nên độ dài chuỗi giảm dần từng đơn vị về 0.

Với hàm is\_symmetric(code):

1.  Trường hợp cơ sở trả đúng chưa: Đúng, chuỗi rỗng (0 ký tự) và chuỗi 1 ký tự đều là đối xứng nên trả về True.
2.  Ghép kết quả đúng chưa: Đúng, nếu ký tự đầu khác ký tự cuối thì chắc chắn trả về False; nếu bằng nhau thì tính đối xứng của cả chuỗi phụ thuộc hoàn toàn vào phần giữa code\[1:-1\].
3.  Mỗi lần gọi có tiến về cơ sở không: Có, mỗi lần gọi bỏ đi 2 ký tự ở hai đầu nên độ dài chuỗi giảm đi 2; chuỗi lẻ tiến về 1, chuỗi chẵn tiến về 0, cả hai đều dừng tại len(code) \<= 1.

## 6\. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự

*   Với mã dài k ký tự:
    *   reverse\_code(code): Mỗi bước giảm 1 ký tự (từ k xuống 0) nên có tổng cộng k + 1 lời gọi (1 lời gọi ban đầu và k lời gọi đệ quy).
    *   is\_symmetric(code): Mỗi bước giảm 2 ký tự. Trong trường hợp xấu nhất (mã đối xứng), có tổng cộng k // 2 + 1 lời gọi (1 lời gọi ban đầu và k // 2 lời gọi đệ quy). Trường hợp tốt nhất (ký tự đầu khác ký tự cuối ngay lập tức) chỉ tốn 1 lời gọi.
*   Với mã dài 5.000 ký tự:
    *   reverse\_code cần 5.001 tầng gọi trên call stack; is\_symmetric (khi đối xứng) cần 2.501 tầng gọi.
    *   Vì Python mặc định giới hạn độ sâu đệ quy khoảng 1.000 tầng, cả hai hàm đều sẽ gặp lỗi RecursionError: maximum recursion depth exceeded. Với mã quá dài như vậy, nên chuyển sang cài đặt bằng vòng lặp (bộ nhớ phụ O(1) cho kiểm tra đối xứng, không bị tràn call stack).

## 7\. Bốn bộ dữ liệu thử cho is\_symmetric

| Loại trường hợp | Mã thử | Kết quả mong đợi | Kết quả sau khi sửa |
| --- | --- | --- | --- |
| Mã đối xứng độ dài lẻ | "12321" | True | True |
| Mã đối xứng độ dài chẵn | "7887" | True | True |
| Mã không đối xứng chỉ khác ở giữa | "123421" | False | False |
| Mã rỗng | "" | True | True |