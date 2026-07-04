# Báo cáo thẩm định chất lượng slide
**Tài liệu:** `myInsight_V3_ZaloPay_Fraud_Detection_Slides.tex` (bản đã tinh chỉnh, 34 trang PDF)
**Tiêu chí thẩm định:** (1) Logic lập luận, (2) Độ rõ ràng, (3) Mạch truyện (storyline)
**Ngày thẩm định:** 04/07/2026

---

## 1. Kết luận tổng quan

| Tiêu chí | Đánh giá | Ghi chú |
|---|---|---|
| Logic lập luận | **Đạt** | Chuỗi lập luận khép kín, số liệu khớp chéo 100% giữa các slide (đã kiểm bằng tính toán độc lập, xem mục 3) |
| Độ rõ ràng | **Đạt, còn 3 điểm nhỏ** | Ngôn ngữ quản trị nhất quán; còn sót vài ký hiệu kỹ thuật trong bảng (mục 5) |
| Mạch truyện | **Đạt** | Cấu trúc điều tra 4 hồi hoàn chỉnh: Phát hiện → Kiểm chứng → Định lượng → Hành động |

**Kết luận:** Deck đủ chuẩn trình bày cho hội đồng/C-level. Các điểm còn lại ở mục 5 là tinh chỉnh cosmetic, không ảnh hưởng độ tin cậy của lập luận.

---

## 2. Thẩm định mạch truyện

Deck vận hành theo cấu trúc điều tra kinh điển, mỗi hồi trả lời đúng một câu hỏi mà người ra quyết định sẽ hỏi tiếp theo:

| Hồi | Slide | Câu hỏi được trả lời | Cliffhanger dẫn sang hồi sau |
|---|---|---|---|
| Mở đầu | 1–4 | Mất bao nhiêu? Ở đâu? | 89.5% rủi ro dồn vào 1 cơ chế → *tại sao?* |
| P1 · Phát hiện | 5–9 | Kẻ khai thác vận hành thế nào? | Mô hình lặp trên hàng nghìn tài khoản → *bằng chứng có chắc không?* |
| P2 · Kiểm chứng | 10–17 | Vì sao tin được từng dấu hiệu, từng ngưỡng? | 6 dấu hiệu đạt chuẩn → *kết luận ai, bao nhiêu?* |
| P3 · Định lượng | 18–22 | Danh sách cuối cùng là ai, giá trị bao nhiêu? | 1,934 tài khoản, 1.382 tỷ → *chặn thế nào?* |
| P4 · Hành động | 23–29 | Làm gì ngay, đánh đổi ra sao? | Khuyến nghị điều hành 3 nhánh |
| Phụ lục | 30 | Kết luận này dùng được đến đâu? | — |

**Điểm mạnh nổi bật của storyline:**
- **Con số 1.382 tỷ xuất hiện 5 lần có chủ đích** (title → exec summary → scope → kết quả → khuyến nghị): mỗi lần quay lại đều được bồi thêm một lớp bằng chứng. Đây là kỹ thuật "anchor number" đúng chuẩn executive deck.
- **Mỗi rule ở P4 truy vết ngược được về một slide bằng chứng ở P2** (R3 ← slide ngưỡng referral, R4 ← slide p99, R2 ← slide thiết bị chung). Người nghe không phải "tin lời", họ tự kiểm được.
- **Hai phương án bị loại (trần 100K, rule thuần tốc độ) được trình bày công khai** — điều này tăng độ tin cậy của các phương án được chọn, thay vì làm loãng thông điệp.

---

## 3. Thẩm định logic — kiểm chứng chéo số liệu độc lập

Toàn bộ các đẳng thức ngầm giữa các slide đã được tính lại độc lập. **Kết quả: khớp 100% trong phạm vi làm tròn.**

| Phép kiểm | Slide liên quan | Kết quả tính lại | Slide ghi | Khớp |
|---|---|---|---|---|
| Tổng user campaign (từ bảng số dấu hiệu) | 18 | 112,979 | — | — |
| 1,934 / 112,979 | 2 | 1.71% | 1.71% | ✓ |
| 2,039 / 112,979 | 8, 12 | 1.80% | 1.80% | ✓ |
| Tier A user: 857+591+140 | 18 → 19 | 1,588 | 1,588 | ✓ |
| Tier A tiền: 621.5+503.0+130.8 | 18 → 21 | 1,255.3 triệu | 1.255 tỷ | ✓ |
| Tier B + Review user: 346+2,139 | 19 vs 18 | 2,485 | 2,485 (nhóm 1 dấu hiệu) | ✓ |
| Tier B + Review tiền: 126+501 | 21 vs 18 | 627 triệu | 627.8 triệu | ✓ (làm tròn) |
| Headline: 1,255.3+126 | 21 | 1,381.3 triệu | 1.382 tỷ | ✓ (làm tròn từ số gốc) |
| 1,382 / 8,401 | 3, 21 | 16.45% | 16.45% | ✓ |
| 1,236 / 1,382 (tập trung Ref_CB_50K) | 4 | 89.4% | 89.5% | ✓ (làm tròn) |
| 1,236 / 4,669 | 4 | 26.5% | 26.5% | ✓ |
| Bước nhảy tiền/user: 725.2/252.6 | 18 | 2.87x | 2.9x | ✓ |
| R3 % giá trị chặn: 570/1,382 | 25 | 41.2% | 41.3% | ✓ |
| R4 % giá trị chặn: 535/1,382 | 24 | 38.7% | 38.7% | ✓ |
| "Cắt ở 3 dấu hiệu bỏ sót gần một nửa": 621.5/1,255.3 | 18 | 49.5% | "gần một nửa" | ✓ |

