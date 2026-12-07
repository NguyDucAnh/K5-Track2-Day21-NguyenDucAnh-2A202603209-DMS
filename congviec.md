# Kế hoạch làm bài Lab Day 21 — Nhóm 4 người

Tài liệu này chia việc và lịch phối hợp dựa trên `STUDENT_LAB.md`, `CHECKPOINTS.md` và `SUBMISSION.md`. Mỗi người làm trên CVAT cục bộ của mình; chỉ chuyển các ZIP export annotations-only và kết quả cần thiết giữa các máy.

## Mục tiêu

Hoàn thành gán nhãn 3 clip và 12 ảnh landmark, gán độc lập phần c1 để đo đồng thuận, xem xét và sửa các flag, tính QC, rồi đóng gói bài nộp có thể chạy lại.

## Phân công 4 người

| Người | Phần gán nhãn chính | Vai trò sau khi gán | Đầu ra cá nhân |
|---|---|---|---|
| A | Clip c1: state video và landmark của c1 (3 ảnh tổng hợp + 1 ảnh LaPa) | Reviewer/adjudicator: xem flag, ghi quyết định và xử lý bất đồng c1 | 2 ZIP trước; 2 ZIP sau; các dòng review có bằng chứng; quyết định bất đồng c1 |
| B | Clip c2: state video và landmark của c2 (3 ảnh tổng hợp + 1 ảnh LaPa) | Data engineer: nhận ZIP, chạy normalize/check/compare/QC, giữ cấu trúc đầu ra | 2 ZIP trước; 2 ZIP sau; đầu ra pipeline/QC được cập nhật từ dữ liệu cả nhóm |
| C | Clip c3: state video và landmark của c3 (3 ảnh tổng hợp + 1 ảnh LaPa) | Người viết báo cáo: tổng hợp ca khó, số liệu trước/sau, hạn chế và bảng đóng góp | 2 ZIP trước; 2 ZIP sau; bản nháp `submission/report.md` và README |
| D | Gán độc lập c1: state video và 3 ảnh tổng hợp của c1, dùng replica 2; không xem nhãn của A trước khi hoàn tất | Hỗ trợ reviewer/QC: kiểm tra phiếu QC, số liệu và danh sách tệp nộp | 2 ZIP overlap đuôi `-r2`; ghi nhận thời điểm hoàn tất độc lập; rà soát QC và submission |

**Chia tải sau giai đoạn gán:** A xem và phân xử flag; B chạy pipeline; C viết báo cáo; D kiểm tra QC/nộp bài. Trong lúc chờ CVAT xử lý hoặc các thành viên hoàn tất, người rảnh có thể rà soát quy tắc và kiểm tra tài liệu, nhưng không xem nhãn c1 của A trước khi D hoàn tất lượt độc lập.

## Nguyên tắc phối hợp

1. Mỗi người dùng đúng `driver_id`, `clip_id` và hướng dẫn trong package. Không tự suy đoán frame map.
2. Dữ liệu và CVAT của mỗi người là riêng. Không gửi ảnh/video/landmark; chỉ gửi ZIP export dạng annotations-only, không lưu ảnh.
3. Trước khi chia sẻ ZIP, làm theo mục “Kiểm ZIP trước khi chuẩn hóa” trong `SUBMISSION.md`: bỏ tên/email cá nhân trong `<owner>` hoặc `<assignee>` nếu có, giữ nguyên task, frame và nhãn.
4. D đặt tên ZIP theo task và replica 2. D không mở bản gán của A hoặc báo cáo gộp có thể tiết lộ nhãn A cho đến khi hoàn tất và export bản của mình.
5. Mọi lỗi cần sửa phải được sửa trên CVAT của người sở hữu clip/task, sau đó export lại. Không sửa tay file export để thay nhãn.
6. Không commit ảnh, video, `.env`, token CVAT, package ZIP, gold hoặc task ID. Giữ thông tin đăng nhập trên máy cá nhân.
7. Dùng checkpoint bên dưới. Chỉ chuyển bước khi sản phẩm của bước trước đã đủ.

## Lịch thực hiện song song (khoảng 2,5–3 giờ)

