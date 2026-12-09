# Nguồn và giấy phép của thành phần bên thứ ba

EULA phi thương mại của Offline Meeting AI chỉ áp dụng cho phần thuộc quyền
cấp phép của VanNamDigital. Các thành phần có giấy phép riêng giữ nguyên các
quyền theo giấy phép đó, kể cả quyền sử dụng thương mại nếu giấy phép cho phép.

## Eigen — MPL-2.0

Moonshine Voice 0.1.6 chứa phần Eigen theo MPL-2.0. Nguồn tương ứng được cung
cấp trực tiếp trong bộ cài, sau khi cài tại:

`licenses/sources/moonshine-eigen-d8d8fa29.zip`

Archive chứa cây `core/third-party/Eigen` nguyên bản tại revision Moonshine
`d8d8fa29d05ca67441a7719e70099f9f48917a93`, bao gồm các thông báo và giấy phép
nguồn. Ứng dụng sử dụng DLL Moonshine upstream nguyên bản theo SHA-256 ghi
trong `moonshine-runtime.json`, không sửa mã nguồn Eigen/Moonshine.

- Nguồn trực tuyến: https://github.com/moonshine-ai/moonshine/tree/d8d8fa29d05ca67441a7719e70099f9f48917a93/core/third-party/Eigen
- Giấy phép MPL: `licenses/moonshine/EIGEN-MPL2.txt` trong thư mục cài.
- Nội dung nguồn trong archive giữ nguyên giấy phép của từng tệp.

## Thông báo và giấy phép khác

- `THIRD_PARTY_NOTICES.md`: tên, giấy phép và nguồn của các thành phần.
- `licenses/`: thông báo của codec và Moonshine, cùng `components/` chứa các
  văn bản giấy phép thư viện/model. Một số văn bản dành cho model tùy chọn,
  không có nghĩa là model đó đã được đóng gói trong bộ cài.
- Trong ứng dụng: **Giới thiệu → Thư viện bên thứ ba** có cả giấy phép các
  package Flutter/Dart do Flutter thu thập khi build.
- `engine/python/`: bản quyền Python và giấy phép trong metadata của các
  package đi kèm; `models/`: model card và giấy phép của model được đóng gói.
- QuickMT EN→VI: https://huggingface.co/quickmt/quickmt-en-vi — CC-BY-4.0.
  Weights được cung cấp ở định dạng CTranslate2 INT8; giữ ghi công QuickMT.

Bản cài công khai 2.1.2 đóng gói Zipformer EN và QuickMT EN→VI, cùng các
runtime cần thiết. Các model Whisper, Viet-ASR, SMaLL-100, Supertonic,
Moonshine English và trợ lý AI được tải riêng theo lựa chọn của người dùng.
VinAI AGPL và weights Mozilla/Bergamot chưa xác minh không nằm trong bộ cài
công khai này. Hãy đọc giấy phép của đúng model trước khi phân phối lại.

## English

The application's personal noncommercial EULA does not restrict rights
under the separate licenses of third-party or separately licensed components.
Corresponding Eigen source for the unmodified upstream Moonshine 0.1.6 DLL
is included in `licenses/sources/moonshine-eigen-d8d8fa29.zip` in the installed
package. It is the original `core/third-party/Eigen` tree at the revision
linked above, retaining its source notices and licenses. See the component
notices and About → Third-party libraries for the other licenses.
