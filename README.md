# Hệ thống hướng dẫn tham quan Thảo Cầm Viên Sài Gòn

Ứng dụng Streamlit hỗ trợ xem bản đồ, nhận vị trí, tìm phân khu, gợi ý tuyến đi bộ và nghe thuyết minh bằng tiếng Việt, tiếng Anh hoặc tiếng Trung.

- **Ứng dụng:** https://hdvthaocamvien.streamlit.app/
- **Mã nguồn:** https://github.com/Khanh-code/thao-cam-vien-lbs
- **Phiên bản đối chiếu:** [`34602d306f456b1cf5c480520ebb3eb051ff0f88`](https://github.com/Khanh-code/thao-cam-vien-lbs/tree/34602d306f456b1cf5c480520ebb3eb051ff0f88), cập nhật mã ngày 18/10/2026; đối chiếu README ngày 05/11/2026.

Số liệu dưới đây được xác định từ mã nguồn và tệp dữ liệu của phiên bản này. Bản chạy trực tuyến có thể được cập nhật riêng; giao diện không cung cấp bằng chứng về SHA đang triển khai. Tham số `?v=...` trên URL là mã khách tạm, không phải mã phiên bản phần mềm.

## 1. Chức năng hiện có

### Dành cho khách tham quan

- Dùng ngay không cần đăng nhập; ứng dụng tạo mã khách tạm và gắn vào URL `?v=...`. Quét QR là một cách mở ứng dụng, không phải điều kiện bắt buộc để tạo mã khách.
- Xem sơ đồ minh họa Thảo Cầm Viên hoặc chuyển sang bản đồ địa lý/ảnh vệ tinh. Cọc đánh số theo phân khu; một số khu có thêm điểm hiển thị phụ.
- Chạm bản đồ để mô phỏng di chuyển hoặc bật **Dùng GPS của tôi** để theo dõi vị trí điện thoại. Mở trang tại cổng mặc định chưa kích hoạt thuyết minh, lưu vị trí hoặc tính lượt ghé cho đến khi bắt đầu di chuyển/chọn điểm.
- Tìm theo nhu cầu như “nhà vệ sinh”, “ăn uống”, “cho bé chơi”, tên loài hoặc phân khu. Tìm kiếm dùng từ điển và quy tắc so khớp, hỗ trợ một số câu có/không dấu, lỗi gõ và tiếng Anh/Trung; mặc định trả tối đa sáu kết quả.
- Chọn nơi muốn đến để tính tuyến trên mạng lối đi bằng Dijkstra. Với khu nhiều điểm, ứng dụng chọn điểm chính/phụ gần khách theo khoảng cách địa lý rồi tìm tuyến đến đó.
- Chọn tiếng Việt, Anh hoặc Trung; hiển thị nội dung và yêu cầu phát thuyết minh khi đến gần vùng nghe. Trình duyệt có thể yêu cầu người dùng tương tác trước khi cho phát âm thanh tự động.

### Dành cho quản trị viên

- Đăng nhập để biên tập nội dung tiếng Việt, màu, ảnh và vùng nghe; thêm, sửa hoặc ẩn phân khu.
- Khi bật **Tự dịch**, lưu nội dung tiếng Việt rồi lần lượt dịch/tạo giọng đọc cho tiếng Anh và tiếng Trung. Mỗi ngôn ngữ có trạng thái riêng; cả thao tác nhiều ngôn ngữ không phải một giao dịch nguyên khối.
- Xem thống kê lượt ghé được ứng dụng ghi nhận, số tài khoản khách mới và số điểm lưu vết; tạo/tải mã QR mở ứng dụng.
- Đổi mật khẩu trong giao diện. Phiên quản trị hết hạn sau một giờ tính từ lúc đăng nhập; quyền được kiểm tra lại ở tầng dịch vụ.

Migration `003_admin_and_visitors.sql` tạo tài khoản mẫu **`admin` / `123456`**. Đổi mật khẩu sau lần đăng nhập đầu; không dựa vào việc giao diện sẽ tự hiện cảnh báo. Mật khẩu được lưu bằng PBKDF2-SHA256 có salt. Các hàm dịch vụ hỗ trợ bản dịch và bảng thuật ngữ, nhưng giao diện quản trị hiện chưa có form biên tập trực tiếp bản Anh/Trung hoặc bảng thuật ngữ.

## 2. Dữ liệu của phiên bản hiện hành

| Thành phần | Quy mô trong tệp nguồn | Nguồn xác định |
| --- | ---: | --- |
| Phân khu | 52 | `neon_52_phan_khu.sql` |
| Bản nội dung Việt/Anh/Trung | 156 | 52 bản cho mỗi ngôn ngữ trong SQL |
| Điểm hiển thị phụ | 14 | Dữ liệu `exhibit_pins` |
| Cặp pixel–tọa độ hiệu chỉnh | **135** | `so_do_tcv.json` |
| Đỉnh của mạng lối đi hiện hành | **654** | `neon_loi_di.sql` |
| Cạnh của mạng lối đi hiện hành | **882** | `neon_loi_di.sql` |
| Thành phần liên thông của mạng hiện hành | 1 | Duyệt đồ thị vô hướng từ dữ liệu SQL |

Đây là quy mô của dữ liệu đi kèm mã nguồn, không phải cam kết rằng mọi cơ sở dữ liệu đang triển khai có cùng số bản ghi sau khi quản trị viên chỉnh sửa.

**Phân biệt các tệp dữ liệu:** `neon_52_phan_khu.sql` vẫn chứa mạng cũ **143 đỉnh / 144 cạnh**. Mạng mới nằm riêng trong `neon_loi_di.sql`; khi nạp cả hai, phải nạp tệp phân khu trước và tệp mạng mới sau. Các con số **26 cặp hiệu chỉnh** và **1.192 đoạn đường** trong README trước không mô tả bộ dữ liệu hiện hành.

Hình học dùng WGS84, SRID 4326. Các truy vấn khoảng cách/chiều dài theo mét chuyển sang kiểu `geography`. Vùng nghe được tạo quanh điểm tham quan để kích hoạt thuyết minh; không mặc nhiên là ranh giới hàng rào chuồng hoặc toàn bộ khu có thể đi lại.

### Sơ đồ minh họa và TPS

`artmap.py` dùng 135 cặp mốc trong `so_do_tcv.json` để xây dựng phép nội suy thin-plate spline (TPS). Chiều pixel → tọa độ được tính qua mặt phẳng mét cục bộ; chiều tọa độ → pixel dùng TPS ngược làm ước lượng ban đầu và bốn bước Newton để giải ngược phép biến đổi thuận.

Leaflet `CRS.Simple` chỉ phục vụ hiển thị sơ đồ. PostGIS và pgRouting vẫn tính trên tọa độ địa lý. Kiểm tra chuyển đổi thuận–ngược không phải phép đo sai số thực địa; chưa có căn cứ trong kết quả kiểm thử để công bố sai số định vị trung vị 12 m.

## 3. Vị trí, vùng nghe và định tuyến

### Ngưỡng vận hành 10 m và cấu hình test 50 m

- `tracking.NARRATION_RADIUS_M` mặc định **10 m**, cấu hình bằng `[visitor].narration_radius` hoặc `VISITOR_NARRATION_RADIUS`.
- `app.py` truyền ngưỡng này tường minh vào cả truy vấn có lịch sử khách và nhánh dự phòng `query_nearby`.
- Khoảng cách được tính tới `geom_poly`; nếu thiếu vùng thì dùng điểm `geom`. Vì vậy, **10 m không luôn là khoảng cách từ tâm cọc**: với vùng nghe có diện tích, ngưỡng được tính từ mép vùng.
- Hàm `query_nearby()` khi gọi độc lập vẫn có mặc định 50 m. `tests/conftest.py` cũng đặt mặc định **50 m** vì hai phân khu giả lập cách nhau khoảng 65 m, cần kiểm tra tình huống cách đều và thứ tự ưu tiên. Đây không phải cấu hình vận hành mặc định.

Trong tập ứng viên, ứng dụng lấy nhóm có khoảng cách không quá khoảng cách nhỏ nhất cộng **5 m**, ưu tiên khu chưa ghé; sau đó xét phía bên phải hướng di chuyển, khoảng cách và mã khu. Nếu chưa có hướng đi, hướng tham chiếu là phía bắc. Khi tọa độ không đổi, phiên giữ khu đang thuyết minh để hạn chế chuyển khu chỉ vì lịch sử vừa được cập nhật.

### Cập nhật GPS

Thành phần trình duyệt dùng `navigator.geolocation.watchPosition`: gửi lần đầu, khi dịch chuyển ít nhất **3 m**, hoặc khi có callback mới sau hơn **30 giây** từ lần gửi trước. Đây không phải chu kỳ lấy vị trí cố định 30 giây.

Cần cấp quyền vị trí và dùng HTTPS hoặc localhost. Sai số/callback phụ thuộc thiết bị, trình duyệt và môi trường. Kiểm tra vị trí “trong khu” hiện dựa trên khoảng cách **không quá 1.000 m tới trung bình tọa độ các phân khu**, chưa phải phép kiểm tra nằm trong polygon ranh giới Thảo Cầm Viên. Khi GPS không dùng được, khách vẫn có thể chọn điểm trên bản đồ.

### Phạm vi của tuyến gợi ý

`get_shortest_path()` chọn đỉnh mạng gần điểm đầu/cuối rồi gọi `pgr_dijkstra(..., directed=false)`. Tuyến tối ưu theo tổng `cost` giữa hai đỉnh đã chọn trên đồ thị; chưa bảo đảm điểm phụ được chọn có chi phí mạng thấp nhất hoặc tuyến đã được kiểm tra đi lại an toàn tại thực địa.

Quãng đường hiển thị là tổng chi phí các cạnh, chưa cộng đầy đủ đoạn nối từ vị trí khách vào mạng và từ mạng đến điểm đích. Thời gian đi bộ là ước lượng theo **70 m/phút**. Thông báo tới nơi xuất hiện khi khu đích đang được thuyết minh hoặc khách cách một điểm đích dưới **15 m**.

## 4. Nội dung, vùng nghe và thống kê

### Bản dịch và âm thanh

Thứ tự nội dung là bản dịch trong cơ sở dữ liệu → bản Anh/Trung đi kèm trong JSON nếu khớp tên tiếng Việt → nội dung tiếng Việt kèm thông báo thiếu bản dịch. Tên tiếng Việt được giữ kèm tên dịch. Khi thiếu bản dịch ngoại ngữ, ứng dụng không dùng nhầm đường dẫn audio tiếng Việt cho ngôn ngữ đó.

Luồng dịch trong `translator.py` thử lần lượt:

1. Endpoint JSON `translate.googleapis.com` với `client=gtx`.
2. `deep_translator.GoogleTranslator`.
3. `MyMemoryTranslator` khi các nhánh trước không thành công.

Đây không phải tích hợp Google Cloud Translation API có khóa xác thực. Bảng thuật ngữ giúp giữ tên riêng/tên loài bằng mã giữ chỗ. Dịch ngược tạo điểm gợi ý dựa trên so khớp từ, không phải thước đo độ chính xác ngữ nghĩa đã được chuẩn hóa. Điểm thấp hoặc mất thuật ngữ là dấu hiệu cần xem lại, chưa tự động ngăn lưu bản dịch.

Giọng đọc gTTS tạo khi quản trị viên lưu được ghi vào `exhibit_translations.audio_data`. Giọng đọc tạo theo nhu cầu bằng `auto_voice` chỉ nằm trong cache máy chủ, không tự ghi vào database. Ứng dụng ưu tiên audio đã tạo trong database, rồi tệp MP3 hợp lệ, sau đó mới thử tạo giọng đọc theo nội dung đang hiển thị khi đủ điều kiện. Cần mạng cho các dịch vụ dịch/giọng đọc trực tuyến.

Không nên xem thao tác Lưu là hoàn toàn nguyên khối: tiếng Việt được lưu trước, Anh/Trung xử lý riêng và có thể lỗi từng phần. Phân khu mới cũng có thể đã được tạo dù bước tạo audio sau đó thất bại. Tên/nội dung không đổi có thể được bỏ qua khi đã đủ audio và bản dịch; thiếu audio/bản dịch hoặc thay màu/ảnh vẫn có thể phát sinh cập nhật.

### Quản lý phân khu

Giao diện tạo vùng tròn bằng `ST_Buffer(geography, bán_kính)` quanh điểm khách đứng quan sát; bán kính nhập trong khoảng 10–60 m. Trước khi lưu, dịch vụ kiểm tra hình học, mức chồng lấn và khoảng cách của vùng tới lối đi. Đây là kiểm tra dữ liệu, không phải xác nhận điểm đã tiếp cận được ngoài thực địa.

Xóa phân khu là ẩn (`is_active=false`) để giữ quan hệ lịch sử. Ảnh tải lên được thu nhỏ, chuyển JPEG với cạnh dài tối đa 1.280 px và lưu trong database. Kiểm duyệt từ ngữ chạy ở tầng dịch vụ trước khi lưu các nội dung liên quan.

### Mã khách, vị trí và lượt ghé

`tracking.py` quản lý UUID khách theo chu kỳ ngày hoặc tuần, theo múi giờ `Asia/Ho_Chi_Minh`. Hết chu kỳ, mã được làm mới; dữ liệu thống kê cũ vẫn được giữ. Cả vị trí GPS và vị trí mô phỏng đều có thể được lưu sau khi khách bắt đầu thao tác.

Migration **`009_visit_count.sql`** thêm `visit_count` và `last_visited_at`. Khi khu được chọn khác trạng thái `inside_zone`, ứng dụng ghi nhận một lượt; ra khỏi toàn bộ vùng sẽ xóa trạng thái, để lần vào lại có thể tăng lượt. Đứng yên trong cùng khu không tăng theo mỗi lần Streamlit chạy lại.

Thống kê theo khu hiện cộng **`visit_count`**, không còn mang nghĩa “mỗi khách một lần/khu/ngày”. Lượt này cũng không phải số người duy nhất hoặc số lần nghe hết audio; GPS dao động và việc đổi khu được chọn có thể ảnh hưởng bộ đếm. Database chưa có migration 009 dùng cách đếm dòng cũ. “Khách mới” là số mã khách mới được tạo, không phải số người đã được xác thực danh tính.

## 5. Cấu trúc mã nguồn

| Tệp/thư mục | Vai trò |
| --- | --- |
| `app.py` | Điểm chạy ứng dụng Streamlit, ghép giao diện khách và các dịch vụ |
| `admin_ui.py`, `auth.py` | Giao diện quản trị, xác thực và phân quyền |
| `config.py` | Cấu hình kết nối và đọc settings |
| `db_services.py` | Pool kết nối, truy vấn phân khu/lối đi/lân cận và Dijkstra |
| `tracking.py`, `location.py`, `gps_component/` | Mã khách, lưu vết/lượt ghé, diễn giải và nhận GPS |
| `search.py` | Từ điển nhu cầu, so khớp và chọn điểm chính/phụ |
| `artmap.py`, `so_do_tcv.json`, `static/` | Sơ đồ, mốc hiệu chỉnh và chuyển đổi TPS |
| `content.py`, `translator.py`, `moderation.py` | Nội dung, âm thanh, dịch và kiểm duyệt |
| `zones.py` | Quản lý phân khu, vùng nghe và ảnh |
| `data_sync.py` | Đồng bộ hai tệp dữ liệu SQL và lưu dấu kiểm tra |
| `migrations/`, `run_migrations.py` | Migration 001–009 và công cụ chạy migration |
| `neon_52_phan_khu.sql`, `neon_loi_di.sql` | Bộ phân khu và mạng lối đi hiện hành |
| `english_content.json`, `chinese_content.json`, `glossary.json` | Nội dung và thuật ngữ đi kèm |
| `tests/` | 9 tệp `test_*.py` và `conftest.py`, tổng cộng 10 tệp |

Các mô-đun chạy trong cùng ứng dụng Python; đây chưa phải kiến trúc nhiều dịch vụ độc lập. `app.py` là điểm vào cần dùng cho giao diện hiện hành.

## 6. Cài đặt cục bộ

### 6.1. Chuẩn bị

- Python 3.12 là môi trường đã được kiểm thử.
- PostgreSQL có PostGIS, pgRouting và hỗ trợ ICU nếu dùng cấu hình tiếng Việt bên dưới.
- Công cụ `psql`/`createdb` trên PATH; để chạy toàn bộ test còn cần `pg_dump`.
- Trình duyệt có quyền vị trí nếu dùng GPS; mạng khi dùng nền bản đồ/ảnh từ xa, dịch hoặc tạo giọng đọc.

Môi trường xác minh ngày 04/11/2026: Python **3.12.14**, pytest **9.1.1**, PostgreSQL **16.10**, PostGIS **3.6.2**, pgRouting **4.0.1**. Đây là bộ phiên bản đã chạy được, không phải cam kết rằng repository đã khóa toàn bộ phiên bản phụ thuộc.

```powershell
git clone https://github.com/Khanh-code/thao-cam-vien-lbs.git
cd thao-cam-vien-lbs
```

Muốn tái lập đúng snapshot của README, chọn commit trước khi cài phụ thuộc:

```powershell
git checkout 34602d306f456b1cf5c480520ebb3eb051ff0f88
```

Sau đó tạo môi trường Python và cài phụ thuộc:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 6.2. Tạo database và schema gốc cho lần cài mới

**Chỉ áp dụng cho database mới.** Các migration và `neon_setup.sql` hiện giả định ba bảng gốc đã tồn tại; chúng không tự tạo đầy đủ database hoặc cài extension.

Ví dụ PostgreSQL cục bộ chạy ở cổng 5432:

```powershell
createdb -h 127.0.0.1 -p 5432 -U postgres --template=template0 --encoding=UTF8 --locale-provider=icu --icu-locale=vi tcv
psql -h 127.0.0.1 -p 5432 -U postgres -d tcv
```

Trong phiên SQL của database `tcv`, chạy:

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
CREATE EXTENSION IF NOT EXISTS pgrouting;

CREATE TABLE exhibits (
    id serial PRIMARY KEY,
    name text NOT NULL,
    description text,
    audio_file text,
    geom geometry(Point, 4326),
    geom_poly geometry(Polygon, 4326)
);

CREATE TABLE walkways (
    id serial PRIMARY KEY,
    name text,
    geom geometry(LineString, 4326),
    cost double precision,
    reverse_cost double precision,
    source bigint,
    target bigint
);

CREATE TABLE walkways_vertices_pgr (
    id bigserial PRIMARY KEY,
    the_geom geometry(Point, 4326)
);

CREATE INDEX idx_walkways_geom ON walkways USING gist (geom);
CREATE INDEX idx_walkways_vertices_geom
    ON walkways_vertices_pgr USING gist (the_geom);
```

Dùng `\q` để thoát `psql`. Khi dùng database có sẵn hoặc Neon, bỏ bước tạo database mới, kiểm tra schema/quyền extension và cấu hình kết nối tương ứng. ICU `vi` là cấu hình đã xác minh cho phép so khớp chữ hoa/chữ thường tiếng Việt bằng `lower()`; locale C đã gây lỗi phát hiện trùng tên trong một lần kiểm thử.

### 6.3. Cấu hình kết nối

Chép `.streamlit/secrets.toml.example` thành `.streamlit/secrets.toml`, rồi chỉnh:

```toml
[postgres]
host = "127.0.0.1"
port = 5432
dbname = "tcv"
user = "postgres"
password = "YOUR_LOCAL_POSTGRES_PASSWORD"
sslmode = "prefer"
pool_size = 10

[visitor]
reset_period = "day"       # day hoặc week
narration_radius = 10      # mét tới vùng nghe, không luôn từ tâm cọc
tie_metres = 5

[app]
auto_data_sync = true      # dùng cho database mới; đọc mục 7 trước khi cập nhật DB đã biên tập
public_url = "https://hdvthaocamvien.streamlit.app/"
```

Không đưa mật khẩu thật vào Git. Với dịch vụ cloud, dùng yêu cầu SSL do nhà cung cấp quy định. Mã mặc định `sslmode=prefer`, không mặc định `require`.

Biến môi trường **ưu tiên hơn** Streamlit Secrets. Mã hiện không tự đọc file `.env`.

| Biến môi trường | Setting tương ứng | Mặc định trong mã |
| --- | --- | --- |
| `POSTGRES_HOST` | `postgres.host` | `localhost` |
| `POSTGRES_PORT` | `postgres.port` | `5432` |
| `POSTGRES_DBNAME` | `postgres.dbname` | `postgis_36_sample` |
| `POSTGRES_USER` | `postgres.user` | `postgres` |
| `POSTGRES_PASSWORD` | `postgres.password` | Chuỗi rỗng |
| `POSTGRES_SSLMODE` | `postgres.sslmode` | `prefer` |
| `POSTGRES_POOL_SIZE` | `postgres.pool_size` | `10`, giới hạn 1–100 |
| `VISITOR_NARRATION_RADIUS` | `visitor.narration_radius` | `10` m |
| `VISITOR_TIE_METRES` | `visitor.tie_metres` | `5` m |
| `VISITOR_RESET_PERIOD` | `visitor.reset_period` | `day` |
| `APP_AUTO_DATA_SYNC` | `app.auto_data_sync` | Bật; tắt bằng `0`, `false`, `no` |
| `APP_PUBLIC_URL` | `app.public_url` | Địa chỉ ứng dụng trực tuyến ở đầu README |
| `APP_MAP_IMAGE_URL` | `app.map_image_url` | Ảnh `static/so_do_tcv.jpg` trên GitHub `main` |

`ADMIN_USERNAME` và `ADMIN_PASSWORD_HASH` chỉ là phương án dự phòng khi thiếu bảng `admin_users`, không thay thế tài khoản trong database. Không có cấu hình `ADMIN_PASSWORD` dạng bản rõ.

### 6.4. Migration và khởi chạy

Sau khi tạo schema và cấu hình kết nối:

```powershell
.\.venv\Scripts\python.exe run_migrations.py
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Với database mới và `auto_data_sync=true`, lần mở đầu ứng dụng nạp `neon_52_phan_khu.sql` rồi `neon_loi_di.sql`, lưu dấu kiểm tra vào `app_meta`. Không cần nạp thêm hai tệp này bằng tay cho quy trình cài mới trên.

Đăng nhập tài khoản mẫu rồi đổi mật khẩu. `START_APP.ps1` là tiện ích chạy nhanh; nó không cài PostgreSQL hoặc dựng schema gốc, chỉ kiểm tra một số import và vẫn có thể mở ứng dụng sau khi migration lỗi. Quy trình cài mới ở trên là hướng dẫn chính.

`neon_setup.sql` đã gộp migration 001–009; `neon_update.sql` chứa 004–009, dù một số chú thích đầu tệp chưa được cập nhật. Hai tệp này vẫn không thay thế bước tạo các bảng gốc.

## 7. Đồng bộ và cập nhật dữ liệu

`data_sync.ensure_map_data()` chạy qua cache tài nguyên của tiến trình Streamlit. Nó so 16 ký tự đầu SHA-256 từng tệp với các khóa riêng `map_data` và `walkways` trong `app_meta`; tệp có dấu kiểm tra không đổi được bỏ qua. Việc sửa tệp trong một tiến trình đang chạy chưa bảo đảm được xử lý ngay; cần khởi động lại hoặc làm mới cache theo cách triển khai.

- Thay riêng `neon_loi_di.sql` nạp lại mạng đường mà không sửa phân khu.
- Thay `neon_52_phan_khu.sql` có thể ghi đè tên, vị trí, bản dịch/audio và thay đổi các phân khu đã biên tập. Tệp này còn nạp mạng cũ 143/144.
- Nếu chỉ tệp phân khu thay đổi nhưng dấu kiểm tra tệp mạng vẫn được coi là hiện hành, mạng mới có thể bị bỏ qua sau khi mạng cũ được nạp lại. **Luôn kiểm tra số đỉnh/cạnh sau cập nhật; không chỉ dựa vào thông báo đồng bộ.**
- Đồng bộ chỉ tự thử migration 009; không thay thế việc chạy toàn bộ `run_migrations.py`.

Với database đã được quản trị viên biên tập, sao lưu và đặt `APP_AUTO_DATA_SYNC=0` trước khi quyết định nạp dữ liệu. Nếu đã chủ động chọn nạp lại dữ liệu theo cơ chế tự động và tệp phân khu thay đổi, có thể xóa riêng dấu kiểm tra mạng trên database đã có `app_meta` để buộc tệp mạng được nạp sau tệp phân khu ở lần khởi động tiếp theo:

```sql
DELETE FROM app_meta WHERE key = 'walkways';
```

Chỉ bật lại đồng bộ sau khi đã xác định phạm vi ghi đè. Nếu chọn nạp SQL thủ công, nạp tệp phân khu trước và tệp mạng sau; tiếp tục tắt đồng bộ cho tới khi dấu kiểm tra được quản lý nhất quán, vì nạp bằng `psql` không tự ghi fingerprint.

Kiểm tra database sau khi cài/cập nhật:

```sql
SELECT COUNT(*) AS active_zones FROM exhibits WHERE is_active;
SELECT language, COUNT(*) FROM exhibit_translations GROUP BY language ORDER BY language;
SELECT COUNT(*) AS extra_pins FROM exhibit_pins;
SELECT COUNT(*) AS vertices FROM walkways_vertices_pgr;
SELECT COUNT(*) AS edges FROM walkways;
SELECT postgis_full_version(), pgr_version();
```

Với bộ dữ liệu mới chưa được biên tập: kỳ vọng 52 khu, 52 dòng cho mỗi ngôn ngữ, 14 điểm phụ, **654 đỉnh / 882 cạnh**. Số 135 cặp hiệu chỉnh được đếm trong JSON, không suy ra từ bảng database.

Ảnh sơ đồ mặc định tải từ nhánh GitHub `main`. Khi cần tái lập một snapshot, dùng `APP_MAP_IMAGE_URL` trỏ đến URL ảnh gắn đúng commit, thay vì phụ thuộc ảnh mới nhất của nhánh.

## 8. Kiểm thử

Lệnh thu thập/chạy các test trong repository:

```powershell
.\.venv\Scripts\python.exe -m pytest tests -q -ra
```

Lệnh này không tự chuẩn bị database mẫu hoặc cô lập đầy đủ dịch vụ ngoài. Các bài cần database chỉ được bật khi `TCV_TEST_DB=1`; nếu chưa bật, 27 bài được đánh dấu bỏ qua. Không dùng database vận hành cho bộ test: một số bài nạp lại dữ liệu, tạo/xóa bản sao database và kiểm tra CRUD.

Để chạy phần tích hợp, cần database thử riêng với ba khu mẫu, trong đó hai khu đầu đúng tọa độ mà test giả định: `(10.7880, 106.7047)` và `(10.7880, 106.7053)`. Không dùng trực tiếp database 52 khu làm fixture này. Cần `psql`, `pg_dump` trên PATH và quyền tạo/xóa các database bản sao `tcv_map52_copy`, `tcv_sync_copy`, `tcv_circle_copy`; một số test cố định `localhost` và user `postgres`. Đặt thêm `PGPORT` nếu dùng cổng khác.

`tests/conftest.py` dùng `setdefault` cho `APP_AUTO_DATA_SYNC=0` và `VISITOR_NARRATION_RADIUS=50`. Biến đã tồn tại có thể làm cấu hình test khác đi. Sau khi kiểm thử, bỏ cấu hình 50 m trước khi chạy ứng dụng vận hành.

### Kết quả đã xác minh

Ngày **04/11/2026**, cùng commit `34602d3` đạt **129 passed, 0 failed, 0 skipped**, trong **205,12 giây**, trên bộ phiên bản ở mục 6.1. Mã nguồn và các câu lệnh kiểm tra gốc được giữ nguyên.

Lần chạy sử dụng database mẫu riêng, UTF-8/ICU `vi`, `TCV_TEST_DB=1` và bộ chạy bổ trợ chặn HTTP ra ngoài bằng lỗi kết nối có kiểm soát. Điều này cần thiết vì test dự phòng dịch hiện chưa tự giả lập nhánh `_google_api`; chạy nguyên trạng có thể gọi mạng và cho kết quả phụ thuộc dịch vụ. Vì vậy, không nên hiểu rằng chỉ chạy lệnh pytest trên mọi máy sẽ tự tái lập 129/129.

Nhật ký, báo cáo JUnit, dữ liệu khởi tạo, bộ chặn HTTP, script chạy và phiên bản phụ thuộc được lưu trong gói bằng chứng **`Minh_chung_kiem_thu_PostGIS_34602d3.zip`** phát hành kèm đợt kiểm thử; gói này không nằm sẵn trong repository gốc.

Kết quả trên xác nhận các tình huống logic và tích hợp đã định nghĩa trong môi trường thử. Nó không chứng minh độ chính xác GPS/kích hoạt thuyết minh ở 10 m, chất lượng bản dịch, độ trễ giao diện, khả năng chịu tải hoặc tỉ lệ dẫn đường đúng tại thực địa.

## 9. Tài nguyên và giới hạn kỹ thuật

Pool PostgreSQL mặc định tối đa 10 kết nối, có semaphore và cơ chế trả kết nối. Cache danh mục phân khu/lối đi là 600 giây; hàm `query_nearby` 5 giây/tối đa 2.048 mục; `get_shortest_path` 60 giây/tối đa 1.024 mục. Migration 001 tạo GiST biểu thức khớp phép lọc vùng nghe trên `geography`.

Các cơ chế này phục vụ quản lý tài nguyên; chưa có benchmark kèm theo để khẳng định giảm 90% kết nối, truy vấn dưới 100 ms hoặc GiST luôn có độ phức tạp `O(log N)`. Streamlit vẫn chạy lại logic khi trạng thái thay đổi, dù Folium có lớp động cho vị trí và đường đi.

Các giới hạn cần lưu ý khi mở rộng:

- Liên thông đồ thị không xác nhận mọi đoạn đường đang mở hoặc không cắt vật cản ngoài thực địa.
- Sơ đồ minh họa, vùng nghe quanh điểm và một điểm đại diện cho nhiều loài có thể không khớp nơi khách đang quan sát.
- Tìm kiếm phụ thuộc từ điển ý định và các `map_no` trong mã; thêm khu mới có thể cần sửa quy tắc liên quan.
- GPS, autoplay, dịch và tạo giọng đọc phụ thuộc trình duyệt, quyền truy cập hoặc dịch vụ bên ngoài.
- Cần thống nhất locale, dữ liệu, migration và phiên bản thư viện giữa môi trường kiểm thử và triển khai.

Dữ liệu có nguồn OpenStreetMap cần giữ ghi công và tuân thủ [ODbL](https://www.openstreetmap.org/copyright).