### Chặng 0 — Chuẩn bị chung, 0:00–0:15

**Cả 4 người cùng làm trên máy mình:**

- Fork/clone đúng fork nhóm; cấu hình `git user.name`, `git user.email` bằng địa chỉ GitHub noreply; kiểm tra `origin` trỏ tới fork nhóm.
- Cài/kiểm tra Python, Docker Compose, FFmpeg/ffprobe; cài requirements và giải nén package nhóm ở gốc repo.
- Tạo `.env` cục bộ và cấu hình CVAT local. Không chia sẻ token.
- Chạy:

```sh
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on
```

- Chỉ bắt đầu tạo task khi preflight báo `0 FAIL` và `[PASS] CVAT auth`.
- Làm các thao tác khám phá E1–E4 trong `STUDENT_LAB.md` mục 5.1 (khoảng 15 phút): thử thứ tự điểm skeleton, group, trạng thái điểm và keyframe/event. Sau khi thử E6 ở giai đoạn phù hợp, xóa lỗi đã gieo hoặc làm trên bản sao trước khi gán thật.

**Checkpoint:** cả 4 người truy cập được CVAT local, package đã giải nén, đúng manifest và đã hiểu quy tắc task.

### Chặng 1 — Tạo task, 0:15–0:25

Mỗi người chạy dry-run trước, kiểm tra danh sách task và prefix đúng `day21-gXX*`, sau đó mới tạo task bằng `--apply` trên CVAT local của mình.

Người A:

```sh
python -m dms_lab create-tasks --clips c1
python -m dms_lab create-tasks --clips c1 --apply
```

Người B thay `c1` bằng `c2`; người C thay bằng `c3`.

Người D tạo task độc lập:

```sh
python -m dms_lab create-tasks --clips c1 --replica 2
python -m dms_lab create-tasks --clips c1 --replica 2 --apply
```

`--apply` ở đây chỉ tạo task trong CVAT local của chính người chạy. Không chạy lệnh trên server dùng chung nếu chưa được cho phép. Nếu gặp 429/timeout, đợi CVAT xử lý xong rồi chạy lại từng lệnh một. Kiểm tra `data/manifests/tasks.json` cục bộ, không đưa file này vào bài nộp.

### Chặng 2 — Gán nhãn song song, 0:25–1:25

**A, B, C và D làm đồng thời**, mỗi người khoảng 60 phút. D chỉ gán c1 và 3 ảnh tổng hợp của c1 theo replica 2; D không gán ảnh LaPa.

#### Công việc chung cho state video

- Tạo một track `face_state` cho tài xế từ đầu đến cuối clip; dùng `outside` khi mặt ra khỏi khung.
- Điền `role=driver`, `driver_id` đúng manifest. Theo dõi mắt trái/phải theo ảnh, mắt tổng hợp, miệng, đầu, gaze và review reason theo guideline mục 4.1.
- Không coi `unknown` là `false`. Khi thiếu bằng chứng/che khuất/nhòe/bất đối xứng, chọn giá trị phù hợp và ghi lý do, bật `can_review` khi cần.
- Chỉ gán `gaze=phone` khi nhìn thấy rõ đang nhìn điện thoại; cúi nhìn đùi là `other`.
- Đặt event theo bằng chứng liên tục và đúng ngưỡng: eyes closed ít nhất 16 frame; yawn/phone ít nhất 30 frame. `true` ở frame bắt đầu, `false` ở `end+1`; đoạn ngắn hơn ngưỡng vẫn giữ state nhưng event false. Không nối qua unknown/outside.

#### Công việc chung cho landmark

- A/B/C: mỗi người xử lý task ảnh gồm 3 ảnh tổng hợp và 1 ảnh LaPa. Trên từng ảnh chọn đúng một mặt theo ghi chú trong `data/README_day21-gXX.md`.
- Vẽ box `face` với `role=driver`, `face_uid=<clip_id>-drv`; tạo đủ 7 skeleton với ID cố định 0–49 và group cả box + 7 skeleton vào một group.
- Theo đúng trái/phải theo ảnh và thứ tự điểm trong mục 4.3. Không bỏ điểm, không đặt điểm không quan sát được tại (0,0). Dùng `visible`, `occluded` hoặc `outside` và ghi `visibility_reason` khi cần.
- Đặt điểm `occluded` khi vẫn có căn cứ để ước lượng; `outside` khi ngoài ảnh hoặc không còn căn cứ. Mắt nhắm/môi khép có thể làm hai viền chạm nhau.
- D chỉ làm 3 ảnh tổng hợp c1 cho overlap; không làm ảnh LaPa.

