# Báo cáo Day 21 — DMS · Nhóm 67

**Thành viên A (nhóm trưởng)** · Lớp K5 L2B, Track 2
**Repo:** `K5-L2B-Track2-DAY21-Nhom67-DMS` · **Guideline:** `dms-lab-v1.1`

## 1. Phân công và dữ liệu

Nhóm chia 4 phần: A gán `g03-c1`, B gán `g03-c2`, C gán `g03-c3` (clip khó nhất: tay che mắt, kính râm, khẩu trang), D gán độc lập `g03-c1-r2` để đo đồng thuận. Mỗi người chạy CVAT trên máy mình; ZIP annotation là thứ duy nhất trao đổi giữa các máy.

Dữ liệu cuối: **3 clip video × 480 frame = 1440 state frame**, **5 event**, **12 ảnh landmark × 50 điểm = 600 điểm**, **12 face box**.

## 2. Ca khó

**c1 (A).** Frame 7–16 bị gán `eye_left=closed` do nối suy từ blink trước; thực tế cả hai mắt mở, sửa `eye_left=open`. Đoạn `mouth=yawn` bị kéo 68–154; ngáp thật chỉ 126–154 = **29 frame < 30**, nên thu hẹp và giữ `yawn_event=false`. Frame 466–479 mắt nhắm 14 frame sát cuối clip: đặt `eyes_closed_event=true`, run chạm biên nên tool ghi `pending` (`partial_end`) và thêm `review_reason=partial_event`; không tính là positive. Ảnh LaPa có 2 người, chỉ gán mặt nữ ở tâm (740, 800), đủ 50 điểm và `face_uid=g03-c1r-drv`; 3 điểm bị che do pose (p14, p30, p42) đặt `visibility_reason=pose`.

**c3 (C).** Blur 21–29; tay che mắt 174–192; kính râm 228–254; khẩu trang 296–329 và 360–394 — các vùng này để `occluded`/`unknown` kèm `review_reason`. Ngáp 55–84 = 30 frame nên `yawn_event=true`; closure 125–139 = 15 frame < 16 nên `false`; closure 472–479 = 8 frame sát cuối clip nên `pending`. Ảnh `g03-c3r` (LaPa) gán mặt trung tâm, đủ 50 điểm.

**c2 (B).** Clip distraction, modality `simulated_gray` (ảnh xám mô phỏng, không gọi là NIR). Điện thoại xuất hiện 99–128 = **30 frame = 1 s**, vừa đủ ngưỡng nên `gaze=phone`, `head=down`, `phone_event=true` (event `confirmed`). Đoạn cúi đầu 206–230 (anchor `f00216`) không có điện thoại nên gán `gaze=other`, không gán `phone`. Liếc 2 bên 253–280 (`left`) và 305–321 (`right`) gán `gaze=side`. Chớp mắt 352–356 chỉ 5 frame nhắm (< 16), không tạo `eyes_closed_event`. 11 frame 53–63 mặt ra khỏi khung hình nên ghi `outside`, các thuộc tính để `unknown`. Ảnh LaPa `g03-c2r` có hai lông mày bị tóc che: giữ `occluded` + `visibility_reason=hair`. Hai cờ `VISIBILITY_MIN` ở đây được ghi `false_positive`.

## 3. Số liệu trước / sau

| Lượt | Kết quả |
|---|---|
| Before (3 clip) | **12 flag = 8 error + 4 review**: 1 `EYE_AGGREGATE_MISMATCH`, 3 `EVENT_STATE_CONFLICT`, 4 `BAD_GROUP`; 1 `EVENT_DURATION` (c3) + 3 `VISIBILITY_MIN` |
| After (3 clip) | **0 error, 5 review**: 2 `EVENT_DURATION` (c1 466–479, c3 472–479) + 3 `VISIBILITY_MIN` (c2r ×2, c3) — tất cả đã phân xử `false_positive` |
| Landmark | 558 điểm trước → **600/600** sau; 8 → **12** face box; 0 `MISSING_POINT_ID`, `BAD_GROUP`, `INVALID_COORD` |
| QC decision | Before: **Rework (batch)** (event 3/4 = 75% > 10%); After: **Release** (0/1429 frame, 0/600 điểm, 0/5 event) |

Mẫu số state là **1429** vì 11 frame c2 (53–63) nằm ngoài khung hình, không tính là lỗi nhãn.

## 4. Đồng thuận A vs D (c1)

`compare --intersect` trên 480 frame và 3 ảnh synthetic:

| Tầng | Kết quả |
|---|---|
| Event | F1 **1.0**; `eyes_closed` 18–33 khớp tuyệt đối, boundary 0 frame |
| Landmark | **150/150** điểm trong dung sai; NME **0.0060**; 0 lỗi trạng thái |
| State | eye/head **1.0**; gaze **1.0** trên 432 frame so sánh được; mouth **0.9396** |
| Frame error rate | **16.04%** (77/480) — 48 frame A để `gaze=unknown` khi mắt nhắm và 29 frame A gọi `yawn`, D gọi `other_open` |

Đây là **agreement**, không phải accuracy. Hai bất đồng đã chốt trong `qc/review_log.csv` (mã `ADJ-*`): giữ `mouth=yawn` 126–154 theo A (ngáp thật 29 frame, `yawn_event=false` ở cả hai cách) và giữ `gaze=unknown` khi `eye=closed` theo A (không đoán hướng nhìn khi mắt nhắm; 48 frame bị loại khỏi gaze agreement).

## 5. Hạn chế

- CVAT local là **2.83.1**, lệch bản lab test 2.75.x; `preflight` chỉ WARN, export/import vẫn tương thích.
- Toàn bộ clip là synthetic, chưa có video cabin thật; kết quả chỉ dùng cho mục đích lab.
- Đồng thuận chỉ đo được ở c1 (có bản gán độc lập); c2/c3 không có annotator thứ hai.
- LaPa chỉ gán một mặt người; không suy diễn danh tính hay thuộc tính cá nhân.
- Repo public chỉ dùng mã A/B/C/D; thông tin cá nhân nộp qua LMS, không đưa vào repo.
