# Phân công Day 21 — DMS (nhóm 4 người)

Repo nhóm: `K5-L2B-Track2-DAY21-Nhom67-DMS` · Lớp L2B · Nhóm 67
Dùng **mã thành viên A/B/C/D** trong repo public, không ghi tên thật; username GitHub chỉ để phối hợp trong nhóm.

## 0. Gói dữ liệu `day21-g03-package.zip`

Giải nén ở gốc repo (tạo `data/manifests/`, `data/prepared/`). `data/` đã bị Git ignore — **không commit ảnh/video/gói đề**; mỗi thành viên tự nhận gói qua kênh riêng của nhóm và giải nén trên máy mình.

Thông tin chung:

- `driver_id` cho cả 3 clip: **`drv-g03`**
- Đường dẫn ảnh thật: `data/prepared/anchors/g03-c{1,2,3}r_lapa_*.jpg`; `face_uid` = `<clip_id>-drv` (ví dụ `g03-c1r-drv`)
- Video: 640×480, 30 fps, 480 frame (16 s), CFR

| Clip | Task state | Task landmark | Kịch bản | Điểm khó chính |
|---|---|---|---|---|
| `g03-c1` | `day21-g03-state-g03-c1` | `day21-g03-landmark-g03-c1` | fatigue (`synthetic_rgb`) | `eyes_closed` đầu clip, `yawn` ~giây 5; anchor frame 191 một mắt half/một mắt open → `eye=unknown` + `review_reason=asymmetric` |
| `g03-c2` | `day21-g03-state-g03-c2` | `day21-g03-landmark-g03-c2` | distraction (`simulated_gray`) | điện thoại xuất hiện (anchor frame 120) → `gaze=phone`, `phone_event` ≥30 frame; không gọi là NIR |
| `g03-c3` | `day21-g03-state-g03-c3` | `day21-g03-landmark-g03-c3` | occlusion (`synthetic_rgb`) | tay che mắt, kính râm, khẩu trang cuối clip → `occluded`/`unknown` + `review_reason`, landmark điểm `outside` + `visibility_reason` |

Anchor tổng hợp (3 ảnh/clip, đều là ca khó): c1 `f00028` (mắt nhắm), `f00081` (mắt nhắm), `f00191` (bất đối xứng); c2 `f00120` (cầm điện thoại), `f00216`, `f00261`; c3 `f00178` (tay che mắt), `f00233` (kính râm), `f00319` (khẩu trang).

Ảnh thật LaPa — chỉ gán **một mặt** gần tâm ghi trong `data/README_day21-g03.md`:

| Ảnh | Task | Tâm mặt (px) | Rộng ~px | Ca khó |
|---|---|---|---|---|
| `g03-c1r_lapa_8604096936_0.jpg` | landmark c1 | (740, 800) | 460 | mặt quay nghiêng, ảnh có người thứ hai bên trái — không gán người đó |
| `g03-c2r_lapa_11895262983_1.jpg` | landmark c2 | (370, 442) | 286 | kính râm + tóc che trán/lông mày |
| `g03-c3r_lapa_6590115311_3.jpg` | landmark c3 | (296, 393) | 247 | há miệng/cười mạnh, điểm môi trong khó |

## 1. Vai và việc

| Mã | Tài khoản GitHub | Vai chính | Việc cụ thể | Sản phẩm bàn giao |
|---|---|---|---|---|
| **A** | `@entity-solo` | Annotator c1 + Report/Submission lead | Gán state + landmark c1 (3 ảnh tổng hợp + 1 ảnh LaPa); sửa flag của c1; viết `report.md`, `submission/README.md`; commit + tag `day21-submission` | 2 ZIP c1 (`before`/`after`), `report.md`, `submission/README.md`, tag |
| **B** | `@letuananhcntt05-star` | Annotator c2 + Reviewer/Adjudicator | Gán c2; mở `report.html`, tạo `qc/review_log.csv`, triage flag cả 3 clip; phân xử bất đồng A vs D | 2 ZIP c2, `qc/review_log.csv` (≥3 dòng đủ decision + evidence), ghi chú phân xử |
| **C** | `@nmduc2504` | Annotator c3 + Data engineer/QC | Gán c3; gom 6 ZIP, chạy `normalize`/`check`, `compare --intersect`; viết `qc_input_before/after.yaml`, `qc_summary.json`, `qc_form.csv` | 2 ZIP c3, `work/*`, `reports/*`, `qc/*` |
| **D** | `@HoaNguyen1903` | Annotator độc lập c1 + QC support | Tạo task `-r2`, gán c1 lần 2 (video + 3 ảnh tổng hợp), **không xem bài A**; hỗ trợ C kiểm ZIP/ảnh LaPa và làm evidence | 2 ZIP `-r2` trong `exports/overlap/` |

