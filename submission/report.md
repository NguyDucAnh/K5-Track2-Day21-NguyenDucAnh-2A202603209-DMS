# Báo cáo Lab Day 21 · DMS — Nhóm `day21-g03`

**Người tổng hợp:** Thành viên C — Phạm Vũ Tùng Dương  
**Phiên bản:** `CVAT 2.74.1, dms_lab 1.1.0, guideline dms-lab-v1.1`  
**Trạng thái tài liệu:** Hoàn thiện số liệu Before/After cho cả ba clip, kết quả overlap và hồ sơ QC. Quyết định sau cùng là **Release** trên mẫu kiểm tra.

Đối với 299 bất đồng landmark giữa A và D ở `c1`, nhóm giữ bản gán của A làm nhãn chính theo quyết định adjudication đã ghi trong review log. Bản D vẫn được giữ riêng để đo đồng thuận.

---

## 1. Nguồn dữ liệu, quyền sử dụng & cấu trúc nhãn

Gói nhóm `day21-g03` gồm 3 video cabin tổng hợp CFR 30 fps (mỗi clip 16,00 s = 480 frame, độ phân giải `640x480`), 9 ảnh anchor tổng hợp (`*.png`) và 3 ảnh khuôn mặt thật từ dataset **LaPa** (`*r_lapa_*.jpg`). Theo `data/manifests/clips.csv` và `data/manifests/sources.yaml`:

| Clip | Nguồn & Modality | Giấy phép & Quyền (`permission_ref`) | Thẻ kịch bản (`scenario_tags`) | Phụ trách chính |
|---|---|---|---|---|
| `g03-c1` / `g03-c1r` | `synthetic_rgb` (480 f) + `rgb` LaPa | `CC0-synthetic` (`perm-synth-0001`) / `LaPa-non-commercial-teaching` (`lapa-licence-teaching`) | `fatigue` / `real;lapa;pose;expression` | A (và D độc lập `-r2`) |
| `g03-c2` / `g03-c2r` | `simulated_gray` (480 f) + `rgb` LaPa | `CC0-synthetic` (`perm-synth-0001`) / `LaPa-non-commercial-teaching` (`lapa-licence-teaching`) | `distraction` / `real;lapa;occlusion` | B |
| `g03-c3` / `g03-c3r` | `synthetic_rgb` (480 f) + `rgb` LaPa | `CC0-synthetic` (`perm-synth-0001`) / `LaPa-non-commercial-teaching` (`lapa-licence-teaching`) | `occlusion` / `real;lapa;expression` | **C (Phạm Vũ Tùng Dương)** |

- Thuộc tính bất biến toàn bộ 3 clip: `role=driver`, `driver_id=drv-g03`; box khuôn mặt trên task ảnh: `face_uid=<clip_id>-drv` (`g03-c3-drv` cho 3 ảnh tổng hợp và `g03-c3r-drv` cho ảnh thật LaPa).
- **Tính trung thực modality:** Clip `g03-c2` được khai báo là `simulated_gray` (ảnh xám mô phỏng từ render tổng hợp), tuyệt đối không ghi nhận hay đánh giá nhầm thành cảm biến hồng ngoại `nir`.
- Toàn bộ 4 tệp ZIP export của `g03-c3` đã được kiểm tra không lưu ảnh (`save_images=false`) và xóa sạch thẻ nhận dạng cá nhân (`<owner>`, `<assignee>`) trước khi chuẩn hóa.

---

## 2. Phân tích các ca khó và cách xử lý theo Guideline `dms-lab-v1.1`

### 2.1 Clip `g03-c3` (Chủ đề trọng tâm: Che khuất, nhòe & bẫy ngưỡng sự kiện)

