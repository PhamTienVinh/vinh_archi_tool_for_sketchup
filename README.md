<div align="center">
  <img width="256" height="162" alt="Vinh Archi Tool Logo" src="https://github.com/user-attachments/assets/f080a57f-2a8b-47be-b866-1fdf460c8a57" />

  <h1>Vinh Archi Tool for SketchUp</h1>

  <p>
    <strong>Hệ sinh thái công cụ All-in-One chuyên sâu dành cho Kiến Trúc Sư &amp; Nhà Thiết Kế Nội Thất trên SketchUp</strong><br />
    <em>Dựng hình · Kết cấu thép · Cắt lát · Trải UV · Đo Laser &amp; Lỗ Ban · Xưởng CAD 2D/3D · Xuất Revit/3ds Max/IFC · Quản lý Toolbar đa phiên bản</em>
  </p>

  <p>
    <a href="https://github.com/PhamTienVinh/vinh_archi_tool_for_sketchup/releases/latest">
      <img src="https://img.shields.io/badge/Download-v1.0.2-5C7850?style=for-the-badge&logo=github" alt="Tải bản mới nhất v1.0.2" />
    </a>
    <img src="https://img.shields.io/badge/SketchUp-2022%20–%202027-7A5B47?style=for-the-badge&logo=sketchup&logoColor=white" alt="SketchUp 2022 - 2027" />
    <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-B57A86?style=for-the-badge" alt="Windows & macOS" />
    <a href="https://tienvinh.artstation.com">
      <img src="https://img.shields.io/badge/Author-Phạm_Tiến_Vinh-A06B50?style=for-the-badge" alt="Tác giả Phạm Tiến Vinh" />
    </a>
  </p>

  <p>
    <a href="#-giới-thiệu">Giới thiệu</a> •
    <a href="#-bộ-21-công-cụ-toàn-diện">Bộ công cụ</a> •
    <a href="#-điểm-mới-ở-phiên-bản-v102">Điểm mới v1.0.2</a> •
    <a href="#%EF%B8%8F-hướng-dẫn-cài-đặt">Cài đặt</a> •
    <a href="#-cập-nhật-tự-động-ota">Cập nhật tự động</a> •
    <a href="#-liên-hệ--ủng-hộ">Liên hệ</a>
  </p>
</div>

---

## 🌟 Giới thiệu

**Vinh Archi Tool** là bộ tiện ích mở rộng (Extension) tất cả trong một được thiết kế chuyên biệt cho quy trình thiết kế Kiến trúc — Nội thất — Kết cấu trên **SketchUp**.

Thay vì phải cài hàng chục plugin rời rạc dễ xung đột và rối thanh công cụ, **Vinh Archi Tool** gom trọn **21+ công cụ thực chiến** vào một thanh công cụ duy nhất, vận hành mượt mà trên cả mô hình nặng nhờ lõi xử lý biên dịch riêng và giao diện **Pastel đồng bộ** (*Nâu ấm · Hồng phấn · Xanh lá dịu*) nhẹ mắt khi làm việc nhiều giờ liền.

### Tại sao nên dùng Vinh Archi Tool?
- **Tất cả trong một hệ sinh thái gọn gàng**: từ dựng khối, dựng thép, trải UV vải/rèm, đo Laser/Lỗ Ban đến xuất CAD 2D/3D, Revit/IFC, 3ds Max và quản lý bố cục thanh công cụ.
- **Mượt trên file nặng**: bộ xử lý CAD & giải UV biên dịch riêng chạy nền không làm treo SketchUp, khung xem trước WebGL2 / Canvas 60 FPS.
- **Không phụ thuộc SketchUp Pro ở nhiều tính năng lõi**: tự xuất DXF/DWG 2D, DXF/DWG 3D và IFC 2x3/IFC 4 ngay cả trên các bản SketchUp tiêu chuẩn.
- **Tương thích rộng**: hỗ trợ từ **SketchUp 2022 đến SketchUp 2027+** (tối ưu sâu cho Windows và tương thích tốt với macOS).

---

## 🧰 Bộ 21+ công cụ toàn diện

### 1. 📐 Xưởng Chuyển Đổi CAD & Liên Thông BIM — `Advance Transfer`
Bộ công cụ xuất/nhập bản vẽ mạnh mẽ gồm 4 phân hệ tích hợp:

| Phân hệ | Tính năng nổi bật |
| :--- | :--- |
| **Xuất CAD 2D (DWG / DXF)** | • Tự nhận diện xuất **vùng đang chọn** hay **cả file** mà không cần bật nút.<br>• Đủ mọi loại hình: **Mặt bằng, Mặt đứng, Mặt cắt, 3D tự do, Mái, Trần, Góc SU**, đồng bộ sẵn **Scene** & **Section Plane**.<br>• **Đặt hướng 360°**, tạo nhanh **4 vách nội thất**, kéo **Vết cắt** ngay trên mặt bằng và co kéo **Hộp cắt 3D (Section Box)** trực quan trong khung xem trước.<br>• **Dim tự động chính xác** (Kiến trúc / Đồ rời nội thất / Tổng bao), bật/tắt & tùy chỉnh màu, bề dày nét, cỡ chữ cho **Dim · Cao độ · Cắt MB · Chữ**, hỗ trợ **tỉ lệ tùy chỉnh `1:N`** đồng bộ 1:1 giữa xem trước và file CAD (`VINH_DIM`).<br>• 4 chế độ màu WYSIWYG: **Vật liệu · Tag/Layer · Chuẩn CTB · Trắng (7)**, 3 kiểu xuất (**Chỉ nét / Chỉ mảng màu / Nét + Màu**), dàn trang giấy A4–A0 có khung tên. |
| **Xuất CAD 3D (DWG / DXF 3D)** | • Xuất từng đối tượng thành **khối liền đặc (`POLYFACE`)** 100%, ẩn sạch cạnh chéo tam giác nội bộ.<br>• 3 chế độ **Chỉ khối đặc / Khối + Nét / Chỉ nét**, giữ nguyên Component thành **Block 3D (`INSERT`)**.<br>• Tương tác trực tiếp trên khung 3D: cầm nắm xoay 360°, co kéo **Hộp cắt 3D**, **vẽ tối đa 6 mặt cắt nghiêng/đứng/ngang trực tiếp trên khối 3D** và đảo chiều cắt.<br>• Chỉnh màu realtime 60 FPS theo **Vật liệu, Tag/Layer, Chuẩn CTB, Trắng (7)**, lưu & áp lại bảng màu custom. |
| **Nhập CAD (DWG / DXF 2D & 3D)** | • Xem trước 2D lẫn xoay 3D nếu bản vẽ có cao độ Z, kèm công cụ **Đo kiểm** xác nhận đơn vị trước khi nhập.<br>• Lọc layer nhanh, chọn cách dựng riêng từng layer (*Nét, Mặt, Dựng khối, Tường từ tim, Đường dẫn, Bỏ qua*), tự tô màu theo Layer, hoàn tác trọn bộ chỉ với 1 lần `Ctrl+Z`. |
| **Xuất Revit · 3ds Max · IFC** | • **Revit & BIM (IFC 2x3 / IFC 4)**: tự nhận diện cấu kiện (*Tường, Sàn, Cột, Dầm, Cửa, Cầu thang, Nội thất…*) và phân tầng, giữ cố định mã **GUID** để *Reload* lại bản Link trong Revit, giữ nguyên tên tiếng Việt.<br>• **3ds Max (FBX / 3DS)**: giữ cây nhóm, vật liệu, ảnh map, đúng tỉ lệ và chiều đứng.<br>• Hỗ trợ thêm **DWG 3D** và bản **SKP 2020** cho lệnh Import CAD của Revit. |

---

### 2. 📏 Đo Đạc, Thước Laser 3D & Phong Thủy — `Advance Measure`
Thanh công cụ gọn trên khung nhìn 3D (bấm `Tab` để chuyển nhanh giữa 3 công cụ):

- **Đo đa năng**: đo **Dài** (*2 điểm · Cạnh · Chu vi*), **Diện tích**, **Thể tích** (khối kín nhiều lớp co giãn), **Tọa độ** (`X/Y/Z`), **Góc** 3 điểm có cung tròn và **Độ dốc** bề mặt/cạnh theo `°` hoặc `%`.
- **Thước Laser 3D**: bắn chùm tia Laser trong không gian 3D theo hệ trục **Global** hoặc **Local** (tự nhận trục Group/Component/mặt đang rê) với 3 chế độ:
  - **Chùm trục (`±X, ±Y, ±Z`)** hỗ trợ bật **Thông thủy 2 chiều** đo thẳng tường-tới-tường và sàn-trần.
  - **Vuông mặt** (bắn vuông góc mặt sang tường đối diện) và **Tự do** (2 điểm bất kỳ).
