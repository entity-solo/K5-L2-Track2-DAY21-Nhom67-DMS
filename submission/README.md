# Day 21 — DMS · Nhóm 67

**Lớp:** K5 L2 · **Track:** 2 · **Repo:** `K5-L2-Track2-DAY21-Nhom67-DMS`

## Thành viên

| Mã | Vai trò | Đóng góp |
|---|---|---|
| A | Nhóm trưởng | Gán c1 (state + landmark); sửa flag c1; report/README; commit/tag/nộp bài |
| B | Reviewer | Gán c2; triage flag; `review_log.csv`; phân xử A vs D |
| C | Data engineer / QC | Gán c3; gom ZIP; `normalize`/`check`/`compare`; phiếu QC |
| D | Annotator độc lập | Gán c1-r2; đo đồng thuận; kiểm ZIP/evidence |

## Phiên bản

| Thành phần | Phiên bản |
|---|---|
| CVAT | Community **2.83.1** (bản lab test là 2.75.0/2.75.1 — `preflight` báo 1 WARN, không FAIL) |
| `dms_lab` | **1.1.0** |
| Guideline | **dms-lab-v1.1** (`config/taxonomy.v1.1.yaml`) |

## Lệnh chạy lại

Chạy từ gốc repo, sau khi giải nén `day21-g03-package.zip` vào `data/` và cấu hình `.env`:

```powershell
# 0. Kiểm tra môi trường
python -m dms_lab preflight --cvat on

# 1. Tạo task (mỗi người trên CVAT của mình)
python -m dms_lab create-tasks --clips c1 --apply
python -m dms_lab create-tasks --clips c1 --replica 2 --apply   # D

# 2. Export + kiểm lần 1
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# 3. Sửa trên CVAT, export lần 2
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# 4. Đồng thuận với bản gán độc lập
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# 5. Quyết định QC
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

## Ghi chú dữ liệu

- Chỉ commit ZIP annotation (`annotations.xml`); không commit ảnh, video, gói đề, `.env`.
- Đã bỏ email/username trong `<owner>` của mọi ZIP trước khi `normalize`/`check`.
- Ảnh LaPa dùng cho mục đích giảng dạy theo giấy phép non-commercial của bộ dữ liệu; chỉ gán một mặt người ở tâm ảnh.
- `reports/*/report.html` mở bằng trình duyệt; link “open job/frame” trỏ tới CVAT của máy chạy `check`.
