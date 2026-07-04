# ZaloPay Fraud Detection

Bài làm lại đề thi ZaloPay Data Competition Vòng 3 — phát hiện tài khoản lạm dụng chương trình khuyến mãi giới thiệu bạn bè. Đây không phải bài nộp gốc trong cuộc thi, mà là phiên bản được xây dựng lại sau đó để hoàn thiện phân tích và cách trình bày.

## Bối cảnh

Campaign `ZPI_220801_115` của ZaloPay cho phép người dùng nhận cashback khi giới thiệu bạn liên kết thẻ ngân hàng. Nhiệm vụ là xác định những tài khoản đang tự động hoá hoặc dàn dựng hành vi để chiếm dụng ưu đãi — còn gọi là *referral farm* hoặc *bot farming* — sau đó đo lường thiệt hại và đề xuất cơ chế phòng ngừa.

Dữ liệu gồm 7 bảng (transaction, user_profile, referral_history, transfer, map_card, campaign_info, appid_info), trải dài từ tháng 3 đến tháng 5/2022.

## Kết quả

Trên 112,979 người dùng và 8.401 tỷ VND ngân sách giải ngân:

- Phát hiện **1,934 tài khoản** rủi ro cao (Tier A + B)
- Tổng giá trị chiếm dụng: **1.382 tỷ VND — 16.45% ngân sách**
- 89.5% giá trị rủi ro tập trung vào một cơ chế duy nhất (Ref_CB_50K)
- Bằng chứng mạng lưới: 11 cụm referral và 6 ví nhận tiền hội tụ từ ≥10 tài khoản Tier A

## Cách tiếp cận

Phân tích theo 4 notebook tuần tự:

**01 — Làm sạch & EDA.** Xử lý missing data (deviceID thiếu 46%, bù qua bảng transfer), lọc scope campaign, tạo feature cơ bản.

**02 — Phân tích hành vi.** Xây dựng 9 tín hiệu nghi ngờ: khối lượng nhóm top 1% (12.1× mặt bằng), referral fanout (11.3×), batch cadence khớp mốc giải ngân (11.2×), referral dồn dập ≤60 giây (6.3×), burst 15 phút (6.2×), thiết bị chung (2.3×).

**03 — Kiểm định.** Bootstrap CI (1,000 lần lặp) cho từng tín hiệu, ma trận Jaccard kiểm tra độ độc lập chéo, phân tích cụm receiver và referral network. Kết quả: 6/9 tín hiệu đủ chuẩn kết luận.

**04 — Phân tầng & quy tắc chặn.** Tier A (≥2 tín hiệu): 1,588 tài khoản, 1.256 tỷ VND. Tier B (1 tín hiệu + bằng chứng mạng): 346 tài khoản, 126 triệu VND. Đánh giá 6 cấu hình quy tắc realtime — khuyến nghị R3 (trần 20 referral, precision 77.4%) + R4 (trần 500K, precision 89.5%) phối hợp giữ lại 631.8 triệu với ảnh hưởng hợp lệ chỉ 2.5 triệu VND.

## Cấu trúc repo

```
├── 01_clean_filter_visualize.ipynb
├── 02_fraud_deep_dive.ipynb
├── 03_validate_hypotheses.ipynb
├── 04_decisioning_impact.ipynb
├── result.xlsx                          # danh sách tài khoản nộp thi
├── outputs/
│   ├── figures/                         # biểu đồ EDA
│   ├── fraud_deep_dive/                 # figures + summary JSON
│   ├── hypothesis_validation/           # figures + summary JSON
│   └── decisioning/                     # figures + summary JSON
└── submission/
    ├── myInsight_V3_..._Slides.pdf      # slide thuyết trình (36 trang)
    ├── myInsight_V3_..._Slides.tex      # LaTeX source
    └── myInsight_V3_..._Dashboard.html  # dashboard tương tác (mở trực tiếp bằng trình duyệt)
```

Dataset thô (~624MB) không có trong repo.

## Stack

Python (pandas, scipy, networkx, matplotlib) · LaTeX/Beamer · Chart.js
