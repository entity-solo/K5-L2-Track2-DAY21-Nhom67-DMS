# Day 21 — DMS · Nhóm 67

**Lớp:** K5 L2B · **Track:** 2 · **Repo:** `K5-L2B-Track2-DAY21-Nhom67-DMS`

## Thành viên

| Mã | Vai trò | Đóng góp |
|---|---|---|
| A | Nhóm trưởng | Gán c1 (state + landmark); sửa flag c1; phân xử A vs D; report/README; commit/tag/nộp bài |
| B | Reviewer | Gán c2; triage `VISIBILITY_MIN`; ghi `review_log.csv` |
| C | Data engineer / QC | Gán c3; gom ZIP; `normalize`/`check`/`compare`; phiếu QC c3 |
| D | Annotator độc lập | Gán c1-r2; đo đồng thuận; kiểm ZIP/evidence |

## Kết quả cuối

| Hạng mục | Số liệu |
|---|---|
| State | **1440** frame (3 clip × 480), 5 event |
| Landmark | **600** điểm (12 ảnh × 50), 12 face box |
| Check after | **0 error**, 5 review đã phân xử (`false_positive`) |
| QC | Before **Rework (batch)** → After **Release** |
| Agreement c1 | Event F1 **1.0**; landmark **150/150**, NME **0.0060**; mouth **0.9396** |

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
python -m dms_lab create-tasks --clips c1 --apply          # A
python -m dms_lab create-tasks --clips c2 --apply          # B
python -m dms_lab create-tasks --clips c3 --apply          # C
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

# 5. Quyết định QC (sinh template rồi điền tay, sau đó chạy quyết định)
python -m dms_lab qc --form-template qc/qc_form.csv
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

## Ghi chú dữ liệu

- Chỉ commit ZIP annotation (`annotations.xml`); không commit ảnh, video, gói đề, `.env`.
- Đã bỏ email/username trong `<owner>` của mọi ZIP trước khi `normalize`/`check`.
- Repo public chỉ dùng mã **A/B/C/D**; không ghi họ tên/MSSV — thông tin cá nhân nộp qua LMS.
- `qc/qc_input_before.yaml` và `qc/qc_input_after.yaml` là mẫu số/confirmed error dùng để sinh `qc_summary.json`.
- Ảnh LaPa dùng cho mục đích giảng dạy theo giấy phép non-commercial của bộ dữ liệu; chỉ gán một mặt người ở tâm ảnh.
- `reports/*/report.html` mở bằng trình duyệt; link “open job/frame” trỏ tới CVAT của máy chạy `check`.
