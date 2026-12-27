# Spam-Review-Prediction

Đồ án môn DS102: phân loại review sản phẩm tiếng Việt vào 4 lớp.

|Nhãn|Ý nghĩa|
|---|---|
|0|No-spam: bình luận bình thường|
|1|Fake review: đánh giá giả|
|2|Review on brand only: chỉ nhận xét về thương hiệu|
|3|Non-review: không phải đánh giá sản phẩm|

Nhãn lệch nhiều: lớp 0 chiếm khoảng 74%, lớp 1 chỉ khoảng 1,5%.

## Độ đo

F1-macro là trung bình F1 của 4 lớp, lớp ít mẫu cũng quan trọng ngang lớp nhiều mẫu.

$$
\text{F1-macro} = \frac{1}{4} \sum_{c=0}^{3} \frac{2 \times P_c \times R_c}{P_c + R_c}
$$

Trong đó $P_c$ và $R_c$ là precision và recall của lớp $c$.

## Cấu trúc

```
Spam-Review-Prediction
|-- dataset
|   |-- ds102_train.csv
|   |-- ds102_dev.csv
|   |-- ds102_test.csv
|   `-- ds102_samplesubmission.csv
|-- EDA
|   |-- EDA_v1.ipynb
|   |-- EDA_v2.ipynb
|   `-- EDA_v3.ipynb
|-- models
|   |-- 01_logistic_regression.ipynb
|   |-- 02_svm.ipynb
|   |-- 03_lightgbm.ipynb
|   |-- 04_phobert.ipynb
|   `-- 05_visobert.ipynb
|-- data_dictionary.md
`-- README.md
```

Mô tả chi tiết từng cột dữ liệu nằm trong [data_dictionary.md](data_dictionary.md).

## Kết quả

Đo trên tập dev, dùng comment gốc chưa làm sạch.

|Mô hình|F1-macro|
|---|---|
|TF-IDF + Logistic Regression|0.6027|
|TF-IDF + SVM tuyến tính|0.6231|
|TF-IDF + metadata + LightGBM|0.6589|
|PhoBERT|0.6545|
|ViSoBERT|0.6527|

## Cách chạy

**Notebook 01, 02, 03** chạy trên máy cá nhân:

```bash
git clone https://github.com/Janne212/Spam-Review-Prediction
cd Spam-Review-Prediction
pip install pandas scikit-learn lightgbm notebook
jupyter notebook
```

Mở notebook trong `models` rồi chạy từ trên xuống.

**Notebook 04, 05** cần GPU, mở bằng nút Open in Colab ở đầu notebook. Notebook 04 cần thêm `HF_TOKEN` (token Hugging Face) trong mục Secrets của Colab.
