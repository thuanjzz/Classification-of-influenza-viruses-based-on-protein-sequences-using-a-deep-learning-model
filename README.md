# Phân Loại Virus Cúm Dựa Trên Trình Tự Protein Bằng Deep Learning

**Đồ án chuyên ngành** - Khoa Học Dữ Liệu  
**Trường Đại học Công nghệ TP.HCM (HUTECH)** - 2025

## Giới thiệu
Đề tài xây dựng mô hình **Deep Learning** để tự động phân loại **5 genotype virus cúm A** (H1N1, H3N2, H5N1, H9N2, H1N2) chỉ dựa trên chuỗi protein **Hemagglutinin (HA)**.

Mô hình sử dụng **ESM-2** (Protein Language Model) để trích xuất đặc trưng sinh học kết hợp với **1D-CNN** và **MLP**, đạt độ chính xác cao và có khả năng áp dụng thực tế trong giám sát dịch tễ.

## Kết quả nổi bật
- **Mô hình tốt nhất**: MLP + ESM-2  
- **Accuracy**: **97.29%**  
- **Macro F1-Score**: **96.07%**  
- F1-Score = **100%** trên H5N1 & H9N2 (các subtype nguy hiểm)

## Công nghệ sử dụng
- **Ngôn ngữ**: Python
- **Mô hình**: ESM-2 (35M), 1D-CNN, MLP
- **Framework**: PyTorch, Hugging Face
- **Xử lý dữ liệu**: Pandas, Scikit-learn, NumPy
- **Môi trường**: Google Colab / Jupyter Notebook

## Dataset
- Nguồn: NCBI
- Số lượng: **71.669 chuỗi protein HA** (sau khi làm sạch và loại trùng lặp)
- 5 lớp (Genotype): H1N1, H3N2, H5N1, H9N2, H1N2

## Cấu trúc repository
├── Classification of influenza viruses based on protein sequences using a deep learning model.pdf

├── virus classification.ipynb

├── EDA.ipynb

├── cleaned_protein_sequences.csv

└── README.md

## Thành viên thực hiện
- Phạm Văn Thân (2286400031)
- Phạm Ninh Thuận (2286400037)
- Nguyễn Anh Thao (2286400030)

Giảng viên hướng dẫn: ThS. Nguyễn Quang Phúc