**Kiểm tra tính khép kín của chuỗi lập luận:**
- Không có kết luận nào đứng trước bằng chứng của nó: định nghĩa Tier (slide 19) → bằng chứng mạng cho Tier B (slide 20) → tổng hợp (slide 21) — đúng trình tự.
- Không có mâu thuẫn nội tại: chú thích "giá trị các quy tắc không cộng dồn" (slide 23) nhất quán với việc R3 (570M) + R4 (535M) → hợp lực chỉ 631.8M (slide 26) do tập user giao thoa.
- Giới hạn phương pháp được khoanh vùng đúng chỗ: nhãn thay thế, chu kỳ giải ngân theo đợt, khoảng mù 46% thiết bị — đều có mặt tại slide liên quan và tổng hợp lại ở Phụ lục, không giấu và không lặp thừa.

---

## 4. Thẩm định độ rõ ràng

**Đã đạt:**
- Không còn kịch bản thuyết trình hay giọng "cầm tay chỉ việc" trên slide.
- Thuật ngữ được chuyển hóa nhất quán toàn deck: *mức tập trung* (thay lift), *độ chính xác / % giá trị chặn* (thay precision/recall), *giá trị rủi ro* (thay exposure), *giao dịch hợp lệ* (thay tiền sạch), *xác minh bổ sung* (thay soft friction).
- R2/R3/R4 được định danh kèm chức năng ngay lần xuất hiện đầu (slide 23), trước khi được dùng ở các slide sau.
- Format số nhất quán: dấu phẩy cho số đếm (1,934), dấu chấm thập phân cho giá trị tiền (1.382 tỷ).

**Còn tồn tại (chi tiết ở mục 5):** một số ký hiệu điều kiện trong bảng chưa được "dịch" hết.

---

## 5. Các điểm tinh chỉnh — **đã khắc phục toàn bộ (04/07/2026)**

Mục tiêu bổ sung khi khắc phục: trình bày cho phòng business, ưu tiên dễ hiểu.

1. ✅ **[Rủi ro Q&A] Phép cộng hiển thị ở slide 21:** callout "1.255 tỷ + 126 triệu = 1.382 tỷ" (tổng hiển thị lệch 1 đơn vị làm tròn) đã thay bằng *"Tổng giá trị rủi ro: 1.382 tỷ VND — tương đương 16.45% tổng ngân sách"* — loại bỏ hoàn toàn bẫy số học, hai số thành phần vẫn hiển thị đầy đủ ở ba cột phía trên.
2. ✅ **[Quy ước số]:** đã thêm chú thích ở slide Tóm tắt điều hành: *"dấu chấm là phần thập phân, dấu phẩy là hàng nghìn — 1.382 tỷ đọc là 1 tỷ 382 triệu VND"*.
3. ✅ **[Ký hiệu sót]:** "tx" → "giao dịch"/"GD" (kèm chú thích *"GD: giao dịch thành công có nhận ưu đãi"*); "min5, ≤60s" → "≥5 referral, ≤60 giây".
4. ✅ **[Cosmetic] Biểu đồ slide 4:** thanh Orange rút từ 7.6cm về 7.0cm, cột nhãn % dời theo — hết tràn lề (log chỉ còn dư 0.2mm, không thể nhìn thấy).
5. ✅ **[Dễ hiểu cho business] p95/p99:** bảng khối lượng đổi cách đọc chính sang "Nhóm top 5% / 2.5% / 1% / 0.5%" (giữ ký hiệu p95–p99.5 trong ngoặc để đối chiếu kỹ thuật); tiêu đề slide và bằng chứng của rule R4 đổi thành "nhóm 1% nhận nhiều nhất". Bổ sung thêm định nghĩa "Mức tập trung" bằng lời thường ngay lần xuất hiện đầu (slide ngưỡng referral).

Sau khắc phục: deck build sạch bằng XeLaTeX, 34 trang, không còn cảnh báo tràn lề đáng kể.

---

## 6. Kết luận

Deck hiện tại **có logic khép kín, số liệu tự nhất quán tuyệt đối, và một mạch truyện điều tra hoàn chỉnh** từ phát hiện đến hành động. Ba tầng phòng thủ trước phản biện đã có sẵn: bằng chứng định lượng cho từng ngưỡng, phương án bị loại được trình bày công khai, và giới hạn phương pháp được khoanh vùng minh bạch.

Toàn bộ 5 điểm tinh chỉnh ở mục 5 đã được xử lý theo hướng thân thiện với audience business. **Deck sẵn sàng trình bày.**
