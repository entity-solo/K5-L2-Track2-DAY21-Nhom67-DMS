# Báo cáo Day 21 — DMS · Nhóm 67

**Thành viên A (nhóm trưởng)** · Lớp K5 L2, Track 2
**Repo:** `K5-L2-Track2-DAY21-Nhom67-DMS` · **Guideline:** `dms-lab-v1.1`

## 1. Phân công và dữ liệu

Nhóm chia 4 phần: A gán `g03-c1` (state + landmark), B gán `g03-c2`, C gán `g03-c3` (clip khó nhất: tay che mắt, kính râm, khẩu trang), D gán độc lập `g03-c1-r2` để đo đồng thuận. Mỗi người chạy CVAT trên máy mình; ZIP annotation là thứ duy nhất trao đổi giữa các máy.

## 2. Ca khó ở c1 (A)

| Ca | Cách xử lý |
|---|---|
| Frame 7–16: `eye_left=closed`, `eye_right=open` nhưng `eye=open` | Kiểm tra lại: đây là vết nối suy từ blink trước; cả hai mắt mở. Sửa `eye_left=open`, giữ `eye=open`. |
| Frame 68–154 bị gán `mouth=yawn` | Ngáp thật chỉ 126–154 = **29 frame < 30**, nên `yawn_event=false`. Thu hẹp `mouth=yawn` về đúng đoạn. |
| Frame 466–479: mắt nhắm 14 frame sát cuối clip | Đặt `eyes_closed_event=true`; run chạm biên nên tool ghi `pending` (`partial_end`), thêm `review_reason=partial_event`. Không tính là positive. |
| Landmark LaPa | Ảnh có 2 người; chỉ gán mặt nữ ở tâm (740, 800). Vẽ đủ 50 điểm, thêm `face` box, `face_uid=g03-c1r-drv`, group face + 7 skeleton. |

## 3. Số liệu trước / sau

| Lượt | Kết quả |
|---|---|
| c1 before | 8 error: 1 `EYE_AGGREGATE_MISMATCH`, 3 `EVENT_STATE_CONFLICT`, 4 `BAD_GROUP` |
| c1 after | **0 error**, 1 review `EVENT_DURATION` (pending cuối clip, đã ghi `false_positive`) |
| Gộp c1 + c2 before | 10 flag: 8 error + 2 review `VISIBILITY_MIN` |
| Gộp c1 + c2 after | **0 error**, 3 review (1 pending c1 + 2 `VISIBILITY_MIN` c2 đã triage) |

Landmark c1 sau sửa: 4 ảnh × 50/50 điểm = 200, 4 face box, group 1–4. Không còn `MISSING_POINT_ID`, `BAD_GROUP`, `INVALID_COORD`.

## 4. Đồng thuận A vs D (c1)

`compare --intersect` trên 480 frame và 3 ảnh synthetic:

| Tầng | Kết quả |
|---|---|
| Event | F1 **1.0**; `eyes_closed` 18–33 khớp tuyệt đối, boundary 0 frame |
| Landmark | **150/150** điểm trong dung sai; NME **0.0060**; 0 lỗi trạng thái |
| State | eye/head/gaze agreement **1.0**; mouth **0.9396** |
| Frame error rate | **16.04%** (77/480) — chủ yếu do 48 frame A để `gaze=unknown` khi mắt nhắm và 29 frame A gọi `yawn`, D gọi `other_open` |

Đây là **agreement**, không phải accuracy. Hai điểm bất đồng được đưa vào `qc/review_log.csv` để B phân xử: (1) 29 frame 126–154 giữ `yawn` (A) hay `other_open` (D); (2) 48 frame mắt nhắm giữ `gaze=unknown` (A) hay `road` (D). Event `yawn` vẫn là `false` ở cả hai cách vì 29 < 30 frame.

## 5. Hạn chế

- c3 do C phụ trách; số liệu gộp cuối và `qc_summary` sẽ chốt sau khi nhận 2 ZIP c3.
- CVAT local là 2.83.1, lệch bản lab test 2.75.x; `preflight` chỉ WARN, export/import vẫn tương thích.
- LaPa chỉ gán một mặt người; không suy diễn danh tính hay thuộc tính cá nhân.
- Chưa có video cabin thật; toàn bộ clip là synthetic, kết quả chỉ dùng cho mục đích lab.
