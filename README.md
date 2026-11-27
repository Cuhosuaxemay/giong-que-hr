# Giọng Quê HR

Chuyển email nội bộ từ tiếng phổ thông sang giọng miền Trung, kèm voice note đọc sẵn. Model AI chạy ngay trên trình duyệt, nội dung email không rời khỏi máy người dùng.

**Dùng thử:** https://taolaolab.com/giong-que-hr/

Một sản phẩm của [Taolao Lab](https://taolaolab.com).

## Tính năng

- Chuyển đổi từng câu sang giọng miền Trung, giữ nguyên các câu không cần đổi.
- Tô sáng chữ đã đổi, kèm nghĩa tiếng phổ thông.
- Voice note giọng Quang Sơn cho 8 email mẫu.
- Bài luyện nghe 6 câu phản hồi bằng giọng miền Trung.
- Chạy hoàn toàn trên trình duyệt, không có máy chủ.

## Thông số

| Thành phần | Chi tiết |
|---|---|
| Model | Seq2seq encoder–decoder, bản Lite thu nhỏ từ ViT5 |
| Kích thước | 21 triệu tham số, lượng tử hoá int8, 28 MB |
| Dữ liệu huấn luyện | 7.197 câu tiếng miền Trung từ [ViDia2Std](https://huggingface.co/datasets/Biu3010/ViDia2Std) |
| Runtime | [ONNX Runtime Web](https://onnxruntime.ai/) (WebAssembly) |
| Giọng đọc | Quang Sơn, [VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS) |
| Máy chủ | Không sử dụng |

## Giới hạn hiện tại

- Chỉ hỗ trợ giọng miền Trung. Dữ liệu gộp Nghệ Tĩnh, Huế và Quảng, nên một email có thể lẫn từ của nhiều vùng.
- Model đôi khi đổi sai từ, nhất là lời chào và ký tên cuối thư (ví dụ "Thân," thành "Xía,"). Nên xem lại các chữ tô vàng trước khi gửi.
- Voice note chỉ có cho email mẫu; mô hình giọng đọc chưa chạy được trên trình duyệt.
- Bộ dữ liệu có 2.915 câu miền Nam và 758 câu miền Bắc, chưa đủ để hỗ trợ hai giọng này.

## Cấu trúc

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Toàn bộ giao diện, tokenizer và vòng lặp giải mã |
| `model/` | Encoder và decoder ONNX int8, tokenizer |
| `ort/` | Tệp WebAssembly của ONNX Runtime |
| `audio/`, `audio.json` | Voice note làm sẵn cho từng câu mẫu |
| `prompts/` | Prompt đã dùng để xây dựng sản phẩm |

## Chạy trên máy

Trang là file tĩnh, không cần cài gì:

```bash
python3 -m http.server 8000
```

Rồi mở http://localhost:8000.

## Nguồn và giấy phép

- Dữ liệu huấn luyện: [ViDia2Std](https://huggingface.co/datasets/Biu3010/ViDia2Std) (CC BY-NC 4.0). Model trong `model/` được huấn luyện từ dữ liệu này nên chỉ dùng cho mục đích phi thương mại.
- Giọng đọc: Quang Sơn của [VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS) (Apache 2.0).
- Runtime: [ONNX Runtime Web](https://onnxruntime.ai/) (MIT).
- Mã nguồn trang: MIT.