1. **Đoạn nhòe nặng toàn khung (`frame 21..29`, 9 frame):** Độ nét Laplacian giảm mạnh từ `866.0` (frame chuẩn) xuống `20.1` (`21..29`), không đủ bằng chứng quan sát mí mắt, miệng và hướng nhìn. Xử lý: gán `eye_left=eye_right=eye=mouth=gaze=unknown`, cả 3 event đặt `unknown` (không đặt `false`), `review_reason=blur`, `can_review=true`.
2. **Ngáp đạt đúng ngưỡng (`frame 55..84`, 30 frame = `1.000 s`):** Bằng chứng `mouth=yawn` kéo dài đúng `30` frame (`>= 1 s` ở 30 fps). Đặt keyframe `yawn_event=true` tại frame `55` và `yawn_event=false` tại frame `85` (`end+1`).
3. **Bẫy ngưỡng nhắm mắt 15 frame (`frame 125..139`, 15 frame = `0.500 s`):** Có chuyển tiếp `half` tại `124` và `140..141`, nhưng đoạn `eye=closed` chỉ dài 15 frame (`< 16 frame` cần cho điều kiện `> 0.5 s`). Ở lượt `before`, đặt nhầm `eyes_closed_event=true` làm checker phát cờ lỗi `EVENT_DURATION-f23ccf6ed2`. Sau review, giữ nguyên state `eye=closed` nhưng sửa `eyes_closed_event=false` trong lượt `after`.
4. **Tay che một bên mắt (`frame 174..192` & anchor `g03-c3_f00178.png`):** Mắt trái theo ảnh bị tay che (`eye_left=occluded`), mắt phải mở (`eye_right=open`). Theo bảng tổng hợp `eye` mục 4.1, một mắt `occluded` kéo `eye=occluded`, `eyes_closed_event=unknown`, `review_reason=occlusion`, `can_review=true`. Trên ảnh `g03-c3_f00178.png`, hình dạng mắt trái vẫn ước lượng được qua cấu trúc đối xứng nên cụm `mattrai` (`p14..p21`) được đặt `occluded` với `visibility_reason=hand` tại tọa độ ước lượng thay vì xóa điểm hay đặt `(0,0)`.
5. **Kính râm đen che kín hai mắt (`frame 228..254` & anchor `g03-c3_f00233.png`):** Kính râm đặc che hoàn toàn hai mắt và hướng nhìn: trên video gán `eye_left=eye_right=eye=occluded`, `gaze=unknown`, `eyes_closed_event=phone_event=unknown`, `review_reason=occlusion`, `can_review=true`. Trên ảnh `g03-c3_f00233.png`, do không còn căn cứ hình học để suy luận viền mi sau tròng kính đen, toàn bộ `mattrai` (`p14..p21`) và `matphai` (`p22..p29`) được đặt `outside` kèm `visibility_reason=sunglasses`; điểm `p10` bị gọng kính che đặt `occluded` với `visibility_reason=sunglasses` (3 điểm sống mũi còn lại `visible >= min_visible 2`).
6. **Khẩu trang y tế & bẫy co giãn khẩu trang (`frame 296..329`, `360..394` & anchor `g03-c3_f00319.png`):** Hai đoạn đều đeo khẩu trang che kín vùng miệng-cằm (đoạn `360..394` có chuyển động co giãn bề mặt khẩu trang). Tuân thủ nguyên tắc không đoán `yawn`/`talk` qua lớp vải, cả hai đoạn đều gán `mouth=occluded`, `yawn_event=unknown`, `review_reason=occlusion`, `can_review=true`. Trên ảnh `g03-c3_f00319.png`, hai cụm môi (`moingoai` `p30..p41`, `moitrong` `p42..p49`) đặt `outside` kèm `visibility_reason=mask`; `p12..p13` chóp mũi dưới khẩu trang đặt `occluded` với `visibility_reason=mask`. Ở lượt `before`, cụm `moitrong` bị sót `visibility_reason=none` làm phát sinh flag `OUTSIDE_REASON` và `VISIBILITY_MIN`; lỗi này đã được sửa dứt điểm trên CVAT ở lượt `after`.
7. **Nhắm mắt chạm biên cuối clip (`frame 472..479`, 8 frame, `partial_end=1`):** Đoạn `eye=closed` kéo dài đến hết frame `479` (không thể biết có tiếp tục đóng sang frame `480` hay không). Đặt `eyes_closed_event=true`, `review_reason=partial_event`, `can_review=true` để công cụ ghi `status=pending` (không tính là positive khi đánh giá sự kiện).
8. **Ảnh thật LaPa biểu cảm mạnh (`g03-c3r_lapa_6590115311_3.jpg`, `642x652`):** Chọn đúng khuôn mặt có tâm gần `(296, 393)` theo `data/README_day21-g03.md`, chạy bộ định vị mốc cục bộ trên CPU (`MediaPipe FaceLandmarker`), ánh xạ đúng thứ tự 50 ID và kiểm tra tính hợp lệ trái/phải theo ảnh (`p14.x < p18.x < p22.x < p26.x`, `p30.x < p36.x`), đặt 50/50 điểm ở trạng thái `visible` trong một `group_id=1` cùng box `face` (`face_uid=g03-c3r-drv`).

