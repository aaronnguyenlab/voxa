# Voxa

**Your voice. Refined.**
AI chỉnh sửa và cá nhân hóa văn phong

Voxa hỗ trợ chỉnh sửa bản nháp tiếng Anh và tiếng Việt cho rõ ràng, dễ đọc hơn, đồng thời hướng đến việc giữ nguyên ý nghĩa, dữ kiện, tên riêng, trích dẫn, liên kết, con số và mức độ chắc chắn của người viết.

## Nhận diện thương hiệu

Hệ thống logo được cung cấp giới thiệu các biến thể logo và câu tagline của Voxa.

<p><img src="assets/brand/voxa-logo-system.png" alt="Hệ thống logo Voxa gồm logo chữ chính, biểu tượng, các bố cục ngang và dọc, phiên bản đơn sắc và huy hiệu" width="640"></p>

<details>
<summary>Xem poster giới thiệu Voxa</summary>
<p><img src="assets/brand/voxa-launch-poster.png" alt="Poster Voxa với logo, hình minh họa dạng sóng và bốn khung nội dung về hỗ trợ viết" width="480"></p>
</details>

## Bắt đầu

- [Hướng dẫn tiếng Anh](README.md)
- [Cài đặt và sử dụng](#cài-đặt-và-sử-dụng)
- [Quyền riêng tư và sử dụng an toàn](#quyền-riêng-tư-và-sử-dụng-an-toàn)
- [Lịch sử phiên bản](CHANGELOG.md) · [Tình trạng QA và danh sách kiểm tra](QA.md)
- [Hỗ trợ](SUPPORT.md) · [Báo cáo bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md)
- [Lộ trình đề xuất](ROADMAP.md)

## Gói được cung cấp

Artifact **v0.8.0** đã được xem xét là một plugin cho Claude. Manifest của gói liệt kê bốn skill:

- `/humanize` — viết lại bản nháp tiếng Anh hoặc tiếng Việt, có lựa chọn về giọng văn, độ dài và đầu ra.
- `/ai-check` — nhận xét văn phong và độ dễ đọc mà không viết lại.
- `/voice-setup` — tạo hồ sơ văn phong từ mẫu người dùng cung cấp trong cuộc trò chuyện hoặc văn bản.
- `/humanize-docx` — chỉnh sửa tài liệu Word; tài liệu trong gói mô tả đầu ra có theo dõi thay đổi hoặc bản sạch.

Gói còn có tài liệu tham khảo và script Python chạy cục bộ để kiểm tra văn phong, mức độ bảo toàn nội dung và tài liệu. Mô tả này dựa trên tài liệu đóng gói; repository này không chứa mã nguồn plugin hoặc các script.

## Cài đặt và sử dụng

README trong gói mô tả quy trình cài **Claude Cowork / desktop** như sau: mở **Customize → Plugins → Upload**, chọn gói `.plugin`, rồi dùng `/humanize` hoặc `/voxa:humanize` trong cuộc trò chuyện. Đây là hướng dẫn do gói cung cấp, chưa được kiểm thử độc lập tại repository này. Repository không cung cấp liên kết tải gói; hãy kiểm tra trạng thái của release trước khi lấy gói. Không coi release ở trạng thái draft là công khai.

Tài liệu gói yêu cầu Python 3 cho các kiểm tra cục bộ và liệt kê `python-docx` cho tính năng Word. Xem [QA và kiểm thử](QA.md) để phân biệt nội dung được tài liệu hóa với những gì đã xác minh.

### Tương thích

| Môi trường | Trạng thái |
|---|---|
| Claude Cowork / desktop | Artifact được cung cấp là plugin Claude. Quy trình cài đặt do gói mô tả, chưa được kiểm thử độc lập. |
| ChatGPT / Gemini | **Chưa xác minh.** Hướng dẫn thay thế trong README của gói cần tệp `Voxa_Full_Specification.md`; tệp này không có trong gói đã xem xét hoặc repository. |

Không tuyên bố khả năng tương thích ngoài plugin Claude được cung cấp.

## Quyền riêng tư và sử dụng an toàn

Tài liệu gói cho biết script chạy cục bộ, chỉ đọc những tệp người dùng chỉ định và không gọi mạng. Kiểm tra tĩnh các script Python trong gói không phát hiện lời gọi rõ ràng tới thư viện mạng; điều này không phải chứng nhận bảo mật hay bảo đảm về dịch vụ AI được sử dụng. Khi dùng Voxa trong Claude, prompt và bản nháp được xử lý theo điều khoản và cài đặt của dịch vụ đó. Theo tài liệu gói, hồ sơ văn phong chỉ được lưu khi người dùng chủ động chọn lưu.

Chỉ gửi nội dung mà bạn có quyền chia sẻ với dịch vụ AI đã chọn. Không gửi mật khẩu, tài liệu mật hoặc dữ liệu cá nhân của người khác. Hãy xem lại mọi chỉnh sửa, nhất là dữ kiện, trích dẫn và cách diễn đạt mức độ chắc chắn. Điểm văn phong không phải kết quả của công cụ phát hiện AI và không chứng minh quyền tác giả.

## Giấy phép và ghi công

Voxa được phân phối theo [MIT License](LICENSE). Các mẫu tiếng Anh được điều chỉnh từ humanizer của Siqi Chen; thông báo MIT được giữ nguyên tại [LICENSE-humanizer.txt](shared/references/LICENSE-humanizer.txt). Gói cũng ghi nhận ý tưởng từ các dự án khác; hãy đọc phần ghi công đi kèm trước khi phân phối lại nội dung của gói.

Voxa thuộc [AI for Academic Productivity](https://github.com/aaronnguyenlab/ai-academic-productivity), cùng với [Veyra](https://github.com/aaronnguyenlab/veyra) và [Nexora](https://github.com/aaronnguyenlab/nexora).