**Checkpoint:** nhãn đã Save trong CVAT. D xác nhận lượt độc lập hoàn tất trước khi xem bất kỳ nhãn/flag nào của A.

### Chặng 3 — Export trước và kiểm tra lần đầu, 1:25–1:45

**A, B, C:** mỗi người export task của mình (2 ZIP: state và landmark) vào thư mục cá nhân, làm sạch thông tin nhận dạng nếu có, rồi gửi ZIP cho B qua kênh riêng của nhóm.

```sh
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
```

Lệnh normalize/check cá nhân có thể báo `not in these exports` cho task của thành viên khác; đây là bình thường.

**B:** gom đủ 6 ZIP gốc (A/B/C: mỗi người 2 ZIP) vào `exports/before/` trên máy B, rồi chạy lại normalize/check trên toàn bộ. Đảm bảo không còn thiếu export. Mở `reports/before/report.html`, đọc `issues.csv` và `summary.json`.

**D:** sau khi đã gửi xong nhãn replica 2 cho B, export 2 ZIP overlap vào `exports/overlap/`, làm sạch metadata nhận dạng và gửi B. B chưa cần chạy compare cho đến khi có cả bản sau sửa.

**Checkpoint:** B có báo cáo gộp trước sửa cho đủ 3 clip/12 ảnh, 6 ZIP chính và 2 ZIP overlap riêng.

### Chặng 4 — Review, phân xử và sửa nhãn, 1:45–2:20

**A làm reviewer/adjudicator; A có thể làm việc cùng từng chủ clip.**

- A mở `reports/before/report.html`, xem từng flag trên đúng CVAT của chủ task. Với clip khác c1, A gửi `clip_id`, frame/ảnh và nội dung flag cho B hoặc C; chủ sở hữu mới mở CVAT của mình để kiểm tra.
- Ghi tối thiểu 3 flag khác nhau vào `qc/review_log.csv`. Mỗi dòng phải có `status`, `decision`, `evidence_ref`; status là `confirmed`, `fixed`, `false_positive` hoặc `unresolved`.
- A phân xử bất đồng c1 sau khi D đã hoàn tất độc lập. Ghi kết luận, lý do và bằng chứng; không dùng cảm tính nếu frame không đủ căn cứ—chọn unresolved/unknown theo hướng dẫn.
- Chủ task sửa lỗi thật trên CVAT của mình, Save và báo A/B. Không sửa nhãn của task do người khác sở hữu.

**B:** chuẩn bị `exports/after/`; sau khi mỗi chủ task báo hoàn tất sửa, nhận đủ 6 ZIP mới, chạy:

```sh
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
```

**Checkpoint:** review log có ít nhất 3 flag đủ bằng chứng; mọi lỗi được xác nhận đã sửa trên CVAT và xuất lại; báo cáo after được tạo từ ZIP after mới.

### Chặng 5 — Đồng thuận và quyết định QC, 2:20–2:40

**B chạy số liệu; A và D cùng xem kết quả c1; D rà soát QC.**

- B chạy compare giữa dữ liệu after và overlap, chỉ trên phần giao nhau:

```sh
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
```

- B chuẩn bị hai file YAML QC theo mẫu trong `STUDENT_LAB.md` mục 5: `qc/qc_input_before.yaml` và `qc/qc_input_after.yaml`. Điền mẫu số và số lỗi đã xác nhận riêng cho từng tầng (state frames, landmark points, events); không gộp mẫu số giữa các tầng.
- Ghi rõ `permission_ok`, `reference_ok`, `review_complete`; không đánh dấu đạt nếu quyền/reference chưa được xác nhận hoặc bất đồng chưa xử lý.
- Chạy:

