# Sổ chi tiêu

Web quản lý chi tiêu cá nhân theo tháng. Nhập budget cố định và linh hoạt, ghi từng khoản chi, budget tự trừ.

Ví dụ: budget cố định 12/2026 là 3.000.000, đi chợ ngày 23/12/2026 hết 725.000, còn lại 2.275.000.

## Tính năng

- Budget cố định và linh hoạt theo tháng, tự trừ khi ghi khoản chi.
- Thu nhập cố định (lương) và linh hoạt (thưởng, làm thêm), kèm số dư của tháng.
- Thêm, đổi tên, đổi nhóm, xóa, khôi phục hoặc xóa hẳn danh mục khỏi dữ liệu. Đổi nhóm thì các khoản đã ghi chuyển theo.
- Tổng thu chi 12 tháng, sao lưu, khôi phục và tải CSV.

## Tính năng

- Budget cố định và linh hoạt theo tháng, tự trừ khi ghi khoản chi.
- Thu nhập cố định (lương) và linh hoạt (thưởng, làm thêm), kèm số dư của tháng.
- Thêm, đổi tên, đổi nhóm, xóa, khôi phục hoặc xóa hẳn danh mục khỏi dữ liệu. Đổi nhóm thì các khoản đã ghi chuyển theo.
- Tổng thu chi 12 tháng, sao lưu, khôi phục và tải CSV.

## Tính năng

- Budget cố định và linh hoạt theo tháng, tự trừ khi ghi khoản chi.
- Thu nhập cố định (lương) và linh hoạt (thưởng, làm thêm), kèm số dư của tháng.
- Thêm, đổi tên, đổi nhóm, xóa, khôi phục hoặc xóa hẳn danh mục khỏi dữ liệu. Đổi nhóm thì các khoản đã ghi chuyển theo.
- Tổng thu chi 12 tháng, sao lưu, khôi phục và tải CSV.

## Đưa lên GitHub Pages

1. Tạo một repository **Public** trên GitHub, ví dụ `so-chi-tieu`.
2. Chọn **Add file → Upload files**, kéo `index.html` và `README.md` vào, rồi bấm **Commit changes**.
3. Vào **Settings → Pages**. Ở **Source** chọn **Deploy from a branch**, chọn branch `main`, thư mục `/ (root)`, rồi bấm **Save**.
4. Chờ vài phút, web sẽ có ở `https://<tên-github>.github.io/so-chi-tieu/`.

Chạy thử trên máy: mở `index.html` bằng trình duyệt.

## Dữ liệu nằm ở đâu

- Dữ liệu lưu trong trình duyệt (`localStorage`) của từng người, không gửi lên GitHub hay máy chủ nào.
- Mỗi trình duyệt là một sổ riêng, không tự đồng bộ giữa điện thoại và máy tính.
- Hai người dùng chung một trình duyệt trên cùng một máy sẽ thấy chung một sổ.
- Xóa dữ liệu trình duyệt là mất sổ. Hãy bấm **Tải bản sao lưu** mỗi tháng.
- Trên iPhone, Safari có thể xóa dữ liệu của web lâu không mở. Hãy thêm web vào Màn hình chính trước, rồi nhập liệu từ biểu tượng đó.
- Đổi tên tài khoản GitHub hoặc đổi tên miền thì sổ sẽ trống ở địa chỉ mới. Hãy sao lưu trước, rồi khôi phục.

**Không** đưa tệp sao lưu `.json` hoặc `.csv` lên repository này, vì ai cũng xem được.

## Công nghệ

Một tệp HTML, CSS và JavaScript thuần, không cần cài đặt hay build. Phông chữ Be Vietnam Pro tải từ Google Fonts.
