# Mini app lịch khám

Mini app tạo poster lịch khám chạy bằng HTML, CSS và JavaScript. Vercel phục vụ thư mục `public`. Bản mẫu lịch làm việc ở `/lich-lam-viec-ver2.html`. Ảnh mặc định nằm trong `public/assets`. Điện thoại, máy tính và từng tên miền lưu lịch riêng trong trình duyệt.

## Chạy thử trên máy

Với Node.js đã cài, chạy trong thư mục dự án.

```powershell
npm run dev
```

Mở [bản local](http://127.0.0.1:4173/). Lịch thử được lưu trong trình duyệt tại địa chỉ này. Dùng `Ctrl+C` để dừng máy chủ nếu chạy lệnh trong terminal.

## Triển khai từ GitHub lên Vercel

1. Sau khi duyệt bản local, đưa mã nguồn lên repo GitHub.
2. Trên Vercel Dashboard, chọn **Add New → Project** và import repo đó. Chọn thư mục gốc của repo vì `vercel.json` nằm ở đó.
3. Triển khai. `vercel.json` chọn preset Other, bỏ qua bước build và phục vụ `public`. Trên Vercel, mini app mở được ở `/` và `/lich-kham`.

## Chuyển lịch đang lưu từ WordPress

1. Mở trang lịch cũ bằng đúng trình duyệt và hồ sơ đã chỉnh lịch. Mở DevTools, chọn Console rồi chạy đoạn dưới để tải tệp JSON. Nếu trình duyệt chặn thao tác dán, có thể gõ trực tiếp.

   ```js
   (() => {
     const data = localStorage.getItem("lich-kham-tuan-v4");
     if (!data) return alert("Trình duyệt này chưa có lịch đã lưu.");
     const url = URL.createObjectURL(new Blob([data], { type: "application/json" }));
     const link = document.createElement("a");
     link.href = url;
     link.download = "lich-kham-sao-luu.json";
     link.click();
     setTimeout(() => URL.revokeObjectURL(url), 1000);
   })();
   ```

2. Mở địa chỉ Vercel sẽ dùng thường xuyên. Trong phần chỉnh lịch, chọn **Cài đặt ít dùng (admin) → Sao lưu lịch → Nhập bản sao lưu** và chọn tệp vừa tải. Bản nhập sẽ thay lịch đang lưu ở địa chỉ đó sau khi xác nhận.
3. Kiểm tra tuần, ảnh và một file PNG xuất thử. Các ảnh mẫu WordPress được đổi sang ảnh đi kèm. Ảnh tùy chỉnh đã tải từ máy được lưu trong tệp JSON. Nếu từng dán một URL ảnh riêng từ WordPress, hãy tải ảnh đó từ máy vào app mới trước khi tắt nơi lưu ảnh cũ.

Từ bản Vercel, dùng **Tải bản sao lưu** trong cùng mục để lưu lịch hoặc chuyển sang thiết bị khác.
