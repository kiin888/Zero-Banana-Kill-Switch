# Zero Banana Privacy Policy / Chính sách quyền riêng tư

Effective date / Ngày áp dụng: 2026-11-20

## English

Zero Banana is an independent image and video watermark cleanup extension. It
is not affiliated with, sponsored by, or endorsed by Google, Gemini, Flow or Veo.

**Media stays local for cleanup.** Images and videos you select, and supported
Google media you ask the extension to process, are decoded and processed in
your browser. Zero Banana does not upload that media to the developer, GitHub,
an external AI service or an analytics service for processing. Its AI model and
runtime are included in the extension package. Cleanup can affect detail and
does not guarantee perfect removal from every image or video.

**Google website integration.** On supported Gemini and Flow websites the
extension reads media elements, media URLs and download actions to perform its
stated cleanup function. It can fetch the requested media from the supported
Google media servers. Where needed for an authorized image, the browser may
send existing Google cookies to that Google image server. Zero Banana does not
read cookie values or transmit them to the developer. Website pages, other
tabs and browsing history are not collected for advertising or profiling.

**Clipboard and downloads.** Pasting or uploading a file supplies it locally
to the studio. Copy writes a processed image to your clipboard only when you
choose Copy. Supported downloads can be paused and replaced by a processed
local file; if native image cleanup fails, the original download is resumed
where possible. The extension uses download metadata only for this workflow.
It does not provide the developer with your download history.

**Remote availability check.** The extension requests the public JSON at
https://raw.githubusercontent.com/KoxKax/Zero-Banana-Kill-Switch/main/kill-switch.json
to verify whether use is currently enabled. This sends an ordinary HTTPS
request to GitHub infrastructure, which receives connection metadata such as
your IP address under its own privacy practices. Zero Banana adds no account
identifier, license identifier, media, filename, prompt or browsing history to
that request. No executable code is downloaded from this endpoint.

Internet access is required for first verification. A successful enabled
verification permits up to 24 hours offline from the last successful check.
Checks occur at startup, at most once per five minutes for ordinary access
checks, and through a five-minute browser alarm; browser sleep and connectivity
can delay them. The owner can disable availability for all installations using
this mechanism. A recorded revocation stays locked offline until a valid
enabled policy is obtained. Availability and continued offline use are not
guaranteed. Previously saved files are not remotely erased.

**Local storage and retention.** The extension stores your enable/disable
preference and the latest availability policy/status in Chrome local extension
storage. Temporary original/processed media, playback and queue state remain
on your device while needed for the task. Moving a file between the two studios
uses a temporary local handoff record. Clearing tasks or closing studios
releases their in-memory media; browser storage and downloaded files can be
cleared using normal browser and operating-system controls. Removing the
extension removes its extension storage through Chrome; it does not remove
files you have saved. The developer receives no copy of these local records.

**No analytics or sale.** Zero Banana includes no advertising or analytics
service and does not sell user data. Its use of accessed data is limited to
providing the stated user-facing cleanup functions, in accordance with the
Chrome Web Store User Data Policy, including its Limited Use requirements.
If you voluntarily submit an issue, the information you choose to include is
handled by GitHub; do not attach private media or credentials to public issues.

Support and privacy requests:
https://github.com/KoxKax/Zero-Banana-Kill-Switch/issues

## Tiếng Việt

Zero Banana là tiện ích độc lập hỗ trợ xóa watermark ảnh và video, không phải
sản phẩm của Google và không được Google, Gemini, Flow hay Veo bảo trợ.

**Xử lí media trên thiết bị.** Ảnh/video được chọn hoặc tải theo yêu cầu từ
Google được xử lí ngay trong trình duyệt. Tiện ích không gửi media đến nhà
phát triển, GitHub, dịch vụ AI bên ngoài hay dịch vụ phân tích để xử lí. Model
AI và runtime được đóng gói sẵn. Kết quả có thể mất chi tiết và không bảo đảm
xóa sạch mọi watermark.

**Tích hợp Google.** Tiện ích đọc phần tử media, URL và thao tác tải trên các
trang Gemini/Flow được hỗ trợ để thực hiện chức năng xóa watermark. Trình duyệt
có thể gửi cookie Google hiện có đến đúng máy chủ ảnh Google khi ảnh yêu cầu
quyền truy cập; tiện ích không đọc giá trị cookie hoặc gửi chúng cho nhà phát
triển. Không thu thập lịch sử duyệt web cho quảng cáo hoặc lập hồ sơ.

**Clipboard và tải xuống.** Dán/chọn tệp cung cấp dữ liệu cục bộ cho studio.
Chỉ nút Sao chép mới ghi ảnh đã xử lí vào clipboard. Lượt tải được hỗ trợ có
thể được tạm dừng và thay bằng tệp xử lí cục bộ; nếu xử lí ảnh tải qua menu gốc
thất bại, tiện ích sẽ tiếp tục tải bản gốc khi có thể. Nhà phát triển không nhận
lịch sử tải xuống của người dùng.

**Kiểm tra quyền dùng qua mạng.** Tiện ích đọc JSON công khai ở URL GitHub nêu
trên. GitHub nhận thông tin kết nối HTTPS thông thường như địa chỉ IP theo
chính sách của họ. Tiện ích không thêm mã tài khoản, mã bản quyền, ảnh/video,
tên tệp, prompt hoặc lịch sử duyệt web vào yêu cầu này và không tải mã thực thi
từ JSON. Lần đầu cần kết nối mạng để xác minh; sau một lần xác minh đang mở,
có thể dùng offline tối đa 24 giờ kể từ lần kiểm tra thành công gần nhất.
Kiểm tra thực hiện khi khởi động, định kỳ khoảng 5 phút và khi cần xác minh;
trình duyệt ngủ hoặc mất mạng có thể làm chậm. Chủ sở hữu có thể thu hồi quyền
dùng cho tất cả bản cài có cơ chế này. Khóa đã nhận vẫn có hiệu lực khi offline
cho đến khi lấy được JSON mở quyền hợp lệ. Không bảo đảm luôn khả dụng và
không xóa từ xa các tệp đã lưu.

**Lưu trữ cục bộ.** Trạng thái bật/tắt và JSON/trạng thái xác minh gần nhất
được lưu trong bộ nhớ tiện ích Chrome. Media, hàng đợi và trạng thái phát tạm
thời ở trên thiết bị trong thời gian xử lí. Chuyển tệp giữa hai studio dùng
bản ghi chuyển tiếp cục bộ tạm thời. Xóa tác vụ hoặc đóng studio giải phóng
media trong bộ nhớ; có thể xóa dữ liệu trình duyệt và tệp đã tải bằng chức năng
thông thường. Gỡ tiện ích sẽ xóa bộ nhớ tiện ích qua Chrome, không xóa tệp đã
lưu. Nhà phát triển không nhận những bản ghi cục bộ này.

**Không quảng cáo, không bán dữ liệu.** Tiện ích không tích hợp dịch vụ quảng
cáo/phân tích và không bán dữ liệu. Dữ liệu được truy cập chỉ phục vụ chức năng
xóa watermark hiển thị cho người dùng, theo chính sách dữ liệu Chrome Web
Store, bao gồm yêu cầu Limited Use. Nếu tự gửi issue, nội dung đã chọn gửi sẽ
được GitHub xử lí; không đăng media riêng tư hay thông tin đăng nhập lên issue
công khai. Liên hệ hỗ trợ/quyền riêng tư tại trang Issues nêu trên.

