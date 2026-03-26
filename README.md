# 🛒 Project E-commerce Sales Analysis

> Dự án phân tích dữ liệu bán hàng trực tuyến với tập trung vào phân tích khách hàng, xu hướng, và làm sạch dữ liệu.
> An end-to-end e-commerce sales data analysis project focused on customer segmentation, trend forecasting, and data cleaning.

---

## 📋 Mục đích Dự án / Project Purpose

| Mục tiêu | Mô tả |
|---|---|
| 👥 **Phân tích khách hàng** | Customer Segmentation – Phân nhóm khách hàng dựa trên hành vi mua sắm |
| 📈 **Dự báo xu hướng** | Trend Forecasting – Dự báo doanh thu và xu hướng bán hàng theo thời gian |
| 🧹 **Làm sạch dữ liệu** | Data Cleaning & Exploration – Xử lý và chuẩn bị dữ liệu thô |
| 📊 **Dashboard** | Trực quan hóa dữ liệu thông qua Power BI dashboard |

---

## 🛠️ Công nghệ Sử dụng / Tech Stack

| Công nghệ | Mục đích |
|---|---|
| ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) | Phân tích dữ liệu, xử lý dữ liệu (`pandas`, `numpy`, `scikit-learn`) |
| ![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white) | Phân tích thống kê, visualizations (`ggplot2`, `dplyr`) |
| ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white) | Truy vấn cơ sở dữ liệu |
| ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black) | Dashboard và Business Intelligence |
| ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white) | Thực hiện phân tích tương tác |

---

## 📁 Cấu trúc Dự án / Project Structure

```
Project-E-commerce-Sales-Analysis/
│
├── data/
│   ├── raw/                  # Dữ liệu thô / Raw data
│   └── processed/            # Dữ liệu đã xử lý / Processed data
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb        # Làm sạch dữ liệu
│   ├── 02_exploratory_analysis.ipynb # Khám phá dữ liệu
│   ├── 03_customer_segmentation.ipynb # Phân nhóm khách hàng
│   └── 04_trend_forecasting.ipynb    # Dự báo xu hướng
│
├── sql/
│   └── queries.sql           # Truy vấn SQL
│
├── r_analysis/
│   └── statistical_analysis.R # Phân tích thống kê bằng R
│
├── dashboards/
│   └── ecommerce_dashboard.pbix # Power BI Dashboard
│
└── README.md
```

---

## 🚀 Hướng dẫn Cài đặt / Getting Started

### Yêu cầu / Prerequisites

- Python 3.8+
- R 4.0+
- Jupyter Notebook / JupyterLab
- Power BI Desktop
- MySQL hoặc PostgreSQL (tùy chọn)

### Cài đặt thư viện Python / Install Python Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### Cài đặt gói R / Install R Packages

```r
install.packages(c("ggplot2", "dplyr", "tidyr", "readr", "caret"))
```

---

## 📊 Các Phân tích Chính / Key Analyses

### 1. 🧹 Làm sạch Dữ liệu (Data Cleaning)
- Xử lý giá trị null / missing values
- Loại bỏ dữ liệu trùng lặp / removing duplicates
- Chuẩn hóa định dạng dữ liệu / normalizing data formats
- Phát hiện và xử lý outliers

### 2. 🔍 Khám phá Dữ liệu (EDA)
- Thống kê mô tả / descriptive statistics
- Phân tích phân phối dữ liệu / distribution analysis
- Tương quan giữa các biến / correlation analysis
- Visualizations với `matplotlib`, `seaborn`, và `ggplot2`

### 3. 👥 Phân nhóm Khách hàng (Customer Segmentation)
- Phân tích **RFM** (Recency, Frequency, Monetary)
- Phân cụm K-Means / K-Means Clustering
- Xác định nhóm khách hàng giá trị cao / high-value customers

### 4. 📈 Dự báo Xu hướng (Trend Forecasting)
- Phân tích chuỗi thời gian / time series analysis
- Dự báo doanh thu theo tháng / monthly revenue forecasting
- Phát hiện mùa vụ / seasonality detection

### 5. 📊 Dashboard (Power BI)
- Tổng quan doanh thu / revenue overview
- Phân tích theo khu vực / regional analysis
- Top sản phẩm bán chạy / top-selling products
- Xu hướng theo thời gian / time-based trends

---

## 🤝 Đóng góp / Contributing

Mọi đóng góp đều được hoan nghênh! Vui lòng tạo **Pull Request** hoặc mở **Issue** nếu bạn muốn cải thiện dự án này.

1. Fork repository
2. Tạo branch mới: `git checkout -b feature/your-feature`
3. Commit changes: `git commit -m 'Add some feature'`
4. Push to branch: `git push origin feature/your-feature`
5. Mở Pull Request

---

## 📄 Giấy phép / License

Dự án này được phân phối dưới giấy phép **MIT License**. Xem file [LICENSE](LICENSE) để biết thêm chi tiết.

---

## 👤 Tác giả / Author

**Hungthang1234**  
📧 GitHub: [@Hungthang1234](https://github.com/Hungthang1234)

---

*⭐ Nếu dự án này hữu ích với bạn, hãy cho một ngôi sao nhé! / If you find this project useful, please give it a star!*
