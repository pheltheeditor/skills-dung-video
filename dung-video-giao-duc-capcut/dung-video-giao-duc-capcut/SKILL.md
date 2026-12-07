---
name: "dung-video-giao-duc-capcut"
description: "Dựng video giáo dục 1 góc máy (khung ngang) trong CapCut từ footage + brief/kịch bản: cắt filler, phụ đề, SFX, nhạc nền, intro/outro, xuất file; màu và retouch do người dùng tự chỉnh khi duyệt."
---

# Dựng video giáo dục trong CapCut (dùng chung)

Dùng khi người dùng nói kiểu "dựng video này", "edit video bài giảng", "làm video từ footage và kịch bản này".
Skill này dùng chung cho mọi video giáo dục 1 góc máy. Khóa "Làm việc trong thời đại AI" (2 góc máy) vẫn dùng skill `dung-tho-capcut`.

Người dùng skill có thể không phải người tạo ra nó (ví dụ sếp của người tạo). Không giả định đường dẫn, máy hay thư mục nào: **luôn hỏi**.

## Quy tắc cứng (không bao giờ vi phạm)
- Phần dựng (cắt, phụ đề, nhạc, SFX, intro/outro) làm bằng cách **đọc/ghi file project CapCut** qua quyền truy cập file trên máy (device_list_dir / device_stage_files / device_commit_files). Không dùng computer use cho phần này.
- **CapCut phải tắt hẳn trước mỗi lần ghi**, kể cả biểu tượng ở khay hệ thống. Nếu CapCut đang mở, lần lưu tiếp theo của nó sẽ ghi đè bản của agent.
- Luôn sao lưu timeline trước mỗi lần ghi: `draft_content.SAOLUU_<mô tả>.json` trong thư mục project.
- Không sửa brief, kịch bản, ghi chú của người dùng.
- Agent **không** tự thêm lớp điều chỉnh màu hay retouch mặt vào file project. Hai việc này người dùng tự làm ở bước duyệt (xem bước 7). Khi nhắc, luôn dặn retouch không quá đà (làm mịn và làm trắng 10–20).
- **Không bao giờ** để nhạc hoặc SFX lấn át giọng nói.
- Gặp tình huống lạ hoặc không chắc → **dừng lại và hỏi**, không tự quyết.