- **Thước Lỗ Ban trực tiếp trên màn hình**: hiển thị gọn ở góc trên bên trái khung nhìn 3D (không mở cửa sổ che mô hình, không giới hạn kích thước lớn), tích hợp đủ cả **3 thước**:
  - **52,2 cm · Thông thủy** (cửa, cửa sổ, ô thoáng)
  - **42,9 cm · Dương trạch** (bếp, giường, tủ, khối đặc, bậc thang)
  - **38,8 cm · Âm phần** (bàn thờ, tủ thờ, nội thất thờ cúng)
  - Kéo trượt trực tiếp trên thước, tra đủ cung lớn/cung nhỏ/ý nghĩa, tự động gợi ý & nhảy nhanh đến kích thước tốt gần nhất.
- **Đo Đơn (`1×`) / Liên tục (`Σ`) & Chuyển sang Dim thật (`→ Dim` / `Enter`)**: số đo bám vào vật thể khi xoay góc nhìn, chỉnh đơn vị (`mm/cm/m/in/ft`), số lẻ và cỡ chữ realtime; bấm `Enter` hoặc `→ Dim` để biến toàn bộ thành Dimension & Text thật của SketchUp trong 1 bước Undo.

---

### 3. 🎨 Trải Phẳng UV & Hệ Công Cụ Vật Liệu — `Advance UV` & Material Suite
- **`Advance UV`** — trải phẳng và căn chỉnh map mượt từ tường phẳng đến mền, gối, rèm cửa, sofa hàng chục nghìn mặt:
  - **Transform UV**: dời, xoay, co giãn không méo trực tiếp trong không gian 2D + **Copy / Paste UV** giữ đồng bộ tỉ lệ vân.
  - **Align Texture**: bỏ qua đường chéo tam giác ẩn (hết lỗi xoay lệch `45°`), bấm chọn cạnh chuẩn để căn cả mảng, tự xử lý rèm cửa cong (*Quad-Follow*) và vải/gối (*LSCM + ARAP*), hỗ trợ Random U/V/Xoay 90° lát gạch & gỗ.
  - **Unwrap UV Studio (60 FPS + lõi NumPy)**: **8 chế độ chiếu & trải** (*Tự động · LSCM Vải · Quad-Follow · Smart UV · Khối hộp · Khối trụ · Mặt cầu · Trải phẳng*), khung xem trước 2D đúng tỉ lệ vật lý thật 100%, **cắt Seam trực tiếp trên 3D** (hỗ trợ Edge Loop), soi độ giãn **Stretch Heat-Map**, bật/tắt lưới **Checker**, xếp đảo chống chồng đè, bảo toàn **Texel Density** (tỉ lệ thật).
  - **Reset UV**: đặt lại UV chuẩn tỉ lệ thực tế (tự bù co giãn của Group/Component).
- **`Advance Paint`**: sơn vật liệu xuyên sâu qua nhiều tầng Group / Component chỉ bằng 1 cú click.
- **`Front Face`**: kiểm tra và đảo nhanh mặt chuẩn hướng ra ngoài.
- **Bộ xử lý Texture (3 công cụ)**:
  - `Export Texture Folder To .SKM, JPG, PNG`: chuyển hàng loạt thư mục ảnh vật liệu thành bộ file `.SKM` dùng ngay trong SketchUp.
  - `Export All Textures To Folder`: trích xuất toàn bộ ảnh map có trong dự án ra thư mục gọn gàng.
  - `Export Model To Texture`: xuất riêng các ảnh vật liệu đang gán trên đối tượng được chọn.

---

