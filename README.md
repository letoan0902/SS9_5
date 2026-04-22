# SS9_5 - I18N ngắn gọn

## Luồng hoạt động
1. Người dùng truy cập `/?lang=ja` hoặc `/?lang=ko`.
2. `LocaleChangeInterceptor` đọc param `lang` và nhận diện yêu cầu đổi ngôn ngữ.
3. `CookieLocaleResolver` lưu locale vào cookie để những lần quay lại sau vẫn nhớ ngôn ngữ.
4. `MessageSource` nạp file `messages_ja.properties` hoặc `messages_ko.properties`.
5. `index.html` dùng `#{...}` để render chữ đúng ngôn ngữ từ cùng một giao diện duy nhất.

## Vì sao chọn CookieLocaleResolver
Yêu cầu số 2 nói rằng hôm sau khách quay lại web vẫn phải nhớ ngôn ngữ đã chọn. `SessionLocaleResolver` chỉ sống theo session nên không phù hợp. `CookieLocaleResolver` lưu được lâu hơn và đúng với bài toán ghi nhớ sở thích.

## Fallback khi gặp `?lang=ar`
Project dùng:
- `messages.properties`: bundle gốc tiếng Anh
- `messages_ja.properties`: tiếng Nhật
- `messages_ko.properties`: tiếng Hàn

Khi người dùng nhập `/?lang=ar`, Spring vẫn xử lý request bình thường. Vì không tồn tại `messages_ar.properties`, `ResourceBundleMessageSource` sẽ fallback về `messages.properties`, nên trang vẫn hiển thị tiếng Anh mặc định và không bị trắng trang.