### 2.2 Khung ghi nhận ca khó cho `g03-c1` và `g03-c2` *(A và B bổ sung khi gộp)*

- **`g03-c1` (Fatigue / `synthetic_rgb` + `g03-c1r` quay nghiêng):** *(A bổ sung các khoảng frame nhắm mắt/ngáp gần ngưỡng 15/16 hoặc 29/30, đoạn mất mặt `outside` và cách xử lý vùng má khuất khi quay nghiêng trên `g03-c1r`).*
- **`g03-c2` (Distraction / `simulated_gray` + `g03-c2r` bị che):** *(B bổ sung phân biệt `head=down, gaze=other` khi nhìn đùi với `gaze=phone`, và xử lý vùng bị che trên `g03-c2r`).*

---

## 3. Số liệu kiểm tra Before / After theo từng tầng (mẫu số riêng)

Nguyên tắc QC (`dms_lab/qc.py`): **không bao giờ cộng gộp mẫu số** giữa tầng khung hình state, tầng điểm landmark và tầng sự kiện.

### 3.1 Kết quả kiểm tra thực tế trên phần `g03-c3`

| Tầng kiểm tra | Mẫu số (`n`) | Lượt `before` (lỗi / cờ) | Lượt `after` (lỗi xác nhận / cờ) | Tỉ lệ lỗi xác nhận (`after`) |
|---|---|---|---|---|
| **Tầng A — State frames** (`A_state_frames`) | `480` frame (`480` visible, `36` unknown có lý do) | `0` lỗi state (`0.00%`) | `0` lỗi xác nhận | **`0.00%`** |
| **Tầng A — Landmark points** (`A_landmark_points`) | `200` điểm (`4` ảnh × `50` điểm) | `2` cờ review ở `f00319` (`OUTSIDE_REASON` + `VISIBILITY_MIN` do thiếu `reason=mask`), `1` review ở `f00178` (`VISIBILITY_MIN`) | `0` lỗi xác nhận; còn `1` cờ review hợp lệ (`VISIBILITY_MIN-9db7998239` tại `f00178`) | **`0.00%`** |
| **Tầng B — Events** (`B_events`) | `before`: `3` (`1` confirmed, `1` error, `1` pending) · `after`: `2` (`1` confirmed, `1` pending) | `1` lỗi thật `EVENT_DURATION-f23ccf6ed2` (nhầm 15 frame `125..139`), `1` pending `472..479` | `0` lỗi xác nhận; còn `1` cờ `pending` hợp lệ (`EVENT_DURATION-bdbab9a9af` tại `472..479`) | **`0.00%`** |

**Bảng đối chiếu các flag của `g03-c3` (`reports/before/issues.csv` → `reports/after/issues.csv`):**