A là chủ repo, phụ trách commit/tag/push và nộp LMS. Nếu nhóm đổi vai, sửa bảng này rồi báo cả nhóm.

Quy tắc cứng: **D không mở task của A** cho tới khi `compare --intersect` chạy xong (mục "độc lập + phân xử", 8 điểm).

## 2. Timeline 3 giờ

| Giờ | Việc | Ai |
|---|---|---|
| 0:00–0:15 | Setup venv, `preflight --cvat on` (0 FAIL), làm E1–E4 trên task của mình; tạo task | Tất cả; A chốt preflight |
| 0:15–1:15 | Gán nhãn | A: c1 · B: c2 · C: c3 · D: c1-r2 |
| 1:15–1:35 | Export `exports/before` (mỗi người 2 ZIP); C gom đủ 6 ZIP → `normalize` + `check`; B copy `issues.csv` → `qc/review_log.csv` và bắt đầu triage | A/B/C/D export, C chạy pipeline, B review |
| 1:35–2:10 | Chủ clip sửa lỗi `confirmed` trên CVAT → Save → export vào `exports/after`; C chạy lại `normalize`/`check`; D export `exports/overlap` | A/B/C sửa, C check, D export |
| 2:10–2:35 | `compare --intersect` → `qc/agreement.json`; B phân xử A vs D; C viết `qc_input_before/after.yaml` + `qc --form-template` + `qc_summary.json` | C + B, A viết report |
| 2:35–3:00 | Rà `submission/` (đúng 6+6+2 ZIP, annotations-only, không PII/ảnh), commit, tag, push; nộp LMS | A chủ trì, cả nhóm soát |

## 3. Lệnh theo từng người

```powershell
# A / B / C (thay c1 bằng c2, c3)
python -m dms_lab create-tasks --clips c1            # dry-run trước
python -m dms_lab create-tasks --clips c1 --apply
python -m dms_lab export --out exports/before        # 2 ZIP
python -m dms_lab export --out exports/after         # sau khi sửa

# D (độc lập)
python -m dms_lab create-tasks --clips c1 --replica 2 --apply
python -m dms_lab export --replica 2 --out exports/overlap

# C (data engineer, sau khi gom đủ ZIP)
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
```

Mỗi annotator tự chạy `normalize`/`check` trên ZIP của mình trước khi gửi, vì link "open job/frame" trong `report.html` chỉ đúng trên CVAT của máy chạy lệnh.

## 4. Checklist nộp bài (`submission/`)