## Bước 0 — Hỏi đầu vào (một lần, gộp thành một tin nhắn)
Hỏi người dùng các mục sau. Mục nào đã có trong tin nhắn thì không hỏi lại:
1. Đường dẫn **footage** (góc toàn, khung ngang).
2. **Brief, kịch bản, ghi chú** (file đính kèm, đường dẫn trên máy hoặc link).
3. Thư mục **project CapCut**, hoặc tên project nếu đã tạo. Trên Windows thường nằm ở `C:\Users\<tên>\AppData\Local\CapCut\User Data\Projects\com.lveditor.draft\`. Nếu chưa có quyền thư mục, nhờ người dùng bấm "+" → "Add folder" (hoặc dùng device_request_folder_access).
4. File **Intro** và **Outro**.
5. Thư mục **SFX** (bộ mặc định của người tạo skill: `C:\PC\SOUND EFFECTS\SFX AGENT`; máy khác thì hỏi đường dẫn).
6. Video sẽ **đăng ở đâu** (xem phần nhạc nền).
7. **Nơi lưu file xuất** và **nội dung ngắn để đặt tên file**.

## Quy trình

### 1. Dựng thô: cắt filler và khoảng dừng
- Nhờ người dùng mở project, chạy **Phụ đề tự động tiếng Việt** trong CapCut, rồi tắt hẳn CapCut.
- Đọc `materials.texts[].words` (start_time/end_time tính bằng ms, tương đối với segment) để lấy mốc từng chữ.
- Cắt filler ("ờ, ừm, ờm, à…") khi đó là tiếng đệm, không cắt khi chữ có nghĩa (vd "à" trong "À, ví dụ…" đầu câu thì nghe lại ngữ cảnh). Tinh chỉnh biên cắt về điểm trũng năng lượng để không mất phụ âm đầu hoặc cuối.
- Khoảng lặng: **giữ 0,2–0,4 giây** giữa các câu, cắt phần dài hơn.
- Đoạn nói vấp hoặc nói lại: so với kịch bản, giữ lần nói trọn vẹn cuối cùng.
- Đoạn trong kịch bản/ghi chú bị đánh dấu cắt (gạch ngang, ghi chú "bỏ") thì cắt.
- **Âm thanh sau khi cắt phải nghe tự nhiên, không vấp chữ.** Không cắt giữa từ. Chỗ nào nối nghe gấp thì để dư 1–2 khung hình.
- Nhịp: **trung bình**, nhịp giảng bài tự nhiên, không dồn dập, không để khoảng chết làm chán.
- Cắt ripple đồng bộ mọi track (kể cả phụ đề). Căn theo khung hình của footage (30 hoặc 60 fps). Track chính phải liền mạch (gap = 0).

### 2. Phụ đề
- Font **Mulish Black**, cỡ **12**. Máy người dùng phải có font Mulish Black. Học đường dẫn font và style từ một text có sẵn dùng Mulish Black. Nếu chưa có, nhờ người dùng đổi font cho một dòng phụ đề rồi tắt CapCut, agent sẽ chép style đó cho mọi dòng. Không tìm thấy font trên máy → dừng và nhờ người dùng cài font.
- **Tách dòng hợp lý, không cụt ngủn:**
  - mỗi dòng là một cụm ý trọn vẹn, ưu tiên ngắt ở dấu câu và ranh giới cụm từ;
  - không để dòng kết thúc bằng hư từ hoặc từ nối ("của, và, là, thì, mà, những, các, cho, với, để…");
  - không tách đôi cụm danh từ, tên riêng, số và đơn vị;
  - không có dòng chỉ 1–2 chữ; một dòng không dài quá bề ngang an toàn của khung hình;
  - thời gian hiện mỗi dòng khớp lời nói, tối thiểu khoảng 0,8 giây.
- **Kiểm tra chính tả:** đối chiếu với kịch bản để sửa lỗi nhận giọng (tên riêng, thuật ngữ, từ tiếng Anh, dấu thanh). Liệt kê mọi chỗ đã sửa trong báo cáo. Chỗ lời nói khác kịch bản thì phụ đề theo **lời nói thật**.

### 3. SFX
- Lấy từ thư mục SFX người dùng cung cấp. Với bộ mặc định `SFX AGENT`, dùng theo bảng dưới. Thư mục khác thì chọn theo tên file và nghe thử (phân tích độ dài, độ "gắt").

| File | Dài | Dùng khi |
|---|---|---|
| `ting liet ke.MP3` | 0,9 s | Mỗi ý khi liệt kê ("thứ nhất, thứ hai…", gạch đầu dòng trong kịch bản) |
| `tiếng liệt kê điện tử.MP3` | 0,3 s | Liệt kê nhanh, nhiều ý ngắn liền nhau, nội dung công nghệ. **File rất to**, đặt thấp hơn mức chung khoảng 6–8 dB |
| `ping nhan manh.mp3` | 1,3 s | Nhấn nhá một từ hoặc cụm từ quan trọng. File nhỏ, có thể đặt ở mức to nhất trong khoảng chung |
| `ping ý quan trọng.mp3` | 2,8 s | Câu chốt, thông điệp chính của đoạn. Dùng tiết chế, vài lần mỗi video |
| `sfx khi đúng.MP3` | 0,9 s | Ý đúng, cách làm đúng, "nên làm" |
| `sfx khi sai.MP3` | 0,5 s | Ý sai, sai lầm thường gặp, "không nên làm" |
| `click chuot.MP3` | 0,4 s | Khi nói về thao tác bấm, chọn, nhấn trên máy |
| `sfx fade in broll.mp3` | 1,7 s | Chuyển cảnh hoặc khi B-roll, hình minh họa xuất hiện |
| `Task.mp3` | 1,8 s | Khi một element đồ họa pop up (text nổi, icon, khung thông tin, hình minh họa bật lên). Đặt đúng khung hình element xuất hiện |

- Không lạm dụng: tránh chồng nhiều SFX sát nhau. Ưu tiên đặt vào đầu cụm từ hoặc khoảng nghỉ, không đè lên chữ quan trọng.
- Âm lượng **−10 đến −15 dB** (hệ số tuyến tính trong JSON ≈ 0,32 → 0,18), chỉnh theo độ to thực của từng file để mọi SFX nghe đều nhau và luôn nhỏ hơn giọng nói.

### 4. Nhạc nền
- **Không lời, không bản quyền, hợp với nội dung** (giáo dục: nhẹ nhàng, tích cực, không chiếm chú ý).
- Nguồn mặc định: **Facebook Sound Collection**, tìm theo thể loại hợp với nội dung giảng viên.
  - ⚠️ Giấy phép Sound Collection chỉ cho phép dùng trên nền tảng của Meta (Facebook, Instagram). **Nếu video đăng ở nơi khác** (YouTube, TikTok, nền tảng khóa học, website) → **dừng và hỏi** người dùng nguồn nhạc khác.
  - Mở trang bằng trình duyệt, gợi ý 2–3 bài (tên, thể loại, lý do chọn). **Xin phép trước khi tải**. Nếu trang cần đăng nhập hoặc chấp nhận điều khoản, để người dùng tự làm.
- Âm lượng **−20 dB** (hệ số ≈ 0,10). Fade in/out 1–2 giây. Nhạc dừng hoặc fade trước Outro nếu Outro có âm thanh riêng.
- Kiểm tra cuối: không đoạn nào nhạc hoặc SFX to hơn giọng nói.

### 5. Intro và Outro
- Dùng file người dùng cung cấp. Đặt Intro ở đầu, Outro ở cuối, dời toàn bộ timeline cho khớp.
- Nếu Intro/Outro là compound hoặc preset trong project khác: khi chép, quét mọi `material_id`/`extra_material_refs`, chép thêm phần còn thiếu tới khi **số tham chiếu thiếu = 0**. Thiếu tham chiếu sẽ gây lỗi "Media Not Found".

### 6. Duyệt bản dựng
- Báo người dùng mở CapCut xem lại (gửi báo cáo, xem phần cuối skill).
- Nhận góp ý → nhờ người dùng **tắt hẳn CapCut** → sửa → lặp lại tới khi người dùng **duyệt bản cuối**.
- **Chưa duyệt thì không xuất.**

### 7. Màu và retouch (người dùng tự làm, trước khi xuất)
- Khi người dùng đã ưng phần dựng, nhắc người dùng tự làm trong CapCut:
  - thêm **lớp điều chỉnh** phủ toàn video, chỉnh cân bằng trắng và nhiệt độ màu (ưu tiên da tự nhiên, chỉnh nhẹ tay);
  - áp **preset chỉnh mặt** của họ cho speaker, làm mịn và làm trắng **10–20**, không quá đà.
- Nếu người dùng gửi ảnh chụp khung hình, agent có thể phân tích (độ lệch xám, tông da) và gợi ý hướng chỉnh, vd "da hơi xanh → tăng nhiệt độ màu nhẹ".
- Người dùng xác nhận đã làm xong → sang bước xuất.

### 8. Xuất video (chỉ sau khi đã duyệt)
- Đề xuất thông số theo footage gốc:
  - độ phân giải theo footage, **không upscale**: footage 4K → đề xuất 4K (hoặc Full HD nếu cần file nhẹ); footage Full HD → Full HD;
  - fps theo footage: **30 hoặc 60**, giữ nguyên;
  - MP4, H.264, bitrate mức khuyến nghị hoặc cao.
- Tên file: **`DD-MM - Nội dung video`**, DD-MM là ngày xuất (vd `23-11 - Cách dùng AI viết email.mp4`). Không dùng dấu `/` vì Windows không cho phép.
- Lưu vào nơi người dùng đã chỉ định.
- **Xin quyền dùng computer use** để mở CapCut và bấm Export. Nếu không được cấp quyền → gửi người dùng thông số chính xác để tự xuất.

## Ghi timeline CapCut (Windows)
- Timeline thật nằm ở `Timelines/<main_timeline_id>/draft_content.json` (id trong `Timelines/project.json`). Bản ở thư mục gốc giống hệt. Ghi **cả hai**, kèm `draft_content.json.bak` và `template-2.tmp` ở cả hai nơi.
- Dùng `expectedMtimeMs` khi commit. Bị từ chối → stage lại, dựng trên bản mới nhất.
- Trước khi commit, kiểm tra mtime của `draft_content.json`: nếu vừa đổi vài phút trước thì nhắc người dùng tắt hẳn CapCut và chờ xác nhận. Sau khi ghi, stage lại để chắc file không bị ghi đè.
- Tạo segment mới: deep-copy segment có sẵn, clone các `extra_material_refs` (speed, canvas, sound_channel_mapping, placeholder_info…) với id mới, xoá `raw_segment_id`.
- Track gợi ý: footage chính (giữ audio) · lớp điều chỉnh · phụ đề · SFX · nhạc nền · Intro/Outro.
- Kiểm tra trước khi ghi: JSON hợp lệ, track chính liền mạch, số tham chiếu thiếu = 0, âm lượng nhạc và SFX đúng mức.

## Khi nào phải dừng lại và hỏi
- Thiếu đường dẫn, file hoặc quyền thư mục.
- Video đăng ngoài Facebook/Instagram mà nguồn nhạc là Sound Collection.
- Không tìm thấy font Mulish Black trên máy.
- Lời nói khác kịch bản nhiều, không rõ nên giữ đoạn nào.
- Footage có vấn đề lạ: nhiều người nói, đổi cảnh, âm thanh hỏng, khung dọc.
- Bất cứ chỗ nào không chắc chắn.

## Báo cáo cho người dùng (tiếng Việt, ngắn)
- Tổng thời lượng trước và sau khi cắt, số chỗ đã cắt.
- Lời nhắc: màu và retouch người dùng tự làm trước khi xuất.
- Danh sách lỗi chính tả phụ đề đã sửa.
- Vị trí SFX và lý do, bài nhạc đã dùng và nguồn.
- Những chỗ **nên nghe hoặc xem lại** (điểm cắt kém chắc chắn).
- Tên file sao lưu để khôi phục.

## Nhật ký cập nhật
Người tạo skill ôn lại mỗi tuần và báo thay đổi; ghi lại ở đây.
- 23-11-2026: bản đầu tiên.
- 27-11-2026: bỏ phần agent tự thêm lớp điều chỉnh màu và preset retouch; người dùng tự làm ở bước duyệt. Trên máy chỉ cần font Mulish Black. Thêm bảng SFX cho bộ `SFX AGENT`.
- 27-11-2026: thêm quy ước cho `Task.mp3`: dùng khi pop up element đồ họa.