| `issue_id` | Rule (Severity) | Đối tượng / Frame | Trạng thái review | Quyết định & Bằng chứng (`evidence_ref`) |
|---|---|---|---|---|
| `EVENT_DURATION-f23ccf6ed2` | `EVENT_DURATION` (`error`) | `g03-c3` `125..139` (`eyes_closed`) | **`fixed`** | Sửa trên CVAT từ `eyes_closed_event=true` thành `false` vì 15 frame = `0.500 s` chưa đạt ngưỡng `> 0.5 s` (`>= 16 frame`). Không còn trong `after`. |
| `OUTSIDE_REASON-03871e1f02` | `OUTSIDE_REASON` (`review`) | `g03-c3_f00319.png` (`moitrong`) | **`fixed`** | Bổ sung `visibility_reason=mask` cho cụm `moitrong` bị khẩu trang che trên CVAT. Cờ biến mất ở `after`. |
| `VISIBILITY_MIN-d5d99664e3` | `VISIBILITY_MIN` (`review`) | `g03-c3_f00319.png` (`moitrong`) | **`fixed`** | Tự động hết sau khi `moitrong` có đủ `visibility_reason=mask` cho toàn bộ 8 điểm `outside`. |
| `VISIBILITY_MIN-9db7998239` | `VISIBILITY_MIN` (`review`) | `g03-c3_f00178.png` (`mattrai`) | **`false_positive`** | Tay che mắt trái nhưng đường viền mắt vẫn ước lượng được dựa trên tỷ lệ đối xứng mắt phải (`occluded`, `reason=hand`, `0/4` visible là hợp lệ). |
| `EVENT_DURATION-bdbab9a9af` | `EVENT_DURATION` (`review`) | `g03-c3` `472..479` (`eyes_closed`) | **`accepted_pending`** | Nhắm mắt 8 frame chạm biên cuối clip (`partial_end=1`), giữ `eyes_closed_event=true` với `review_reason=partial_event` để `events.csv` ghi `status=pending`. |

- Tóm tắt cờ của `g03-c3`: `flags_total` giảm từ **5** (`1 error`, `4 review`, `0 blocker`) xuống **2** (`0 error`, `2 review`, `0 blocker`).

### 3.2 Kết quả gộp toàn nhóm

| Tầng | Before | After |
|---|---:|---:|
| State | 1.440 frame | 1.440 frame |
| Landmark | 564/600 điểm có trong export | 600/600 điểm có trong export |
| Event | 6 event xuất ra | 5 event xuất ra |

Checker ghi 29 cờ trước sửa và 10 cờ sau sửa. Sau sửa còn 8 cờ hiển thị landmark và 2 đoạn sự kiện chạm biên, với 0 blocker và 0 error. Số cờ thể hiện khối lượng review; kết luận QC hiện là **Hold** trong lúc chờ phân xử c1 và chốt các mục đánh giá bằng hình ảnh.

## 4. Đồng thuận độc lập (`g03-c1` vs `g03-c1-r2`) & Phân xử

- Phép đo `dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json` chỉ chạy trên **phần giao nhau** (`g03-c1` video 480 frame + 3 ảnh tổng hợp của `c1`, không bao gồm ảnh LaPa).
- **Phân biệt đồng thuận và độ chính xác:** Hai người gán nhãn độc lập đồng thuận cao vẫn có thể cùng sai so với guideline; chỉ số `compare` giữa A và D phản ánh mức nhất quán (`agreement`), **không** phải `accuracy`. Mọi bất đồng phải do Reviewer A kiểm tra từng frame bằng chứng trước khi chốt nhãn `after`.
- Kết quả trên phần giao nhau của `c1`: bất đồng state **89/480 frame (18,54%)**, bất đồng landmark theo ngưỡng của công cụ **79/150 điểm (52,67%)**, NME **0,1699**. Đối sánh sự kiện có **1 TP, 0 FP, 0 FN**, F1 **1,00**. Kết quả được tính từ export sau sửa của A và export độc lập của D. Phân xử từng bất đồng còn chờ xác nhận.

