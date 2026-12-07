# Bài nộp Day 21 · DMS — Nhóm `day21-g03` (Phần hoàn thiện Người C — Phạm Vũ Tùng Dương)

> **Ghi chú bàn giao:** Nhánh này chứa đầy đủ phần gán nhãn clip `g03-c3` (2 ZIP `before` + 2 ZIP `after` đã làm sạch PII), báo cáo tổng hợp nháp `submission/report.md` và tài liệu tái lập `submission/README.md` do thành viên **C (Phạm Vũ Tùng Dương)** thực hiện. Khi Data Engineer (B) và Nhóm trưởng gom bài toàn nhóm (`c1`, `c2`, `c3`, `c1-r2`), cần bổ sung tiếp phần của A/B/D và tạo `manifest/`, `normalized/`, `qc/` trước khi gắn tag `day21-submission`.

## Phiên bản công cụ & guideline

`CVAT 2.74.1, dms_lab 1.1.0, guideline dms-lab-v1.1`

- Media trong gói `day21-g03-package.zip`: 3 clip tổng hợp CFR 30 fps (16 s, 480 frame/clip), 9 ảnh anchor tổng hợp (`*.png`) và 3 ảnh khuôn mặt thật từ dataset **LaPa** (`*r_lapa_*.jpg`, không phân phối lại hay đưa vào commit).
- Không có ảnh, video, `.env`, token CVAT hay `tasks.json` trong thư mục nộp bài.

## Bảng đóng góp thành viên

| Thành viên | Vai trò | Đóng góp |
|---|---|---|
| A *(chờ nhóm trưởng điền tên)* | Annotator c1 & Reviewer/Adjudicator | Gán nhãn state video và landmark (3 ảnh tổng hợp + 1 ảnh LaPa) cho `g03-c1`; rà soát flag `reports/before/`, ghi `qc/review_log.csv` và phân xử bất đồng `c1` với bản độc lập của D. |
| B *(chờ nhóm trưởng điền tên)* | Annotator c2 & Data Engineer / QC | Gán nhãn state video và landmark (3 ảnh tổng hợp + 1 ảnh LaPa) cho `g03-c2`; gom 6 ZIP `before`, 6 ZIP `after`, 2 ZIP `overlap`; chạy `normalize`, `check`, `compare --intersect` và tổng hợp `qc/`. |
| C — Phạm Vũ Tùng Dương | Annotator c3 & Người viết báo cáo | Gán nhãn state video và landmark (3 ảnh tổng hợp + 1 ảnh LaPa bằng MediaPipe local) cho `g03-c3` trên CVAT local; sửa cờ sau kiểm tra và xuất 4 ZIP `before`/`after` sạch PII; soạn `submission/report.md` và `submission/README.md`. |
| D *(chờ nhóm trưởng điền tên)* | Annotator độc lập c1 & Kiểm tra QC | Gán nhãn độc lập `g03-c1` và 3 ảnh tổng hợp (`--replica 2`, đuôi `-r2`); xuất `exports/overlap/`, đối chiếu phiếu `qc/qc_form.csv`, `qc/qc_summary.json` và danh sách tệp nộp cuối cùng. |

## Lệnh chạy lại (Reproducibility)

Thực hiện tại thư mục gốc repo sau khi giải nén gói đề `day21-g03-package.zip` và cấu hình `.env` cục bộ cho CVAT:

```bash
# 1. Kiểm tra dữ liệu nguồn & môi trường (bước 0)
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# 2. Tạo task trên CVAT cục bộ (Người C dùng --clips c3; A dùng c1; B dùng c2; D dùng c1 --replica 2)
python -m dms_lab create-tasks --clips c3
python -m dms_lab create-tasks --clips c3 --apply

# 3. Export lần 1 (before), làm sạch thông tin <owner>/<assignee> trong ZIP rồi chuẩn hóa & kiểm tra
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# 4. Sửa nhãn đã xác nhận trên CVAT, export lần 2 (after), làm sạch PII rồi chạy lại
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# 5. (Bước gộp toàn nhóm của B & D) Đo đồng thuận phần giao nhau c1 và tính quyết định QC theo tầng
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

### Lệnh kiểm tra lại nhanh riêng các ZIP `c3` trong `submission/`

```bash
python -m dms_lab normalize --input submission/exports/before --out work/c3_before
python -m dms_lab check --input work/c3_before --out reports/c3_before
python -m dms_lab normalize --input submission/exports/after --out work/c3_after
python -m dms_lab check --input work/c3_after --out reports/c3_after
```