| Mục | Nội dung | Người phụ trách |
|---|---|---|
| `README.md` | Lệnh chạy lại, phiên bản CVAT/toolkit/guideline, bảng đóng góp | A |
| `manifest/` | `clips.csv`, `frame_map.csv` từ gói nhóm | C |
| `exports/before/` | 6 ZIP annotations-only (3 state + 3 landmark) | A/B/C |
| `exports/after/` | 6 ZIP annotations-only sau khi sửa | A/B/C |
| `exports/overlap/` | 2 ZIP `-r2` của c1 | D |
| `normalized/` | Toàn bộ output của `normalize` từ `exports/after/` | C |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` | C |
| `qc/review_log.csv` | ≥3 flag khác nhau, đủ status/decision/evidence | B |
| `qc/agreement.json`, `qc_form.csv`, `qc_summary.json` | Kết quả compare, phiếu QC, quyết định Release/Hold/Rework | C + B |
| `report.md` | 1–2 trang: ca khó, số liệu trước/sau, phân xử, hạn chế | A |
| `bonus/` | Chỉ nếu làm bonus | D |

Trước khi commit: kiểm ZIP chỉ có annotations, bỏ email/tên thật trong `annotations.xml`; không commit ảnh, video, `.env`, gói đề.

## 5. Bảng đóng góp (điền vào `submission/README.md`)

| Thành viên | Đóng góp |
|---|---|
| A | Gán c1; sửa flag c1; viết report và README; commit/tag/nộp bài |
| B | Gán c2; triage flag và ghi `review_log.csv`; phân xử A vs D |
| C | Gán c3; gom ZIP; normalize/check/compare; phiếu QC và quyết định |
| D | Gán độc lập c1-r2; đo đồng thuận; kiểm ZIP và evidence |

Điều kiện điểm đóng góp: ≥3 thành viên khác nhau với phần việc đã điền.

## 6. Mốc tự kiểm

Theo [CHECKPOINTS.md](CHECKPOINTS.md): `0 FAIL` + `[PASS] CVAT auth` → đủ 6 ZIP trước → `reports/before/` đủ 3 clip + 12 ảnh → ≥3 dòng review có quyết định và bằng chứng → `qc/agreement.json` chỉ đo c1 và ảnh chung → tag trỏ đúng commit đã nộp.

## 7. Tình trạng repo — cập nhật 08/12/2026

**Trạng thái:** `main` đã push; commit mới nhất xem `git log -1`. Working tree sạch sau mỗi lần cập nhật.

### Đã xong

| Hạng mục | Kết quả |
|---|---|
| Preflight | 29 check, 0 FAIL, 1 WARN (CVAT 2.83.1 so với bản lab 2.75.1) |
| c1 state (task 42) | Sửa 4 lỗi: `eye` 7–16, `yawn` 68–154 → 126–154 (29 frame < 30 nên `yawn_event=false`), `eyes_closed_event` 0–17 = false, 466–479 = true + `review_reason=partial_event`; check: **0 error**, 1 review pending |
| c1 landmark (task 43) | 4 ảnh × 50/50 điểm = 200; 4 face box `role=driver`; `face_uid` `g03-c1-drv` (3 ảnh) / `g03-c1r-drv` (LaPa); group face + 7 skeleton = 1–4; **0 error** |
| c2 (B) | 480 frame; 11 frame 53–63 `outside`; 2 `VISIBILITY_MIN` ở ảnh LaPa đã triage `false_positive` |
| c3 (C) | 480 frame; blur 21–29, tay 174–192, kính 228–254, khẩu trang 296–329/360–394; ngáp 55–84 = 30 frame; closure 125–139 = 15 frame (false); closure 472–479 = 8 frame (pending); 0 error, 2 review |
| ZIP | Đủ **6 before + 6 after + 2 overlap**, chỉ có `annotations.xml`, không email/tên thật |
| Gộp 3 clip | **1440 state, 5 event, 600 landmark, 12 face**; before 12 flag (8 error + 4 review) → after **0 error, 5 review** |
| `compare --intersect` | `qc/agreement.json`: event F1 **1.0**; landmark **150/150**, NME **0.0060**; eye/head **1.0**, gaze **1.0** (432 frame), mouth **0.9396**; `frame_error_rate=16.04%` (77/480, do 48 frame `gaze=unknown` + 29 frame `yawn` vs `other_open`) |
| Review log | **15 dòng**, 6 rule: 8 `fixed`, 5 `false_positive`, 2 `resolved` (phân xử A vs D); đủ decision + evidence |
| QC | `qc_input_before/after.yaml`, `qc_form.csv` (54 dòng), `qc_summary.json`: before **Rework (batch)** → after **Release** |
| `submission/` | `manifest/`, `normalized/` (1440/5/600/12), `qc/before|after/`, `agreement.json`, `review_log.csv`, `qc_form.csv`, `qc_summary.json`, `qc_input_*.yaml`, `README.md`, `report.md` |

### Ghi chú xử lý

- C push c3 nhưng `submission/normalized/`, `submission/qc/before|after/` và `submission/manifest/frame_map.csv` còn nguyên marker conflict `<<<<<<<`/`=======`/`>>>>>>>`. A đã chạy lại `normalize`/`check`/`compare` từ 14 ZIP sạch và thay toàn bộ các tệp này.
- `frame_map.csv` trong `submission/manifest/` được copy lại từ `data/manifests/` (bản C push bị conflict, 1942 dòng thay vì 1452).
- Repo public chỉ dùng mã A/B/C/D; không có họ tên/MSSV trong tệp được track.

### Còn lại

| Hạng mục | Trạng thái |
|---|---|
| Tag `day21-submission` | Đã tạo và push, trỏ `f5a1b67`. Commit sau đó (bổ sung review log/report) chỉ vào bài nộp nếu nhóm trưởng dời tag |
| Nộp LMS | Nhóm trưởng dán link fork public kèm tag |

### B kiểm lại bài nộp (08/12/2026)

- Chạy lại `normalize` → `check` → `compare --intersect` từ 14 ZIP trong `submission/exports/`: `states/landmarks/events/faces/unknown.csv`, `qc/before|after/issues.csv` khớp byte với bản đã commit; `agreement.json` chỉ khác đường dẫn `reference`/`prediction`.
- 14 ZIP chỉ chứa `annotations.xml`; `<owner>` rỗng hoặc `redacted`, không có email.
- Toàn bộ 12 flag before và 5 flag after đều có dòng trong `review_log.csv`; đã điền `job_id`/`review_url` cho 4 dòng còn trống (c3 lấy task/job từ ZIP của C, ADJ dùng job 36 của c1).
- `report.md`: viết đầy đủ đoạn ca khó c2 (phone 99–128 = 30 frame, cúi đầu không điện thoại 206–230 → `gaze=other`, liếc 2 bên, chớp 5 frame, `outside` 53–63, lông mày LaPa bị tóc che).
