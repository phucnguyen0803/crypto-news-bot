# Crypto News Bot → Telegram

Bot tự quét 8 nguồn tin (CoinDesk, Cointelegraph, The Block, Decrypt, CryptoSlate, The Defiant, SEC, Fed) mỗi 5 phút. Bot chấm điểm từng tin rồi gửi ngay sang Telegram những tin quan trọng (vĩ mô/Fed, pháp lý/SEC, ETF, hack, sự cố sàn, biến động mạnh). Mỗi tin gửi kèm giá BTC/ETH tại thời điểm đó.

## Quy trình

```
RSS 8 nguồn ──► lọc tin mới (≤ 6h, chưa gửi) ──► chấm điểm từ khoá
      ──► gom tin trùng sự kiện (+2 điểm/nguồn) ──► điểm ≥ MIN_SCORE ──► Telegram
```

| Mức | Điểm | Ví dụ |
|---|---|---|
| 🔴 RẤT QUAN TRỌNG | ≥ 11 | Fed đổi lãi suất, SEC duyệt/từ chối ETF, sàn lớn bị hack |
| 🟠 QUAN TRỌNG | 8–10 | BTC sập mạnh, dòng tiền ETF lớn, kiện tụng |
| 🟡 ĐÁNG CHÚ Ý | 7 | Tin chính sách, exploit DeFi nhỏ |

Ngưỡng mặc định 7 cho khoảng 5–10 tin/ngày. Muốn ít tin hơn thì tăng lên 9, muốn nhiều hơn thì giảm còn 6.

## Bước 1 — Tạo bot Telegram (2 phút)

1. Trong Telegram, mở **@BotFather**, gõ `/newbot`, đặt tên rồi copy **token** (dạng `123456:ABC-...`).
2. Mở bot vừa tạo, bấm **Start** và gửi một tin bất kỳ.
3. Mở trình duyệt vào `https://api.telegram.org/bot<TOKEN>/getUpdates` rồi tìm `"chat":{"id": ...}`. Số đó là **CHAT_ID**.
   (Muốn gửi vào group/channel thì thêm bot vào đó, gửi một tin, xem lại getUpdates. ID của group thường bắt đầu bằng `-100`.)

## Bước 2 — Chạy 24/7 miễn phí bằng GitHub Actions

1. Tạo repo **Public** mới trên GitHub, upload toàn bộ thư mục này lên (giữ nguyên `.github/workflows/`).
   Chọn Public vì GitHub Actions miễn phí không giới hạn cho repo public. Repo private chỉ có 2.000 phút/tháng, mà chạy 5 phút/lần sẽ tốn khoảng 8.600 phút. Token nằm trong Secrets nên được mã hoá, người khác không xem được.
2. Vào repo, chọn **Settings → Secrets and variables → Actions → New repository secret**, rồi thêm:
   - `TELEGRAM_BOT_TOKEN`
   - `TELEGRAM_CHAT_ID`
3. (Tuỳ chọn) Ở tab **Variables**, thêm `MIN_SCORE` để đổi ngưỡng.
4. Vào tab **Actions**, chọn workflow *Crypto News -> Telegram*, rồi bấm **Run workflow**.
   Lần chạy đầu bot gửi tin "✅ đã kích hoạt" và ghi nhận các bài cũ, không gửi dồn. Các lần sau bot tự chạy mỗi 5 phút.

> Lưu ý: GitHub đôi khi trễ lịch 5–15 phút lúc cao điểm. Nếu cần nhanh hơn (1–2 phút), dùng cách bên dưới.

## Cách khác — Chạy trên MacBook (nhanh hơn, cần máy bật)

```bash
export TELEGRAM_BOT_TOKEN="..." TELEGRAM_CHAT_ID="..."
python3 crypto_news_bot.py --test        # gửi tin thử
python3 crypto_news_bot.py --loop 120    # quét mỗi 2 phút, Ctrl+C để dừng
```

## Lệnh hữu ích

- `--dry-run`: in ra tin sẽ gửi mà không gửi (dùng để chỉnh từ khoá)
- Muốn thêm nguồn tin: sửa `FEEDS`. Muốn chỉnh từ khoá hay trọng số: sửa `RULES` trong `crypto_news_bot.py`.
