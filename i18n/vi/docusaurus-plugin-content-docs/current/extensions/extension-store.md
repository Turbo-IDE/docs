---
title: Extensions Store
sidebar_position: 17
---

# Extensions Store

**Extensions Store** là kho tiện ích mở rộng cộng đồng của Turbo-IDE. Mọi tiện ích trong đó đều được đội ngũ Turbo-IDE kiểm duyệt trước khi xuất hiện, nên các khối bạn nạp từ Store đã được kiểm tra và an toàn để chạy. Đây là nơi để khám phá các khối mới do người khác tạo ra và để tự đăng tiện ích của bạn.

## Mở Store

Mở menu **Tools** của trình biên tập và chọn **Extensions Store**, hoặc chọn **Visit Extension Store** ở cuối [thư viện tiện ích](/extensions/overview). Store mở trong một cửa sổ riêng để bạn duyệt mà không rời khỏi dự án.

## Duyệt và dùng một tiện ích

- Tìm kiếm hoặc lọc catalog, rồi bấm vào một tiện ích để nạp. Các khối của nó được thêm vào bảng khối ngay lập tức và được lưu cùng dự án, nên bất cứ ai mở lại dự án sau đó cũng có đúng các khối đó.
- Mỗi mục hiển thị tên, tác giả, phiên bản và mô tả của tiện ích, kèm ảnh bìa nếu tác giả cung cấp.
- Nạp một tiện ích từ Store cũng giống như nạp bất kỳ tiện ích nào khác: các khối xuất hiện dưới dạng một nhóm mới ở cuối bảng khối. Xem [Tổng quan tiện ích mở rộng](/extensions/overview) để biết sự khác nhau giữa tiện ích tích hợp và tiện ích từ xa.

## Đăng một tiện ích

Chọn **Publish an extension** trong Store để gửi tiện ích của bạn. Bạn cung cấp:

- **ID** và **tên** của tiện ích.
- **Tên tác giả công khai** hiển thị trên mục listing.
- **Phiên bản** và **mô tả**.
- **Ảnh bìa** tùy chọn (PNG, JPEG hoặc WebP, tối đa 2 MB).

Việc gửi không cần và không gửi session token tài khoản. Worker áp dụng giới hạn gửi theo IP và giữ mọi bản gửi để admin duyệt, nên một tiện ích mới sẽ không xuất hiện trong Store cho đến khi được phê duyệt.

## Kiểm duyệt và cập nhật

Quản trị viên xem xét mã JavaScript đã gửi trong admin panel của main-page. Khi được duyệt, phiên bản sẽ tự động xuất hiện trong Store. Quản trị viên có thể cập nhật thông tin, ảnh bìa hoặc mã nguồn của phiên bản đã duyệt, hoặc gỡ tất cả phiên bản của một tiện ích khỏi Store. Bản gửi và cập nhật đang chờ duyệt sẽ chưa được liệt kê.

## Nếu bạn chỉ muốn tự dùng một tiện ích

Nếu bạn muốn nạp một tiện ích mà không công khai, hãy chọn **Custom Extension** trong thư viện tiện ích. Xem [Tiện ích tùy chỉnh](/extensions/custom-extension) để biết cách nạp từ URL, tệp cục bộ hoặc mã JavaScript dán trực tiếp, kể cả sự khác nhau giữa tiện ích sandboxed và unsandboxed.

## Xem thêm

- [Tổng quan tiện ích mở rộng](/extensions/overview)
- [Tiện ích tùy chỉnh](/extensions/custom-extension)
- [Xây dựng tiện ích mở rộng: Giới thiệu](/building-extensions/introduction)