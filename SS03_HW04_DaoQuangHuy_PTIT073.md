# Bài 4: Phân tích & Lựa chọn Iterative Prompting

## 1. Đáp án lựa chọn

**Chọn phương án C.**

Phương án C thể hiện đúng nhất tư duy **Iterative Prompting** vì người dùng không bỏ cuộc, không bắt đầu lại một cách ngẫu nhiên, mà tiếp tục làm việc trên cùng phiên chat, đánh giá kết quả AI đã trả về, chỉ rõ điểm chưa đạt và bổ sung yêu cầu tối ưu cụ thể.

## 2. Vì sao phương án C đúng với quy trình Iterative Prompting

Phương án C:

> Giữ nguyên phiên chat cũ, phản hồi trực tiếp cho AI bằng cách chỉ rõ điểm chưa tối ưu (vòng lặp chạy đến n-1 quá chậm đối với số lớn) và đưa ra chỉ dẫn bổ sung (yêu cầu sửa vòng lặp chỉ chạy đến căn bậc hai của n để giảm độ phức tạp thuật toán từ O(n) xuống O(sqrt(n))).

Phương án này đúng với quy trình:

### Bước 1: Đánh giá kết quả

Người dùng xem lại đoạn code AI sinh ra và nhận ra thuật toán đang kiểm tra ước số từ `2` đến `n - 1`.

Đây là cách làm đúng về mặt logic nhưng chưa tối ưu về hiệu năng, đặc biệt khi `n` là số lớn.

### Bước 2: Nhận diện lỗi hoặc điểm chưa đạt

Người dùng xác định rõ vấn đề:

- Vòng lặp chạy đến `n - 1`.
- Độ phức tạp gần `O(n)`.
- Khi kiểm tra số lớn, số vòng lặp quá nhiều nên chương trình chậm.

Việc chỉ rõ lỗi giúp AI hiểu chính xác phần cần sửa, thay vì phải đoán lại toàn bộ yêu cầu.

### Bước 3: Tinh chỉnh prompt

Người dùng đưa ra chỉ dẫn bổ sung cụ thể:

- Chỉ duyệt từ `2` đến `Math.sqrt(n)`.
- Giảm độ phức tạp từ `O(n)` xuống `O(sqrt(n))`.
- Tối ưu hàm kiểm tra số nguyên tố theo hướng hiệu quả hơn.

Đây chính là bản chất của Iterative Prompting: dùng phản hồi trước đó làm nền, sau đó bổ sung thông tin để AI cải thiện kết quả ở lượt tiếp theo.

## 3. Ví dụ phản hồi theo đúng Iterative Prompting

```text
Code bạn trả về đúng về mặt ý tưởng nhưng chưa tối ưu hiệu năng vì vòng lặp đang duyệt từ 2 đến n - 1. Với số lớn, cách này có độ phức tạp O(n) và chạy chậm.

Hãy sửa lại hàm kiểm tra số nguyên tố để vòng lặp chỉ duyệt từ 2 đến căn bậc hai của n bằng Math.sqrt(n). Mục tiêu là giảm độ phức tạp xuống O(sqrt(n)). Vui lòng trả về mã Java đã tối ưu và giải thích ngắn gọn vì sao chỉ cần kiểm tra đến căn bậc hai của n.
```

## 4. Vì sao phương án A không hiệu quả

Phương án A:

> Bỏ cuộc và tự mình viết lại code tối ưu bằng tay vì AI không thông minh như quảng cáo.

Phương án này không thể hiện Iterative Prompting vì người dùng dừng tương tác ngay sau kết quả chưa đạt. Trong thực tế, AI có thể cải thiện câu trả lời nếu được phản hồi cụ thể.

Hệ quả:

- Không tận dụng được khả năng sửa lỗi và tối ưu qua nhiều lượt của AI.
- Không giúp AI hiểu yêu cầu tối ưu thật sự.
- Người dùng mất thêm thời gian tự sửa thay vì dùng AI như công cụ hỗ trợ lặp.

## 5. Vì sao phương án B không hiệu quả

Phương án B:

> Tiếp tục mở một phiên chat mới từ đầu và dán lại prompt ban đầu nhưng đổi từ viết hoa, hy vọng AI sẽ tự hiểu và trả về kết quả khác tốt hơn.

Phương án này cũng không đúng với Iterative Prompting vì người dùng không chỉ ra lỗi cụ thể và không bổ sung ràng buộc kỹ thuật mới.

Việc mở phiên chat mới làm mất ngữ cảnh của câu trả lời trước đó. Việc đổi chữ hoa hoặc thay đổi hình thức câu chữ không giải quyết nguyên nhân chính là prompt ban đầu thiếu yêu cầu tối ưu thuật toán.

Hệ quả:

- AI có thể tiếp tục sinh lại thuật toán chậm như cũ.
- Không có quá trình đánh giá và tinh chỉnh rõ ràng.
- Kết quả phụ thuộc vào may mắn thay vì hướng dẫn có chủ đích.

## 6. Kết luận

Phương án C là lựa chọn đúng vì thể hiện đầy đủ quy trình Iterative Prompting:

- **Đánh giá:** Nhận ra code chạy từ `2` đến `n - 1`.
- **Nhận diện lỗi:** Xác định thuật toán chậm với số lớn.
- **Tinh chỉnh:** Yêu cầu sửa vòng lặp đến `Math.sqrt(n)` để giảm độ phức tạp.

Đây là cách làm thực tế và hiệu quả nhất khi AI trả về kết quả chưa đạt yêu cầu ở lượt đầu tiên.