### 4. 🏗️ Dựng Hình, Kết Cấu Thép & Cắt Lát — Modeling & Structural
- **`Steel Profile Studio`**:
  - Thư viện **21 loại tiết diện thép chuẩn**: *Thép I, H, Dầm I lệch cánh, C, U, V/L, T, Thép Z phẳng, Xà gồ Z có móc / lệch cánh / móc 45°, Xà gồ Sigma (Σ), Thép mũ (Ω), Ống tròn, Hộp vuông/chữ nhật, Thanh tròn/vuông/chữ nhật/lục giác đặc, Thép tấm, Ray cầu trục*.
  - Dựng cấu kiện 3D tự do hoặc **chạy theo đường dẫn 3D nhiều phương chống xoắn tuyệt đối**, làm việc chính xác ngay cả khi đang mở bên trong Group/Component.
  - **Đối xứng gương (Mirror)** chuẩn quanh mọi điểm neo trong 9 điểm neo, xem trước tiết diện SVG trực tiếp, lưu thư viện cá nhân và tự tính khối lượng thép (`kg`).
- **`Slicer`**: cắt lát địa hình, khối kiến trúc và **mọi bề mặt bất kỳ (không cần khối Solid)** thành lát tầng, hệ sườn, nan quạt hoặc trắc ngang.
- **`Stretch Tool`**: quét chọn vùng đối tượng và kéo giãn tự do mà không làm méo tỉ lệ chi tiết hai đầu.
- **`Oxyz Gizmo`**: bộ trục tọa độ 3D thông minh hiển thị ngay trên khung nhìn (SketchUp 2023+) giúp di chuyển, xoay, kéo đùn chính xác theo trục.
- **`Reset Rotation`**: đưa góc xoay Group/Component về trục Global hoặc Local tức thì.
- **`Soften Edges`**: hộp thoại làm mềm/làm sắc cạnh trực quan.
- **`Isolate Selection`**: cô lập nhanh đối tượng đang chọn để tập trung chỉnh sửa không bị vướng.
- **`Proxy`**: chuyển đổi đối tượng nhiều đa giác (cây cối, nội thất nặng…) sang dạng **Proxy Box / Wireframe** để làm nhẹ file tức thì và khôi phục lại bất cứ lúc nào.

---

### 5. 🖥️ Quản Lý Thanh Công Cụ, Camera & Tiện Ích Hệ Thống
- **`Toolbar Manager`** *(nâng cấp toàn diện)*:
  - **Khởi động & thao tác tức thì**: mở cửa sổ và bật/tắt hàng trăm thanh công cụ mượt mà không giật lag.
  - Tìm kiếm tiếng Việt không dấu, bộ lọc 1 chạm (*Tất cả · Đang bật · Đang tắt · ★ Sao · SketchUp · Plugin*), ghim **Yêu thích (`★`)**, chế độ **Gọn màn hình** ẩn nhanh các plugin phụ và nút **Hoàn tác**.
  - **Quản lý nhiều bộ bố cục (Workspaces)** và tính năng **Tự giữ bố cục mặc định khi thoát** (chống nhảy loạn thanh công cụ khi SketchUp treo/crash, luôn tạo bản sao lưu `.vinharchi.bak`).
  - **Xuất/Nạp giữ nguyên vị trí tương thích chéo SketchUp 2022 ↔ 2023 ↔ 2024 ↔ 2025 ↔ 2026 ↔ 2027+**:
    - Kể cả khi các phiên bản SketchUp cài **khác plugin**, công cụ tự khớp đúng những plugin trùng tên về đúng cạnh neo/hàng/tọa độ, **giữ nguyên các plugin riêng và thanh/khay mới của bản đích**, không chèn plugin thừa.
    - **Tự ghi nhớ `PrivatePreferences.json` (2023–2027) / Registry (2022) riêng cho từng phiên bản** trong cùng một hồ sơ `.vatoolbar`.
- **`View Manager`**: quản lý, sắp xếp và chuyển đổi góc nhìn (Scenes) nhanh gọn.
- **`Advance Camera`**: canh tiêu cự, góc nhìn chuẩn kiến trúc và **sửa lỗi hở/cắt mặt (Camera Clipping)** nhanh chóng bằng chế độ *Force + Near = 1*.
- **`Open SketchUp Folders`**: mở nhanh các thư mục hệ thống của SketchUp (*Plugins, Materials, Components, Styles…*) chỉ bằng 1 click.
- **`Auto Updater (OTA)`**: tự kiểm tra phiên bản mới, tải và cài đặt trực tiếp ngay trong SketchUp từ **GitHub Releases** (kèm nguồn dự phòng GitHub).

---

## ✨ Điểm mới ở phiên bản `v1.0.2`