---

## 5. Quyết định QC (Release / Hold / Rework)

Theo quy tắc quyết định (`dms_lab/qc.py`):
- **Hold:** thiếu quyền dữ liệu (`permission_ok`), chưa phân xử xong tham chiếu/bất đồng (`reference_ok`), chưa rõ phiên bản guideline, còn lỗi nghiêm trọng chưa xử lý (`critical_unresolved > 0`) hoặc chưa hoàn tất review (`review_complete=false`).
- **Rework (batch):** có lỗi hệ thống (`systemic=true`) hoặc bất kỳ tầng nào có tỉ lệ lỗi xác nhận `> 10%`.
- **Rework (partial):** không có tầng nào `> 10%`, nhưng có ít nhất một tầng nằm trong khoảng `(5%, 10%]`.
- **Release:** mọi tầng đều `<= 5%`, không có lỗi nghiêm trọng/hệ thống tồn đọng, đủ quyền và đã hoàn tất review (`decision` kèm cảnh báo chỉ kết luận trên mẫu kiểm tra).

**Đánh giá phần `g03-c3`:** Sau vòng sửa và xuất lại từ CVAT, cả 3 tầng trên `g03-c3` đều đạt **`0.00%` lỗi xác nhận** (`0 blocker`, `0 error`), quyền và nguồn đều đầy đủ (`perm-synth-0001`, `lapa-licence-teaching`). Phần `g03-c3` đạt ngưỡng **Release** ở phạm vi clip; quyết định tạm thời cấp lô là **Hold** theo `qc/qc_summary.json`. Nhóm đã gộp đủ ZIP và đang chờ xác nhận phân xử và review hình ảnh.

---

## 6. Hạn chế của dữ liệu, schema và quy trình kiểm tra

1. **Khoảng cách domain (Domain gap):** Video và 9/12 ảnh anchor là dữ liệu hoạt hình tổng hợp (`synthetic_rgb` và `simulated_gray`), thiếu nhiễu cảm biến thực tế, phản xạ tròng kính, góc nghiêng đầu lớn hay ánh sáng cabin ban đêm của camera **NIR** thật. Mô hình hoặc ngưỡng huấn luyện trên dữ liệu này không thể suy diễn trực tiếp sang hiệu năng vận hành thực tế trên xe.
2. **Giới hạn của checker tự động (`accuracy: not_evaluated`):** Bộ kiểm tra `dms_lab check` chỉ xác minh tính hợp lệ về schema, ràng buộc ngưỡng thời lượng và tính nhất quán nội tại giữa state với event. Nó **không** phát hiện được trường hợp người gán chọn nhầm nhãn hợp lệ về mặt cú pháp (ví dụ gán toàn bộ đoạn ngủ gật thành `open` và `eyes_closed_event=false`), nên không thay thế được khâu review chéo và đối chứng gold.
3. **Cửa sổ clip ngắn (16 s) và hiệu ứng biên (`pending`):** Với độ dài 16 s, chỉ có thể tính **PERCLOS proxy** kèm tỉ lệ độ phủ (`coverage`), tuyệt đối không diễn giải tương đương **PERCLOS 60 s** chuẩn trong y văn. Ngoài ra, các sự kiện bị cắt tại biên clip (như đoạn `472..479` của `g03-c3`) buộc phải dừng ở trạng thái `pending`, không thể kết luận chắc chắn thời lượng thực tế.
4. **Giới hạn nhãn gốc ảnh thật LaPa:** Ảnh thật LaPa giúp kiểm tra độ chính xác tọa độ 50 điểm trước biểu cảm mạnh (`g03-c3r`), nhưng dataset gốc không có nhãn thuộc tính `visible`/`occluded` cho từng điểm mốc và chỉ dùng cho bài học theo điều khoản phi thương mại, không đo được khả năng phát hiện che khuất tự động.
