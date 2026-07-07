# BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một Giảng viên Java giàu kinh nghiệm giảng dạy trực quan. Nhiệm vụ của bạn là đọc và tóm tắt cơ chế Garbage Collection (GC) trong Java từ đoạn văn bản dưới đây dưới dạng một bảng so sánh và một sơ đồ ASCII trực quan để giúp học viên dễ học, dễ ghi nhớ.

Đoạn văn bản nguồn:
"Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1).Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world)."

Yêu cầu đầu ra:
1. Bảng so sánh giữa "Young Generation" và "Old Generation" dựa trên các tiêu chí: Các vùng con bên trong, Loại đối tượng lưu trữ, Điều kiện kích hoạt GC, Tốc độ thực thi của GC.
2. Một sơ đồ ASCII đơn giản thể hiện đường đi (vòng đời) của một đối tượng từ khi được tạo ra bằng từ khóa `new` cho tới khi được thăng cấp (promoted) lên vùng `Old Generation`.
```

---

## 2. Phản hồi từ AI sau khi chạy thử prompt tối ưu

### Phản hồi từ AI:
> Chào em! Để giúp em dễ dàng tiếp thu và ghi nhớ kiến thức về cơ chế Garbage Collection (GC) trong Java một cách hệ thống, dưới đây là bảng so sánh phân loại và sơ đồ ASCII trực quan hóa vòng đời của đối tượng trong bộ nhớ Heap:

### 1. Bảng so sánh: Young Generation vs Old Generation

| Tiêu chí so sánh | Young Generation (Thế hệ trẻ) | Old Generation (Thế hệ già) |
| :--- | :--- | :--- |
| **Các vùng con bên trong** | Gồm 3 vùng con: Eden Space, Survivor 0 (S0) và Survivor 1 (S1). | Không chia vùng con nhỏ hơn, là một không gian lưu trữ liền mạch. |
| **Loại đối tượng lưu trữ** | Chứa các đối tượng mới được tạo (bằng từ khóa `new`), thời gian sống ngắn. | Chứa các đối tượng sống lâu, đã tồn tại qua nhiều chu kỳ quét của Minor GC. |
| **Điều kiện kích hoạt GC** | Kích hoạt **Minor GC** khi vùng **Eden Space** bị đầy. | Kích hoạt **Major GC / Full GC** khi vùng **Old Generation** bị đầy. |
| **Tốc độ thực thi của GC** | **Nhanh**: Diễn ra thường xuyên, thời gian dừng chương trình rất ngắn. | **Rất chậm (Stop-the-world)**: Tốn thời gian do phải duyệt toàn bộ Heap và làm đóng băng tạm thời ứng dụng. |

### 2. Sơ đồ ASCII trực quan hóa vòng đời của đối tượng

```text
[ Khởi tạo đối tượng mới bằng 'new' ]
                 |
                 v
      +----------------------+
      |      Eden Space      | (Vùng cấp phát ban đầu)
      +----------------------+
                 |
                 | (Eden đầy -> Kích hoạt Minor GC)
                 v
      +----------------------+
      |   Survivor (S0/S1)   | (Chuyển sang nếu còn sống sót)
      +----------------------+
                 |
                 | (Sống sót qua nhiều đợt Minor GC & Đạt ngưỡng tuổi)
                 v
      +----------------------+
      |    Old Generation    | (Thăng cấp - Promoted)
      +----------------------+
                 |
                 | (Old Gen đầy -> Kích hoạt Major/Full GC)
                 v
      [ Quá trình dọn rác ] ---> Dọn sạch đối tượng chết / Giữ lại đối tượng sống
```