- **Toolbar Manager thế hệ mới**:
  - Tối ưu tốc độ khởi động & bật/tắt mượt tức thì (loại bỏ hoàn toàn độ trễ khi mở cửa sổ và khi gạt nút trên hàng trăm plugin).
  - Xuất/nạp vị trí neo/thả **tương thích chéo từ SketchUp 2022 đến 2027+**, xử lý thông minh khi các phiên bản cài khác plugin và tự ghi nhớ `PrivatePreferences.json` riêng cho từng phiên bản.
- **Steel Profile Studio**: nâng cấp đối xứng gương (Mirror) chuẩn trên cả 21 loại tiết diện, sửa dứt điểm lỗi xoắn khi chạy ống theo đường dẫn 3D nhiều trục và lỗi lệch tâm khi vẽ trong Group/Component.
- **Advance Transfer (CAD 2D/3D)**: hoàn thiện xuất DWG trực tiếp, vẽ mặt cắt tự do trên 3D, chế độ cầm nắm xoay 3D, Dim tự động chuẩn xác, tỉ lệ custom `1:N`, bảng màu Tag/Layer & CTB trực quan realtime và tự nhận diện vùng chọn.
- **Advance Measure**: bổ sung **Thước Laser 3D** (Global/Local, Thông thủy 2 chiều), **Thước Lỗ Ban** không giới hạn kích thước vẽ trực tiếp góc trái màn hình và tính năng chuyển sang **Dim thật**.
- **Advance UV**: nâng cấp lõi giải **NumPy** (`LSCM + ARAP`, `Quad-Follow`, `Smart UV`), khung Preview 2D đúng tỉ lệ thực 100%, cắt Seam trên 3D và tối ưu mượt cho vải/mền/gối/rèm nhiều poly.
- **Auto Updater nâng cấp**: hỗ trợ tải trực tiếp từ **GitHub Releases** (tốc độ CDN cao, không giới hạn dung lượng 25 MB, tự chọn gói Windows/macOS) kèm dự phòng tương thích ngược với các máy cập nhật từ `v1.0.0`.

---

## ⚙️ Hướng dẫn cài đặt

Bạn chỉ cần cài đặt thủ công **một lần duy nhất** — từ các bản sau, công cụ sẽ tự động thông báo và cập nhật bằng 1 cú click.

1. Tải file cài đặt mới nhất **`vinh_archi_tool_v1.0.2.rbz`** tại trang [**Releases**](https://github.com/PhamTienVinh/vinh_archi_tool_for_sketchup/releases/latest).
2. Mở **SketchUp** (hỗ trợ từ **SketchUp 2022** đến **SketchUp 2027+**).
3. Vào menu **Extensions → Extension Manager**.
4. Bấm nút **Install Extension** ở góc dưới bên trái.
5. Chọn file `vinh_archi_tool_v1.0.2.rbz` vừa tải và bấm **Open**.
6. Khởi động lại SketchUp (khuyến nghị nếu nâng cấp từ bản cũ) và bắt đầu sử dụng! 🎉

---

## 🔄 Cập nhật tự động (OTA)

- Mỗi khi có phiên bản mới, **Vinh Archi Tool** sẽ tự động hiển thị thông báo cập nhật gọn gàng ngay khi mở SketchUp — chỉ cần bấm **Cập nhật ngay** và đợi thanh tiến trình chạy xong.
- Bạn cũng có thể kiểm tra thủ công bất cứ lúc nào tại: **Extensions → ☕ Vinh Archi Tool → Check for Updates**.

---

## 🤝 Liên hệ & Ủng hộ

Mọi góp ý tính năng mới, báo lỗi hoặc trao đổi về quy trình kiến trúc trên SketchUp đều rất được trân trọng:

- 🌐 **Portfolio / ArtStation:** [tienvinh.artstation.com](https://tienvinh.artstation.com)
- 💬 **Facebook:** [facebook.com/t1tienvinh](https://www.facebook.com/t1tienvinh)
- 🎬 **YouTube:** [youtube.com/@t1tienvinh](https://www.youtube.com/@t1tienvinh)
- 📧 **Email:** `vinh.phamtienvinh28@gmail.com`

---

<div align="center">
  <i>Được thiết kế và phát triển với ❤️ bởi <b>Phạm Tiến Vinh</b></i>
</div>
