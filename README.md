# BÀI TẬP
Trên dữ liệu NYC:
- Bài 1:
    - Đếm số chuyến bay trễ của các sân bay (cột 'origin').
    - Tương tự, đếm số chuyến bay không trễ của các sân bay.
    - Tạo bảng hiển thị số chuyến bay trễ với không trễ.
    - Vẽ lên biểu đồ.
- Bài 2:
    - Thực hiện tương tự với các hãng hàng không (cột 'carrier').
- Bài 3:
    - Tính thời gian trễ (gồm 'dep_delay' và 'arr_delay') trung bình của các hãng.
    - Tính thời gian trễ (gồm 'dep_delay' và 'arr_delay') trung bình từ các sân bay.
    - Vẽ các kết quả lên biểu đồ.
- Bài 4:
    - Tính tổng, trung bình (mean), trung vị (median) của quãng đường bay của từng hãng (cột 'distance').

# DỮ LIỆU
`nycflights.csv` gồm 336.776 chuyến bay khởi hành từ ba sân bay của New York (EWR, JFK, LGA) trong năm 2013. File được lưu bằng Git LFS.

# CÁCH CHẠY
Cần Python 3.11 trở lên.

1. Cài [Git LFS](https://git-lfs.com) trước khi clone. Nếu đã clone mà `nycflights.csv` chỉ có vài dòng, chạy trong thư mục dự án:

    ```
    git lfs install
    git lfs pull
    ```

2. Cài thư viện:

    ```
    pip install -r requirements.txt
    ```

3. Mở notebook rồi chọn **Run All**:

    ```
    jupyter notebook DA08_BaiTap1234_An.ipynb
    ```
