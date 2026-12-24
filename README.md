# cdtools-ocr

Optional text recognition (OCR) package for CDTools PDF. CDTools PDF downloads it once, when "Nhận chữ (OCR)" is used for the first time, checks its SHA-256 and then works offline. Documents never leave the computer.

Gói nhận chữ tùy chọn của CDTools PDF: chỉ tải một lần khi dùng chức năng "Nhận chữ (OCR)" lần đầu, sau đó chạy không cần mạng. Tài liệu không gửi đi đâu.

Máy không có mạng: tải tệp zip đúng hệ điều hành ở mục **Releases**, chép sang máy đó rồi chọn "Chọn tệp có sẵn…" trong CDTools PDF.

## Contents / Thành phần

| Part | Version | Licence |
|---|---|---|
| [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) | 5.5.6 | Apache 2.0 |
| [Leptonica](https://github.com/DanBloomberg/leptonica) | 1.87.0 | BSD 2-Clause |
| [tessdata_fast](https://github.com/tesseract-ocr/tessdata_fast) `vie`, `eng` | 87416418 | Apache 2.0 |

`cdtools-ocr` is a small command-line program that links these libraries statically. It is not an official build of the Tesseract project. The licence texts are in the `licenses` folder of each package.

Windows x64, and Linux x64 with glibc 2.34 or later (Linux Mint 21 and later).