```sh
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

- Hoàn thành `qc/qc_form.csv`: mỗi clip có kết quả cho từng mục áp dụng A1–A8, B1–B7; ghi `pass`/`fail`/`n/a`, issue ID nếu có, bằng chứng, reviewer và thời điểm.
- Áp dụng quy tắc quyết định: Hold khi thiếu quyền/reference/guideline hoặc còn lỗi nghiêm trọng chưa xử lý; Rework toàn lô nếu lỗi hệ thống hoặc tầng nào >10%; Rework một phần nếu >5% đến 10%; Release khi mọi tầng ≤5% và review hoàn tất.

**Checkpoint:** `agreement.json`, phiếu QC và `qc_summary.json` nhất quán với review log và báo cáo after; quyết định có số liệu lẫn lý do.

### Chặng 6 — Báo cáo, đóng gói và nộp, 2:40–3:00

**C viết, B gom tệp, D kiểm tra, A duyệt nội dung review.**

- Tạo `submission/` theo đúng bảng trong `SUBMISSION.md`: README, manifest, exports before/after/overlap, normalized, báo cáo QC, review log, agreement, QC form/summary, report và bonus nếu nhóm thực hiện.
- `submission/README.md`: ghi lệnh tái lập, phiên bản CVAT/toolkit/guideline và bảng đóng góp của cả 4 người.
- `submission/report.md` (1–2 trang): nêu ca khó, số liệu theo tầng trước/sau, bất đồng c1 và cách phân xử, quyết định Release/Hold/Rework và lý do, hạn chế.
- Kiểm tra danh sách file sắp commit. Không đưa ảnh/video, `.env`, token, package ZIP, gold hoặc `tasks.json` vào commit.
- Nhóm trưởng commit/push, tạo tag `day21-submission`, kiểm tra tag trỏ tới commit cuối và nộp link fork public trên LMS trước hạn.

## Cách xử lý khi một người bị chậm

- Người gán vẫn sở hữu nhãn và phải sửa task của mình. Người khác có thể hỗ trợ đọc guideline, kiểm tra báo cáo hoặc hướng dẫn thao tác, nhưng không sửa nhãn thay khi chưa thống nhất.
- Nếu CVAT báo 429/timeout, chờ xử lý rồi thử từng lệnh; không tạo task lặp tùy tiện. Toolkit ghi nhận task để chạy lại không tạo trùng.
- Nếu thiếu ZIP, thiếu map hoặc `check` báo blocker, dừng kết luận Release; tìm đúng đầu vào/manifest và chạy lại pipeline từ export mới.
- Nếu không đủ thời gian xử lý một flag, ghi `unresolved` cùng bằng chứng và để quyết định QC phản ánh trạng thái đó.

## Danh sách bàn giao cuối

- [ ] 6 ZIP before: 3 state + 3 landmark, đúng tên task.
- [ ] 6 ZIP after mới, sau khi sửa trên CVAT.
- [ ] 2 ZIP overlap replica 2 của c1 (video + 3 ảnh tổng hợp).
- [ ] `work/after/` được normalize từ ZIP after và `reports/after/` có CSV/JSON/HTML.
- [ ] `qc/review_log.csv` có ít nhất 3 dòng flag đã xem, quyết định và bằng chứng.
- [ ] `qc/agreement.json` được chạy với `--intersect`.
- [ ] QC input before/after, `qc_form.csv`, `qc_summary.json`, có mẫu số riêng mỗi tầng.
- [ ] `submission/README.md`, `submission/report.md`, manifest và bảng đóng góp đủ 4 người.
- [ ] Đã rà soát không có ảnh/video, credentials, package đề, gold hoặc task ID trong commit.
- [ ] Fork/tag `day21-submission` đã kiểm tra và link đã nộp trên LMS.

## Tham chiếu

- [Hướng dẫn lab đầy đủ](STUDENT_LAB.md)
- [Các checkpoint](CHECKPOINTS.md)
- [Hướng dẫn nộp bài](SUBMISSION.md)
- [Quy tắc sử dụng dữ liệu và thông tin đăng nhập](RULES.md)
