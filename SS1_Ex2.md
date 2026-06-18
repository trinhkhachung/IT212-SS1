## BÀI 2: Tối ưu Prompt (Giải nghĩa logic code Java)

**1. Nội dung Prompt sau khi tối ưu:**
> "Hãy giải thích ngắn gọn logic các điều kiện rẽ nhánh và ý nghĩa kết quả đầu ra của hàm Java `checkLevel` dưới đây. Chỉ cần tập trung vào việc mô tả số điểm (points) cần thiết để phân loại thành viên:
> ```java
> public class MemberCheck {
>     public static String checkLevel(int points) {
>         if (points >= 1000) {
>             return "VIP";
>         }
>         return "Standard";
>     }
> }
> ```"

**2. Đoạn phản hồi nhận được từ AI sau khi chạy thử:**

Hàm `checkLevel` dùng để phân loại hạng khách hàng dựa trên tham số đầu vào là điểm số tích lũy (`points`). Logic rẽ nhánh hoạt động cụ thể như sau:
* **Hạng VIP:** Nếu số điểm tích lũy đạt từ 1000 điểm trở lên (`points >= 1000`), hàm rẽ nhánh vào trong lệnh `if` và trả về chuỗi `"VIP"`.
* **Hạng Tiêu chuẩn:** Nếu số điểm tích lũy dưới 1000 điểm, điều kiện `if` không thỏa mãn, hàm đi thẳng tới lệnh `return` cuối cùng và trả về chuỗi `"Standard"`.