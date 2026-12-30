# HW2: Phân khúc khách hàng (Wholesale Customers)

Sinh viên: Đinh Huy Hoàng, MSSV 2451062013. Môn học: Machine Learning.

Bài phân cụm 440 khách hàng của một nhà phân phối bằng K-Means, Hierarchical Clustering, DBSCAN và GMM, so sánh trước và sau PCA. Mô hình được chọn là K-Means với K = 2 trên dữ liệu log1p và chuẩn hoá.

## Cấu trúc

```text
HW2_2451062013_DinhHuyHoang/
├── HW2_2451062013_DinhHuyHoang.ipynb   code và báo cáo đầy đủ
├── BaoCao_HW2.pdf                      bản báo cáo không kèm code
├── data/Wholesale customers data.csv
├── outputs/
│   ├── results.csv                     tất cả cấu hình đã chạy
│   ├── selected_configs.csv            cấu hình tốt nhất của từng thuật toán
│   ├── customer_clusters.csv           440 khách hàng và nhãn cụm
│   ├── cluster_profile.csv             đặc điểm từng cụm
│   └── figures/
├── requirements.txt
└── README.md
```

## Cách chạy

Cần Python 3.10 trở lên.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace HW2_2451062013_DinhHuyHoang.ipynb
```

Có thể mở notebook bằng VS Code hoặc Jupyter rồi chọn Run All. Chạy hết mất khoảng 1 đến 2 phút. Các file trong `outputs/` sẽ được ghi đè.

Kết quả nộp được tạo với Python 3.12, scikit-learn 1.10.0, NumPy 2.6.0, pandas 3.1.2. Phiên bản khác có thể làm lệch vài chữ số cuối.

## Dữ liệu

File dữ liệu đã đính kèm trong `data/`. Nếu thiếu, notebook tự tải từ UCI. Muốn tải tay thì vào https://archive.ics.uci.edu/dataset/292/wholesale+customers, giải nén và đặt file `Wholesale customers data.csv` vào thư mục `data/`.

Nguồn: Cardoso, M. (2013). Wholesale customers. UCI Machine Learning Repository. https://doi.org/10.24432/C5030X. Giấy phép CC BY 4.0.

## Các cột trong results.csv

| Cột | Ý nghĩa |
|---|---|
| algorithm, preprocessing, hyperparameters | Cấu hình đã chạy, hyperparameter ghi dạng JSON |
| n_clusters, n_noise, coverage, min_cluster_size | Số cụm, số điểm noise, tỉ lệ khách được gán cụm, cỡ cụm nhỏ nhất |
| silhouette, davies_bouldin, calinski_harabasz | Metric đo trong không gian dùng để fit |
| các cột có đuôi _ref | Metric đo trong không gian 6 chiều trước PCA, dùng để so sánh trước và sau PCA |
| ari_channel, nmi_channel | Mức trùng khớp với biến Channel |
| inertia, bic, aic | Chỉ có ở K-Means hoặc GMM |
| meets_constraints | Có ít nhất 2 cụm, coverage từ 80%, cụm nhỏ nhất từ 5% số khách |

File `selected_configs.csv` có thêm hai cột `stability_ari` và `stability_se`: độ ổn định khi chạy lại trên 80% số khách và sai số chuẩn của nó.
